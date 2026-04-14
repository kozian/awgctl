# awgctl

CLI for managing AmneziaWG server peers running inside a Docker container (as deployed by AmneziaVPN client).

Runs on the **host machine**, communicates with the container via `docker exec` / `docker cp`. Fully compatible with the AmneziaVPN desktop client: updates both the AWG config and `clientsTable` JSON so peers are visible in the AmneziaVPN UI and vice-versa.

## Prerequisites

- Python 3.10+
- Docker
- AmneziaWG container running (deployed via AmneziaVPN)

## Installation

```bash
curl -o /usr/local/bin/awgctl https://raw.githubusercontent.com/kozian/awgctl/main/awgctl
chmod +x /usr/local/bin/awgctl
```

Or clone and symlink:

```bash
git clone https://github.com/kozian/awgctl.git
ln -s "$(pwd)/awgctl/awgctl" /usr/local/bin/awgctl
```

No external Python dependencies required (stdlib only).

## Usage

### Peer management

```bash
# Create a new peer (config printed to stdout, save it!)
awgctl peer add alice > alice.conf

# List all peers with live status (handshake, traffic)
awgctl peer list

# Remove a peer (by name or public key)
awgctl peer remove alice

# Rename a peer (oldname can be a name or a public key)
awgctl peer rename alice alice-phone
```

### Data retrieval

```bash
# Show awg/wg interface status
awgctl show

# Print server config
awgctl awg.conf

# Print clientsTable JSON
awgctl clientTable
```

### Important: client config is one-shot

The client private key exists only at creation time. The server stores only the public key. If you lose the config, remove the peer and add it again:

```bash
awgctl peer remove alice
awgctl peer add alice > alice.conf
```

## Environment variables

| Variable | Description | Default |
|---|---|---|
| `AWGCTL_ENDPOINT` | `host:port` for client configs | auto: `ip route get 8.8.8.8` src + `ListenPort` |
| `AWGCTL_DNS` | DNS for clients | `1.1.1.1, 1.0.0.1` |
| `AWGCTL_ALLOWED_IPS` | AllowedIPs in client config | `0.0.0.0/0, ::/0` |
| `AWGCTL_KEEPALIVE` | PersistentKeepalive (seconds) | `25` |
| `AWGCTL_CONFIG_PATH` | AWG config path inside container | `/opt/amnezia/awg/awg0.conf` |
| `AWGCTL_CLIENTS_TABLE_PATH` | clientsTable path inside container | next to config file |

Set them in `.bashrc`, `.env`, or a systemd unit:

```bash
export AWGCTL_ENDPOINT="203.0.113.1:51820"
export AWGCTL_DNS="8.8.8.8, 8.8.4.4"
```

For AmneziaWG versions 1.0–1.5 use `/opt/amnezia/awg/wg0.conf` instead of `awg0.conf`.

```bash
export AWGCTL_CONFIG_PATH='/opt/amnezia/awg/wg0.conf'
```


## AmneziaVPN compatibility

This tool maintains full compatibility with the AmneziaVPN desktop client:

- Both the AWG config file and `clientsTable` are updated on every add/remove/rename
- `clientId` in `clientsTable` is the peer's public key (base64), matching AmneziaVPN's convention
- `awg syncconf` is used to apply changes without container restart
- Obfuscation parameters (`Jc`, `S1`, `H1`, etc.) are passed through as-is
