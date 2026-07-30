# Pairing the Foundry module

The Foundry module must pair with the backend before it can serve capability
requests. Pairing issues a token that the module uses to authenticate its
WebSocket connection.

## Prerequisites

- The LoreBridge backend is running and healthy (`/health` returns `ok`)
- The backend is reachable at your public HTTPS URL via the reverse proxy
- `LOREBRIDGE_PAIRING_ENABLED` is set to `true` in the backend configuration

## Steps

Open the Foundry world as a GM, then:

1. Go to **Game Settings → Configure Settings → Module Settings → LoreBridge**.
2. Enable **LoreBridge Capability API**.
3. Enable **Remote AI Integration**.
4. Leave **Remote AI Provider** set to **None**.
5. Select **Save Settings** and reload the world when prompted.
6. Return to the LoreBridge module settings and select **Configure LoreBridge**.
7. Enter the public backend base URL:

   ```
   https://<YOUR_DOMAIN>/lorebridge-api
   ```

8. Select **Save URL**, then **Check Connection**. The panel should confirm the
   backend is reachable.
9. Select **Pair** and confirm the one-time pairing code when it appears.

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

## Notes

- The Foundry pairing token is stored as a client-scoped browser setting. It
  is not an AI provider API key.
- If you clear browser storage or switch browsers, you will need to pair again.
- The module reconnects automatically after a backend restart. You do not need
  to re-pair after a backend update.

## Next step

[Connect an AI client](AI-Client-Setup)
