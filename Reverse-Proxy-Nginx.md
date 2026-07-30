# Reverse proxy — Nginx

## Requirements

The reverse proxy must:

- Terminate TLS and forward requests over HTTP to `127.0.0.1:3210`
- Strip the `/lorebridge-api` path prefix before proxying
- Forward the `Authorization` header without modification
- Proxy WebSocket connections (used by the Foundry module adapter)
- Pass `X-Forwarded-For` and related headers

## Installation

Follow the [official Nginx installation guide](https://nginx.org/en/docs/install.html)
for your platform. For TLS certificates, use
[Certbot](https://certbot.eff.org/) or another ACME client.

## Configuration

Add a location block for LoreBridge **before** any existing Foundry location
block in your server configuration. The example below assumes a single server
block for your domain with an existing Foundry proxy.

```nginx
server {
    listen 443 ssl;
    server_name <YOUR_DOMAIN>;

    # TLS configuration (managed by Certbot or your certificate provider)
    ssl_certificate     /etc/letsencrypt/live/<YOUR_DOMAIN>/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/<YOUR_DOMAIN>/privkey.pem;

    # LoreBridge — must appear before the Foundry catch-all
    location /lorebridge-api/ {
        proxy_pass         http://127.0.0.1:3210/;
        proxy_http_version 1.1;

        # WebSocket support
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection "upgrade";

        # Forwarded headers
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Pass auth header through
        proxy_set_header Authorization $http_authorization;
        proxy_pass_header  Authorization;

        proxy_read_timeout 60s;
    }

    # Existing Foundry handler
    location / {
        proxy_pass http://127.0.0.1:30000;
        # ... your existing Foundry proxy settings
    }
}
```

Replace `<YOUR_DOMAIN>` with your public domain name and adjust the certificate
paths for your setup.

## Apply and verify

```bash
sudo nginx -t
sudo systemctl reload nginx
curl -s https://<YOUR_DOMAIN>/lorebridge-api/health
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
