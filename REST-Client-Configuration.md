Create the REST client once with `whalealert.NewClient(apiKey, options...)` and reuse it. The client initializes the `Status`, `Transactions`, `Blocks`, and `Addresses` services and is documented as safe for concurrent use after construction. [1]

```go
client := whalealert.NewClient(apiKey)
```

## Default behavior

The default REST base URL is `https://leviathan.whale-alert.io`. The library creates an `http.Client` with a 30-second timeout, sends its default `User-Agent`, and disables retries until explicitly configured. [1]

| Setting | Default | Notes |
|---|---:|---|
| Base URL | `https://leviathan.whale-alert.io` | Override primarily for tests or a compatible service endpoint. [1] |
| HTTP timeout | `30s` | Applied by the default HTTP client. [1] |
| User-Agent | `whale-alert-go/1.0.0 (+https://github.com/tigusigalpa/whale-alert-go)` | May be overridden. [1] |
| Retry attempts | `0` | Retry is disabled by default. [1] |
| First retry delay | `500ms` | Used only after retry is enabled. [1] |
| Maximum retry delay | `10s` | Used only after retry is enabled. [1] |

## Functional options

Pass options after the API key when constructing a client. Options are applied in their supplied order. [1]

| Option | Purpose | Important detail |
|---|---|---|
| `WithBaseURL(u)` | Replaces the API base URL. | Trailing slashes are removed. [1] |
| `WithHTTPClient(hc)` | Replaces the current HTTP client. | A `nil` client is ignored. [1] |
| `WithTimeout(d)` | Changes the current HTTP client’s `Timeout`. | Apply it after `WithHTTPClient` if both are used. [1] |
| `WithUserAgent(ua)` | Replaces the `User-Agent` header value. | Applies to each REST request. [1] |
| `WithRetry(n, initial, max)` | Enables/configures retrying. | GET requests only; see below. [1] |
| `WithRequestHook(h)` | Registers a pre-request callback. | Hooks run in registration order and receive a redacted URL. [1] |

The following example configures a finite timeout, client identification, request logging, and retries while keeping the API key in the environment.

```go
package main

import (
    "context"
    "io"
    "log"
    "os"
    "time"

    whalealert "github.com/tigusigalpa/whale-alert-go"
)

func main() {
    client := whalealert.NewClient(
        os.Getenv("WHALE_ALERT_API_KEY"),
        whalealert.WithTimeout(15*time.Second),
        whalealert.WithUserAgent("my-service/1.0"),
        whalealert.WithRetry(3, 500*time.Millisecond, 8*time.Second),
        whalealert.WithRequestHook(func(_ context.Context, method, redactedURL string, _ io.Reader) {
            log.Printf("outbound request: %s %s", method, redactedURL)
        }),
    )

    _, _ = client.Status.GetSupportedBlockchains(context.Background())
}
```

## Timeouts and contexts

Every REST method accepts a `context.Context`. When the supplied context has no deadline and the configured HTTP client has a positive timeout, the library creates a derived context with that timeout. A context deadline takes precedence, and cancellation is honored while the client waits between retries. [1]

> **Production guidance:** Set a request-scoped deadline at the call site when a request has an application-specific latency budget. Keep the client timeout as a broader safety net.

```go
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

transaction, err := client.Transactions.GetTransaction(ctx, "ethereum", hash)
```

## Retry policy

The retry policy applies only to idempotent `GET` requests. It retries request-level transport failures and HTTP `429` or `5xx` responses, up to `MaxAttempts` retries after the initial request. The delay grows as `initialDelay * 2^attempt` and is capped at `maxDelay`; a valid `Retry-After` header replaces the calculated wait for that response. [1]

| Example configuration | Request attempts at most | Nominal waits before retries |
|---|---:|---|
| `WithRetry(0, ..., ...)` | 1 | None |
| `WithRetry(1, 500*time.Millisecond, 10*time.Second)` | 2 | 500 ms |
| `WithRetry(3, 500*time.Millisecond, 10*time.Second)` | 4 | 500 ms, 1 s, 2 s |

The implementation does **not** add randomized jitter. If many process instances can retry simultaneously, consider selecting a per-process initial delay or coordinating retries at a higher layer. This is an operational recommendation; the concrete retry behavior above is defined by the library implementation. [1]

## Custom HTTP transport

Use `WithHTTPClient` to provide a transport or connection policy that your application manages. Configure its timeout directly or follow it with `WithTimeout`.

```go
httpClient := &http.Client{
    Timeout: 20 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:        50,
        MaxIdleConnsPerHost: 10,
    },
}

client := whalealert.NewClient(apiKey, whalealert.WithHTTPClient(httpClient))
```

## Request hooks and secret handling

A request hook executes immediately before every outbound REST request. Its URL has the `api_key` query value replaced with `REDACTED`, so the hook can support safe request-level observability. Avoid logging headers or any user-managed data that could contain credentials. [1]

## References

[1]: https://github.com/tigusigalpa/whale-alert-go/blob/v1.0.6/client.go "REST client configuration and request implementation"
