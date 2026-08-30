Transaction-list and address-transaction-list calls return a page object with a `Transactions` slice and an optional `Next` URL. Treat `Next` as an opaque value supplied by the provider: do not edit its query string and do not follow it with an unrelated HTTP client. Pass it to the matching library method instead. [1]

| Initial method | Page type | Continue with |
|---|---|---|
| `Transactions.ListTransactions` | `*TransactionPage` | `Transactions.ListTransactionsNext` |
| `Addresses.GetAddressTransactions` | `*AddressTransactionPage` | `Addresses.GetAddressTransactionsNext` |

## Security behavior for next URLs

Before making a continuation request, the library parses the provider-supplied URL and requires its scheme and host to match the client’s configured base URL. It then adds the client’s current API key to the URL when a key is configured. If validation fails, the continuation method returns an error rather than contacting a different origin. [1]

> **Why this matters:** A pagination link should not become an unintended outbound request. Let the library validate it and preserve the client configuration.

## Manual pagination

Manual pagination is the clearest option when your application needs to checkpoint, rate-limit, batch, or stop between pages. The continuation method returns the same page type as the initial request. [1]

```go
page, err := client.Transactions.ListTransactions(ctx, "ethereum", whalealert.TransactionOptions{
    StartHeight: 768801,
    Limit:       100,
})
if err != nil {
    return err
}

for {
    for _, tx := range page.Transactions {
        // Persist or process tx before requesting more data.
        fmt.Println(tx.Hash)
    }

    if page.Next == "" {
        break
    }

    page, err = client.Transactions.ListTransactionsNext(ctx, page.Next)
    if err != nil {
        return err
    }
}
```

Use the identical pattern for address transactions, changing the initial call and the continuation method.

```go
page, err := client.Addresses.GetAddressTransactions(ctx, "ethereum", address, whalealert.AddressTransactionOptions{
    Limit: 100,
})
if err != nil {
    return err
}

for {
    for _, tx := range page.Transactions {
        // Process tx here.
    }

    if page.Next == "" {
        break
    }

    page, err = client.Addresses.GetAddressTransactionsNext(ctx, page.Next)
    if err != nil {
        return err
    }
}
```

This structure processes the **initial** page as well as every later page.

## Lazy transaction iterator

For transaction pages, `whalealert.NewTransactionIterator` lazily obtains later pages as the consumer advances. It holds the current page, requests a new page only after current transactions are consumed, and returns `io.EOF` when the result set is exhausted. There is no corresponding address-transaction iterator in this release. [1]

```go
package main

import (
    "context"
    "errors"
    "fmt"
    "io"

    whalealert "github.com/tigusigalpa/whale-alert-go"
)

func consumeTransactions(ctx context.Context, client *whalealert.Client) error {
    first, err := client.Transactions.ListTransactions(ctx, "ethereum", whalealert.TransactionOptions{
        StartHeight: 768801,
        Limit:       100,
    })
    if err != nil {
        return err
    }

    iter := whalealert.NewTransactionIterator(ctx, client, first)
    for {
        tx, err := iter.Next()
        if errors.Is(err, io.EOF) {
            return nil
        }
        if err != nil {
            return err
        }
        fmt.Println(tx.Hash)
    }
}
```

Alternatively, use `HasNext` to avoid calling `Next` after exhaustion. `HasNext` returns true while the current page has unread items or a non-empty next URL remains. [1]

```go
for iter.HasNext() {
    tx, err := iter.Next()
    if err != nil {
        return err
    }
    process(tx)
}
```

## Choosing an approach

| Need | Recommended approach | Reason |
|---|---|---|
| Minimal item-by-item processing of transaction results | `TransactionIterator` | It fetches later pages only on demand. [1] |
| Address transaction pages | Manual pagination | The release provides no address iterator. [1] |
| Durable checkpoints, custom sleeps, or page-level transactions | Manual pagination | The application controls every request boundary. |
| Early termination after enough results | Either | Stop iterating; both approaches only request later pages when asked. [1] |

## Failure and cancellation behavior

Pass a cancellable context to the initial request and to the iterator. If a continuation request fails, the iterator returns that error; the caller decides whether to retry at the application layer, report the failure, or stop. Read [Error Handling and Resilience](Error-Handling-and-Resilience) for error inspection and built-in GET retry behavior. [1]

`NewTransactionIterator` expects a non-nil client and an initial non-nil page returned from `ListTransactions`; validate the initial error before constructing it. [1]

## References

[1]: https://github.com/tigusigalpa/whale-alert-go/blob/v1.0.6/pagination.go "Pagination implementation and transaction iterator"
