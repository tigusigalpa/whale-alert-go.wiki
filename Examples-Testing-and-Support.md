The repository includes runnable REST and WebSocket examples. They are intended as starting points for local experimentation with an environment-provided `WHALE_ALERT_API_KEY`. Review the source before using an example in production, and do not publish a key in terminal history, screenshots, or commits. [1]

## Run the included examples

From the repository root, set an API key for the current command and run an example.

| Example | Command | Demonstrates |
|---|---|---|
| REST | `WHALE_ALERT_API_KEY=your-key go run examples/rest/main.go` | Client creation, blockchain discovery, blockchain status, and transaction listing. [1] |
| WebSocket | `WHALE_ALERT_API_KEY=your-key go run examples/websocket/main.go` | WebSocket URL construction, alert subscription, handlers, reconnect configuration, and graceful shutdown. [1] |

For shells where inline environment assignment is unsuitable, export the variable first.

```bash
export WHALE_ALERT_API_KEY="your-key"
go run examples/rest/main.go
go run examples/websocket/main.go
```

The REST example makes authenticated calls after the public discovery call, and the WebSocket example requires a working API key to establish an authorized streaming connection. [1]

## Test the library

The project includes unit coverage for the REST client, service methods, errors, pagination helpers, and WebSocket behavior. Run the standard test suite from the repository root. [1]

```bash
go test ./...
```

Use Go’s race detector when changing shared-client, callback, or connection-lifecycle code.

```bash
go test -race ./...
```

Run the usual static and formatting checks before opening a pull request.

```bash
go vet ./...
gofmt -l .
```

`gofmt -l .` prints files that need formatting. An empty result indicates that Go’s formatter finds no files to rewrite.

## Reporting an issue

Search existing [GitHub issues](https://github.com/tigusigalpa/whale-alert-go/issues) first. A useful report explains the library version, Go version, operating system, the affected package (`whalealert` or `websocket`), a minimal reproduction, expected versus actual behavior, and sanitized error output.

Do **not** include an API key, unredacted request URL, account information, or other credentials. The library redacts `api_key` for request hooks, but other application logs and third-party instrumentation may not. [1]

## Pull-request guidance

Keep a change scoped, add or update tests that establish observable behavior, run the test commands above, and update documentation when the public API or behavior changes. Code in both client packages has concurrency-sensitive behavior; changes to retries, handlers, reconnects, and shutdown should preserve existing synchronization and race-test coverage. [1]

## Project boundaries

This is an **unofficial** SDK. It does not create Whale Alert accounts, issue API keys, determine API-plan access, or control the upstream API. Questions about account access, provider limits, and upstream API semantics belong to Whale Alert’s official documentation or support channels. [1] [2]

| Topic | Best starting point |
|---|---|
| Go-wrapper behavior or a defect in this repository | [Repository issues](https://github.com/tigusigalpa/whale-alert-go/issues) |
| Package API and generated Go documentation | [pkg.go.dev](https://pkg.go.dev/github.com/tigusigalpa/whale-alert-go) |
| Whale Alert API account, entitlement, or protocol behavior | [Official Whale Alert API documentation](https://developer.whale-alert.io/api-account/documentation) |
| License terms | [`LICENSE`](https://github.com/tigusigalpa/whale-alert-go/blob/main/LICENSE) |

## References

[1]: https://github.com/tigusigalpa/whale-alert-go/tree/v1.0.6 "whale-alert-go v1.0.6 README, examples, and tests"
[2]: https://developer.whale-alert.io/api-account/documentation "Whale Alert Enterprise API documentation"
