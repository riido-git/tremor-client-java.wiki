# Tremor Java Client

**tremor-client-java** is a lightweight Java 8 client for Tremor ingestion. It keeps the public API small, uses OkHttp for transport, Gson for JSON, and focuses on one job: sending exception events to Tremor cleanly.

## What It Covers

- Synchronous ingestion to `POST /tremor/api/v1/ingest`
- API key authentication with `X-API-Key`
- Direct `Throwable` capture for the easy path
- Explicit event builders when you want full payload control
- Caller-managed or library-managed `OkHttpClient`
- Local validation before the HTTP request is sent
- Fingerprint return value from Tremor on success

## Quick Examples

### Capture a Throwable

```java
import in.riido.tremor.client.TremorClient;

try (TremorClient client = new TremorClient("your-api-key")) {
    String fingerprint = client.send(new IllegalStateException("checkout failed"));
}
```

### Capture a Throwable with Tags and Custom Data

```java
import in.riido.tremor.client.TremorCaptureOptions;
import in.riido.tremor.client.TremorClient;

TremorCaptureOptions options = TremorCaptureOptions.builder()
    .tag("payments")
    .tag("critical")
    .putUserCustomData("orderId", "12345")
    .version("1.2.3")
    .build();

try (TremorClient client = new TremorClient("http://localhost:8080/tremor", "your-api-key")) {
    String fingerprint = client.send(new IllegalStateException("checkout failed"), options);
}
```

### Suppress, Report, and Continue

```java
import in.riido.tremor.client.TremorCaptureOptions;
import in.riido.tremor.client.TremorClient;

try (TremorClient client = new TremorClient("your-api-key")) {
    client.reportAndSuppress(
        TremorCaptureOptions.builder().tag("background-job").build(),
        () -> {
            runJob();
        });
}
```

### Send an Explicit Event

```java
import in.riido.tremor.client.TremorClient;
import in.riido.tremor.client.model.TremorError;
import in.riido.tremor.client.model.TremorEvent;
import in.riido.tremor.client.model.TremorStackFrame;

TremorError error = TremorError.builder()
    .className("java.lang.IllegalStateException")
    .message("checkout failed")
    .frame(new TremorStackFrame("CheckoutService", "submit", "CheckoutService.java", 42))
    .build();

TremorEvent event = TremorEvent.builder()
    .machineName("api-1")
    .version("1.2.3")
    .tag("payments")
    .error(error)
    .build();

try (TremorClient client = new TremorClient("your-api-key")) {
    String fingerprint = client.send(event);
}
```

## Requirements

- Java 8 or higher
- A Tremor server exposing `/tremor/api/v1/ingest`
- A valid Tremor API key

## Getting Started

1. [Installation](Installation)
2. [Configuration](Configuration)
3. [Throwable Capture](Throwable-Capture)
4. [Explicit Event Model](Explicit-Event-Model)
5. [Error Handling](Error-Handling)
6. [Troubleshooting](Troubleshooting)

## Documentation

### Core Pages

- [Installation](Installation)
- [Configuration](Configuration)
- [Error Handling](Error-Handling)
- [Troubleshooting](Troubleshooting)

### Sending Events

- [Throwable Capture](Throwable-Capture)
- [Explicit Event Model](Explicit-Event-Model)

## License

Apache License 2.0
