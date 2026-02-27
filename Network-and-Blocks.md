# Network and Blocks

## Connecting to a Node

```go
import (
    "github.com/fbsobreira/gotron-sdk/pkg/client"
    "google.golang.org/grpc"
    "google.golang.org/grpc/credentials/insecure"
)

// Standard connection
conn := client.NewGrpcClient("grpc.trongrid.io:50051")
err := conn.Start(grpc.WithTransportCredentials(insecure.NewCredentials()))
if err != nil {
    log.Fatal(err)
}
defer conn.Stop()

// Or use the helper
conn2 := client.NewGrpcClient("grpc.trongrid.io:50051")
err = conn2.Start(client.GRPCInsecure())
if err != nil {
    log.Fatal(err)
}
defer conn2.Stop()
```

### Common Nodes

| Network | Address |
|---------|---------|
| Mainnet (TronGrid) | `grpc.trongrid.io:50051` |
| Shasta Testnet | `grpc.shasta.trongrid.io:50051` |
| Nile Testnet | `grpc.nile.trongrid.io:50051` |
| Local | `127.0.0.1:50051` |

### API Key

TronGrid requires an API key for higher rate limits:

```go
conn.SetAPIKey("your-api-key")
```

The API key is sent as the `TRON-PRO-API-KEY` gRPC metadata header.

### Custom Timeout

```go
conn := client.NewGrpcClientWithTimeout("grpc.trongrid.io:50051", 10*time.Second)
```

### Reconnect

```go
// Reconnect to the same node
err := conn.Reconnect("")

// Reconnect to a different node
err := conn.Reconnect("grpc.shasta.trongrid.io:50051")
```

## Block Queries

### Latest Block

```go
block, err := conn.GetNowBlock()
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Block number: %d\n", block.BlockHeader.RawData.Number)
fmt.Printf("Timestamp: %d\n", block.BlockHeader.RawData.Timestamp)
fmt.Printf("Witness: %x\n", block.BlockHeader.RawData.WitnessAddress)
fmt.Printf("Transactions: %d\n", len(block.Transactions))
```

### Block by Number

```go
block, err := conn.GetBlockByNum(12345678)
if err != nil {
    log.Fatal(err)
}
```

### Block by Hash

```go
block, err := conn.GetBlockByID("0000000000bc614e...")
if err != nil {
    log.Fatal(err)
}
```

### Block Range

Get a range of blocks (start inclusive, end exclusive):

```go
blocks, err := conn.GetBlockByLimitNext(12345678, 12345688) // 10 blocks
if err != nil {
    log.Fatal(err)
}
for _, block := range blocks.Block {
    fmt.Printf("Block %d: %d txs\n",
        block.BlockHeader.RawData.Number,
        len(block.Transactions))
}
```

### Latest N Blocks

```go
blocks, err := conn.GetBlockByLatestNum(5) // last 5 blocks
if err != nil {
    log.Fatal(err)
}
```

### Block Transaction Info

Get all transaction receipts for a block:

```go
txInfoList, err := conn.GetBlockInfoByNum(12345678)
if err != nil {
    log.Fatal(err)
}
for _, info := range txInfoList.TransactionInfo {
    fmt.Printf("TX: %x, Fee: %d, Result: %v\n",
        info.Id, info.Fee, info.Result)
}
```

## Transaction Queries

### Get Transaction by ID

```go
tx, err := conn.GetTransactionByID("abc123def456...")
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Type: %v\n", tx.RawData.Contract[0].Type)
```

### Get Transaction Receipt

Includes fee details, energy usage, and contract results:

```go
info, err := conn.GetTransactionInfoByID("abc123def456...")
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Fee: %d SUN\n", info.Fee)
fmt.Printf("Block: %d\n", info.BlockNumber)
fmt.Printf("Result: %v\n", info.Result)
fmt.Printf("Energy used: %d\n", info.Receipt.EnergyUsage)
fmt.Printf("Energy fee: %d\n", info.Receipt.EnergyFee)
fmt.Printf("Bandwidth used: %d\n", info.Receipt.NetUsage)

// Contract logs (events)
for _, log := range info.Log {
    fmt.Printf("Event from %x: %d topics\n", log.Address, len(log.Topics))
}
```

## Broadcasting

After signing a transaction, broadcast it to the network:

```go
result, err := conn.Broadcast(signedTx)
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Success: %v\n", result.Result)
fmt.Printf("Code: %v\n", result.Code)
```

The `Broadcast` method returns an error if:
- The network rejects the transaction
- The result code is not `SUCCESS`
- The gRPC call fails

## Network Information

### List Nodes

```go
nodes, err := conn.ListNodes()
if err != nil {
    log.Fatal(err)
}
for _, node := range nodes.Nodes {
    fmt.Printf("Node: %s:%d\n", string(node.Address.Host), node.Address.Port)
}
```

### Node Info

Get detailed information about the connected node:

```go
info, err := conn.GetNodeInfo()
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Code version: %s\n", info.ConfigNodeInfo.CodeVersion)
fmt.Printf("Active connections: %d\n", info.CurrentConnectCount)
fmt.Printf("Cheat witness entries: %d\n", len(info.CheatWitnessInfoMap))
```

### Maintenance Time

TRON has maintenance periods every 6 hours for SR rotation:

```go
mt, err := conn.GetNextMaintenanceTime()
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Next maintenance: %d (unix ms)\n", mt.Num)
```

### Total Transactions

```go
total, err := conn.TotalTransaction()
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Total transactions on network: %d\n", total.Num)
```

## Pricing

### Energy Price

```go
prices, err := conn.GetEnergyPrices()
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Energy prices: %s\n", prices.Prices)
// Format: "timestamp:price,timestamp:price,..."
```

### Bandwidth Price

```go
prices, err := conn.GetBandwidthPrices()
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Bandwidth prices: %s\n", prices.Prices)
```

### Memo Fee

```go
fee, err := conn.GetMemoFee()
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Memo fee: %s\n", fee.Prices)
```

## Helper Functions

The client package provides helper functions for building gRPC messages:

```go
// BytesMessage from raw bytes
msg := client.GetMessageBytes([]byte{0x01, 0x02})

// NumberMessage from int64
msg := client.GetMessageNumber(12345678)

// PaginatedMessage for list endpoints
msg := client.GetPaginatedMessage(0, 10) // offset, limit
```

## CLI Usage

```bash
# Node info
tronctl bc node

# Next maintenance time
tronctl bc mt

# Transaction details
tronctl bc tx abc123def456...

# Node metadata
tronctl utility metadata

# Node metrics
tronctl utility metrics

# Address conversion
tronctl utility base58-to-addr TAddress...
tronctl utility addr-to-base58 41abcdef...
```

## Next Steps

- [[Getting Started]] - Basic SDK usage
- [[Smart Contracts]] - Contract interactions
- [[Account Management]] - Account queries and operations
