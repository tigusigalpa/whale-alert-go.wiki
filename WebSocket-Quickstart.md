The `github.com/tigusigalpa/whale-alert-go/websocket` package manages a connection to the Whale Alert alerts WebSocket. Create a client with a URL that includes `api_key`, register message/error handlers, connect, send one or more subscriptions, and call `Listen` to run the read loop. [1] [2]

> **Important:** `Listen` blocks. The message callback is invoked directly from the read loop, so keep handler work short and hand off expensive processing to your own worker or queue. [1]

## Lifecycle

| Step | Method | Result |
|---:|---|---|
| 1 | `websocket.NewClient(Config)` | Creates a disconnected, concurrency-safe client. [1] |
| 2 | `OnMessage` / `OnError` | Registers callbacks for decoded messages and errors. [1] |
| 3 | `Connect(ctx)` | Opens the WebSocket and starts the ping loop. [1] |
| 4 | `SubscribeAlerts` and/or `SubscribeSocials` | Sends a subscription on the active connection. [1] |
| 5 | `Listen(ctx)` | Reads, decodes, and dispatches messages until termination. [1] |
| 6 | `Close()` | Sends a normal close frame and closes the active connection. [1] |

## Complete alert-streaming example

This program builds the endpoint URL without embedding the API key in a format string, subscribes to Ethereum alerts of at least USD 500,000, and closes the connection when the process receives an interrupt or termination signal. The alert filter must contain at least one filter field and has a minimum `MinValueUSD` of 100,000. [1]

```go
package main

import (
    "context"
    "errors"
    "fmt"
    "log"
    "net/url"
    "os"
    "os/signal"
    "syscall"
    "time"

    "github.com/tigusigalpa/whale-alert-go/websocket"
)

func main() {
    apiKey := os.Getenv("WHALE_ALERT_API_KEY")
    if apiKey == "" {
        log.Fatal("WHALE_ALERT_API_KEY is required")
    }

    endpoint := url.URL{
        Scheme: "wss",
        Host:   "leviathan.whale-alert.io",
        Path:   "/ws",
    }
    query := endpoint.Query()
    query.Set("api_key", apiKey)
    endpoint.RawQuery = query.Encode()

    client := websocket.NewClient(websocket.Config{
        URL:          endpoint.String(),
        Timeout:      15 * time.Second,
        PingInterval: 30 * time.Second,
        Reconnect: websocket.ReconnectConfig{
            MaxAttempts:  5,
            InitialDelay: time.Second,
            MaxDelay:     30 * time.Second,
        },
    })

    client.OnMessage(func(msg websocket.Message) {
        switch msg.EventType {
        case websocket.EventTypeSubscribedAlerts:
            fmt.Printf("subscribed: %#v\n", msg.AlertConfirm)
        case websocket.EventTypeAlert:
            if msg.Alert != nil {
                fmt.Printf("[%s] %s\n", msg.Alert.Blockchain, msg.Alert.Text)
                // Queue or otherwise process msg.Alert quickly.
            }
        }
    })

    client.OnError(func(err error) {
        log.Printf("websocket: %v", err)
    })

    ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
    defer stop()

    if err := client.Connect(ctx); err != nil {
        log.Fatal(err)
    }
    defer client.Close()

    if err := client.SubscribeAlerts(ctx, websocket.AlertSubscription{
        ID:          "ethereum-whales",
        Blockchains: []string{"ethereum"},
        MinValueUSD: 500_000,
    }); err != nil {
        log.Fatal(err)
    }

    // Closing the connection makes a blocked read loop exit cleanly.
    go func() {
        <-ctx.Done()
        _ = client.Close()
    }()

    if err := client.Listen(ctx); err != nil && !errors.Is(err, context.Canceled) {
        log.Fatal(err)
    }
}
```

## Configuration

`Config.URL` is passed to the WebSocket dialer. The library does not append an API key to it, so callers must provide a complete URL. Zero `Timeout` and zero `PingInterval` use defaults of 30 seconds. Reconnection is disabled until `Reconnect.MaxAttempts` is greater than zero. [1]

| `websocket.Config` field | Purpose | Default / recommendation |
|---|---|---|
| `URL string` | Complete `ws://` or `wss://` endpoint URL, including the query key required by the provider. | Required for a useful connection. [1] |
| `Timeout time.Duration` | WebSocket handshake timeout. | `30s` when zero. [1] |
| `PingInterval time.Duration` | Interval between client ping frames. | `30s` when zero. [1] |
| `Reconnect ReconnectConfig` | Automatic recovery policy after read-loop failure. | Disabled when `MaxAttempts == 0`. [1] |

## Connection state and shutdown

Call `IsConnected()` when you need the client’s current connection-state flag. `Close()` is safe to call when no connection is active and returns `nil` in that case. A normal close is treated as a clean shutdown by the read loop. [1]

```go
if client.IsConnected() {
    if err := client.Close(); err != nil {
        log.Printf("close websocket: %v", err)
    }
}
```

The WebSocket API sends provider failures to the error handler as `*websocket.WSError` and stops normal delivery for that message. See [WebSocket Subscriptions and Events](WebSocket-Subscriptions-and-Events) for filter rules, event structures, reconnection, and error handling. [1]

## References

[1]: https://github.com/tigusigalpa/whale-alert-go/tree/v1.0.6/websocket "whale-alert-go WebSocket package"
[2]: https://developer.whale-alert.io/api-account/documentation "Whale Alert Enterprise API documentation"
