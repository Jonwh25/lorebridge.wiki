# Troubleshooting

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
