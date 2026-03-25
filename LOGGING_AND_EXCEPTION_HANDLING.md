# Logging & Exception Handling Patterns for Django/DRF

> Feed this document to Claude Code as project instructions (CLAUDE.md or system prompt)
> to enforce these patterns in your codebase.

---

## 1. Logging Patterns

### 1.1 Logger initialization

Every module gets one logger at the top. Use the structured logger, not stdlib.

```python
import structlog

logger = structlog.get_logger(__name__)
```

Never use `logging.getLogger()` directly — structlog wraps it and adds context propagation.

### 1.2 Log messages are event names, not sentences

```python
# GOOD — filterable, indexable, grep-able
logger.info("order_created", order_id=order.id, user_id=user.id)
logger.warning("payment_retry_scheduled", order_id=order.id, attempt=3)
logger.error("stripe_webhook_signature_invalid", endpoint="/webhooks/stripe")

# BAD — not searchable, context buried in string
logger.info(f"An order was created by user {user.id}")
logger.warning(f"Retrying payment for order {order.id}, attempt 3")
```

### 1.3 Context goes in kwargs, never in the message

```python
# GOOD — structured, queryable in log aggregation
logger.info("email_sent", recipient=email, template="welcome", latency_ms=42)

# BAD — unstructured, can't filter/aggregate
logger.info(f"Sent {template} email to {email} in 42ms")
```

### 1.4 Use `.exception()` inside except blocks

`.exception()` is identical to `.error()` but automatically attaches the stack trace.

```python
try:
    process_payment(order)
except PaymentGatewayError as e:
    # .exception() captures the traceback automatically
    logger.exception("payment_processing_failed", order_id=order.id, gateway="stripe")
    raise
```

### 1.5 Log levels

| Level | Use for |
|---|---|
| `DEBUG` | Verbose diagnostic info. Disabled in production. |
| `INFO` | Normal lifecycle events: task started, task completed, cache warmed. |
| `WARNING` | Recoverable issues: retry scheduled, fallback used, deprecated code path hit. |
| `ERROR` | Failed operation affecting a single request or task. |
| `CRITICAL` | System-wide failure: database unreachable, worker can't start. |

### 1.6 Request context via middleware

Use `structlog.contextvars.bind_contextvars()` in middleware to auto-attach context to every log within a request. Place it after authentication so user info is available.

```python
def user_logging_context_middleware(get_response):
    def middleware(request):
        if request.user.is_authenticated:
            structlog.contextvars.bind_contextvars(
                user_id=request.user.id,
                org_id=getattr(request.user, "org_id", None),
            )
        return get_response(request)
    return middleware
```

Every log call in that request now automatically includes `user_id` and `org_id` without passing them explicitly.

### 1.7 Task context in Celery

Bind task metadata into structlog context at the start of each task so all logs within the task carry it.

```python
@receiver(signals.bind_extra_task_metadata)
def bind_task_context(sender, signal, task=None, logger=None):
    if task:
        structlog.contextvars.bind_contextvars(task_name=task.name)
```

### 1.8 Suppressing noisy loggers

Silence verbose third-party libraries by either raising their level or routing to `NullHandler`:

```python
# In LOGGING config
"loggers": {
    "boto3": {"level": "WARN"},
    "botocore": {"level": "WARN"},
    "kafka.conn": {"level": "WARN"},
    "django.server": {"handlers": ["null"]},       # dev server noise
    "django.utils.autoreload": {"handlers": ["null"]},  # autoreload noise
}
```

### 1.9 Per-module log level overrides

For tasks/modules where you need visibility even when root is at WARNING/ERROR:

```python
"yourapp.tasks.email": {
    "level": "INFO",
    "handlers": ["console"],
    "propagate": False,  # prevents duplicates with root logger
},
```

---

## 2. Exception Handling Patterns

### 2.1 Exception hierarchy — two tiers

**Tier 1: API exceptions (user-facing).** Extend `APIException`. These are intentional errors returned to the client. They are **not** reported to error tracking.

```python
from rest_framework.exceptions import APIException
from rest_framework import status

class QuotaLimitExceeded(APIException):
    status_code = status.HTTP_402_PAYMENT_REQUIRED
    default_code = "quota_limit_exceeded"
    default_detail = "Your organization has reached its billing limit."

class Conflict(APIException):
    status_code = status.HTTP_409_CONFLICT
    default_code = "conflict"

class ServiceUnavailable(APIException):
    status_code = 503
    default_detail = "Service is temporarily busy. Please try again later."
```

**Tier 2: Everything else (unexpected).** These bubble up as 500s and **are** reported to error tracking.

The reporting callback checks the tier:

```python
def exception_reporting(exception, context):
    """Only report non-API exceptions to error tracking."""
    if not isinstance(exception, APIException):
        logger.exception(exception, path=context["request"].path)
        return capture_exception(exception)
    return None
```

### 2.2 Consistent error response format

All API errors — whether from DRF, custom exceptions, or raw Django views — return the same JSON shape:

```json
{
    "type": "validation_error",
    "code": "invalid",
    "detail": "Human-readable error message",
    "attr": "field_name_or_null"
}
```

For non-DRF views, use a helper to match this format:

```python
def generate_exception_response(
    endpoint: str,
    detail: str,
    code: str = "invalid",
    type: str = "validation_error",
    attr: str | None = None,
    status_code: int = 400,
) -> JsonResponse:
    return JsonResponse(
        {"type": type, "code": code, "detail": detail, "attr": attr},
        status=status_code,
    )
```

### 2.3 View-level patterns

**Catch `IntegrityError` and translate to validation error:**

