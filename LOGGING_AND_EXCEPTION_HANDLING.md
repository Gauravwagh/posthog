# Logging & Exception Handling Guide for Django Projects

> Extracted from the PostHog codebase. Use this as Claude Code instructions to implement
> the same patterns in your Django project.

---

## Overview

This guide covers a production-grade logging and exception handling setup for Django using:

- **structlog** — structured, context-rich logging with JSON output for production
- **django-structlog** — auto-injects request metadata (request_id, user_id) into every log
- **drf-exceptions-hog** — consistent JSON error responses for DRF APIs
- **Sentry or PostHog** — external error tracking for unhandled exceptions
- **Celery integration** — structured logs in async tasks with auto-retry patterns

---

## 1. Dependencies

```
# pyproject.toml or requirements.txt
structlog>=23.1.0
django-structlog>=6.0
drf-exceptions-hog>=0.4.0
sentry-sdk[django]  # or posthoganalytics for PostHog error tracking
```

---

## 2. Logging Configuration

Create a `settings/logs.py` file (or add to your main settings) with this configuration:

```python
# settings/logs.py
import os
import logging
import threading

import structlog

DEBUG = os.getenv("DEBUG", "false").lower() == "true"
TEST = os.getenv("TEST", "false").lower() == "true"

# --- Configuration knobs via env vars ---
LOGGING_FORMATTER_NAME = os.getenv("LOGGING_FORMATTER_NAME", "default")
# "default" = colored console output (dev), "json" = single-line JSON (production)

DEFAULT_LOG_LEVEL = os.getenv("DJANGO_LOG_LEVEL", "ERROR" if TEST else "INFO")
# Tests use ERROR to keep output clean; production uses INFO


# --- Custom filter: suppress noisy libraries ---
class FilterStatsd(logging.Filter):
    """Suppress noisy statsd client logs."""
    def filter(self, record):
        return not record.name.startswith("statsd.client")


# --- Custom processor: add process/thread IDs ---
def add_pid_and_tid(
    logger: logging.Logger,
    method_name: str,
    event_dict: structlog.types.EventDict,
) -> structlog.types.EventDict:
    """Add process ID and thread ID to every log entry for debugging concurrency issues."""
    event_dict["pid"] = os.getpid()
    event_dict["tid"] = threading.get_ident()
    return event_dict


# --- Shared processor chain for both structlog and stdlib loggers ---
foreign_pre_chain: list[structlog.types.Processor] = [
    structlog.contextvars.merge_contextvars,     # inject bound context (request_id, team_id, etc.)
    structlog.processors.TimeStamper(fmt="iso"),  # ISO 8601 timestamps
    structlog.stdlib.add_logger_name,             # logger name in output
    structlog.stdlib.add_log_level,               # log level in output
    add_pid_and_tid,                              # custom: pid + tid
    structlog.stdlib.PositionalArgumentsFormatter(),
    structlog.processors.StackInfoRenderer(),
    structlog.processors.format_exc_info,         # format exceptions nicely
    structlog.processors.UnicodeDecoder(),
]


# --- Configure structlog ---
structlog.configure(
    processors=[
        structlog.stdlib.filter_by_level,         # respect log levels
        *foreign_pre_chain,
        structlog.stdlib.ProcessorFormatter.wrap_for_formatter,
    ],
    context_class=structlog.threadlocal.wrap_dict(dict),
    logger_factory=structlog.stdlib.LoggerFactory(),
    wrapper_class=structlog.stdlib.BoundLogger,
    cache_logger_on_first_use=True,
)


# --- Django LOGGING dict ---
LOGGING = {
    "version": 1,
    "disable_existing_loggers": True,
    "formatters": {
        # Pretty colored output for local development
        "default": {
            "()": structlog.stdlib.ProcessorFormatter,
            "processor": structlog.dev.ConsoleRenderer(colors=DEBUG),
            "foreign_pre_chain": foreign_pre_chain,
        },
        # Single-line JSON for production log aggregation (ELK, Datadog, etc.)
        "json": {
            "()": structlog.stdlib.ProcessorFormatter,
            "processor": structlog.processors.JSONRenderer(),
            "foreign_pre_chain": foreign_pre_chain,
        },
    },
    "filters": {
        "filter_statsd": {
            "()": "yourproject.settings.logs.FilterStatsd",  # adjust import path
        },
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "formatter": LOGGING_FORMATTER_NAME,  # switch via env var
            "filters": ["filter_statsd"],
        },
        "null": {
            "class": "logging.NullHandler",
        },
    },
    "root": {
        "handlers": ["console"],
        "level": DEFAULT_LOG_LEVEL,
    },
    "loggers": {
        # Django core
        "django": {
            "handlers": ["console"],
            "level": DEFAULT_LOG_LEVEL,
        },
        "django.server": {
            "handlers": ["null"],  # suppress noisy dev server logs
        },
        "django.utils.autoreload": {
            "handlers": ["null"],  # suppress autoreload logs
        },

        # Noisy third-party libraries
        "kafka.conn": {"level": "WARN"},
        "boto3": {"level": "WARN"},
        "botocore": {"level": "WARN"},

        # App-specific loggers — set to INFO to see task progress even when
        # root is at WARNING/ERROR
        "yourproject.tasks.email": {
            "level": "INFO",
            "handlers": ["console"],
            "propagate": False,
        },
        "yourproject.tasks.exports": {
            "level": "INFO",
            "handlers": ["console"],
            "propagate": False,
        },
        # Add more as needed...
    },
}
```

