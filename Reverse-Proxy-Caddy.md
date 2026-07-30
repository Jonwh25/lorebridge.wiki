# Reverse proxy — Caddy

Caddy automatically obtains and renews TLS certificates. It is the simplest
reverse proxy option for most LoreBridge deployments.

## Requirements

The reverse proxy must:

- Terminate TLS and forward requests over HTTP to `127.0.0.1:3210`
- Strip the `/lorebridge-api` path prefix before proxying
- Forward the `Authorization` header without modification
- Proxy WebSocket connections (used by the Foundry module adapter)
- Pass `X-Forwarded-For` and related headers

## Installation

Follow the [official Caddy installation guide](https://caddyserver.com/docs/install)
for your platform.

## Configuration

Edit your Caddyfile (typically `/etc/caddy/Caddyfile` on Linux or
`C:\caddy\Caddyfile` on Windows) and add the LoreBridge handler **before** any
catch-all handler for Foundry.

```caddy
<YOUR_DOMAIN> {
    @lorebridge path /lorebridge-api /lorebridge-api/*
    handle @lorebridge {
        uri strip_prefix /lorebridge-api
        reverse_proxy 127.0.0.1:3210
    }

    # Keep your existing Foundry handler below.
    handle {
        reverse_proxy 127.0.0.1:30000
    }
}
```

Replace `<YOUR_DOMAIN>` with your public domain name.

## Apply and verify

**Linux:**

```bash
sudo caddy fmt --overwrite /etc/caddy/Caddyfile
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
curl -s https://<YOUR_DOMAIN>/lorebridge-api/health
```

**Windows:**

```powershell
caddy fmt --overwrite C:\caddy\Caddyfile
caddy validate --config C:\caddy\Caddyfile
# Restart the Caddy service or process
Invoke-RestMethod https://<YOUR_DOMAIN>/lorebridge-api/health
```

Expected response:

```json
{
  "status": "ok",
  "service": "lorebridge-backend",
  "version": "0.2.0",
  "pairingEnabled": true
}
```

Do not open port 3210 directly to the internet. All external traffic must go
through the reverse proxy.

## Next step

[Pair the Foundry module](Foundry-Pairing)
