# Account Management

## Query Account

### Basic Account Info

```go
account, err := conn.GetAccount("TAddress...")
if err != nil {
    log.Fatal(err)
}

fmt.Printf("Balance: %d SUN (%.6f TRX)\n", account.Balance, float64(account.Balance)/1e6)
fmt.Printf("Name: %s\n", string(account.AccountName))
fmt.Printf("Is Witness: %v\n", account.IsWitness)

// TRC10 token balances
for tokenID, balance := range account.AssetV2 {
    fmt.Printf("Token %s: %d\n", tokenID, balance)
}

// Voting info
for _, vote := range account.Votes {
    fmt.Printf("Voted for %x: %d votes\n", vote.VoteAddress, vote.VoteCount)
}
```

### Detailed Account Info

`GetAccountDetailed` returns a comprehensive view including resources, delegations, frozen balances, and rewards in a single call:

```go
details, err := conn.GetAccountDetailed("TAddress...")
if err != nil {
    log.Fatal(err)
}

fmt.Printf("Address: %s\n", details.Address)
fmt.Printf("Balance: %d SUN\n", details.Balance)
fmt.Printf("TRON Power: %d\n", details.TronPower)
fmt.Printf("TRON Power Used: %d\n", details.TronPowerUsed)

// Resources
fmt.Printf("Bandwidth: %d / %d\n", details.BWUsed, details.BWTotal)
fmt.Printf("Energy: %d / %d\n", details.EnergyUsed, details.EnergyTotal)

// Staking
fmt.Printf("Frozen V1: %d SUN\n", details.FrozenBalance)
fmt.Printf("Frozen V2: %d SUN\n", details.FrozenBalanceV2)

// Delegation capacity
fmt.Printf("Max Delegatable Bandwidth: %d\n", details.MaxCanDelegateBandwidth)
fmt.Printf("Max Delegatable Energy: %d\n", details.MaxCanDelegateEnergy)

// Rewards
fmt.Printf("Unclaimed Rewards: %d SUN\n", details.Rewards)
fmt.Printf("Withdrawable Balance: %d SUN\n", details.WithdrawableBalance)
fmt.Printf("Unfreeze Slots Left: %d\n", details.UnfreezeLeft)

// Votes
for addr, count := range details.Votes {
    fmt.Printf("Voted for %s: %d\n", addr, count)
}

// Frozen resources (V2)
for _, f := range details.FrozenResourcesV2 {
    fmt.Printf("Frozen %s: %d SUN", f.Type, f.Amount)
    if f.DelegateTo != "" {
        fmt.Printf(" (delegated to %s)", f.DelegateTo)
    }
    fmt.Println()
}

// Pending unfreezes
for _, uf := range details.UnfrozenResource {
    fmt.Printf("Unfreezing %s: %d SUN (expires: %d)\n", uf.Type, uf.Amount, uf.Expire)
}
```

### Account Net (Bandwidth)

```go
net, err := conn.GetAccountNet("TAddress...")
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Free bandwidth: %d / %d\n", net.FreeNetUsed, net.FreeNetLimit)
fmt.Printf("Staked bandwidth: %d / %d\n", net.NetUsed, net.NetLimit)
```

## Activate Account

New TRON addresses must be activated before they can be used. This requires a small TRX transfer or an explicit activation:

```go
tx, err := conn.CreateAccount(
    "TActivatorAddress...",  // pays the activation fee
    "TNewAddress...",        // address to activate
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

## Update Account Name

Set the account name (can only be done once):

```go
tx, err := conn.UpdateAccount(
    "TOwnerAddress...",  // account to update
    "MyAccountName",     // new name
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

## Withdraw Voting Rewards

Claim accumulated rewards from Super Representative voting:

```go
// Check unclaimed rewards first
rewards, err := conn.GetRewardsInfo("TAddress...")
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Unclaimed rewards: %d SUN (%.6f TRX)\n", rewards, float64(rewards)/1e6)

// Withdraw
tx, err := conn.WithdrawBalance("TAddress...")
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

## Multi-Signature (Account Permissions)

TRON supports multi-signature accounts with three permission levels: Owner, Witness, and Active.

### Set Up Multi-Sig

```go
// Owner permission: controls the account (highest level)
owner := map[string]interface{}{
    "threshold": int64(2), // requires 2 signatures
    "keys": map[string]int64{
        "TAddress1...": 1, // weight 1
        "TAddress2...": 1, // weight 1
        "TAddress3...": 1, // weight 1
    },
}

// Active permissions: for daily operations
actives := []map[string]interface{}{
    {
        "name":      "transfers",
        "threshold": int64(1), // requires 1 signature
        "operations": map[string]bool{
            "TransferContract":      true,
            "TransferAssetContract": true,
            "TriggerSmartContract":  true,
        },
        "keys": map[string]int64{
            "TAddress1...": 1,
            "TAddress2...": 1,
        },
    },
}

tx, err := conn.UpdateAccountPermission(
    "TOwnerAddress...", // account to update
    owner,              // owner permission (required)
    nil,                // witness permission (nil if not a witness)
    actives,            // active permissions (up to 8)
)
if err != nil {
    log.Fatal(err)
}
// Sign with the current owner key and broadcast...
```

### Permission Rules

- **Owner**: Required. Controls account ownership, permission updates, and all operations. Max 5 keys.
- **Witness**: Optional. Only for Super Representatives. Controls block production.
- **Active**: Optional. Up to 8 active permission groups. Each can have different operations and thresholds. Max 5 keys per group.
- **Threshold**: Must be <= total weight of all keys in the permission.
- **Operations**: Map of contract type names to booleans. Available types include `TransferContract`, `TransferAssetContract`, `TriggerSmartContract`, `FreezeBalanceV2Contract`, `DelegateResourceContract`, etc.

## CLI Usage

```bash
# Check balance
tronctl account balance myaccount

# Get detailed account info
tronctl account info myaccount

# Get address
tronctl account address myaccount

# Send TRX (amount in TRX)
tronctl account send TReceiverAddress 10.5 --signer myaccount

# Activate a new account
tronctl account activate TNewAddress --signer myaccount

# Withdraw voting rewards
tronctl account withdraw --signer myaccount

# Manage permissions
tronctl account permission --allow O:2:TAddr1-1+TAddr2-1 --signer myaccount

# Sign a message
tronctl account sign "hello tron" --signer myaccount

# Verify a signature
tronctl account verify "hello tron" <SIGNATURE_HEX>
```

## Next Steps

- [[Key Management]] - Manage private keys and signing
- [[Staking and Delegation]] - Freeze TRX and delegate resources
- [[Getting Started]] - Basic SDK usage
