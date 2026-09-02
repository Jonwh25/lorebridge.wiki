# Uninstalling LoreBridge

## 1. Remove the Foundry module

1. Open the Foundry world as a GM.
2. Go to **Game Settings → Manage Modules**.
3. Disable LoreBridge and reload the world.
4. Go to **Setup → Add-on Modules**.
5. Find LoreBridge and select **Uninstall**.

## 2. Stop and remove the backend service

**Linux — PM2:**

```bash
pm2 stop lorebridge-backend
pm2 delete lorebridge-backend
pm2 save
```

**Linux — systemd:**

```bash
sudo systemctl stop lorebridge-backend
sudo systemctl disable lorebridge-backend
sudo rm /etc/systemd/system/lorebridge-backend.service
sudo systemctl daemon-reload
```

**Windows — PM2:**

```powershell
pm2 stop lorebridge-backend
pm2 delete lorebridge-backend
pm2 save
```

**Windows — Task Scheduler:**

Open Task Scheduler, find the LoreBridge task, and delete it.

## 3. Remove the reverse proxy configuration

Remove the LoreBridge location or handler block from your Caddy, Nginx, or IIS
configuration and reload the proxy.

## 4. Remove files

Delete the repository directory and the data directory:

```bash
rm -rf <LOREBRIDGE_DIR>
rm -rf <DATA_DIR>
```

## 5. Remove client configuration

- **Claude Desktop**: remove the `lorebridge` entry from
  `%APPDATA%\Claude\claude_desktop_config.json` and restart Claude Desktop.
- **Codex**: remove the `[mcp_servers.lorebridge]` section from
  `.codex/config.toml` and remove the `LOREBRIDGE_CODEX_TOKEN` environment
  variable.

## Dossier data and export cache

Disabling LoreBridge's Campaign Codex integration preserves the dossier flags in
the Foundry world; re-enable the integration and reload to restore widget access.
Complete non-destructive export to ordinary GM-only pages is deferred backlog
work, not an available migration action. Preserve a Foundry world backup before
removing the integration; GitHub Markdown export does not include every dossier
field. See [NPC Dossier](Campaign-Codex-NPC-Dossier).

Removing `cc-export-hashes.json` affects only incremental GitHub export efficiency.
Removing the backend identity file invalidates pairing tokens; these are different
recovery operations.
