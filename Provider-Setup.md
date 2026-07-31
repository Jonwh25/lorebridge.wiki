# AI provider setup

Configuring a provider enables the `generateBoxedText` feature, which lets a
GM generate read-aloud boxed text from a selected journal page or scene without
modifying any Foundry document.

Provider credentials are **never** stored in Foundry settings or returned by
any API. They are set as environment variables on the backend only.

## Supported providers

| Provider | Variable | Model used |
| --- | --- | --- |
| Anthropic | `ANTHROPIC_API_KEY` | `claude-haiku-4-5-20251001` |
| OpenAI | `OPENAI_API_KEY` | `gpt-4o-mini` |

Anthropic is preferred when both keys are set.

## Getting an API key

**Anthropic:** sign in at [console.anthropic.com](https://console.anthropic.com),
navigate to **API Keys**, and create a new key.

**OpenAI:** sign in at [platform.openai.com](https://platform.openai.com),
navigate to **API keys**, and create a new secret key.

## Adding the key to your backend

### PM2 (Linux)

Edit your PM2 ecosystem config (e.g. `~/lorebridge-backend.config.cjs`) and add
the key to the `env` block:

```javascript
env: {
  LOREBRIDGE_HOST: "127.0.0.1",
  LOREBRIDGE_PORT: "3210",
  LOREBRIDGE_PAIRING_ENABLED: "true",
  LOREBRIDGE_DATA_DIR: "/data/lorebridge-data",
  ANTHROPIC_API_KEY: "sk-ant-your-key-here"
}
```

Restart the backend:

```bash
pm2 restart lorebridge-backend
pm2 save
```

### systemd (Linux)

Edit the service file:

```bash
sudo systemctl edit lorebridge-backend
```

Add under `[Service]`:

```ini
Environment=ANTHROPIC_API_KEY=sk-ant-your-key-here
```

Restart the service:

```bash
sudo systemctl restart lorebridge-backend
```

## Verify the provider is healthy

Use a pairing token to check the provider status endpoint:

```bash
curl -s https://<YOUR_DOMAIN>/lorebridge-api/v1/provider/status \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

Expected when configured correctly:

```json
{ "provider": "anthropic", "enabled": true, "healthy": true }
```

Expected when no key is set:

```json
{ "provider": "none", "enabled": false, "healthy": null }
```

`healthy: false` means the key was rejected by the provider. Check that the key
is correct and has not been revoked.

## Using generateBoxedText

With the provider configured and Foundry open as GM, open the browser console
and run:

```js
// Find a journal page
const results = await LoreBridge.searchJournals({ query: "Tser Falls", limit: 1 });
const page = await LoreBridge.getJournalPage({
  journalId: results.results[0].journalId,
  pageId: results.results[0].matchedPageId,
});

// Generate boxed text
const result = await LoreBridge.generateBoxedText({
  content: page.page.text.plainText.slice(0, 2000),
  documentName: page.page.name,
  documentType: "journalPage",
  sourceId: page.sourceId,
  sourceName: page.sourceName,
  tone: "gothic",     // gothic | neutral | heroic | mysterious
  length: "medium",   // short | medium | long
  audience: "players" // players | gm
});

console.log(result.preview);
```

The preview is returned as a string. Copy it to a chat message or journal note
manually — LoreBridge does not post to chat or modify documents automatically.

## Security notes

- The key is read once at startup and held in memory only — it is never written
  to disk by LoreBridge
- The `GET /v1/provider/status` endpoint returns `provider`, `enabled`, and
  `healthy` only — the key itself is never included in any response
- Generation requests are authenticated with a pairing token; unauthenticated
  requests are rejected before the provider is called
- Content sent to the provider is bounded at 4000 characters per request
