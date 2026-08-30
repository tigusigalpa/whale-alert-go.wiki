The root package exposes four service fields on `*whalealert.Client`: `Status`, `Transactions`, `Blocks`, and `Addresses`. Every operation accepts a `context.Context` as its first argument. Provider-specific valid blockchain names, symbols, transaction types, limits, formats, and account entitlements are governed by Whale Alert’s upstream documentation. [1] [2]

## Endpoint inventory

| Service | Go method | HTTP path | API key | Result |
|---|---|---|---|---|
| Status | `GetSupportedBlockchains(ctx)` | `GET /status` | No | `[]Blockchain` |
| Status | `GetBlockchainStatus(ctx, blockchain)` | `GET /{blockchain}/status` | Yes | `*BlockchainStatus` |
| Transactions | `GetTransaction(ctx, blockchain, hash)` | `GET /{blockchain}/transaction/{hash}` | Yes | `*Transaction` |
| Transactions | `ListTransactions(ctx, blockchain, opts)` | `GET /{blockchain}/transactions` | Yes | `*TransactionPage` |
| Transactions | `ListTransactionsNext(ctx, nextURL)` | Provider `next` URL | Yes | `*TransactionPage` |
| Blocks | `GetBlock(ctx, blockchain, height)` | `GET /{blockchain}/block/{height}` | Yes | `*Block` |
| Addresses | `GetAddressTransactions(ctx, blockchain, address, opts)` | `GET /{blockchain}/address/{address}/transactions` | Yes | `*AddressTransactionPage` |
| Addresses | `GetAddressTransactionsNext(ctx, nextURL)` | Provider `next` URL | Yes | `*AddressTransactionPage` |

The library locally rejects an empty API key for every key-required method, an empty `blockchain` where applicable, an empty transaction hash or address, a zero `StartHeight` for transaction listing, and non-positive block heights. Those validations are separate from the provider’s validation. [1]

## Status service

`GetSupportedBlockchains` is the public discovery call. It returns blockchain names and their associated symbols, and it deliberately makes the request without an `api_key` query parameter. [1]

```go
chains, err := client.Status.GetSupportedBlockchains(ctx)
if err != nil {
    return err
}
for _, chain := range chains {
    fmt.Printf("%s supports %v\n", chain.Name, chain.Symbols)
}
```

`GetBlockchainStatus` returns the available block-height window for a provider blockchain. Use the returned `StartHeight` when you need a valid starting point for `ListTransactions`. [1]

```go
status, err := client.Status.GetBlockchainStatus(ctx, "ethereum")
if err != nil {
    return err
}
fmt.Printf("start=%d end=%d count=%d\n",
    status.StartHeight, status.EndHeight, status.BlockCount)
```

## Transactions service

### Get one transaction

`GetTransaction` retrieves a normalized transaction by blockchain identifier and transaction hash. Both string arguments must be non-empty. [1]

```go
transaction, err := client.Transactions.GetTransaction(
    ctx,
    "ethereum",
    "0x0123...",
)
if err != nil {
    return err
}

fmt.Printf("height=%d fee=%s %s\n",
    transaction.Height, transaction.Fee, transaction.FeeSymbol)
```

### List transactions

`ListTransactions` begins at a required non-zero block height and returns a `TransactionPage`. Its options map directly to query parameters only when the relevant Go field has a non-zero/non-empty value. [1]

| `TransactionOptions` field | Query parameter | Required | Library behavior |
|---|---|---:|---|
| `StartHeight int64` | `start_height` | Yes | Returns an error if zero. [1] |
| `Symbol string` | `symbol` | No | Omitted when empty. [1] |
| `TransactionType string` | `transaction_type` | No | Omitted when empty. [1] |
| `Limit int` | `limit` | No | Omitted unless greater than zero. [1] |
| `StartIndex int` | `start_index` | No | Omitted unless greater than zero. [1] |
| `Order string` | `order` | No | Omitted when empty. [1] |
| `Format string` | `format` | No | Omitted when empty. [1] |

```go
page, err := client.Transactions.ListTransactions(ctx, "ethereum", whalealert.TransactionOptions{
    StartHeight:     status.StartHeight,
    Symbol:          "USDT",
    TransactionType: "transfer",
    Limit:           100,
    Order:           "asc",
})
if err != nil {
    return err
}

for _, tx := range page.Transactions {
    fmt.Println(tx.Hash)
}
```

Pass `page.Next` unchanged to `ListTransactionsNext` only when it is non-empty. The client checks the URL origin before making the follow-up request; see [Pagination](Pagination). [1]

## Blocks service

`GetBlock` retrieves a block at a positive height. It returns a `*Block` with its timestamp, hash, and decoded transactions. [1]

```go
block, err := client.Blocks.GetBlock(ctx, "bitcoin", 768801)
if err != nil {
    return err
}

fmt.Printf("block %s has %d decoded transactions\n", block.Hash, len(block.Transactions))
```

## Addresses service

`GetAddressTransactions` returns an `AddressTransactionPage` for a blockchain address. Unlike transaction listing, it does not require a start height; the provider documentation describes the available window for the endpoint. [1] [2]

| `AddressTransactionOptions` field | Query parameter | Library behavior |
|---|---|---|
| `Symbol string` | `symbol` | Omitted when empty. [1] |
| `TransactionType string` | `transaction_type` | Omitted when empty. [1] |
| `Limit int` | `limit` | Omitted unless greater than zero. [1] |
| `StartIndex int` | `start_index` | Omitted unless greater than zero. [1] |
| `Order string` | `order` | Omitted when empty. [1] |

```go
page, err := client.Addresses.GetAddressTransactions(
    ctx,
    "ethereum",
    "0x0123...",
    whalealert.AddressTransactionOptions{
        Symbol: "USDC",
        Limit:  50,
        Order:  "desc",
    },
)
if err != nil {
    return err
}

for _, tx := range page.Transactions {
    fmt.Println(tx.Hash)
}
```

Use `GetAddressTransactionsNext(ctx, page.Next)` for any next page. It applies the same origin validation described in [Pagination](Pagination). [1]

## Response models

All REST response structs are documented in [Models and Data Handling](Models-and-Data-Handling). In particular, preserve `Transaction.Fee` and `Address.Amount` as strings when exact representation matters. [1]

## References

[1]: https://github.com/tigusigalpa/whale-alert-go/tree/v1.0.6 "whale-alert-go v1.0.6 REST service source"
[2]: https://developer.whale-alert.io/api-account/documentation "Whale Alert Enterprise API documentation"
