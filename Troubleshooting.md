# Troubleshooting

## Run LoreBridge diagnostics first

As a GM, open **Game Settings → Module Settings → Open LoreBridge Settings →
Diagnostics**, then select **Run diagnostics**. The view checks:

- LoreBridge and Foundry versions
- GM authorization
- backend reachability and version
- this browser's pairing state
- the Foundry adapter connection
- whether the AI provider and GitHub backup are configured on the backend

Passed, failed, disabled, and not-configured results are shown separately. Failed
checks include a concise next action. Diagnostics are read-only and use current
LoreBridge state; they do not restart services, change settings, re-pair the
browser, or make new provider or GitHub access checks.

Select **Copy diagnostics** when sharing results. The bounded summary contains
only the check time, LoreBridge and Foundry versions, states, and safe error
codes. It excludes credentials, configured URLs, backend and adapter identifiers,
repository details, runtime error text, and campaign content. Review the pasted
summary before sharing it, especially if you add your own notes.

## Health check returns 404

The reverse proxy is not routing `/lorebridge-api` to the backend.

- **Caddy**: confirm the `@lorebridge` matcher and `handle` block appear before
  any catch-all Foundry handler. Validate and reload Caddy.
- **Nginx**: confirm the `/lorebridge-api/` location block appears before the
  Foundry catch-all. Test with `nginx -t` and reload.
- **IIS**: confirm the URL Rewrite rule for `lorebridge-api` appears before any
  Foundry rewrite rule and that ARR proxy is enabled.

## Foundry says it cannot connect

1. Verify the public health endpoint in a browser:
   `https://<YOUR_DOMAIN>/lorebridge-api/health`
2. Verify the URL configured in the LoreBridge module settings ends at
   `/lorebridge-api` with no trailing slash.
3. Check the backend is running:

   **Linux — PM2:** `pm2 status && pm2 logs lorebridge-backend --lines 50 --nostream`

   **Linux — systemd:** `sudo systemctl status lorebridge-backend`

   **Windows — PM2:** `pm2 status`

4. Confirm LoreBridge is enabled in module settings and the world is open as a GM.
5. Reload the world after changing the **Remote AI Integration** setting.

## MCP request returns 401

The AI client's token was rejected.

- Confirm the token is correctly set in the client configuration and matches
  what was printed during pairing.
- If the backend was reinstalled or the data directory was changed, the identity
  changed and all tokens are invalid. Generate new tokens for each client.
- Restart the AI client after updating its token or environment variable.

## MCP reports that no adapter provides a tool

The backend is running but the Foundry module is not connected.

- Keep the Foundry world open in a GM browser.
- Run `LoreBridge.getConnectionStatus()` in the Foundry browser console and
  check the state.
- Wait a moment for automatic reconnection after restarting the backend.
- Confirm the Foundry module version is compatible with the backend version.

## Pairing fails

Pairing codes are one-time values that expire after the configured TTL (five
minutes by default). Generate a new code and complete pairing immediately
without interruption.

## Claude Desktop shows "MCP servers could not be loaded"

The `lorebridge` entry in `claude_desktop_config.json` is not valid.

- Confirm the `command` is `node` and Node.js is installed and on the system PATH.
- Confirm the path in `args` points to the actual location of
  `scripts/mcp-proxy.mjs` on your machine.
- Confirm the JSON in the file is valid (no trailing commas, matched braces).
- Check `%APPDATA%\Claude\logs\mcp.log` for a specific error after restarting
  Claude Desktop.

## WebSocket connection drops repeatedly

- Confirm the reverse proxy has WebSocket support enabled.
- **Nginx**: check that `proxy_set_header Upgrade` and `Connection "upgrade"`
  are present in the LoreBridge location block.
- **IIS**: confirm WebSocket Protocol is installed and ARR WebSocket proxying
  is enabled.
- Check for proxy timeout settings that may be closing idle connections.

## generate_roll_table or propose_journal_update returns "no AI provider configured"

These tools require an AI provider to be set up on the backend. Check the
provider status:

```bash
curl -s https://<YOUR_DOMAIN>/lorebridge-api/v1/provider/status \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

If `enabled` is `false`, no provider environment variable is set. If `healthy`
is `false`, the provider rejected the request (bad API key, or the local
service is not running).

See [Provider setup](Provider-Setup) for configuration instructions.

## propose_journal_update returns "writes are disabled"

**Enable AI-Proposed Writes** is off in the LoreBridge module settings. Open
**Game Settings → Configure Settings → Module Settings → LoreBridge → Configure
Features** and toggle it on.

## Ollama is configured but generate_roll_table fails

1. Confirm the Ollama service is running:

   ```bash
   systemctl status ollama
   ```

2. Confirm the model is pulled:

   ```bash
   ollama list
   ```

   If the model is not listed, pull it: `ollama pull llama3.2`

3. Confirm the `OLLAMA_BASE_URL` in your PM2 or systemd config matches the
   address Ollama is listening on (default `http://localhost:11434`).

4. Restart the backend after any config change:

   ```bash
   pm2 restart lorebridge-backend
   ```

## list_macro_tools returns an empty list

No GM-owned script macros have a valid `loreBridgeTool` declaration. See
[Macro Tools](Macro-Tools) for how to create one. Confirm:

- The macro is owned by the GM (not a player)
- The macro type is **Script** (not Chat)
- The macro body contains `const loreBridgeTool = { name, description, ... }`
  at the top level with a non-empty `name` and `description`

## CC Export always says every file was exported

Reload the Foundry tab after deploying the module. The new dialog has Committed
and Unchanged columns; the old dialog has only Files. If the new UI still reports
all files committed on every run, verify the backend was updated and restarted
and its data directory can retain `cc-export-hashes.json`. See
[incremental export](Campaign-Backups#incremental-campaign-codex-export).

## Campaign Codex objective proposal cannot be applied

Use a Campaign Codex Quest journal ID, keep the GM browser connected and paired,
and enable AI-proposed writes. Expired or already-used tokens require a new
proposal. Read the current objectives again before replacing the full list.
See [quest objectives](Campaign-Codex-Quest-Objectives).
