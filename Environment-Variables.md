# Environment variables

All LoreBridge backend configuration is provided through environment variables.

| Variable | Default | Description |
| --- | --- | --- |
| `LOREBRIDGE_HOST` | `127.0.0.1` | Address the backend listens on. Keep this set to `127.0.0.1` (loopback) in production and let the reverse proxy handle public traffic. |
| `LOREBRIDGE_PORT` | `3210` | Port the backend listens on. |
| `LOREBRIDGE_PAIRING_ENABLED` | `false` | Set to `true` to allow new clients to pair. Pairing codes are one-time values that expire after the TTL. |
| `LOREBRIDGE_PAIRING_TTL_SECONDS` | `300` | How long a pairing code remains valid (in seconds). Five minutes is the default. |
| `LOREBRIDGE_DATA_DIR` | `.lorebridge` | Directory where the backend stores its persistent identity file. |

## Data directory

The data directory contains the backend's identity file, which holds the secret
used to sign and verify pairing tokens. Keep this directory:

- **Private**: readable only by the user that runs the backend
- **Backed up**: losing it invalidates all existing tokens and requires every
  client to pair again
- **Outside source control**: never commit it to the repository

See [Backup and recovery](Backup) for guidance on protecting this directory.
