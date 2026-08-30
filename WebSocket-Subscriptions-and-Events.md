After `Connect` succeeds, use `SubscribeAlerts` to request transaction alerts or `SubscribeSocials` to request social events. Each method serializes and sends a JSON message over the active connection. A successful send confirms only local transmission; provider subscription confirmations arrive later through the registered message handler. [1]

## Alert subscriptions

`AlertSubscription` serializes with `type: "subscribe_alerts"`. Before sending it, the library requires `MinValueUSD` to be at least `100000` and requires at least one non-empty filter among `Blockchains`, `Symbols`, or `TxTypes`. Failure returns a descriptive validation error before the message is sent. [1]

| Field | JSON field | Requirement | Purpose |
|---|---|---|---|
| `ID string` | `id` | Optional | Application-selected subscription identifier. [1] |
| `Blockchains []string` | `blockchains` | At least one filter field must be present. | Restricts events by blockchain. [1] |
| `Symbols []string` | `symbols` | At least one filter field must be present. | Restricts events by asset symbol. [1] |
| `TxTypes []string` | `tx_types` | At least one filter field must be present. | Restricts events by transaction type. [1] |
| `MinValueUSD float64` | `min_value_usd` | Must be `>= 100000`. | Sets the alert’s USD-value threshold. [1] |

Use provider-approved values for blockchain, symbol, and transaction-type filters. The Go library validates filter presence and the minimum USD amount; it does not maintain its own enumerated provider-value list. [1] [2]

```go
err := client.SubscribeAlerts(ctx, websocket.AlertSubscription{
    ID:          "large-btc-or-eth",
    Blockchains: []string{"bitcoin", "ethereum"},
    TxTypes:     []string{"transfer"},
    MinValueUSD: 250_000,
})
if err != nil {
    return err
}
```

## Social subscriptions

`SocialSubscription` serializes with `type: "subscribe_socials"`. Its `ID` is optional, and this release does not apply an additional local filter validation before sending it. [1]

```go
err := client.SubscribeSocials(ctx, websocket.SocialSubscription{
    ID: "social-feed",
})
if err != nil {
    return err
}
```

## Decoded messages

Register `OnMessage` before calling `Listen`. Each inbound payload is wrapped in `websocket.Message`; inspect `EventType` first and then the corresponding pointer field. Unknown or malformed JSON is surfaced as `EventTypeUnknown` with the raw bytes retained in `Raw`. [1]

| `EventType` | Populated field | Meaning |
|---|---|---|
| `EventTypeSubscribedAlerts` | `AlertConfirm` | Confirmation of an alert subscription. [1] |
| `EventTypeSubscribedSocials` | `SocialConfirm` | Confirmation of a social subscription. [1] |
| `EventTypeAlert` | `Alert` | Transaction alert event. [1] |
| `EventTypeSocial` | `Social` | Social event. [1] |
| `EventTypeError` | `Error` | Provider-sent error; it is sent to `OnError`, not `OnMessage`. [1] |
| `EventTypeUnknown` | none; inspect `Raw` | Message could not be classified. [1] |

```go
client.OnMessage(func(msg websocket.Message) {
    switch msg.EventType {
    case websocket.EventTypeSubscribedAlerts:
        fmt.Printf("alert subscription confirmed: %#v\n", msg.AlertConfirm)

    case websocket.EventTypeAlert:
        if msg.Alert != nil {
            fmt.Printf("%s: %s\n", msg.Alert.Blockchain, msg.Alert.Text)
        }

    case websocket.EventTypeSocial:
        if msg.Social != nil {
            fmt.Printf("social: %s\n", msg.Social.Text)
        }

    case websocket.EventTypeUnknown:
        log.Printf("unrecognized payload: %s", msg.Raw)
    }
})

client.OnError(func(err error) {
    if errors.Is(err, websocket.ErrSubscriptionFailed) {
        log.Printf("provider rejected a subscription: %v", err)
        return
    }
    log.Printf("WebSocket error: %v", err)
})
```

For a provider error event, the read loop calls `OnError` with `*websocket.WSError` and continues listening. `WSError` matches `ErrSubscriptionFailed` using `errors.Is`. [1]

## Reconnection behavior

Automatic reconnection is opt-in. `Listen` attempts recovery after a read-loop error only if `Reconnect.MaxAttempts` is positive and the client has attempts remaining. On a successful reconnect, the client sends its most recently stored alert and social subscription again. [1]

| `ReconnectConfig` field | Meaning | Practical guidance |
|---|---|---|
| `MaxAttempts int` | Maximum reconnect attempts after a read failure. [1] | Set a finite positive number to enable recovery. |
| `InitialDelay time.Duration` | Delay used for the first reconnect wait. [1] | Set a non-zero value. |
| `MaxDelay time.Duration` | Cap on the exponential delay. [1] | Set a non-zero value greater than or equal to `InitialDelay`. |

The delay calculation is `InitialDelay * 2^(attempt-1)`, capped at `MaxDelay`. If a reconnect dial attempt fails and the configured maximum has been reached, `Listen` returns `ErrMaxReconnects`; if no recovery is enabled, it returns the original read error. [1]

```go
Reconnect: websocket.ReconnectConfig{
    MaxAttempts:  5,
    InitialDelay: time.Second,
    MaxDelay:     30 * time.Second,
},
```

`GetSubscriptionID()` returns the most recently assigned subscription ID, which the client retains as part of its reconnection state. It is a convenience for inspection, not a provider confirmation. [1]

## Callback and concurrency guidance

The client is documented as safe for concurrent use and serializes WebSocket writes internally. Nevertheless, registered callback code runs inline with inbound-message processing. Keep callbacks non-blocking, copy or enqueue data if it must be processed asynchronously, and ensure that your own shared state is synchronized. [1]

## References

[1]: https://github.com/tigusigalpa/whale-alert-go/tree/v1.0.6/websocket "WebSocket subscriptions, models, and client implementation"
[2]: https://developer.whale-alert.io/api-account/documentation "Whale Alert Enterprise API documentation"
