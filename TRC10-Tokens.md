# TRC10 Tokens

TRC10 tokens are native TRON tokens that don't require smart contracts. They are built into the protocol and have lower bandwidth costs than TRC20 tokens.

## Query Tokens

### List All Tokens

```go
// List all TRC10 tokens (page -1 for all)
tokens, err := conn.GetAssetIssueList(-1)
if err != nil {
    log.Fatal(err)
}
for _, token := range tokens.AssetIssue {
    fmt.Printf("Name: %s, ID: %s, Supply: %d\n",
        string(token.Name), token.Id, token.TotalSupply)
}

// Paginated (page 0, default 10 per page)
tokens, err = conn.GetAssetIssueList(0)

// Paginated with custom limit
tokens, err = conn.GetAssetIssueList(0, 20)
```

### Get Token by Name

```go
token, err := conn.GetAssetIssueByName("BTT")
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Name: %s\n", string(token.Name))
fmt.Printf("Abbr: %s\n", string(token.Abbr))
fmt.Printf("Total Supply: %d\n", token.TotalSupply)
fmt.Printf("Precision: %d\n", token.Precision)
```

### Get Token by ID

```go
token, err := conn.GetAssetIssueByID("1000001")
if err != nil {
    log.Fatal(err)
}
```

### Get Tokens by Issuer

```go
tokens, err := conn.GetAssetIssueByAccount("TIssuerAddress...")
if err != nil {
    log.Fatal(err)
}
for _, token := range tokens.AssetIssue {
    fmt.Printf("Token: %s (ID: %s)\n", string(token.Name), token.Id)
}
```

## Transfer Tokens

```go
tx, err := conn.TransferAsset(
    "TSenderAddress...",    // from
    "TReceiverAddress...",  // to
    "1000001",              // asset name (token ID)
    1000000,                // amount (in token's smallest unit)
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

## Issue a New Token

```go
import "time"

now := time.Now()
startTime := now.Add(1 * time.Hour).UnixMilli()    // ICO starts in 1 hour
endTime := now.Add(30 * 24 * time.Hour).UnixMilli() // ICO ends in 30 days

// Frozen supply: map of "days" -> "amount"
frozenSupply := map[string]string{
    "30": "1000000", // freeze 1,000,000 tokens for 30 days
}

tx, err := conn.AssetIssue(
    "TIssuerAddress...",     // issuer address
    "MyToken",               // name
    "My custom TRC10 token", // description
    "MTK",                   // abbreviation/symbol
    "https://mytoken.io",    // URL
    6,                       // precision (0-6)
    100000000000,            // total supply (in smallest unit)
    startTime,               // ICO start time (unix ms, must be in the future)
    endTime,                 // ICO end time (must be after start)
    10000,                   // free asset net limit
    10000,                   // public free asset net limit
    1,                       // TRX num (ICO price ratio: trxNum tokens cost icoNum TRX)
    1,                       // ICO num
    0,                       // vote score
    frozenSupply,            // frozen supply
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| `precision` | Decimal places (0-6) |
| `totalSupply` | Total supply in smallest unit (must be > 0) |
| `startTime` | ICO start time in unix milliseconds (must be in the future) |
| `endTime` | ICO end time in unix milliseconds (must be after startTime) |
| `FreeAssetNetLimit` | Free bandwidth per account for this token (>= 0) |
| `PublicFreeAssetNetLimit` | Total free bandwidth pool for all accounts (>= 0) |
| `trxNum` | ICO ratio: number of tokens received |
| `icoNum` | ICO ratio: per this many TRX |
| `frozenSupply` | Map of freeze days to token amounts |

## Participate in ICO

Purchase tokens during an active ICO:

```go
tx, err := conn.ParticipateAssetIssue(
    "TBuyerAddress...",     // buyer
    "TIssuerAddress...",    // token issuer address
    "1000001",              // token ID
    10000000,               // TRX amount to spend (in SUN)
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

## Update Token Info

Update the description and bandwidth limits of a token you issued:

```go
tx, err := conn.UpdateAssetIssue(
    "TIssuerAddress...",          // issuer (must be token owner)
    "Updated token description",  // new description
    "https://mytoken.io/v2",      // new URL
    20000,                        // new free asset net limit
    20000,                        // new public free asset net limit
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

## Unfreeze Token Supply

Unfreeze the frozen supply after the freeze period expires:

```go
tx, err := conn.UnfreezeAsset("TIssuerAddress...")
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

## Check TRC10 Balance

TRC10 balances are part of the account info:

```go
account, err := conn.GetAccount("TOwnerAddress...")
if err != nil {
    log.Fatal(err)
}

// AssetV2 is a map of token ID -> balance
for tokenID, balance := range account.AssetV2 {
    fmt.Printf("Token %s: %d\n", tokenID, balance)
}
```

## CLI Usage

```bash
# List all TRC10 tokens
tronctl trc10 list

# Get token info
tronctl trc10 info 1000001
tronctl trc10 info TIssuerAddress
tronctl trc10 info BTT

# Send TRC10 tokens
tronctl trc10 send TReceiverAddress 100 1000001 --signer myaccount

# Participate in ICO
tronctl trc10 ico 1000001 10 --signer myaccount

# Issue a new token
tronctl trc10 issue MyToken "My token description" MTK https://mytoken.io 1000000 1 \
  --signer myaccount
```

## TRC10 vs TRC20

| Feature | TRC10 | TRC20 |
|---------|-------|-------|
| Implementation | Native protocol | Smart contract |
| Bandwidth cost | Lower | Higher (contract execution) |
| Energy cost | None | Required |
| Customization | Limited | Full smart contract logic |
| Listing | Built-in | Contract address |
| Transfers | `TransferAsset` | `TRC20Send` / `TriggerContract` |

## Next Steps

- [[TRC20 Tokens]] - Smart contract-based tokens
- [[Getting Started]] - Basic SDK usage