### Key design decisions

| Decision | Rationale |
|---|---|
| `disable_existing_loggers: True` | Prevents duplicate logs from third-party libraries that configure their own loggers |
| Dual formatters (`default` + `json`) | Switch between human-readable dev output and machine-parseable production output via a single env var |
| `NullHandler` for Django server/autoreload | These produce noisy, low-value logs in development |
| `propagate: False` on task loggers | Prevents duplicate log entries when both root and specific loggers handle the same message |
| `filter_by_level` as first processor | Short-circuits processing of messages below the threshold before any expensive formatting |

---

## 3. Django Settings Integration

In your main `settings.py` or `settings/base.py`:

```python
# settings/base.py

INSTALLED_APPS = [
    # ...
    "django_structlog",  # adds request middleware and Celery integration
    # ...
]

MIDDLEWARE = [
    # ... (security, sessions, auth middleware first)
    "django_structlog.middlewares.RequestMiddleware",  # auto-injects request_id, user_id
    "yourproject.middleware.per_request_logging_context_middleware",  # custom context
    "yourproject.middleware.user_logging_context_middleware",  # team/org context
    # ...
]

# DRF configuration
REST_FRAMEWORK = {
    # ... other settings ...
    "EXCEPTION_HANDLER": "exceptions_hog.exception_handler",
}

# django-structlog Celery integration
DJANGO_STRUCTLOG_CELERY_ENABLED = True
```

---

## 4. Custom Logging Middleware

Add request context that enriches every log entry during a request:

```python
# middleware.py
import structlog
from django.conf import settings
from django.http import HttpRequest, HttpResponse
from typing import Callable


def per_request_logging_context_middleware(
    get_response: Callable[[HttpRequest], HttpResponse],
) -> Callable[[HttpRequest], HttpResponse]:
    """
    Adds per-request context to all log entries.
    Placed after django-structlog's RequestMiddleware which provides request_id.
    """
    def middleware(request: HttpRequest) -> HttpResponse:
        structlog.contextvars.bind_contextvars(
            host=request.headers.get("host", ""),
            x_forwarded_for=request.headers.get("x-forwarded-for", ""),
            # Add any deployment-specific context:
            container_hostname=getattr(settings, "CONTAINER_HOSTNAME", ""),
        )
        return get_response(request)

    return middleware


def user_logging_context_middleware(
    get_response: Callable[[HttpRequest], HttpResponse],
) -> Callable[[HttpRequest], HttpResponse]:
    """
    Adds user/team context to logs. Must be placed AFTER authentication middleware.
    """
    def middleware(request: HttpRequest) -> HttpResponse:
        if request.user.is_authenticated:
            structlog.contextvars.bind_contextvars(
                team_id=getattr(request.user, "current_team_id", None),
                # Add org_id, role, or other user context as needed
            )
        return get_response(request)

    return middleware
```

