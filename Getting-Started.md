# Getting Started

## Connecting to a Node

Create a gRPC client and connect to a TRON node:

```go
package main

import (
    "fmt"
    "log"

    "github.com/fbsobreira/gotron-sdk/pkg/client"
    "google.golang.org/grpc"
    "google.golang.org/grpc/credentials/insecure"
)

func main() {
    // Create client (defaults to grpc.trongrid.io:50051 if empty)
    conn := client.NewGrpcClient("grpc.trongrid.io:50051")

    // Connect with insecure credentials (for public nodes)
    err := conn.Start(grpc.WithTransportCredentials(insecure.NewCredentials()))
    if err != nil {
        log.Fatalf("failed to connect: %v", err)
    }
    defer conn.Stop()

    fmt.Println("Connected to TRON node")
}
```

### With API Key (TronGrid)

TronGrid requires an API key for higher rate limits:

```go
conn := client.NewGrpcClient("grpc.trongrid.io:50051")
err := conn.Start(grpc.WithTransportCredentials(insecure.NewCredentials()))
if err != nil {
    log.Fatal(err)
}
conn.SetAPIKey("your-trongrid-api-key")
```

### With Custom Timeout

```go
conn := client.NewGrpcClientWithTimeout("grpc.trongrid.io:50051", 10*time.Second)
```

## Query Account Balance

```go
// Get account info (address in Base58 format)
account, err := conn.GetAccount("TJRabPrwbZy45sbavfcjinPJC18kjpRTv8")
if err != nil {
    log.Fatal(err)
}
// Balance is in SUN (1 TRX = 1,000,000 SUN)
fmt.Printf("Balance: %d SUN (%.6f TRX)\n", account.Balance, float64(account.Balance)/1e6)
```

## Get Account Resources

```go
resources, err := conn.GetAccountResource("TJRabPrwbZy45sbavfcjinPJC18kjpRTv8")
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Energy limit: %d\n", resources.EnergyLimit)
fmt.Printf("Free bandwidth limit: %d\n", resources.FreeNetLimit)
```

## Send TRX

Build a transfer transaction, sign it, and broadcast:

```go
import (
    "github.com/fbsobreira/gotron-sdk/pkg/client"
    "github.com/fbsobreira/gotron-sdk/pkg/client/transaction"
    "github.com/fbsobreira/gotron-sdk/pkg/keys"
)

// Build transfer (amount in SUN: 1 TRX = 1,000,000 SUN)
tx, err := conn.Transfer("TSenderAddress...", "TReceiverAddress...", 1000000)
if err != nil {
    log.Fatal(err)
}

// Sign with a private key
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
fmt.Printf("TX Result: %v\n", result)
```

## Query Blocks

```go
// Get the latest block
block, err := conn.GetNowBlock()
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Block number: %d\n", block.BlockHeader.RawData.Number)

// Get block by number
block, err = conn.GetBlockByNum(12345678)
if err != nil {
    log.Fatal(err)
}
```

## Query Transactions

```go
// Get transaction by ID (hash)
tx, err := conn.GetTransactionByID("abc123...")
if err != nil {
    log.Fatal(err)
}

// Get transaction receipt with fee/energy details
info, err := conn.GetTransactionInfoByID("abc123...")
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Fee: %d SUN\n", info.Fee)
```

## Connection Pattern

A recommended pattern for managing connections:

```go
func withClient(nodeAddr string, fn func(*client.GrpcClient) error) error {
    conn := client.NewGrpcClient(nodeAddr)
    err := conn.Start(grpc.WithTransportCredentials(insecure.NewCredentials()))
    if err != nil {
        return fmt.Errorf("connect: %w", err)
    }
    defer conn.Stop()
    return fn(conn)
}

// Usage
err := withClient("grpc.trongrid.io:50051", func(conn *client.GrpcClient) error {
    account, err := conn.GetAccount("TAddress...")
    if err != nil {
        return err
    }
    fmt.Printf("Balance: %d\n", account.Balance)
    return nil
})
```

## Next Steps

- [[TRC20 Tokens]] - Work with TRC20 tokens
- [[Smart Contracts]] - Deploy and interact with smart contracts
- [[Key Management]] - Manage keys and sign transactions
- [[CLI Reference]] - Use the `tronctl` command-line tool
