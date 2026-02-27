# Exchanges (Bancor DEX)

TRON has a built-in Bancor-style decentralized exchange for TRC10 tokens and TRX. These are protocol-level trading pairs, not smart contract DEXes like SunSwap.

## List Exchanges

```go
// List all exchanges (page -1 for all)
exchanges, err := conn.ExchangeList(-1)
if err != nil {
    log.Fatal(err)
}
for _, ex := range exchanges.Exchanges {
    fmt.Printf("ID: %d, Token1: %s (%d), Token2: %s (%d)\n",
        ex.ExchangeId,
        string(ex.FirstTokenId), ex.FirstTokenBalance,
        string(ex.SecondTokenId), ex.SecondTokenBalance)
}

// Paginated (page 0, default 10 per page)
exchanges, err = conn.ExchangeList(0)

// Paginated with custom limit
exchanges, err = conn.ExchangeList(0, 20)
```

## Get Exchange by ID

```go
exchange, err := conn.ExchangeByID(1)
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Exchange %d\n", exchange.ExchangeId)
fmt.Printf("Token 1: %s, Balance: %d\n", string(exchange.FirstTokenId), exchange.FirstTokenBalance)
fmt.Printf("Token 2: %s, Balance: %d\n", string(exchange.SecondTokenId), exchange.SecondTokenBalance)
fmt.Printf("Creator: %x\n", exchange.CreatorAddress)
```

## Create Exchange

Create a new trading pair between two TRC10 tokens or between TRX and a TRC10 token. Use `_` as the token ID for TRX.

```go
tx, err := conn.ExchangeCreate(
    "TCreatorAddress...", // creator (provides initial liquidity)
    "_",                  // token 1 ID ("_" = TRX)
    10000000,             // token 1 initial balance (10 TRX in SUN)
    "1000001",            // token 2 ID (TRC10 token ID)
    5000000,              // token 2 initial balance
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

The initial balances set the starting exchange rate.

## Inject Liquidity

Add more liquidity to an existing exchange. You provide one token, and the protocol calculates the required amount of the second token automatically:

```go
tx, err := conn.ExchangeInject(
    "TProviderAddress...", // liquidity provider
    1,                     // exchange ID
    "_",                   // token ID to inject ("_" = TRX)
    5000000,               // amount to inject
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
// The matching amount of the second token is deducted automatically
```

## Withdraw Liquidity

Remove liquidity from an exchange:

```go
tx, err := conn.ExchangeWithdraw(
    "TProviderAddress...", // liquidity provider
    1,                     // exchange ID
    "_",                   // token ID to withdraw ("_" = TRX)
    2000000,               // amount to withdraw
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
// The matching amount of the second token is returned automatically
```

## Trade

Execute a trade on an exchange:

```go
tx, err := conn.ExchangeTrade(
    "TTraderAddress...", // trader
    1,                   // exchange ID
    "_",                 // token ID you are selling ("_" = TRX)
    1000000,             // amount to sell
    900000,              // minimum expected amount of the other token
)
if err != nil {
    log.Fatal(err)
}
// Sign and broadcast...
```

The `amountExpected` parameter acts as slippage protection. The transaction fails if the output would be less than this amount.

## CLI Usage

```bash
# List all exchanges
tronctl exchange list

# Create a new exchange (TRX / TRC10)
tronctl exchange create _ 10000000 1000001 5000000 --signer myaccount

# Inject liquidity
tronctl exchange inject 1 _ 5000000 --signer myaccount

# Withdraw liquidity
tronctl exchange withdraw 1 _ 2000000 --signer myaccount

# Trade
tronctl exchange trade 1 _ 1000000 --signer myaccount
```

## Notes

- Bancor exchanges only support TRC10 tokens and TRX
- For TRC20 token trading, use SunSwap or other smart contract DEXes via [[Smart Contracts]]
- The `_` token ID represents TRX
- Exchange rates follow the Bancor formula based on pool balances

## Next Steps

- [[TRC10 Tokens]] - TRC10 token operations
- [[Smart Contracts]] - For TRC20 DEX interactions (SunSwap)
