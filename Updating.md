# Updating LoreBridge

## Foundry module

Use Foundry's built-in module manager to check for and install updates:

1. Open **Game Settings → Manage Modules**.
2. Select **Check for Updates**.
3. Install any available LoreBridge update.
4. Reload the world after updating.

The module update does not affect existing pairing tokens or backend identity.

## Backend

Pull the latest changes and rebuild:

**Linux:**

```bash
cd <LOREBRIDGE_DIR>
git switch main
git pull --ff-only origin main
npm install
npm run validate
npm run build --workspace=@lorebridge/backend
```

Then restart the backend:

```bash
# PM2
pm2 restart lorebridge-backend

# systemd
sudo systemctl restart lorebridge-backend
```

**Windows (PowerShell):**

```powershell
cd <LOREBRIDGE_DIR>
git switch main
git pull --ff-only origin main
npm install
npm run validate
npm run build --workspace=@lorebridge/backend
```

Then restart the backend via PM2 or Task Scheduler.

## After restarting

The Foundry module reconnects automatically. Confirm with the browser console:

```javascript
LoreBridge.getConnectionStatus()
```

Existing pairing tokens remain valid after a backend update unless the data
directory is changed or the identity file is rotated.

## Milestone 33 / v0.33.0 upgrade

Update both backend and module to obtain the quest objective tools and incremental
export result counts. Reload the Foundry tab after copying a development bundle
or installing the module update. Old code already loaded in a browser can keep
showing “files exported” even when the new backend skips unchanged files.

No new environment variables or dependencies are required. The backend creates
an export hash cache in its existing data directory; see
[cache recovery](Campaign-Backups#incremental-campaign-codex-export). Reconnect the
MCP client if the new quest objective tools are absent from its tool catalog.
