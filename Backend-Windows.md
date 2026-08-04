# Backend setup — Windows

Run the backend as a normal user account, not as Administrator.

## 1. Clone and build

Open a PowerShell terminal and run:

```powershell
git clone https://github.com/Jonwh25/lorebridge.git <LOREBRIDGE_DIR>
cd <LOREBRIDGE_DIR>
npm install
npm run validate
npm run build --workspace=@lorebridge/backend
New-Item -ItemType Directory -Force <DATA_DIR>
```

**Example** using `C:\lorebridge` and `C:\lorebridge-data`:

```powershell
git clone https://github.com/Jonwh25/lorebridge.git C:\lorebridge
cd C:\lorebridge
npm install
npm run validate
npm run build --workspace=@lorebridge/backend
New-Item -ItemType Directory -Force C:\lorebridge-data
```

## 2. Start the backend

Choose one of the following options.

### Option A — PM2 (recommended)

PM2 is a cross-platform process manager available on Windows.

Install PM2 globally:

```powershell
npm install -g pm2
npm install -g pm2-windows-startup
```

Create a PM2 configuration file at `<LOREBRIDGE_DIR>\lorebridge-backend.config.cjs`:

```javascript
module.exports = {
  apps: [
    {
      name: "lorebridge-backend",
      script: "<LOREBRIDGE_DIR>\\packages\\backend\\dist\\server.js",
      cwd: "<LOREBRIDGE_DIR>",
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

        // AI provider — uncomment one block:
        //
        // Anthropic (highest priority):
        // ANTHROPIC_API_KEY: "sk-ant-...",
        //
        // OpenAI or OpenAI-compatible endpoint:
        // OPENAI_API_KEY: "sk-...",
        // OPENAI_BASE_URL: "http://localhost:1234/v1",
        // OPENAI_MODEL: "gpt-4o",
        //
        // Ollama (local, no key required):
        // OLLAMA_BASE_URL: "http://localhost:11434",
        // OLLAMA_MODEL: "llama3.2",
      }
    }
  ]
};
```

Start and configure auto-start on login:

```powershell
pm2 start <LOREBRIDGE_DIR>\lorebridge-backend.config.cjs
pm2 save
pm2-startup install
```

### Option B — Task Scheduler

Use Windows Task Scheduler to run the backend at startup without a third-party
process manager.

1. Open **Task Scheduler** and select **Create Task**.
2. **General tab**: give it a name such as `LoreBridge Backend`. Select
   **Run whether user is logged on or not** and check
   **Run with highest privileges** only if required by your environment.
3. **Triggers tab**: add a trigger set to **At startup**.
4. **Actions tab**: add an action with:
   - **Program**: full path to `node.exe` (e.g. `C:\Program Files\nodejs\node.exe`)
   - **Arguments**: `<LOREBRIDGE_DIR>\packages\backend\dist\server.js`
   - **Start in**: `<LOREBRIDGE_DIR>`
5. **Settings tab**: check **Restart the task if it fails**.
6. Set environment variables by wrapping the action in a small launcher script
   (`.cmd` or `.ps1`) that sets the variables before calling `node`.

Example launcher `lorebridge-start.cmd`:

```bat
@echo off
set NODE_ENV=production
set LOREBRIDGE_HOST=127.0.0.1
set LOREBRIDGE_PORT=3210
set LOREBRIDGE_PAIRING_ENABLED=true
set LOREBRIDGE_PAIRING_TTL_SECONDS=300
set LOREBRIDGE_DATA_DIR=<DATA_DIR>

rem AI provider — uncomment one block:
rem
rem Anthropic:
rem set ANTHROPIC_API_KEY=sk-ant-...
rem
rem OpenAI or compatible endpoint:
rem set OPENAI_API_KEY=sk-...
rem set OPENAI_BASE_URL=http://localhost:1234/v1
rem set OPENAI_MODEL=gpt-4o
rem
rem Ollama:
rem set OLLAMA_BASE_URL=http://localhost:11434
rem set OLLAMA_MODEL=llama3.2

node "<LOREBRIDGE_DIR>\packages\backend\dist\server.js"
```

Point the Task Scheduler action at this script instead of `node.exe` directly.

## 3. Verify

```powershell
Invoke-RestMethod http://127.0.0.1:3210/health
```

Expected response:

```
status          : ok
service         : lorebridge-backend
version         : 0.11.0
pairingEnabled  : True
```

## Next step

Configure a reverse proxy to publish the backend over HTTPS:
[IIS](Reverse-Proxy-IIS) · [Caddy](Reverse-Proxy-Caddy) · [Nginx](Reverse-Proxy-Nginx)

See [Environment variables](Environment-Variables) for all configuration options
and [Provider setup](Provider-Setup) for AI provider configuration details.
