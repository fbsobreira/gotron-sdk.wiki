# TRC20 Tokens

The SDK provides dedicated methods for common TRC20 token operations without needing to manually encode ABI parameters.

## Query Token Info

```go
conn := client.NewGrpcClient("grpc.trongrid.io:50051")
conn.Start(grpc.WithTransportCredentials(insecure.NewCredentials()))
defer conn.Stop()

contractAddress := "TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t" // USDT

// Token name
name, err := conn.TRC20GetName(contractAddress)
// name = "Tether USD"

// Token symbol
symbol, err := conn.TRC20GetSymbol(contractAddress)
// symbol = "USDT"

// Token decimals
decimals, err := conn.TRC20GetDecimals(contractAddress)
// decimals = 6
```

## Check Balance

```go
balance, err := conn.TRC20ContractBalance(
    "TOwnerAddress...",                     // wallet address
    "TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t", // token contract
)
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Balance: %s\n", balance.String())
// Balance is in the token's smallest unit (e.g., for USDT with 6 decimals: 1000000 = 1 USDT)
```

## Transfer Tokens

```go
import "math/big"

amount := new(big.Int).SetInt64(1000000) // 1 USDT (6 decimals)

tx, err := conn.TRC20Send(
    "TSenderAddress...",                    // from
    "TReceiverAddress...",                  // to
    "TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t", // USDT contract
    amount,                                // amount in smallest unit
    30000000,                              // fee limit in SUN
)
if err != nil {
    log.Fatal(err)
}

// Sign and broadcast
signedTx, err := transaction.SignTransaction(tx.Transaction, privateKey)
if err != nil {
    log.Fatal(err)
}
result, err := conn.Broadcast(signedTx)
```

## Approve Spending

Allow another address (e.g., a DEX contract) to spend tokens on your behalf:

```go
amount := new(big.Int).SetInt64(1000000000) // approve 1000 USDT

tx, err := conn.TRC20Approve(
    "TOwnerAddress...",                     // token owner
    "TSpenderAddress...",                   // spender (e.g., DEX router)
    "TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t", // token contract
    amount,                                // amount to approve
    30000000,                              // fee limit
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

## Transfer From (after approval)

Transfer tokens from another address that has approved you:

```go
amount := new(big.Int).SetInt64(500000) // 0.5 USDT

tx, err := conn.TRC20TransferFrom(
    "TSpenderAddress...",                   // owner: who signs the tx (the approved spender)
    "TFromAddress...",                      // from: token holder who approved
    "TToAddress...",                        // to: recipient
    "TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t", // token contract
    amount,                                // amount
    30000000,                              // fee limit
)
if err != nil {
    log.Fatal(err)
}
// Sign with the spender's key and broadcast...
```

## Using the CLI

### Check Balance

```bash
tronctl trc20 balance TOwnerAddress TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t
```

### Send Tokens

```bash
tronctl trc20 send TReceiverAddress 1.0 TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t \
  --signer myaccount
```

## Complete Example

```go
package main

import (
    "fmt"
    "log"
    "math/big"

    "github.com/fbsobreira/gotron-sdk/pkg/client"
    "github.com/fbsobreira/gotron-sdk/pkg/client/transaction"
    "github.com/fbsobreira/gotron-sdk/pkg/keys"
    "google.golang.org/grpc"
    "google.golang.org/grpc/credentials/insecure"
)

func main() {
    conn := client.NewGrpcClient("grpc.trongrid.io:50051")
    if err := conn.Start(grpc.WithTransportCredentials(insecure.NewCredentials())); err != nil {
        log.Fatal(err)
    }
    defer conn.Stop()

    usdt := "TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t"
    myAddr := "TSenderAddress..."

    // Check balance
    balance, err := conn.TRC20ContractBalance(myAddr, usdt)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("USDT Balance: %s\n", balance.String())

    // Send 10 USDT
    amount := new(big.Int).SetInt64(10000000) // 10 * 10^6
    tx, err := conn.TRC20Send(myAddr, "TReceiverAddress...", usdt, amount, 30000000)
    if err != nil {
        log.Fatal(err)
    }

    // Sign
    privKey, err := keys.GetPrivateKeyFromHex("your-private-key-hex")
    if err != nil {
        log.Fatal(err)
    }
    signedTx, err := transaction.SignTransaction(tx.Transaction, privKey)
    if err != nil {
        log.Fatal(err)
    }

    // Broadcast
    result, err := conn.Broadcast(signedTx)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("Result: %v\n", result)
}
```

## Next Steps

- [[ABI Encoding]] - For custom contract calls beyond the built-in TRC20 methods
- [[Smart Contracts]] - Deploy and interact with any smart contract