---

## 5. How to Use Loggers in Code

### The standard pattern — use everywhere

```python
import structlog

logger = structlog.get_logger(__name__)
```

### Logging with structured context

```python
# Simple informational log
logger.info("worker_metrics_initialized", cohort_backlog=backlog)

# Warning with context
logger.warning("failed_to_initialize_worker_metrics", error=str(e))

# Error with structured fields
logger.error(
    "admin_oauth2_no_user_email",
    user_id=request.user.id,
    username=request.user.username,
)

# Exception logging (includes stack trace automatically)
logger.exception(
    "admin_oauth2_callback_error",
    error=str(e),
    user=request.user.email,
)
```

### Rules for logging

1. **Always use `structlog.get_logger(__name__)`** — not `logging.getLogger()`.
   structlog wraps stdlib logging and adds structured context.
2. **Use event names, not sentences** — `"order_created"` not `"An order was created"`.
   Event names are filterable and indexable.
3. **Pass context as keyword arguments** — `logger.info("event", order_id=123, user_id=456)`,
   not `logger.info(f"event order_id={123}")`.
4. **Use `.exception()` for caught exceptions** — it auto-captures the stack trace.
5. **Never log sensitive data** — no passwords, tokens, full credit card numbers, PII.

---

## 6. Exception Handling

### 6.1 Custom exception classes

Define all API exceptions in a single file for consistency:

```python
# exceptions.py
from typing import Any, Optional, TypedDict

from django.http import HttpRequest, JsonResponse
from rest_framework import status
from rest_framework.exceptions import APIException

import structlog

logger = structlog.get_logger(__name__)


# --- Custom API exceptions ---

class RequestParsingError(Exception):
    """Non-API exception for request parsing failures."""
    pass


class QuotaLimitExceeded(APIException):
    """User has exceeded their billing quota."""
    status_code = status.HTTP_402_PAYMENT_REQUIRED
    default_code = "quota_limit_exceeded"
    default_detail = "Your organization has reached its billing limit for this resource."


class PaidFeatureException(APIException):
    """Feature requires a paid plan."""
    status_code = status.HTTP_402_PAYMENT_REQUIRED
    default_code = "payment_required"

    def __init__(self, feature: Optional[str] = None) -> None:
        feature_name = feature.capitalize().replace("_", " ") if feature else "This feature"
        super().__init__(detail=f"{feature_name} requires a paid plan.")


class Conflict(APIException):
    """Resource conflict (e.g., concurrent modification)."""
    status_code = status.HTTP_409_CONFLICT
    default_code = "conflict"


class ServiceUnavailable(APIException):
    """Downstream service is temporarily overloaded."""
    status_code = 503
    default_detail = "Service is temporarily busy. Please try again later."


class QueryTimeOut(APIException):
    """Database query exceeded time limit."""
    status_code = 504
    default_detail = "Query timed out. Try reducing the scope of your request."


# --- Exception context type ---

class ExceptionContext(TypedDict):
    request: HttpRequest


# --- Exception reporting callback (used by drf-exceptions-hog) ---

def exception_reporting(exception: Exception, context: ExceptionContext) -> Optional[str]:
    """
    Determines which exceptions to report to error tracking.
    Used by drf-exceptions-hog as the EXCEPTION_REPORTING callback.

    Key design: APIExceptions are intentional user-facing errors and are NOT reported.
    Only unexpected exceptions (500s) are sent to error tracking.
    """
    if not isinstance(exception, APIException):
        logger.exception(exception, path=context["request"].path)
        return capture_exception(exception)
    return None


# --- Consistent error response for non-DRF endpoints ---

def generate_exception_response(
    endpoint: str,
    detail: Any,
    code: str = "invalid",
    type: str = "validation_error",
    attr: Optional[str] = None,
    status_code: int = status.HTTP_400_BAD_REQUEST,
) -> JsonResponse:
    """
    Generates a JSON error response matching drf-exceptions-hog format.
    Use this for endpoints NOT handled by DRF (e.g., raw Django views).
    """
    return JsonResponse(
        {"type": type, "code": code, "detail": detail, "attr": attr},
        status=status_code,
    )
```

