# GoTRON SDK

**GoTRON SDK** is a Go SDK and CLI tool (`tronctl`) for interacting with the TRON blockchain via gRPC. It provides both a command-line interface and Go libraries for TRON blockchain operations.

## Features

- Full gRPC client for TRON nodes
- TRX transfers, TRC10, and TRC20 token operations
- Smart contract deployment, triggering, and ABI encoding/decoding
- Event log parsing with automatic TRON address conversion
- HD wallet support (BIP39/BIP44) and encrypted keystore
- Stake 2.0: freeze, delegate, and undelegate resources
- Ledger hardware wallet support
- Super Representative voting and management
- CLI tool (`tronctl`) for all operations

## Quick Links

| Page | Description |
|------|-------------|
| [[Installation]] | Install `tronctl` CLI or add the SDK to your Go project |
| [[Getting Started]] | Connect to a node, send TRX, and query accounts |
| [[Account Management]] | Account info, activation, multi-sig permissions |
| [[TRC10 Tokens]] | Issue, transfer, and query native TRC10 tokens |
| [[TRC20 Tokens]] | Transfer, approve, and query TRC20 token balances |
| [[Smart Contracts]] | Deploy contracts, trigger methods, and parse events |
| [[ABI Encoding]] | Format parameters for contract calls (arrays, addresses, bytes) |
| [[Key Management]] | HD wallets, mnemonic recovery, keystore, and signing |
| [[Staking and Delegation]] | Stake 2.0: freeze, delegate, and manage resources |
| [[Super Representatives]] | SR voting, brokerage, and governance proposals |
| [[Exchanges]] | Bancor DEX: create pairs, trade, and manage liquidity |
| [[Network and Blocks]] | Block/transaction queries, broadcasting, and node info |
| [[CLI Reference]] | All `tronctl` commands, flags, and examples |

## Module

```
go get github.com/fbsobreira/gotron-sdk@latest
```

> **Note:** v2.x versions are retracted. Use v0.x (latest: v0.24.2) or the `latest` tag.

## Links

- [GitHub Repository](https://github.com/fbsobreira/gotron-sdk)
- [Go Package Documentation](https://pkg.go.dev/github.com/fbsobreira/gotron-sdk)
- [TRON Developer Hub](https://developers.tron.network/)
