# Pairing the Foundry module

The Foundry module must pair with the backend before it can serve capability
requests. Pairing issues a token that the module uses to authenticate its
WebSocket connection.

## Prerequisites

- The LoreBridge backend is running and healthy (`/health` returns `ok`)
- The backend is reachable at your public HTTPS URL via the reverse proxy
- `LOREBRIDGE_PAIRING_ENABLED` is set to `true` in the backend configuration
- Spotlight Omnisearch 4.0.2 or newer is installed and enabled in the world

## Steps

Open the Foundry world as a GM, then:

1. Go to **Game Settings → Module Settings** and select **Open LoreBridge Settings**.
2. In the **Connection** section, enable **LoreBridge Capability API** and **Remote AI Integration**.
3. Leave **Remote AI Provider** set to **None** — the provider is configured
   via backend environment variables, not in Foundry.
4. Select **Save Connection**, then reload the world when prompted.
5. Reopen **Open LoreBridge Settings** and return to the **Connection** section.
6. Enter the public backend base URL:

   ```
   https://<YOUR_DOMAIN>/lorebridge-api
   ```

7. Select **Save URL**, then **Check Connection**. The panel should confirm the
   backend is reachable.
8. Select **Pair** and confirm the one-time pairing code when it appears.

The panel should report **Connected** and **Paired: Yes**.

## Verify in the browser console

Open the Foundry browser console (F12) and run:

```javascript
LoreBridge.getConnectionStatus()
```

Expected output:

```javascript
{
  state: "connected",
  sessionId: "session_...",
  backendId: "lb_..."
}
```

---

## World settings

After pairing, review these settings in the LoreBridge Settings workspace
(**Game Settings → Module Settings → Open LoreBridge Settings**):

| Setting | Default | Description |
| --- | --- | --- |
| Session Log Journal | `Session Logs` | Name of the journal that contains session log pages. Each page is treated as one session entry. Change this if your session log journal has a different name. |
| Excluded Compendiums | _(empty)_ | Comma-separated list of compendium pack IDs to hide from LoreBridge tools (e.g. `dnd5e.spells,world.private`). Useful for excluding large system compendiums from search results. |

Dig Down is optional. If it owns file discovery in a large world, disable
Spotlight's file-search option to avoid maintaining duplicate file indexes.
LoreBridge does not change either module's settings automatically.

---

## Feature settings

Open the **Features** section of the LoreBridge Settings workspace to control
which capabilities are active in this world:

| Setting | Default | Description |
| --- | --- | --- |
| Enable AI-Proposed Writes | Off | Allows AI clients to propose journal page updates via `propose_journal_update`. Each change requires explicit GM approval before any content is modified. |
| Enable Foundry UI Buttons | On | Shows LoreBridge generation and suggestion buttons on actor, journal, and scene sheets. |
| Enable /lb Chat Command | On | Allows `/lb` questions, roleplay, city, and NPC commands in the Foundry chat box. |
| Enable Journal Page Q&A Panel | On | Shows the Ask LoreBridge panel on journal sheets. |

These settings require a world reload to take effect.

---

## Notes

- The Foundry pairing token is stored as a client-scoped browser setting. It
  is not an AI provider API key.
- If you clear browser storage or switch browsers, you will need to pair again.
- The module reconnects automatically after a backend restart. You do not need
  to re-pair after a backend update.

## Next step

[Connect an AI client](AI-Client-Setup)