### 6.2 Error response format

All API errors follow a consistent JSON structure:

```json
{
  "type": "validation_error",
  "code": "invalid",
  "detail": "Human-readable error message",
  "attr": "field_name_or_null"
}
```

The `type` field categories:
- `"validation_error"` — 400, bad input
- `"authentication_error"` — 401/403, auth issues
- `"throttled_error"` — 429, rate limited
- `"server_error"` — 500, unhandled exception
- Custom types as needed

### 6.3 DRF settings for exception handling

```python
# settings.py
REST_FRAMEWORK = {
    "EXCEPTION_HANDLER": "exceptions_hog.exception_handler",
}

# drf-exceptions-hog configuration
EXCEPTIONS_HOG = {
    "EXCEPTION_REPORTING": "yourproject.exceptions.exception_reporting",
}
```

This setup means:
1. **DRF `APIException` subclasses** → rendered as structured JSON automatically
2. **Unhandled exceptions** → rendered as `{"type": "server_error", ...}` and reported
   to your error tracking service via the `exception_reporting` callback
3. **Non-DRF views** → use `generate_exception_response()` to match the same format

---

## 7. Error Capture / Tracking

Create a centralized exception capture utility:

```python
# exceptions_capture.py
import structlog

logger = structlog.get_logger(__name__)


def capture_exception(
    error: Exception | None = None,
    additional_properties: dict | None = None,
) -> str | None:
    """
    Capture an exception to your error tracking service (Sentry, PostHog, etc.).
    Returns an event ID if captured, None otherwise.

    Usage:
        try:
            risky_operation()
        except Exception as e:
            capture_exception(e, {"endpoint": "/api/orders"})
    """
    # --- Option A: Sentry ---
    import sentry_sdk
    return sentry_sdk.capture_exception(error)

    # --- Option B: PostHog error tracking ---
    # from posthoganalytics import capture_exception as posthog_capture_exception
    # properties = additional_properties or {}
    # properties.update(_celery_properties())  # add task context if in a worker
    # return posthog_capture_exception(error, properties=properties)


def _celery_properties() -> dict:
    """Add Celery task context to error reports for easier debugging."""
    try:
        from celery import current_task
        task = current_task
        if task and task.request and task.request.id is not None:
            return {
                "celery_task_name": task.name,
                "celery_task_retries": task.request.retries,
            }
    except Exception:
        pass
    return {}
```

---

## 8. Celery Integration

### 8.1 Celery app setup

```python
# celery.py
import os
from celery import Celery
from celery.signals import setup_logging, worker_process_init
from django.dispatch import receiver
from django_structlog.celery.steps import DjangoStructLogInitStep
import django_structlog.celery.signals as signals

import structlog

logger = structlog.get_logger(__name__)

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "yourproject.settings")

app = Celery("yourproject")
app.config_from_object("django.conf:settings", namespace="CELERY")
app.autodiscover_tasks()

# Register structlog step for Celery workers
app.steps["worker"].add(DjangoStructLogInitStep)


@setup_logging.connect
def receiver_setup_logging(loglevel, logfile, format, colorize, **kwargs) -> None:
    """Override Celery's logging setup to use our structlog configuration."""
    from logging import config as logging_config
    from yourproject.settings import logs
    logging_config.dictConfig(logs.LOGGING)


@receiver(signals.bind_extra_task_metadata)
def receiver_bind_extra_request_metadata(sender, signal, task=None, logger=None):
    """Add task name to structlog context for every Celery task."""
    if task:
        structlog.contextvars.bind_contextvars(task_name=task.name)


@worker_process_init.connect
def on_worker_start(**kwargs) -> None:
    """Initialize services when a worker process starts."""
    # Initialize Sentry, analytics, metrics, etc.
    pass
```

