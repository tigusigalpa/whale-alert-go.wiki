The library decodes provider responses into exported Go structs. This page summarizes the package model shapes; provider meanings, available values, and any field additions remain subject to the official Whale Alert API contract. [1] [2]

## REST models

| Type | Selected fields | Used by |
|---|---|---|
| `Blockchain` | `Name string`, `Symbols []string` | `GetSupportedBlockchains`. [1] |
| `BlockchainStatus` | `StartHeight`, `EndHeight`, `BlockCount` (`int64`) | `GetBlockchainStatus`. [1] |
| `Address` | `Amount string`, `Address string`, optional `Owner string` | Transaction inputs and outputs. [1] |
| `SubTransaction` | `Symbol`, `TransactionType`, `Inputs`, `Outputs` | Entries within a transaction. [1] |
| `Transaction` | Height, index, timestamp, hash, fee, fee symbol/price, sub-transactions | Transaction calls and block results. [1] |
| `Block` | `Timestamp int64`, `Hash string`, `Transactions []Transaction` | `GetBlock`. [1] |
| `TransactionPage` | `Transactions []Transaction`, `Next string` | Transaction listing. [1] |
| `AddressTransactionPage` | `Transactions []Transaction`, `Next string` | Address transaction listing. [1] |
| `BlockPage` | Timestamp, hash, transactions, next URL | Exported model; not the return type of the current `GetBlock` method. [1] |

### Transaction shape

A normalized `Transaction` has the following fields. `Height`, `IndexInBlock`, and `Timestamp` are represented as `int64`; their business interpretation and timestamp convention are defined by the upstream API. [1] [2]

| Field | Go type | JSON name |
|---|---|---|
| `Height` | `int64` | `height` |
| `IndexInBlock` | `int64` | `index_in_block` |
| `Timestamp` | `int64` | `timestamp` |
| `Hash` | `string` | `hash` |
| `Fee` | `string` | `fee` |
| `FeeSymbol` | `string` | `fee_symbol` |
| `FeeSymbolPrice` | `json.Number` | `fee_symbol_price` |
| `SubTransactions` | `[]SubTransaction` | `sub_transactions` |

A `SubTransaction` contains an asset `Symbol`, its `TransactionType`, and `Inputs` / `Outputs` address slices. An `Address` consists of the string-valued `Amount`, the address string, and optional owner information. [1]

```go
for _, sub := range transaction.SubTransactions {
    fmt.Printf("%s (%s)\n", sub.Symbol, sub.TransactionType)
    for _, output := range sub.Outputs {
        fmt.Printf("  to=%s amount=%s owner=%s\n",
            output.Address, output.Amount, output.Owner)
    }
}
```

## Financial precision

The REST response models deliberately keep `Transaction.Fee` and `Address.Amount` as strings. Do not convert them to `float64` merely for convenience when you need exact comparison, storage, or arithmetic. Keep the original string for display and use a decimal or integer-based representation appropriate to the asset’s precision for calculations. [1]

> **Do not silently mix REST and WebSocket amount types.** REST transaction amounts and fees are strings, whereas `websocket.AlertAmount.Amount` and `ValueUSD` are `float64`. Convert and round consciously at application boundaries. [1]

`Transaction.FeeSymbolPrice` is `json.Number`. Preserve it as text with `String()`, or call `Int64()` / `Float64()` only after deciding whether the target representation is appropriate for the upstream value. [1]

```go
feePriceText := transaction.FeeSymbolPrice.String()
fmt.Printf("fee=%s %s; price=%s\n",
    transaction.Fee, transaction.FeeSymbol, feePriceText)
```

## Time handling

The library exposes provider timestamps as raw `int64` values. It does not convert them to `time.Time`, label a unit, or adjust a time zone. Consult the upstream API documentation to determine the timestamp convention and convert only once the unit is known. [1] [2]

## WebSocket models

The WebSocket package wraps incoming bytes in `websocket.Message`. Examine `EventType` before accessing a typed field, because only the matching pointer is populated for a decoded event. [1]

| Type | Key fields | Delivery condition |
|---|---|---|
| `Message` | `EventType`, `Raw`, typed pointer fields | Every decoded inbound payload. [1] |
| `AlertEvent` | `ChannelID`, `Timestamp`, `Blockchain`, `TransactionType`, `From`, `To`, `Amounts`, `Text` | `EventTypeAlert`. [1] |
| `AlertAmount` | `Symbol`, `Amount float64`, `ValueUSD float64` | Elements in `AlertEvent.Amounts`. [1] |
| `SocialEvent` | `ChannelID`, `Timestamp`, `Blockchain`, `Text`, `URLs` | `EventTypeSocial`. [1] |
| `SubscribedAlertsConfirmation` | ID, filters, `MinValueUSD` | `EventTypeSubscribedAlerts`. [1] |
| `SubscribedSocialsConfirmation` | ID | `EventTypeSubscribedSocials`. [1] |
| `ErrorEvent` | `Error string` | Provider error event; passed to `OnError`. [1] |

```go
client.OnMessage(func(msg websocket.Message) {
    if msg.EventType != websocket.EventTypeAlert || msg.Alert == nil {
        return
    }

    for _, amount := range msg.Alert.Amounts {
        fmt.Printf("%f %s, USD value=%f\n",
            amount.Amount, amount.Symbol, amount.ValueUSD)
    }
})
```

For a resilient consumer, persist the raw provider-relevant identifiers you need, make downstream processing idempotent, and account for reconnects that may resume a subscription. The library’s own client decodes and dispatches messages but does not provide storage, deduplication, or delivery guarantees for your application. [1]

## References

[1]: https://github.com/tigusigalpa/whale-alert-go/tree/v1.0.6 "whale-alert-go REST and WebSocket model source"
[2]: https://developer.whale-alert.io/api-account/documentation "Whale Alert Enterprise API documentation"
