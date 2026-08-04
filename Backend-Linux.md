# Backend setup — Linux

Run the backend as the same user account that runs Foundry, not as root.

## 1. Clone and build

```bash
git clone https://github.com/Jonwh25/lorebridge.git <LOREBRIDGE_DIR>
cd <LOREBRIDGE_DIR>
npm install
npm run validate
npm run build --workspace=@lorebridge/backend
mkdir -p <DATA_DIR>
```

**Example** using `/opt/lorebridge` and `/opt/lorebridge-data`:

```bash
git clone https://github.com/Jonwh25/lorebridge.git /opt/lorebridge
cd /opt/lorebridge
npm install
npm run validate
npm run build --workspace=@lorebridge/backend
mkdir -p /opt/lorebridge-data
```

## 2. Start the backend

Choose either PM2 or systemd. Both keep the backend running across reboots.

### Option A — PM2

Install PM2 globally if it is not already installed:

```bash
npm install -g pm2
```

Find the absolute path to Node:

```bash
command -v node
```

Create a PM2 configuration file at a path you own, for example
`/home/<YOUR_USER>/lorebridge-backend.config.cjs`:

```javascript
module.exports = {
  apps: [
    {
      name: "lorebridge-backend",
      script: "<LOREBRIDGE_DIR>/packages/backend/dist/server.js",
      cwd: "<LOREBRIDGE_DIR>",
      interpreter: "/absolute/path/to/node",
      autorestart: true,
      watch: false,
      time: true,
      env: {
        NODE_ENV: "production",
        LOREBRIDGE_HOST: "127.0.0.1",
        LOREBRIDGE_PORT: "3210",
        LOREBRIDGE_PAIRING_ENABLED: "true",
        LOREBRIDGE_PAIRING_TTL_SECONDS: "300",
        LOREBRIDGE_DATA_DIR: "<DATA_DIR>",

        // --- AI provider (uncomment one block) ---
        //
        // Anthropic (highest priority):
        // ANTHROPIC_API_KEY: "sk-ant-...",
        //
        // OpenAI or OpenAI-compatible endpoint:
        // OPENAI_API_KEY: "sk-...",
        // OPENAI_BASE_URL: "http://localhost:1234/v1",  // optional; omit for api.openai.com
        // OPENAI_MODEL: "gpt-4o",                       // optional; default: gpt-4o-mini
        //
        // Ollama (local, no key required):
        // OLLAMA_BASE_URL: "http://localhost:11434",
        // OLLAMA_MODEL: "llama3.2",                     // optional; default: llama3.2
      }
    }
  ]
};
```

Start and save the process list:

```bash
pm2 start /home/<YOUR_USER>/lorebridge-backend.config.cjs
pm2 save
```

Configure PM2 to restore the process list on reboot:

```bash
pm2 startup
```

Follow the command PM2 prints. Run it as the user who will own the process
list, not as root.

### Option B — systemd

Create a systemd unit file at `/etc/systemd/system/lorebridge-backend.service`:

```ini
[Unit]
Description=LoreBridge backend
After=network.target

[Service]
Type=simple
User=<YOUR_USER>
WorkingDirectory=<LOREBRIDGE_DIR>
ExecStart=/absolute/path/to/node <LOREBRIDGE_DIR>/packages/backend/dist/server.js
Restart=on-failure
RestartSec=5
Environment=NODE_ENV=production
Environment=LOREBRIDGE_HOST=127.0.0.1
Environment=LOREBRIDGE_PORT=3210
Environment=LOREBRIDGE_PAIRING_ENABLED=true
Environment=LOREBRIDGE_PAIRING_TTL_SECONDS=300
Environment=LOREBRIDGE_DATA_DIR=<DATA_DIR>

# AI provider — uncomment one block:
#
# Anthropic (highest priority):
# Environment=ANTHROPIC_API_KEY=sk-ant-...
#
# OpenAI or OpenAI-compatible endpoint:
# Environment=OPENAI_API_KEY=sk-...
# Environment=OPENAI_BASE_URL=http://localhost:1234/v1
# Environment=OPENAI_MODEL=gpt-4o
#
# Ollama (local, no key required):
# Environment=OLLAMA_BASE_URL=http://localhost:11434
# Environment=OLLAMA_MODEL=llama3.2

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable lorebridge-backend
sudo systemctl start lorebridge-backend
```

## 3. Verify

```bash
curl -s http://127.0.0.1:3210/health
```

Expected response:

```json
{
  "status": "ok",
  "service": "lorebridge-backend",
  "version": "0.11.0",
  "pairingEnabled": true
}
```

## Next step

Configure a reverse proxy to publish the backend over HTTPS:
[Caddy](Reverse-Proxy-Caddy) · [Nginx](Reverse-Proxy-Nginx)

See [Environment variables](Environment-Variables) for all configuration options
and [Provider setup](Provider-Setup) for AI provider configuration details.
