# Whale Alert Go Library Wiki

`whale-alert-go` is an **unofficial Go client** for the Whale Alert Enterprise API. It provides typed access to the available REST endpoints and a dedicated `websocket` subpackage for real-time alerts and social events. The library is not affiliated with, endorsed by, or sponsored by Whale Alert. [1] [2]

> **Scope of this Wiki.** These pages document the Go library’s public interface. Consult the official Whale Alert documentation for account setup, API-plan entitlements, supported provider values, and the upstream HTTP/WebSocket contract. [2]

## Start here

Install the module, keep your API key outside source control, and create a reusable client. The public supported-blockchains endpoint can be called with an empty key; all other REST service methods in this library reject an empty key locally with `ErrMissingAPIKey`. [1]

```bash
go get github.com/tigusigalpa/whale-alert-go
```

```go
import (
    "os"

    whalealert "github.com/tigusigalpa/whale-alert-go"
)

client := whalealert.NewClient(os.Getenv("WHALE_ALERT_API_KEY"))
```

| If you want to… | Read this page |
|---|---|
| Set up the package and make the first request | [Getting Started](Getting-Started) |
| Configure timeouts, observability, or retry behavior | [REST Client Configuration](REST-Client-Configuration) |
| Look up a REST method or request option | [REST API Reference](REST-API-Reference) |
| Consume multiple transaction pages safely | [Pagination](Pagination) |
| Identify and handle provider or transport failures | [Error Handling and Resilience](Error-Handling-and-Resilience) |
| Stream live events | [WebSocket Quickstart](WebSocket-Quickstart) |
| Define alert filters or inspect incoming message types | [WebSocket Subscriptions and Events](WebSocket-Subscriptions-and-Events) |
| Interpret models, timestamps, and monetary fields | [Models and Data Handling](Models-and-Data-Handling) |
| Run repository examples and tests | [Examples, Testing, and Support](Examples-Testing-and-Support) |

## Capabilities at a glance

The REST client groups operations under `Status`, `Transactions`, `Blocks`, and `Addresses`. Each service method accepts `context.Context`, and the constructed REST client is documented as safe to reuse across goroutines. [1]

| Area | What the library provides |
|---|---|
| REST | Supported blockchains, per-blockchain status, single transactions, transaction pages, blocks, and address transaction pages. [1] |
| Reliability | Configurable HTTP client, timeout, request hooks, opt-in retrying of GET requests, typed `APIError`, and pagination-origin validation. [1] |
| WebSocket | Connection management, ping/pong keep-alives, typed events, alert and social subscriptions, opt-in reconnection, and resubscription of stored subscriptions. [1] |
| Data types | Go structs for REST and WebSocket responses; REST amounts and fees that require precision are represented as strings. [1] |

## Package layout

The root package import is `github.com/tigusigalpa/whale-alert-go`, conventionally aliased as `whalealert`. The real-time client is a separate package at `github.com/tigusigalpa/whale-alert-go/websocket`. [1]

```go
import (
    whalealert "github.com/tigusigalpa/whale-alert-go"
    "github.com/tigusigalpa/whale-alert-go/websocket"
)
```

## Operating principles

Use a single REST client for the lifetime of a process unless you have a concrete reason to isolate configuration. Always pass a context with a deadline appropriate to your workload, handle `APIError` through `errors.As`, and treat the provider-supplied `Next` links as opaque values passed back to the library. The pagination helper verifies that a next URL has the configured base URL’s scheme and host before following it. [1]

For WebSocket integrations, register handlers before listening, connect before sending a subscription, keep callback work short or offload it, and call `Close` during shutdown. The read loop invokes registered handlers synchronously, whereas the client serializes writes internally. [1]

## Version boundary

This Wiki targets the repository’s `v1.0.6` release. Check the project’s changelog and source before relying on behavior introduced after that release. [1]

## References

[1]: https://github.com/tigusigalpa/whale-alert-go/tree/v1.0.6 "whale-alert-go v1.0.6 source and README"
[2]: https://developer.whale-alert.io/api-account/documentation "Whale Alert Enterprise API documentation"
