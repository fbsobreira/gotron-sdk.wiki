# Installation

## Go SDK

Add the SDK to your Go project:

```bash
go get github.com/fbsobreira/gotron-sdk@latest
```

Import the client package:

```go
import "github.com/fbsobreira/gotron-sdk/pkg/client"
```

**Requirements:** Go 1.24+

## CLI Tool (`tronctl`)

### From Source

```bash
git clone https://github.com/fbsobreira/gotron-sdk.git
cd gotron-sdk
make
```

The binary is built to `./bin/tronctl`. To install to `~/.local/bin`:

```bash
make install
```

### Using `go build`

```bash
go build -o tronctl ./cmd/main.go
```

### Cross-Compile for Windows

```bash
make build-windows
```

This produces `tronctl.exe`.

### Debug Build

```bash
make debug
```

Builds with debug symbols and disables optimizations.

## Configuration

### Config File

Create `~/.config/tronctl/config.default`:

```yaml
node: grpc.trongrid.io:50051
apiKey: your-trongrid-api-key
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `GOTRON_SDK_DEBUG` | Set to `true` for debug output |

### Shell Completion (Bash)

Generate shell completions:

```bash
tronctl completion > /etc/bash_completion.d/tronctl
```

## Verifying Installation

```bash
tronctl version
```

## Next Steps

- [[Getting Started]] - Connect to a node and make your first query
- [[CLI Reference]] - Full command reference