```python
class OrderViewSet(viewsets.ModelViewSet):
    def perform_create(self, serializer):
        try:
            serializer.save()
        except IntegrityError:
            raise serializers.ValidationError(
                {"name": "An order with this name already exists."}
            )
```

**Catch, log, capture, re-raise for unexpected errors:**

```python
def perform_update(self, serializer):
    try:
        serializer.save()
    except Exception as e:
        logger.exception("order_update_failed", order_id=self.kwargs["pk"])
        capture_exception(e)
        raise
```

**Catch `DoesNotExist` and translate to DRF exception:**

```python
try:
    flag = FeatureFlag.objects.get(pk=flag_id, team_id=team_id)
except FeatureFlag.DoesNotExist:
    raise serializers.ValidationError("Feature flag does not exist.")
```

### 2.4 Serializer validation patterns

- Single-field validation raises `ValidationError` with a string.
- Cross-field validation raises `ValidationError` with a dict keyed by field name.

```python
class OrderSerializer(serializers.ModelSerializer):
    def validate_quantity(self, value):
        if value <= 0:
            raise serializers.ValidationError("Quantity must be positive.")
        return value

    def validate(self, attrs):
        if attrs.get("start_date") and attrs.get("end_date"):
            if attrs["start_date"] > attrs["end_date"]:
                raise serializers.ValidationError(
                    {"end_date": "End date must be after start date."}
                )
        return attrs
```

### 2.5 Centralized exception capture

One function for sending exceptions to your tracking service. Enriches with Celery task context when running inside a worker.

```python
def capture_exception(error=None, additional_properties=None):
    """Send unexpected exceptions to error tracking (Sentry, etc.)."""
    properties = additional_properties or {}
    # Enrich with Celery context if running in a task
    try:
        from celery import current_task
        if current_task and current_task.request.id:
            properties["celery_task_name"] = current_task.name
            properties["celery_task_retries"] = current_task.request.retries
    except Exception:
        pass

    sentry_sdk.capture_exception(error)  # or your tracking SDK
    logger.exception(error)
```

---

## 3. Background Task Error Patterns

### 3.1 Transient vs fatal exception hierarchy

Separate retryable errors from permanent failures so retry logic can `isinstance()` check:

```python
class ProcessTaskError(Exception):
    """Base for all task errors."""
    pass

class ProcessTaskFatalError(ProcessTaskError):
    """Do NOT retry: permissions, missing config, invalid input."""
    pass

class ProcessTaskTransientError(ProcessTaskError):
    """Safe to retry: rate limit, timeout, network blip."""
    pass
```

### 3.2 Celery auto-retry with backoff

Declare retryable exception types on the task decorator — Celery handles retry + backoff automatically:

```python
@shared_task(
    autoretry_for=(
        ConnectionError,
        TimeoutError,
        ProcessTaskTransientError,
    ),
    retry_backoff=1,            # exponential: 1s, 2s, 4s, 8s...
    retry_backoff_max=10,       # capped at 10s
    max_retries=10,
    expires=60 * 10,            # discard if queued > 10min
    reject_on_worker_lost=True, # re-queue if worker crashes
    acks_late=True,             # ack after completion, not receipt
)
def process_data_task(data_id: int) -> None:
    ...
```

### 3.3 Error classification for observability

Classify errors into categories to power dashboards and alerting:

```python
class ErrorCategory(StrEnum):
    TRANSIENT = "transient"       # retry with backoff
    RATE_LIMITED = "rate_limited"  # retry with longer backoff
    USER_ERROR = "user_error"     # return to user, don't retry
    ERROR = "error"               # alert + investigate
    CANCELLED = "cancelled"       # no action needed
```

Walk the `__cause__` chain to classify wrapped exceptions:

```python
def is_non_retryable(error: Exception) -> bool:
    current: BaseException | None = error
    while current is not None:
        if classify(current) == ErrorCategory.USER_ERROR:
            return True
        current = current.__cause__
    return False
```

### 3.4 External API / LLM retry strategies

For calls to external APIs, use a `retry_strategy` property on exceptions to tell the caller how to retry:

```python
class ToolError(Exception):
    @property
    def retry_strategy(self) -> str:
        return "never"

class ToolTransientError(ToolError):
    """Network blip, rate limit — retry same request."""
    @property
    def retry_strategy(self) -> str:
        return "once"

class ToolRetryableError(ToolError):
    """Payload too large, bad params — retry with adjusted input."""
    @property
    def retry_strategy(self) -> str:
        return "adjusted"

class ToolFatalError(ToolError):
    """Permissions, config — do not retry."""
    @property
    def retry_strategy(self) -> str:
        return "never"
```

---

## 4. Rules Summary

1. **One logger per module:** `logger = structlog.get_logger(__name__)` at module top.
2. **Event names, not sentences:** `"order_created"` not `"An order was created"`.
3. **Context in kwargs:** `logger.info("evt", order_id=1)` not `logger.info(f"evt {order_id}")`.
4. **`.exception()` in except blocks** — auto-captures traceback.
5. **Never log sensitive data** — no passwords, tokens, PII.
6. **API exceptions extend `APIException`** — they are user-facing and not reported to error tracking.
7. **Only unexpected exceptions go to error tracking** — the `exception_reporting` callback gates this.
8. **Consistent JSON error shape** — `{type, code, detail, attr}` everywhere, including non-DRF views.
9. **Translate DB errors to validation errors** — `IntegrityError` → `ValidationError`, `DoesNotExist` → `ValidationError` or `NotFound`.
10. **Separate transient from fatal errors** — use exception hierarchies so retry logic can `isinstance()` check.
11. **Celery tasks declare `autoretry_for`** — with exponential backoff and a max retry cap.
12. **Bind request/task context via middleware** — `structlog.contextvars.bind_contextvars()` enriches all downstream logs automatically.