### 8.2 Task retry patterns

```python
# tasks.py
from celery import shared_task


@shared_task(
    ignore_result=True,
    acks_late=True,
    autoretry_for=(
        ConnectionError,        # network issues
        TimeoutError,           # query timeouts
        # Add your transient exception classes here
    ),
    retry_backoff=1,            # exponential backoff multiplier (1, 2, 4, 8, ...)
    retry_backoff_max=10,       # cap backoff at 10 seconds
    max_retries=10,             # give up after 10 attempts
    expires=60 * 10,            # task expires after 10 minutes (prevents queue buildup)
    reject_on_worker_lost=True, # re-queue if worker dies mid-task
    track_started=True,         # track when task begins execution
)
def process_data_task(data_id: int) -> None:
    logger = structlog.get_logger(__name__)
    logger.info("process_data_started", data_id=data_id)

    try:
        # ... do work ...
        pass
    except Exception as e:
        logger.exception("process_data_failed", data_id=data_id)
        capture_exception(e, {"data_id": data_id})
        raise  # let Celery's autoretry handle it
```

---

## 9. Error Classification Pattern

For services that interact with external systems (databases, APIs), classify errors
to drive retry behavior and observability:

```python
# error_classification.py
from enum import StrEnum
from dataclasses import dataclass
from typing import Optional


class ErrorCategory(StrEnum):
    SUCCESS = "success"
    CANCELLED = "cancelled"
    RATE_LIMITED = "rate_limited"
    USER_ERROR = "user_error"
    ERROR = "error"
    TRANSIENT = "transient"


@dataclass
class ErrorMeta:
    name: str
    user_safe: bool | str = False
    category: ErrorCategory | None = None

    def get_category(self) -> ErrorCategory:
        if self.category is not None:
            return self.category
        if self.user_safe:
            return ErrorCategory.USER_ERROR
        return ErrorCategory.ERROR


def classify_error(e: Exception) -> ErrorCategory:
    """
    Classify exceptions into categories for observability and retry decisions.

    - RATE_LIMITED / TRANSIENT → safe to retry with backoff
    - USER_ERROR → return error to user, do not retry
    - ERROR → log + alert, may or may not retry
    """
    if isinstance(e, ConnectionError):
        return ErrorCategory.TRANSIENT
    if isinstance(e, TimeoutError):
        return ErrorCategory.TRANSIENT
    # Add your domain-specific classification here
    return ErrorCategory.ERROR


def is_non_retryable_error(error: Exception) -> bool:
    """
    Walk the exception __cause__ chain to check for non-retryable errors.
    Useful for wrapped exceptions from ORMs or HTTP clients.
    """
    current: BaseException | None = error
    while current is not None:
        category = classify_error(current) if isinstance(current, Exception) else ErrorCategory.ERROR
        if category == ErrorCategory.USER_ERROR:
            return True
        current = current.__cause__
    return False
```

---

## 10. Transient vs Fatal Error Pattern

For background jobs and LLM/API integrations, separate transient (retryable) errors
from fatal (non-retryable) ones:

