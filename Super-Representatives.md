# Super Representatives

Super Representatives (SRs) are elected block producers on the TRON network. The top 27 SRs produce blocks, while the next 100 are Super Representative Partners (SRPs) who earn voting rewards.

## List Witnesses

```go
witnesses, err := conn.ListWitnesses()
if err != nil {
    log.Fatal(err)
}
for _, w := range witnesses.Witnesses {
    fmt.Printf("Address: %x\n", w.Address)
    fmt.Printf("URL: %s\n", string(w.Url))
    fmt.Printf("Votes: %d\n", w.VoteCount)
    fmt.Printf("Produced blocks: %d\n", w.TotalProduced)
    fmt.Printf("Missed blocks: %d\n", w.TotalMissed)
    fmt.Println()
}
```

## Apply to Become an SR

Requires 9999 TRX as a fee:

```go
tx, err := conn.CreateWitness(
    "TOwnerAddress...",       // applicant address
    "https://my-sr-site.io",  // website URL
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

## Update Witness URL

```go
tx, err := conn.UpdateWitness(
    "TOwnerAddress...",            // witness address
    "https://my-new-sr-site.io",   // new URL
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

## Voting

Users who have frozen TRX (staked) receive TRON Power, which is used to vote for SRs. 1 frozen TRX = 1 TRON Power = 1 vote.

### Cast Votes

Each `VoteWitnessAccount` call replaces all previous votes:

```go
witnessMap := map[string]int64{
    "TWitnessAddress1...": 5000000,  // 5M votes
    "TWitnessAddress2...": 3000000,  // 3M votes
    "TWitnessAddress3...": 2000000,  // 2M votes
}

tx, err := conn.VoteWitnessAccount("TVoterAddress...", witnessMap)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

### Check Votes

Votes are part of the account info:

```go
account, err := conn.GetAccount("TVoterAddress...")
if err != nil {
    log.Fatal(err)
}
for _, vote := range account.Votes {
    fmt.Printf("Voted for %x: %d votes\n", vote.VoteAddress, vote.VoteCount)
}
```

Or via `GetAccountDetailed`:

```go
details, err := conn.GetAccountDetailed("TVoterAddress...")
// details.Votes is map[string]int64 with Base58 addresses
// details.TronPower = total voting power
// details.TronPowerUsed = votes cast
```

## Brokerage (Commission)

SRs can set a commission rate that determines how much of the block rewards they keep vs distribute to voters. Default is 20% (the SR keeps 20%, voters get 80%).

### Query Brokerage

```go
brokerage, err := conn.GetWitnessBrokerage("TWitnessAddress...")
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Commission: %.0f%%\n", brokerage)
```

### Update Brokerage

```go
tx, err := conn.UpdateBrokerage(
    "TWitnessAddress...",  // witness address
    20,                     // commission percentage (0-100)
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

## Rewards

### Check Unclaimed Rewards

```go
rewards, err := conn.GetRewardsInfo("TVoterAddress...")
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Unclaimed rewards: %d SUN (%.6f TRX)\n", rewards, float64(rewards)/1e6)
```

### Withdraw Rewards

```go
tx, err := conn.WithdrawBalance("TVoterAddress...")
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

Rewards can only be withdrawn once every 24 hours.

## Network Proposals

SRs can create and vote on network parameter changes (governance proposals).

### List Proposals

```go
proposals, err := conn.ProposalsList()
if err != nil {
    log.Fatal(err)
}
for _, p := range proposals.Proposals {
    fmt.Printf("ID: %d\n", p.ProposalId)
    fmt.Printf("Proposer: %x\n", p.ProposerAddress)
    fmt.Printf("State: %v\n", p.State)
    fmt.Printf("Parameters: %v\n", p.Parameters)
    fmt.Printf("Approvals: %d\n", len(p.Approvals))
    fmt.Println()
}
```

### Create a Proposal

```go
// Parameters map: network parameter ID -> proposed value
parameters := map[int64]int64{
    0: 100000, // parameter 0 = maintenance interval
}

tx, err := conn.ProposalCreate("TWitnessAddress...", parameters)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

### Approve/Reject a Proposal

```go
// Approve
tx, err := conn.ProposalApprove(
    "TWitnessAddress...",  // voter (must be a witness)
    1,                      // proposal ID
    true,                   // true = approve, false = reject
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

### Withdraw a Proposal

The proposer can withdraw their own proposal before it's finalized:

```go
tx, err := conn.ProposalWithdraw(
    "TWitnessAddress...",  // must be the original proposer
    1,                      // proposal ID
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

## CLI Usage

```bash
# List all Super Representatives
tronctl sr list

# Apply to become an SR
tronctl sr create https://my-sr-site.io --signer myaccount

# Set brokerage (commission)
tronctl sr brokerage 20 --signer myaccount

# Vote for SRs
tronctl account vote --wv TWitnessAddress1:100 --signer myaccount

# Withdraw rewards
tronctl account withdraw --signer myaccount

# List governance proposals
tronctl proposal list

# Create a proposal
tronctl proposal create --params 0:100000 --signer myaccount

# Approve a proposal
tronctl proposal approve 1 true --signer myaccount

# Withdraw a proposal
tronctl proposal withdraw 1 --signer myaccount
```

## Next Steps

- [[Staking and Delegation]] - Freeze TRX for voting power
- [[Account Management]] - Account operations
