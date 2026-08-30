The REST client separates locally detected input problems, missing-key errors, upstream non-success responses, and transport or decoding failures. Production code should inspect errors with Go’s `errors.Is` and `errors.As` rather than comparing rendered strings. [1]

## Recommended error-handling pattern

An HTTP response outside the `2xx` range is returned as `*whalealert.APIError`. Use `errors.As` to access the status code, provider-derived message, safe body excerpt, cloned headers, and any parsed `Retry-After` duration. [1]

```go
package main

import (
    "context"
    "errors"
    "fmt"
    "log"

    whalealert "github.com/tigusigalpa/whale-alert-go"
)

func fetchStatus(ctx context.Context, client *whalealert.Client) error {
    status, err := client.Status.GetBlockchainStatus(ctx, "ethereum")
    if err == nil {
        fmt.Printf("end height: %d\n", status.EndHeight)
        return nil
    }

    var apiErr *whalealert.APIError
    if errors.As(err, &apiErr) {
        log.Printf("Whale Alert API error: status=%d message=%q", apiErr.StatusCode, apiErr.Message)
        if apiErr.RetryAfter != nil {
            log.Printf("provider suggested waiting %s", *apiErr.RetryAfter)
        }
    }

    switch {
    case errors.Is(err, whalealert.ErrUnauthorized):
        return fmt.Errorf("verify that the API key is configured: %w", err)
    case errors.Is(err, whalealert.ErrRateLimited):
        return fmt.Errorf("defer or throttle the next request: %w", err)
    case errors.Is(err, context.Canceled), errors.Is(err, context.DeadlineExceeded):
        return err
    default:
        return err
    }
}
```

## `APIError`

| Field | Meaning |
|---|---|
| `StatusCode int` | HTTP status returned by the provider. [1] |
| `Message string` | The `error` or `message` field decoded from a JSON provider error, or the standard HTTP status text when neither is present. [1] |
| `BodyExcerpt string` | A body excerpt capped at 512 bytes; `api_key` query-value patterns are redacted. [1] |
| `Headers http.Header` | A clone of the upstream response headers. [1] |
| `RetryAfter *time.Duration` | Parsed `Retry-After`, when present and valid; otherwise `nil`. [1] |

Never use `BodyExcerpt` as a stable application protocol. It is designed for diagnostic context and may contain provider-controlled text. [1]

## Sentinel errors for REST API responses

`APIError.Is` maps common provider status codes to sentinel errors. This makes `errors.Is` suitable for broad branching while leaving the original status and message available through `errors.As`. [1]

| Sentinel error | Matches when | Typical response |
|---|---:|---|
| `ErrBadRequest` | HTTP 400 | Request parameters rejected. [1] |
| `ErrUnauthorized` | HTTP 401 | Missing, invalid, or rejected API key. [1] |
| `ErrForbidden` | HTTP 403 | Credentials lack access to the request. [1] |
| `ErrNotFound` | HTTP 404 | Requested resource or identifier not found. [1] |
| `ErrValidation` | HTTP 422 | Provider validation failure. [1] |
| `ErrRateLimited` | HTTP 429 | Request quota or rate limit reached. [1] |
| `ErrProviderAPI` | Any status `>= 400` | Catch-all for provider HTTP errors. [1] |

`ErrMissingAPIKey` is different: the key-required service methods return it before sending a request if the client was constructed with an empty API key. [1]

The package also exports `ErrTransport` and `ErrDecoding`, but callers should not assume that all request or JSON-decoding failures match those sentinel values in this release. The current implementation returns contextual wrapped errors for those paths; branch on the underlying error or log the error context as appropriate. [1]

## Local input validation

Methods validate a small set of parameters locally. These failures are returned as descriptive errors rather than as a dedicated sentinel error. Validate application inputs before calling the client when you need field-specific user feedback. [1]

| Method group | Local checks |
|---|---|
| Key-required REST methods | Empty API key returns `ErrMissingAPIKey`. [1] |
| Blockchain operations | Empty blockchain value returns an error. [1] |
| `GetTransaction` | Empty transaction hash returns an error. [1] |
| `ListTransactions` | `StartHeight == 0` returns an error. [1] |
| `GetBlock` | `height <= 0` returns an error. [1] |
| Address operations | Empty address returns an error. [1] |

## Built-in retry behavior

Retries are **off by default**. When enabled with `WithRetry`, the client retries only GET operations after transport errors and after `429` or `5xx` responses. It respects context cancellation during the waiting period. The final non-success response is returned as an `APIError`; a last transport failure is returned with contextual wrapping. [1]

Use the retry facility for transient failures, but design application workflows to remain correct if a request is performed more than once. The library currently exposes REST reads only, yet idempotent application processing is still valuable when persisting fetched events.

## Observability without leaking secrets

Configure `WithRequestHook` to emit method and URL information before a request. The URL sent to the hook redacts the `api_key` value. Do not reconstruct a raw URL or log environment variables in the hook. [1]

## WebSocket errors

The real-time subpackage has its own sentinel errors: `ErrNotConnected`, `ErrConnectionClosed`, `ErrInvalidFilter`, `ErrSubscriptionFailed`, and `ErrMaxReconnects`. Provider error messages received through the stream are delivered to the registered error handler as `*websocket.WSError`, which matches `ErrSubscriptionFailed` via `errors.Is`. [2]

Read [WebSocket Subscriptions and Events](WebSocket-Subscriptions-and-Events) for the event and reconnection lifecycle.

## References

[1]: https://github.com/tigusigalpa/whale-alert-go/blob/v1.0.6/errors.go "REST API errors"
[2]: https://github.com/tigusigalpa/whale-alert-go/tree/v1.0.6/websocket "WebSocket errors and client implementation"
