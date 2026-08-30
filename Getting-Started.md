This guide installs `whale-alert-go`, prepares an API key for authenticated calls, and runs a minimal program. The module exposes the REST client from the root package and exposes real-time support from the `websocket` subpackage. [1]

## Prerequisites

You need a supported Go toolchain and, for authenticated endpoints, a Whale Alert Enterprise API key. The library adds the key as the `api_key` query parameter for authenticated REST requests. The only REST method that intentionally bypasses this requirement is `Status.GetSupportedBlockchains`. [1] [2]

| Requirement | Why it is needed |
|---|---|
| Go module support | The library is installed and resolved as a Go module. |
| Whale Alert API account and key | Required by the upstream API for authenticated REST operations and for the WebSocket URL. [2] |
| `context.Context` | Required by every public REST operation and by WebSocket lifecycle methods. [1] |

## Install the module

Run the following command in the root of your Go project.

```bash
go get github.com/tigusigalpa/whale-alert-go
```

Then import the package with a clear alias.

```go
import whalealert "github.com/tigusigalpa/whale-alert-go"
```

## Store the API key outside source code

Do not commit a key to a repository, source file, or test fixture. A simple local-development pattern is to put the key in an environment variable.

```bash
export WHALE_ALERT_API_KEY="replace-with-your-key"
```

The client passes a redacted URL—not the raw `api_key` value—to request hooks, but callers remain responsible for preventing secrets from entering custom logs, errors, or telemetry. [1]

## First REST request

The following complete program first calls the public supported-blockchains endpoint and then, when `WHALE_ALERT_API_KEY` is set, fetches the status window for Ethereum. The status window’s `StartHeight` can be used as the starting point for later transaction queries. [1]

```go
package main

import (
    "context"
    "fmt"
    "log"
    "os"

    whalealert "github.com/tigusigalpa/whale-alert-go"
)

func main() {
    ctx := context.Background()
    client := whalealert.NewClient(os.Getenv("WHALE_ALERT_API_KEY"))

    // This endpoint is public and works even with an empty API key.
    chains, err := client.Status.GetSupportedBlockchains(ctx)
    if err != nil {
        log.Fatal(err)
    }
    for _, chain := range chains {
        fmt.Printf("%s: %v\n", chain.Name, chain.Symbols)
    }

    // This endpoint requires an API key.
    status, err := client.Status.GetBlockchainStatus(ctx, "ethereum")
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("Available range: %d through %d (%d blocks)\n",
        status.StartHeight, status.EndHeight, status.BlockCount)
}
```

Run it from the directory containing `main.go`.

```bash
go run .
```

If the key is missing, authenticated root-package methods return `whalealert.ErrMissingAPIKey` before an HTTP request is sent. See [Error Handling and Resilience](Error-Handling-and-Resilience) for a safe error-handling pattern. [1]

## Next steps

Use [REST API Reference](REST-API-Reference) to choose an operation, then read [REST Client Configuration](REST-Client-Configuration) before a production deployment. If you need streaming rather than polling, continue with [WebSocket Quickstart](WebSocket-Quickstart).

## References

[1]: https://github.com/tigusigalpa/whale-alert-go/tree/v1.0.6 "whale-alert-go v1.0.6 source and README"
[2]: https://developer.whale-alert.io/api-account/documentation "Whale Alert Enterprise API documentation"
