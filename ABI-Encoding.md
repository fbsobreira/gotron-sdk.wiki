# ABI Encoding

The `pkg/abi` package handles encoding parameters for smart contract calls. It uses a JSON format to describe parameters and their types.

## JSON Parameter Format

Parameters are passed as a JSON array of objects, where each object has a single key (the Solidity type) and its value:

```json
[
  {"type": value},
  {"type": value}
]
```

## Supported Types

### Basic Types

```json
[
  {"uint256": "1000000"},
  {"int256": "-42"},
  {"address": "TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t"},
  {"bool": true},
  {"string": "hello"}
]
```

- Integer types (`uint8`, `uint16`, `uint32`, `uint64`, `uint256`, `int8`, ..., `int256`) are passed as **strings**
- Addresses use TRON **Base58** format (starting with `T`)
- Booleans are native JSON booleans

### Bytes

```json
[
  {"bytes": "48656c6c6f"},
  {"bytes32": "48656c6c6f000000000000000000000000000000000000000000000000000000"}
]
```

- `bytes` (dynamic): hex-encoded or base64-encoded string
- `bytes1` through `bytes32` (fixed): hex-encoded string, must match the declared size

### Arrays (since v0.24.2)

```json
[
  {"uint256[]": ["1000000", "2000000", "3000000"]},
  {"address[]": ["TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t", "TNUC9Qb1rRpS5CbWLmNMxXBjyFoydXjWFR"]},
  {"int32[]": ["1", "-2", "3"]},
  {"bytes[]": ["deadbeef", "cafebabe"]}
]
```

- Array values are always passed as arrays of **strings** (for integers) or **strings** (for addresses/bytes)
- All integer array types are supported: `uint8[]`, `uint16[]`, ..., `uint256[]`, `int8[]`, ..., `int256[]`

### Hex Integers

For `uint256` and `int256`, hex values are also accepted:

```json
[
  {"uint256": "0x1234abcd"}
]
```

## Using with the SDK

### TriggerConstantContract (read-only calls)

```go
// Call SunSwap getAmountsOut(uint256,address[])
data := `[{"uint256": "1000000"}, {"address[]": ["TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t", "TNUC9Qb1rRpS5CbWLmNMxXBjyFoydXjWFR"]}]`

result, err := conn.TriggerConstantContract(
    "",                                    // from (empty for read-only)
    "TKzxdSv2FZKQrEqkKVgp5DcwEXBEKMg2Ax", // contract address
    "getAmountsOut(uint256,address[])",     // method signature
    data,                                  // JSON parameters
)
if err != nil {
    log.Fatal(err)
}
```

### TriggerContract (state-changing calls)

```go
data := `[{"address": "TReceiverAddress..."}, {"uint256": "1000000"}]`

tx, err := conn.TriggerContract(
    "TSenderAddress...",                    // from
    "TContractAddress...",                  // contract
    "transfer(address,uint256)",           // method signature
    data,                                  // JSON parameters
    30000000,                              // fee limit (SUN)
    0,                                     // call value (TRX to send, in SUN)
    "",                                    // TRC10 token ID (empty if none)
    0,                                     // TRC10 token amount
)
```

### EstimateEnergy

```go
data := `[{"address": "TReceiverAddress..."}, {"uint256": "1000000"}]`

estimate, err := conn.EstimateEnergy(
    "TSenderAddress...",
    "TContractAddress...",
    "transfer(address,uint256)",
    data,
    0,  // call value
    "", // token ID
    0,  // token amount
)
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Energy required: %d\n", estimate.EnergyRequired)
```

## Low-Level ABI Functions

### Pack

Encode a method call (selector + parameters):

```go
import "github.com/fbsobreira/gotron-sdk/pkg/abi"

params, err := abi.LoadFromJSON(`[{"uint256": "100"}, {"address": "TAddress..."}]`)
if err != nil {
    log.Fatal(err)
}

encoded, err := abi.Pack("transfer(address,uint256)", params)
if err != nil {
    log.Fatal(err)
}
// encoded contains: 4-byte selector + ABI-encoded parameters
```

### GetPaddedParam

Encode only the parameters (without selector):

```go
params, _ := abi.LoadFromJSON(`[{"uint256": "100"}]`)
padded, err := abi.GetPaddedParam(params)
// padded contains: just the ABI-encoded parameters
```

### Signature

Get the 4-byte method selector:

```go
selector := abi.Signature("transfer(address,uint256)")
// selector = first 4 bytes of keccak256("transfer(address,uint256)")
```

## Decoding Contract Output

### GetParser (decode outputs)

Parse return values from a contract call using the contract's ABI:

```go
// Fetch the contract ABI
contractABI, err := conn.GetContractABI("TContractAddress...")
if err != nil {
    log.Fatal(err)
}

// Get output parser for a method
outputArgs, err := abi.GetParser(contractABI, "balanceOf(address)")
if err != nil {
    log.Fatal(err)
}

// Unpack the output from a constant call result
values, err := outputArgs.Unpack(result.GetConstantResult()[0])
```

### GetInputsParser (decode inputs)

Parse input parameters from transaction data:

```go
inputArgs, err := abi.GetInputsParser(contractABI, "transfer(address,uint256)")
```

### Overloaded Methods

For contracts with overloaded methods (same name, different parameters), use the full signature:

```go
// These are different methods with the same name
args1, _ := abi.GetParser(contractABI, "getValue(uint256)")
args2, _ := abi.GetParser(contractABI, "getValue(uint256,address)")
```

If you use just the name (`"getValue"`), the first matching entry is returned.

## Parsing Event Logs

### GetEventParser

Get indexed and non-indexed argument parsers for an event:

```go
indexed, nonIndexed, err := abi.GetEventParser(contractABI, "Transfer")
if err != nil {
    log.Fatal(err)
}
```

### ParseTopicsIntoMap

Parse event log topics into a map. Automatically converts Ethereum-style addresses to TRON Base58 format:

```go
out := make(map[string]interface{})

// topics should NOT include the event signature (topics[0])
// Pass only the indexed parameter topics (topics[1:])
err := abi.ParseTopicsIntoMap(out, indexed, log.Topics[1:])
if err != nil {
    log.Fatal(err)
}
// Address values in `out` are automatically converted to TRON format
fmt.Printf("from: %s\n", out["from"])  // Prints TRON Base58 address
```

## Common Patterns

### DEX Router Call (arrays)

```go
// SunSwap V2: swapExactTokensForTokens
data := `[
  {"uint256": "1000000"},
  {"uint256": "900000"},
  {"address[]": [
    "TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t",
    "TNUC9Qb1rRpS5CbWLmNMxXBjyFoydXjWFR",
    "TTargetToken..."
  ]},
  {"address": "TReceiverAddress..."},
  {"uint256": "1735689600"}
]`

tx, err := conn.TriggerContract(
    "TSenderAddress...",
    "TSunSwapRouter...",
    "swapExactTokensForTokens(uint256,uint256,address[],address,uint256)",
    data,
    50000000, // fee limit
    0, "", 0,
)
```

### Multi-parameter Contract Call

```go
data := `[
  {"address": "TTokenAddress..."},
  {"uint256": "1000000"},
  {"bytes": ""},
  {"bool": true}
]`

tx, err := conn.TriggerContract(
    "TSender...",
    "TContract...",
    "deposit(address,uint256,bytes,bool)",
    data,
    30000000,
    0, "", 0,
)
```

## Next Steps

- [[Smart Contracts]] - Full contract deployment and interaction guide
- [[TRC20 Tokens]] - Dedicated TRC20 helper methods