```python
# task_exceptions.py


class ProcessTaskError(Exception):
    """Base error for background task processing."""
    pass


class ProcessTaskFatalError(ProcessTaskError):
    """Non-retryable error: permissions, missing config, validation failures."""
    pass


class ProcessTaskTransientError(ProcessTaskError):
    """Retryable error: rate limits, timeouts, network issues."""
    pass


# For LLM / external API integrations:
class ToolError(Exception):
    """Base error for external tool/API calls."""

    @property
    def retry_strategy(self) -> str:
        return "never"  # override in subclasses


class ToolFatalError(ToolError):
    """Do not retry — permissions, config, or validation issue."""

    @property
    def retry_strategy(self) -> str:
        return "never"


class ToolTransientError(ToolError):
    """Retry once without changes — network blip, rate limit."""

    @property
    def retry_strategy(self) -> str:
        return "once"


class ToolRetryableError(ToolError):
    """Retry with adjusted inputs — payload too large, invalid params."""

    @property
    def retry_strategy(self) -> str:
        return "adjusted"
```

---

## 11. View / Serializer Exception Patterns

### In DRF views

```python
# views.py
from rest_framework import serializers
from django.db import IntegrityError

import structlog
from yourproject.exceptions import capture_exception

logger = structlog.get_logger(__name__)


class OrderViewSet(viewsets.ModelViewSet):
    def perform_create(self, serializer):
        try:
            instance = serializer.save()
        except IntegrityError:
            raise serializers.ValidationError(
                {"name": "An order with this name already exists."}
            )

    def perform_update(self, serializer):
        try:
            serializer.save()
        except Exception as e:
            logger.exception("order_update_failed", order_id=self.kwargs["pk"])
            capture_exception(e)
            raise
```

### In serializers

```python
# serializers.py
from rest_framework import serializers


class OrderSerializer(serializers.ModelSerializer):
    def validate_quantity(self, value):
        if value <= 0:
            raise serializers.ValidationError("Quantity must be positive.")
        return value

    def validate(self, attrs):
        # Cross-field validation
        if attrs.get("start_date") and attrs.get("end_date"):
            if attrs["start_date"] > attrs["end_date"]:
                raise serializers.ValidationError(
                    {"end_date": "End date must be after start date."}
                )
        return attrs
```

---

## 12. Quick Reference

### Log levels guide

| Level | When to use |
|---|---|
| `DEBUG` | Verbose diagnostic info (disabled in production) |
| `INFO` | Normal operations: task started, task completed, metrics initialized |
| `WARNING` | Recoverable issues: retry needed, deprecated usage, fallback activated |
| `ERROR` | Failed operations that affect a single request/task |
| `CRITICAL` | System-wide failures: database down, can't start worker |
| `.exception()` | Same as ERROR but auto-includes stack trace. Use inside `except` blocks. |

### Exception hierarchy guide

```
Exception
├── APIException (DRF) — user-facing, NOT reported to error tracking
│   ├── ValidationError (400)
│   ├── AuthenticationFailed (401)
│   ├── PermissionDenied (403)
│   ├── NotFound (404)
│   ├── QuotaLimitExceeded (402)  — custom
│   ├── Conflict (409)            — custom
│   ├── ServiceUnavailable (503)  — custom
│   └── QueryTimeOut (504)        — custom
│
├── ProcessTaskError — background job errors
│   ├── ProcessTaskFatalError    — do not retry
│   └── ProcessTaskTransientError — retry with backoff
│
└── (other unhandled)            — reported to error tracking, returns 500
```

### Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `LOGGING_FORMATTER_NAME` | `"default"` | `"default"` for console, `"json"` for production |
| `DJANGO_LOG_LEVEL` | `"INFO"` (prod) / `"ERROR"` (test) | Root log level |
| `SENTRY_DSN` | — | Sentry error tracking DSN |
| `DEBUG` | `"false"` | Enables colored console output |

### Checklist for new code

- [ ] Use `logger = structlog.get_logger(__name__)` at module level
- [ ] Use event names (snake_case), not sentences
- [ ] Pass context as kwargs, not in the message string
- [ ] Custom API errors extend `APIException` with appropriate `status_code`
- [ ] Celery tasks use `autoretry_for` for transient errors
- [ ] `capture_exception()` is called for unexpected errors only
- [ ] Non-DRF views use `generate_exception_response()` for consistent error format
