# Smart Contracts

## Querying a Contract (read-only)

Use `TriggerConstantContract` for view/pure functions that don't modify state:

```go
// Call balanceOf on a token contract
data := `[{"address": "TOwnerAddress..."}]`

result, err := conn.TriggerConstantContract(
    "",                      // from (empty for read-only calls)
    "TContractAddress...",   // contract address
    "balanceOf(address)",    // method with full signature
    data,                    // JSON-encoded parameters
)
if err != nil {
    log.Fatal(err)
}

// Raw output bytes
output := result.GetConstantResult()[0]
fmt.Printf("Raw output: %x\n", output)
```

The `from` parameter can be empty for read-only calls. The SDK uses a zero address internally.

## Triggering a Contract (state change)

Use `TriggerContract` for functions that modify state:

```go
data := `[{"address": "TReceiverAddress..."}, {"uint256": "1000000"}]`

tx, err := conn.TriggerContract(
    "TSenderAddress...",     // from (who signs)
    "TContractAddress...",   // contract address
    "transfer(address,uint256)", // method signature
    data,                    // JSON-encoded parameters
    30000000,                // fee limit in SUN (30 TRX)
    0,                       // call value: TRX to send with the call (in SUN)
    "",                      // TRC10 token ID (empty if not sending TRC10)
    0,                       // TRC10 token amount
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

### Sending TRX with a Contract Call

To send TRX along with a contract call (e.g., payable functions):

```go
tx, err := conn.TriggerContract(
    "TSender...",
    "TContract...",
    "deposit()",
    "",          // no parameters
    30000000,    // fee limit
    5000000,     // send 5 TRX with the call
    "",
    0,
)
```

## Estimating Energy

Before executing a transaction, estimate the energy cost:

```go
data := `[{"address": "TReceiverAddress..."}, {"uint256": "1000000"}]`

estimate, err := conn.EstimateEnergy(
    "TSenderAddress...",
    "TContractAddress...",
    "transfer(address,uint256)",
    data,
    0,   // call value
    "",  // token ID
    0,   // token amount
)
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Energy required: %d\n", estimate.EnergyRequired)
```

## Deploying a Contract

```go
import "github.com/fbsobreira/gotron-sdk/pkg/proto/core"

// Contract ABI (protobuf format)
contractABI := &core.SmartContract_ABI{
    // ... ABI entries
}

tx, err := conn.DeployContract(
    "TDeployerAddress...",  // deployer
    "MyContract",           // contract name
    contractABI,            // ABI
    "608060405234...",       // bytecode (hex string)
    100000000,              // fee limit (100 TRX)
    50,                     // consume user resource percent (0-100)
    10000000,               // origin energy limit (must be > 0)
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

## Getting Contract ABI

Fetch the ABI of a deployed contract:

```go
contractABI, err := conn.GetContractABI("TContractAddress...")
if err != nil {
    log.Fatal(err)
}
// Use with GetParser, GetInputsParser, or GetEventParser
```

## Parsing Contract Output

### Decode Return Values

```go
import "github.com/fbsobreira/gotron-sdk/pkg/abi"

// Get the contract ABI
contractABI, err := conn.GetContractABI("TContractAddress...")
if err != nil {
    log.Fatal(err)
}

// Get output argument definitions for a method
outputArgs, err := abi.GetParser(contractABI, "getReserves()")
if err != nil {
    log.Fatal(err)
}

// Call the contract
result, err := conn.TriggerConstantContract("", "TContractAddress...", "getReserves()", "")
if err != nil {
    log.Fatal(err)
}

// Decode the output
values, err := outputArgs.Unpack(result.GetConstantResult()[0])
if err != nil {
    log.Fatal(err)
}
```

### Decode Input Data

```go
inputArgs, err := abi.GetInputsParser(contractABI, "transfer(address,uint256)")
if err != nil {
    log.Fatal(err)
}
// Use inputArgs.Unpack() on the data portion of a transaction
```

## Parsing Events

### Setup Event Parser

```go
// Get indexed and non-indexed field parsers for a Transfer event
indexed, nonIndexed, err := abi.GetEventParser(contractABI, "Transfer")
if err != nil {
    log.Fatal(err)
}
```

### Parse Event Topics

```go
// Parse indexed topics from a transaction log
out := make(map[string]interface{})

// log.Topics[0] is the event signature hash - skip it
// Pass only the indexed parameter topics
err := abi.ParseTopicsIntoMap(out, indexed, log.Topics[1:])
if err != nil {
    log.Fatal(err)
}

// Addresses are automatically converted to TRON Base58 format
fmt.Printf("from: %s\n", out["from"])
fmt.Printf("to: %s\n", out["to"])
```

### Parse Non-Indexed Data

```go
// For non-indexed fields, use standard ABI unpacking
values, err := nonIndexed.Unpack(log.Data)
if err != nil {
    log.Fatal(err)
}
```

### Overloaded Methods

When a contract has multiple functions with the same name but different parameters, use the full signature:

```go
// Two different functions named "getValue"
args1, _ := abi.GetParser(contractABI, "getValue(uint256)")
args2, _ := abi.GetParser(contractABI, "getValue(uint256,address)")
```

Using just the name (`"getValue"`) returns the first matching entry.

## Using the Transaction Controller

For more control over signing and broadcasting:

```go
import (
    "github.com/fbsobreira/gotron-sdk/pkg/client/transaction"
    "github.com/fbsobreira/gotron-sdk/pkg/keystore"
)

// Build a contract trigger transaction
tx, err := conn.TriggerContract(
    "TSender...", "TContract...",
    "transfer(address,uint256)",
    `[{"address": "TTo..."}, {"uint256": "100"}]`,
    30000000, 0, "", 0,
)
if err != nil {
    log.Fatal(err)
}

// Use the controller for signing + broadcast + confirmation
ctrl := transaction.NewController(
    conn,
    senderKeystore,
    &senderAccount,
    tx.Transaction,
)

err = ctrl.ExecuteTransaction()
if err != nil {
    log.Fatal(err)
}

// Get the transaction hash
txHash, _ := ctrl.TransactionHash()
fmt.Printf("TX Hash: %s\n", txHash)

// Check for result errors (e.g., REVERT)
if resultErr := ctrl.GetResultError(); resultErr != nil {
    fmt.Printf("Contract error: %v\n", resultErr)
}
```

## CLI Usage

### Read-only Call

```bash
tronctl contract constant TContractAddress \
  "balanceOf(address)" \
  '[{"address":"TOwnerAddress..."}]' \
  --signer myaccount
```

### State-Changing Call

```bash
tronctl contract trigger TContractAddress \
  "transfer(address,uint256)" \
  '[{"address":"TToAddress..."},{"uint256":"1000000"}]' \
  --signer myaccount
```

## Next Steps

- [[ABI Encoding]] - Detailed parameter encoding reference
- [[TRC20 Tokens]] - Simplified TRC20 helper methods
- [[Key Management]] - Signing and key management
