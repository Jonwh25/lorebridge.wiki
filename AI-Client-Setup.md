# Connecting an AI client

Each AI client needs its own dedicated pairing token. Do not copy the token
used by the Foundry browser.

## 1. Generate a token

Run the following commands on the backend host, replacing the `clientName` with
the name of the client you are pairing:

**Linux:**

```bash
PAIRING_CODE=$(
  curl -s -X POST http://127.0.0.1:3210/v1/pairing/start |
  node -pe 'JSON.parse(require("fs").readFileSync(0, "utf8")).code'
)

PAIRING_RESULT=$(
  curl -s -X POST http://127.0.0.1:3210/v1/pairing/complete \
    -H 'Content-Type: application/json' \
    -d "{\"code\":\"${PAIRING_CODE}\",\"clientName\":\"Claude Desktop\"}"
)

printf '%s' "$PAIRING_RESULT" |
  node -pe 'JSON.parse(require("fs").readFileSync(0, "utf8")).token'
```

**Windows (PowerShell):**

```powershell
$code = (Invoke-RestMethod -Method Post http://127.0.0.1:3210/v1/pairing/start).code
$result = Invoke-RestMethod -Method Post http://127.0.0.1:3210/v1/pairing/complete `
  -ContentType 'application/json' `
  -Body (ConvertTo-Json @{ code = $code; clientName = "Claude Desktop" })
$result.token
```

Copy the token immediately. Pairing codes are one-time values that expire after
the configured TTL (five minutes by default).

> [!WARNING]
> Treat the token like a password. Do not paste it into chat, screenshots,
> issue reports, shell history, or repository files.

---

## Configure Claude Desktop

Claude Desktop supports MCP servers configured as local processes. LoreBridge
includes a proxy script (`scripts/mcp-proxy.mjs`) that bridges Claude Desktop's
stdio transport to the LoreBridge HTTP endpoint.

Edit `%APPDATA%\Claude\claude_desktop_config.json` on Windows (create the file
if it does not exist) and add the `lorebridge` entry inside `mcpServers`:

```json
{
  "mcpServers": {
    "lorebridge": {
      "command": "node",
      "args": ["C:\\path\\to\\lorebridge\\scripts\\mcp-proxy.mjs"],
      "env": {
        "LOREBRIDGE_URL": "https://<YOUR_DOMAIN>/lorebridge-api/mcp",
        "LOREBRIDGE_TOKEN": "PASTE_TOKEN_HERE"
      }
    }
  }
}
```

Replace `C:\\path\\to\\lorebridge` with the absolute path to your local clone
of the repository. The proxy script requires Node.js 18 or newer.

Fully quit and restart Claude Desktop after saving.

---

## Configure Codex

Store the token as a user environment variable:

**Windows (PowerShell):**

```powershell
[Environment]::SetEnvironmentVariable(
  "LOREBRIDGE_CODEX_TOKEN",
  "PASTE_TOKEN_HERE",
  "User"
)
```

**Linux/macOS:**

Add to your shell profile (e.g. `~/.bashrc` or `~/.zshrc`):

```bash
export LOREBRIDGE_CODEX_TOKEN="PASTE_TOKEN_HERE"
```

Close and reopen Codex after setting the variable.

Add this project-scoped configuration to `.codex/config.toml`:

```toml
[mcp_servers.lorebridge]
url = "https://<YOUR_DOMAIN>/lorebridge-api/mcp"
bearer_token_env_var = "LOREBRIDGE_CODEX_TOKEN"
enabled = true
required = false
enabled_tools = [
  "get_world_summary",
  "search_journals",
  "get_journal_page",
  "search_actors",
  "get_actor",
  "search_scenes",
  "get_scene",
  "get_active_scene",
  "resolve_uuid",
  "search_campaign",
  "get_related_documents",
]
default_tools_approval_mode = "auto"
```

Restart Codex so it reloads the environment and MCP configuration.

---

## Verify

With the Foundry world open in a GM browser, ask your AI client:

- "How many actors, scenes, and journals are in the loaded world?"
- "Search my Foundry journals for [a location in your world]."
- "Search for NPCs named [a character in your world]."

The client should call the appropriate LoreBridge tool and return results from
your live world.
