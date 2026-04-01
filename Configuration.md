# Configuration

This page covers the client constructors, base URL rules, and `OkHttpClient` ownership model.

## Constructors

`TremorClient` is the main public entry point.

| Constructor | Use case |
|-------------|----------|
| `new TremorClient(apiKey)` | Use local Tremor at `http://localhost:8080/tremor` |
| `new TremorClient(baseUrl, apiKey)` | Use a specific Tremor server |
| `new TremorClient(apiKey, okHttpClient)` | Reuse your own shared `OkHttpClient` with the default base URL |
| `new TremorClient(baseUrl, apiKey, okHttpClient)` | Reuse your own shared `OkHttpClient` and custom base URL |

## Base URL Rules

- Default base URL: `http://localhost:8080/tremor`
- Ingest path: `/api/v1/ingest`
- Resolved request target: `${baseUrl}/api/v1/ingest`
- `baseUrl` must be an absolute URL
- Trailing `/` is normalized away
- If `baseUrl` already ends with `/api/v1/ingest`, it is used as-is

Examples:

```java
new TremorClient("your-api-key");
new TremorClient("http://localhost:8080/tremor", "your-api-key");
new TremorClient("https://tremor.example.com/tremor", "your-api-key");
new TremorClient("https://tremor.example.com/tremor/api/v1/ingest", "your-api-key");
```

## API Key

Pass your Tremor key to the constructor and use the client normally.

The low-level HTTP authentication details are handled internally by the client.

```java
TremorClient client = new TremorClient("http://localhost:8080/tremor", "your-api-key");
```

## OkHttp Ownership

Each `TremorClient` resolves exactly one `OkHttpClient`.

- If you pass an `OkHttpClient`, that single client instance is used
- If you do not pass one, the library creates one internally
- `close()` only shuts down the internally created client
- A caller-provided `OkHttpClient` is never shut down by the library

This is the correct setup when your application already has a shared `OkHttpClient`.

```java
import in.riido.tremor.client.TremorClient;
import okhttp3.OkHttpClient;

OkHttpClient okHttpClient = new OkHttpClient();

TremorClient client =
    new TremorClient("https://tremor.example.com/tremor", "your-api-key", okHttpClient);
```

## Default Timeouts

When the library creates its own `OkHttpClient`, it uses:

- connect timeout: 5 seconds
- read timeout: 10 seconds
- write timeout: 10 seconds
- call timeout: 30 seconds

If you need different transport behavior, provide your own `OkHttpClient`.

## Thread Safety

`TremorClient` is safe to reuse across threads because:

- configuration is immutable after construction
- request-scoped metadata stays in `TremorEvent` or `TremorCaptureOptions`
- the resolved `OkHttpClient` is shared by the client instance

## Closing the Client

Use `try`-with-resources when the library owns the transport:

```java
try (TremorClient client = new TremorClient("your-api-key")) {
    client.send(new IllegalStateException("boom"));
}
```

If you pass a shared `OkHttpClient`, closing `TremorClient` does not shut down that shared transport.
