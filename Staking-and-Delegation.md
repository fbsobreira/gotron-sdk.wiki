# Staking and Delegation

TRON uses a staking model where users freeze TRX to obtain bandwidth and energy resources needed for transactions and smart contract execution.

## Stake 2.0

Stake 2.0 is the current staking mechanism on TRON. It separates resource acquisition (freezing) from resource sharing (delegation).

### Resource Types

```go
import "github.com/fbsobreira/gotron-sdk/pkg/proto/core"

core.ResourceCode_BANDWIDTH // For bandwidth (needed for all transactions)
core.ResourceCode_ENERGY    // For energy (needed for smart contract calls)
```

### Freeze TRX (Stake 2.0)

```go
// Freeze 100 TRX for energy
tx, err := conn.FreezeBalanceV2(
    "TOwnerAddress...",        // owner
    core.ResourceCode_ENERGY,  // resource type
    100000000,                 // amount in SUN (100 TRX)
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

### Unfreeze TRX (Stake 2.0)

```go
// Unfreeze 50 TRX of energy
tx, err := conn.UnfreezeBalanceV2(
    "TOwnerAddress...",
    core.ResourceCode_ENERGY,
    50000000, // amount in SUN
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
// Note: unfrozen TRX enters a 14-day waiting period before withdrawal
```

### Check Available Unfreeze Count

```go
count, err := conn.GetAvailableUnfreezeCount("TOwnerAddress...")
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Available unfreeze slots: %d\n", count.Count)
```

### Check Withdrawable Amount

```go
import "time"

amount, err := conn.GetCanWithdrawUnfreezeAmount(
    "TOwnerAddress...",
    time.Now().UnixMilli(), // current timestamp in milliseconds
)
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Withdrawable: %d SUN\n", amount.Amount)
```

### Withdraw Expired Unfreeze

After the 14-day waiting period, withdraw the TRX:

```go
tx, err := conn.WithdrawExpireUnfreeze("TOwnerAddress...", time.Now().UnixMilli())
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

## Delegation

Stake 2.0 allows you to delegate staked resources to other accounts.

### Delegate Resources

```go
tx, err := conn.DelegateResource(
    "TOwnerAddress...",            // from (resource owner)
    "TReceiverAddress...",         // to (resource recipient)
    core.ResourceCode_ENERGY,     // resource type
    50000000,                     // amount in SUN
    true,                         // lock: prevent undelegation for lockPeriod
    3,                            // lock period in blocks (3-day minimum)
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

### Undelegate Resources

```go
tx, err := conn.UnDelegateResource(
    "TOwnerAddress...",            // owner
    "TReceiverAddress...",         // receiver to reclaim from
    core.ResourceCode_ENERGY,     // resource type
    50000000,                     // amount in SUN
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

### Check Max Delegatable Amount

```go
maxSize, err := conn.GetCanDelegatedMaxSize(
    "TOwnerAddress...",
    int32(core.ResourceCode_ENERGY), // resource type as int32
)
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Max delegatable: %d SUN\n", maxSize.MaxSize)
```

### Query Outgoing Delegations (V2)

View resources you have delegated to others:

```go
delegations, err := conn.GetDelegatedResourcesV2("TOwnerAddress...")
if err != nil {
    log.Fatal(err)
}
for _, list := range delegations {
    for _, dr := range list.DelegatedResource {
        fmt.Printf("To: %x, Bandwidth: %d, Energy: %d\n",
            dr.To,
            dr.FrozenBalanceForBandwidth,
            dr.FrozenBalanceForEnergy,
        )
    }
}
```

### Query Incoming Delegations (V2)

View resources others have delegated to you:

```go
received, err := conn.GetReceivedDelegatedResourcesV2("TReceiverAddress...")
if err != nil {
    log.Fatal(err)
}
for _, list := range received {
    for _, dr := range list.DelegatedResource {
        fmt.Printf("From: %x, Bandwidth: %d, Energy: %d\n",
            dr.From,
            dr.FrozenBalanceForBandwidth,
            dr.FrozenBalanceForEnergy,
        )
    }
}
```

## Account Resources

### Query Current Resources

```go
resources, err := conn.GetAccountResource("TAddress...")
if err != nil {
    log.Fatal(err)
}

fmt.Printf("Free bandwidth: %d / %d\n", resources.FreeNetUsed, resources.FreeNetLimit)
fmt.Printf("Staked bandwidth: %d / %d\n", resources.NetUsed, resources.NetLimit)
fmt.Printf("Energy: %d / %d\n", resources.EnergyUsed, resources.EnergyLimit)
```

### Query Energy/Bandwidth Prices

```go
energyPrices, err := conn.GetEnergyPrices()
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Energy prices: %s\n", energyPrices.Prices)

bandwidthPrices, err := conn.GetBandwidthPrices()
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Bandwidth prices: %s\n", bandwidthPrices.Prices)
```

## Stake 1.0 (Legacy)

> **Note:** Stake 1.0 is deprecated on TRON mainnet. Use Stake 2.0 methods instead.

### Freeze Balance

```go
tx, err := conn.FreezeBalance(
    "TOwnerAddress...",
    "",                           // delegateTo (empty for self)
    core.ResourceCode_ENERGY,
    100000000,                    // amount in SUN
)
```

### Unfreeze Balance

```go
tx, err := conn.UnfreezeBalance(
    "TOwnerAddress...",
    "",                           // delegateTo (empty for self)
    core.ResourceCode_BANDWIDTH,
)
```

## Voting for Super Representatives

Staked TRX gives you voting power (TRON Power):

```go
// Vote for witnesses (SR/SRP)
witnessMap := map[string]int64{
    "TWitnessAddress1...": 5000000, // votes
    "TWitnessAddress2...": 3000000,
}

tx, err := conn.VoteWitnessAccount("TVoterAddress...", witnessMap)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

### Withdraw Rewards

```go
tx, err := conn.WithdrawBalance("TVoterAddress...")
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

### Check Unclaimed Rewards

```go
rewards, err := conn.GetRewardsInfo("TVoterAddress...")
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Unclaimed rewards: %d SUN\n", rewards)
```

## CLI Usage

```bash
# Freeze 100 TRX for energy
tronctl account freeze 100 --type 1 --signer myaccount

# Note: there is currently no `tronctl account unfreeze` command.
# Use SDK methods like `UnfreezeBalanceV2` and `WithdrawExpireUnfreeze`.

# Check account resources
tronctl account info TAddress...

# Vote for SR
tronctl account vote --wv TWitnessAddress1:100 --signer myaccount

# Withdraw rewards
tronctl account withdraw --signer myaccount
```

## Next Steps

- [[Getting Started]] - Basic account and transfer operations
- [[Smart Contracts]] - Use energy for contract calls
