# Key Management

The SDK provides multiple ways to manage private keys: raw private keys, encrypted keystore files, and HD wallets with mnemonic recovery.

## Private Keys

### Generate a New Key

```go
import "github.com/fbsobreira/gotron-sdk/pkg/keys"

privKey, err := keys.GenerateKey()
if err != nil {
    log.Fatal(err)
}

// Get the TRON address
addr := address.BTCECPrivkeyToAddress(privKey)
fmt.Printf("Address: %s\n", addr.String()) // Base58 TRON address
```

### Import from Hex

```go
privKey, err := keys.GetPrivateKeyFromHex("your-64-char-hex-private-key")
if err != nil {
    log.Fatal(err)
}
```

### Import from Bytes

```go
privKey, err := keys.GetPrivateKeyFromBytes(keyBytes)
```

### Export Key Details

```go
dump := keys.EncodeHex(privKey, privKey.PubKey())
fmt.Printf("Private Key: %s\n", dump.PrivateKey)
fmt.Printf("Public Key: %s\n", dump.PublicKey)
fmt.Printf("Compressed: %s\n", dump.PublicKeyCompressed)
```

## HD Wallets (BIP39/BIP44)

TRON uses BIP44 coin type **195**. The derivation path is `m/44'/195'/0'/0/{index}`.

### Generate from Mnemonic

```go
import "github.com/fbsobreira/gotron-sdk/pkg/keys"

mnemonic := "your twelve word mnemonic phrase goes here replace with actual words"
passphrase := "" // optional BIP39 passphrase

// Derive key at index 0
privKey, pubKey := keys.FromMnemonicSeedAndPassphrase(mnemonic, passphrase, 0)

addr := address.BTCECPubkeyToAddress(pubKey)
fmt.Printf("Address[0]: %s\n", addr.String())

// Derive key at index 1
privKey1, pubKey1 := keys.FromMnemonicSeedAndPassphrase(mnemonic, passphrase, 1)
addr1 := address.BTCECPubkeyToAddress(pubKey1)
fmt.Printf("Address[1]: %s\n", addr1.String())
```

### BIP44 Parameters

```go
import "github.com/fbsobreira/gotron-sdk/pkg/keys/hd"

// Standard TRON path
params := hd.NewFundraiserParams(0, 195, 0)
fmt.Println(params.String()) // 44'/195'/0'/0/0

// Custom path
params, err := hd.NewParamsFromPath("44'/195'/0'/0/5")
```

### Derive Keys Manually

```go
import "github.com/fbsobreira/gotron-sdk/pkg/keys/hd"

// Generate master key from seed
secret, chainCode := hd.ComputeMastersFromSeed(seed, []byte("Bitcoin seed"))

// Derive at a specific path
derivedKey, err := hd.DerivePrivateKeyForPath(
    elliptic.P256(), // or secp256k1 curve
    secret,
    chainCode,
    "44'/195'/0'/0/0",
)
```

## Keystore (Encrypted Storage)

The keystore provides encrypted storage for private keys, compatible with Ethereum keystore v3 format.

### Create a Keystore

```go
import "github.com/fbsobreira/gotron-sdk/pkg/keystore"

// StandardScryptN and StandardScryptP for production
ksStandard := keystore.NewKeyStore("/path/to/keystore", keystore.StandardScryptN, keystore.StandardScryptP)

// LightScryptN and LightScryptP for testing (faster but less secure)
ksLight := keystore.NewKeyStore("/path/to/keystore", keystore.LightScryptN, keystore.LightScryptP)
```

### Create an Account

```go
account, err := ks.NewAccount("my-passphrase")
if err != nil {
    log.Fatal(err)
}
fmt.Printf("Address: %s\n", account.Address.String())
```

### List Accounts

```go
accounts := ks.Accounts()
for _, acc := range accounts {
    fmt.Printf("Address: %s\n", acc.Address.String())
}
```

### Unlock and Lock

```go
// Unlock indefinitely
err := ks.Unlock(account, "my-passphrase")

// Unlock for a duration
err := ks.TimedUnlock(account, "my-passphrase", 5*time.Minute)

// Lock
err := ks.Lock(account.Address)
```

### Sign a Transaction

```go
// With unlocked account
signedTx, err := ks.SignTx(account, tx)

// With passphrase (no need to unlock first)
signedTx, err := ks.SignTxWithPassphrase(account, "my-passphrase", tx)
```

### Import and Export

```go
// Import from JSON keystore file
account, err := ks.Import(keystoreJSON, "old-passphrase", "new-passphrase")

// Import from ECDSA private key
account, err := ks.ImportECDSA(ecdsaPrivKey, "passphrase")

// Export to JSON
keystoreJSON, err := ks.Export(account, "passphrase", "export-passphrase")

// Update passphrase
err := ks.Update(account, "old-passphrase", "new-passphrase")

// Delete account
err := ks.Delete(account, "passphrase")
```

## Transaction Signing

### Direct Signing (without keystore)

```go
import "github.com/fbsobreira/gotron-sdk/pkg/client/transaction"

// With btcec private key
signedTx, err := transaction.SignTransaction(tx, btcecPrivKey)

// With ECDSA private key
signedTx, err := transaction.SignTransactionECDSA(tx, ecdsaPrivKey)
```

### With Transaction Controller

```go
ctrl := transaction.NewController(
    conn,        // gRPC client
    ks,          // keystore
    &account,    // signer account
    tx,          // transaction to sign
)

err := ctrl.ExecuteTransaction()
if err != nil {
    log.Fatal(err)
}
```

## Message Signing

```go
import "github.com/fbsobreira/gotron-sdk/pkg/keystore"

// Sign a message (TRON format)
// Hash: keccak256("\x19TRON Signed Message:\n" + len(message) + message)
hash := keystore.TextHash([]byte("Hello, TRON!"))

// Sign with the keystore
signature, err := ks.SignHash(account, hash)
```

## Address Utilities

```go
import "github.com/fbsobreira/gotron-sdk/pkg/address"

// Convert Base58 to Address
addr, err := address.Base58ToAddress("TJRabPrwbZy45sbavfcjinPJC18kjpRTv8")

// Convert hex to Address
addr := address.HexToAddress("41...")

// Check if valid
fmt.Println(addr.IsValid())

// Get different formats
fmt.Println(addr.String())  // Base58
fmt.Println(addr.Hex())     // Hex with 41 prefix

// From public key
addr := address.PubkeyToAddress(ecdsaPubKey)
```

## CLI Key Management

```bash
# List accounts
tronctl keys list

# Show keystore location
tronctl keys location

# Create new account
tronctl keys add myaccount

# Import from private key
tronctl keys import-private-key PRIVATE_KEY_HEX myaccount

# Import from keystore file
tronctl keys import-ks /path/to/keystore.json myaccount

# Recover from mnemonic
tronctl keys recover-from-mnemonic myaccount

# Export private key
tronctl keys export-private-key TAddress...

# Export keystore file
tronctl keys export-ks TAddress... /output/directory

# Generate a random private key (for reference, not stored)
tronctl keys random-pk

# Remove account
tronctl keys remove myaccount
```

## Next Steps

- [[Getting Started]] - Use keys to sign and send transactions
- [[Smart Contracts]] - Sign and execute contract calls
