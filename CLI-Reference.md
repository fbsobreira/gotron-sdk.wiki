# CLI Reference

`tronctl` is the command-line tool for interacting with the TRON blockchain.

## Global Flags

| Flag | Description | Default |
|------|-------------|---------|
| `--node` | gRPC node address | `grpc.trongrid.io:50051` |
| `--signer` | Account name to sign transactions | |
| `--verbose` | Enable verbose output | `false` |
| `--no-wait` | Don't wait for confirmation | `false` |
| `--ledger` | Use Ledger hardware wallet | `false` |
| `--ks-dir` | Custom keystore directory | |
| `--withTLS` | Use TLS for gRPC connection | `false` |
| `--apiKey` | TronGrid API key | |
| `--no-pretty` | Raw output (no formatting) | `false` |
| `--passphrase` | Prompt for passphrase | `false` |
| `--passphrase-file` | Read passphrase from file | |
| `--file` | Path to file when command supports it | |

`--dry-run` and `--timeout` exist on the root command, but are not parsed under subcommands in the current CLI.

## Account Commands

### Balance

```bash
tronctl account balance <ACCOUNT_NAME>
```

Shows TRX balance and account details.

### Send TRX

```bash
tronctl account send <TO_ADDRESS> <AMOUNT> --signer <ACCOUNT>
```

Transfer TRX to another address. Amount is in TRX.

### Activate Account

```bash
tronctl account activate <ADDRESS> --signer <ACCOUNT>
```

Activate a new account on the network.

### Account Info

```bash
tronctl account info <ACCOUNT_NAME>
```

Display detailed account information including resources, frozen balances, and permissions.

### Freeze

```bash
tronctl account freeze <AMOUNT> --type <0|1> --signer <ACCOUNT>
```

Freeze TRX to obtain resources (`0=Bandwidth`, `1=Energy`). Optional: `--delegate <ADDRESS>`.

### Vote

```bash
tronctl account vote --wv <WITNESS_ADDRESS:VOTES> --signer <ACCOUNT>
```

Vote for Super Representatives.

### Withdraw Rewards

```bash
tronctl account withdraw --signer <ACCOUNT>
```

Withdraw accumulated voting rewards.

### Permissions

```bash
tronctl account permission --allow O:2:TAddr1-1+TAddr2-1 --signer <ACCOUNT>
```

Manage account permissions (multi-signature). You can repeat `--allow` for Owner/Witness/Active rules.

### Sign Message

```bash
tronctl account sign <MESSAGE> --signer <ACCOUNT>
```

### Verify Signature

```bash
tronctl account verify <MESSAGE> <SIGNATURE_HEX>
```

### Get Address

```bash
tronctl account address [ACCOUNT_NAME]
```

## Key Management Commands

### List Keys

```bash
tronctl keys list
```

List all accounts in the keystore.

### Keystore Location

```bash
tronctl keys location
```

Show the keystore directory path.

### Add Account

```bash
tronctl keys add <ACCOUNT_NAME>
```

Generate a new account and save to keystore.

### Remove Account

```bash
tronctl keys remove <ACCOUNT_NAME>
```

Remove an account from the keystore.

### Generate Mnemonic

```bash
tronctl keys mnemonic
```

Generate a new BIP39 mnemonic phrase.

### Recover from Mnemonic

```bash
tronctl keys recover-from-mnemonic [ACCOUNT_NAME]
```

Recover an account from a mnemonic phrase.

### Import Keystore File

```bash
tronctl keys import-ks <KEYSTORE_FILE> [ACCOUNT_NAME]
```

Import from an Ethereum-compatible keystore JSON file.

### Import Private Key

```bash
tronctl keys import-private-key <HEX_PRIVATE_KEY> [ACCOUNT_NAME]
```

Import from a hex-encoded private key.

### Export Private Key

```bash
tronctl keys export-private-key <ADDRESS>
```

Export the private key for an account.

### Export Keystore

```bash
tronctl keys export-ks <ADDRESS> <OUTPUT_DIR>
```

Export account as a keystore JSON file.

### Random Private Key

```bash
tronctl keys random-pk
```

Generate and display a random private key (not stored).

### Address from Private Key

```bash
tronctl keys address-pk
```

## Blockchain Commands

### Node Info

```bash
tronctl bc node
```

List connected network nodes.

### Maintenance Time

```bash
tronctl bc mt
```

Show next maintenance time.

### Transaction Info

```bash
tronctl bc tx <TX_HASH>
```

Get transaction details by hash.

## TRC10 Token Commands

### Issue Token

```bash
tronctl trc10 issue <NAME> <DESCRIPTION> <SYMBOL> <URL> <TOTAL_SUPPLY> <RATIO> \
  --signer <ACCOUNT>
```

Issue a new TRC10 token.

### Send Token

```bash
tronctl trc10 send <TO_ADDRESS> <AMOUNT> <TOKEN_ID|TOKEN_NAME> --signer <ACCOUNT>
```

Transfer TRC10 tokens.

### Participate in ICO

```bash
tronctl trc10 ico <TOKEN_ID|TOKEN_NAME> <AMOUNT> --signer <ACCOUNT>
```

Participate in a TRC10 token ICO.

### List Tokens

```bash
tronctl trc10 list
```

List all TRC10 tokens.

### Token Info

```bash
tronctl trc10 info <TOKEN_ID|ISSUER_ADDRESS|TOKEN_NAME>
```

Get information about a specific TRC10 token.

## TRC20 Token Commands

### Send Token

```bash
tronctl trc20 send <TO_ADDRESS> <AMOUNT> <CONTRACT_ADDRESS> --signer <ACCOUNT>
```

Transfer TRC20 tokens.

### Check Balance

```bash
tronctl trc20 balance <ADDRESS> <CONTRACT_ADDRESS>
```

Check TRC20 token balance.

## Smart Contract Commands

### Deploy Contract

```bash
tronctl contract deploy <CONTRACT_NAME> --signer <ACCOUNT>
```

Deploy a smart contract.

### Constant Call (read-only)

```bash
tronctl contract constant <CONTRACT_ADDRESS> <METHOD> [PARAMETER_JSON_ARRAY] --signer <ACCOUNT>
```

Call a view/pure function. In the current CLI, `--signer` is still required.

Example:
```bash
tronctl contract constant TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t \
  "balanceOf(address)" \
  '[{"address":"TJRabPrwbZy45sbavfcjinPJC18kjpRTv8"}]' \
  --signer myaccount
```

### Trigger Contract (state change)

```bash
tronctl contract trigger <CONTRACT_ADDRESS> <METHOD> [PARAMETER_JSON_ARRAY] \
  --signer <ACCOUNT>
```

Execute a state-changing contract function.

## Exchange (Bancor DEX) Commands

### Create Exchange

```bash
tronctl exchange create <TOKEN1> <AMOUNT1> <TOKEN2> <AMOUNT2> --signer <ACCOUNT>
```

### Inject Liquidity

```bash
tronctl exchange inject <EXCHANGE_ID> <TOKEN_ID> <AMOUNT> --signer <ACCOUNT>
```

### Withdraw Liquidity

```bash
tronctl exchange withdraw <EXCHANGE_ID> <TOKEN_ID> <AMOUNT> --signer <ACCOUNT>
```

### List Exchanges

```bash
tronctl exchange list
```

### Trade

```bash
tronctl exchange trade <EXCHANGE_ID> <TOKEN_ID> <AMOUNT> --signer <ACCOUNT>
```

## Super Representative Commands

### List Witnesses

```bash
tronctl sr list
```

List all Super Representatives.

### Create Witness

```bash
tronctl sr create <URL> --signer <ACCOUNT>
```

Apply to become a Super Representative.

### Update Brokerage

```bash
tronctl sr brokerage <COMMISSION_PERCENT> --signer <ACCOUNT>
```

Set the reward distribution ratio.

## Proposal Commands

### List Proposals

```bash
tronctl proposal list
```

### Create Proposal

```bash
tronctl proposal create --params <ID:VALUE> --signer <ACCOUNT>
```

### Approve Proposal

```bash
tronctl proposal approve <PROPOSAL_ID> <true|false> --signer <ACCOUNT>
```

### Withdraw Proposal

```bash
tronctl proposal withdraw <PROPOSAL_ID> --signer <ACCOUNT>
```

## Configuration Commands

### Set Config

```bash
tronctl config set <PARAM> <VALUE>
```

### Get Config

```bash
tronctl config get <PARAM>
```

## Utility Commands

### Node Metadata

```bash
tronctl utility metadata
```

### Node Metrics

```bash
tronctl utility metrics
```

### Address Conversion

```bash
# Base58 to hex address
tronctl utility base58-to-addr <BASE58_ADDRESS>

# Hex to Base58 address
tronctl utility addr-to-base58 <HEX_ADDRESS>
```

## Debug Mode

Enable debug output with the environment variable:

```bash
GOTRON_SDK_DEBUG=true tronctl account balance myaccount
```

## Examples

### Full Transaction Flow

```bash
# 1. Create an account
tronctl keys add myaccount

# 2. Check balance
tronctl account balance myaccount

# 3. Send TRX
tronctl account send TReceiverAddress 10.5 --signer myaccount

# 4. Check TRC20 balance
tronctl trc20 balance TMyAddress TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t

# 5. Send TRC20 tokens
tronctl trc20 send TReceiverAddress 100 TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t \
  --signer myaccount
```

### Using a Custom Node

```bash
tronctl --node 127.0.0.1:50051 account balance myaccount
```

### Using TronGrid with API Key

```bash
tronctl --apiKey YOUR_API_KEY account balance myaccount
```

## Next Steps

- [[Installation]] - Install `tronctl`
- [[Getting Started]] - SDK usage in Go
