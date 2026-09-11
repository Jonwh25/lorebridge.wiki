# AI provider setup

Configuring a provider enables AI generation features inside Foundry — boxed
text, NPC profiles, session recaps, encounter suggestions, and more — and
powers the `/lb` chat commands and in-sheet buttons.

Provider credentials are **never** stored in Foundry settings or returned by
any API. They are set as environment variables on the backend only.

## Supported providers

| Provider | How to enable | Default model |
| --- | --- | --- |
| Anthropic (Claude) | Set `ANTHROPIC_API_KEY` | `claude-haiku-4-5-20251001` |
| OpenAI | Set `OPENAI_API_KEY` | `gpt-4o-mini` |
| OpenAI-compatible (LM Studio, etc.) | Set `OPENAI_API_KEY` + `OPENAI_BASE_URL` | Configured model |
| Ollama (local, no key required) | Set `OLLAMA_BASE_URL` | `llama3.2` |

**Priority order:** Anthropic → OpenAI → Ollama. If multiple variables are set,
the highest-priority provider wins.

---

## Anthropic (Claude)

### Get an API key

Sign in at [console.anthropic.com](https://console.anthropic.com), navigate to
**API Keys**, and create a new key.

### Configure

Edit your PM2 ecosystem config (e.g. `~/lorebridge-backend.config.cjs`):

```javascript
env: {
  LOREBRIDGE_HOST: "127.0.0.1",
  LOREBRIDGE_PORT: "3210",
  LOREBRIDGE_PAIRING_ENABLED: "true",
  LOREBRIDGE_DATA_DIR: "/data/lorebridge-data",
  ANTHROPIC_API_KEY: "sk-ant-your-key-here"
}
```

Restart:

```bash
pm2 restart lorebridge-backend
pm2 save
```

---

## OpenAI

### Get an API key

Sign in at [platform.openai.com](https://platform.openai.com), navigate to
**API keys**, and create a new secret key.

### Configure

```javascript
env: {
  LOREBRIDGE_PAIRING_ENABLED: "true",
  OPENAI_API_KEY: "sk-your-key-here"
}
```

To override the default model (`gpt-4o-mini`), add `OPENAI_MODEL`:

```javascript
env: {
  LOREBRIDGE_PAIRING_ENABLED: "true",
  OPENAI_API_KEY: "sk-your-key-here",
  OPENAI_MODEL: "gpt-4o"
}
```

---

## OpenAI-compatible endpoints (LM Studio, text-generation-webui, etc.)

Any server that speaks the OpenAI `/v1/chat/completions` API works. Set
`OPENAI_BASE_URL` to the full base URL **including `/v1`**:

```javascript
env: {
  LOREBRIDGE_PAIRING_ENABLED: "true",
  OPENAI_API_KEY: "lm-studio",
  OPENAI_BASE_URL: "http://localhost:1234/v1",
  OPENAI_MODEL: "mistral-7b-instruct"
}
```

`OPENAI_API_KEY` must be set to something (any non-empty value) even if the
local server does not require authentication — it is sent as the Bearer token.

The provider will report as `"openai"` in the status endpoint.

---

## Ollama (local, no API key required)

Ollama runs models entirely on your own hardware. No internet connection or
account is needed for generation once Ollama is installed.

### Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

This installs Ollama and registers it as a systemd service. Confirm it is
running:

```bash
systemctl status ollama
```

### Pull a model

```bash
ollama pull llama3.2
```

This downloads approximately 2 GB. Confirm the model is available:

```bash
ollama list
```

**RAM requirements:** `llama3.2` (3B parameters) needs approximately 4 GB of
free RAM. If RAM is tight, use the smaller `llama3.2:1b` instead (~1.3 GB,
needs ~2 GB RAM). CPU-only operation works but generation will be slower
(typically 20–60 seconds per response on modest hardware).

### Configure

```javascript
env: {
  LOREBRIDGE_PAIRING_ENABLED: "true",
  OLLAMA_BASE_URL: "http://localhost:11434",
  OLLAMA_MODEL: "llama3.2"
}
```

`OLLAMA_MODEL` is optional — `llama3.2` is the default. You can use any model
you have pulled locally (e.g. `mistral`, `gemma3`, `phi4`).

The provider will report as `"ollama"` in the status endpoint.

---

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

Expected when no provider is configured:

```json
{ "provider": "none", "enabled": false, "healthy": null }
```

`healthy: false` means the provider rejected the request. For cloud providers,
check that the key is correct and has not been revoked. For Ollama, check that
the Ollama service is running (`systemctl status ollama`) and the model is
pulled (`ollama list`).

---

## ElevenLabs (TTS / voice)

ElevenLabs provides text-to-speech for NPC `@mention` responses, the AI Combat
Narrator, and per-NPC voice profiles. It is independent of the AI text provider
— you can use any text provider alongside ElevenLabs.

### Requirements

The ElevenLabs **Starter plan** or higher is required for API voice access. The
free tier does not expose the voices API.

### Get an API key

Sign in at [elevenlabs.io](https://elevenlabs.io), navigate to **Profile →
API Keys**, and create a new key.

### Configure

Add `ELEVENLABS_API_KEY` to your PM2 ecosystem config:

```javascript
env: {
  LOREBRIDGE_PAIRING_ENABLED: "true",
  ANTHROPIC_API_KEY: "sk-ant-your-key-here",
  ELEVENLABS_API_KEY: "your-elevenlabs-key-here"
}
```

Restart the backend after changing environment variables:

```bash
pm2 restart lorebridge-backend
pm2 save
```

### Verify

`GET /v1` capabilities will include `"tts"` when ElevenLabs is configured:

```bash
curl -s https://<YOUR_DOMAIN>/lorebridge-api/v1 \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

The `"tts"` entry in the `capabilities` array confirms the key is set. Voice
lists in the NPC Workspace and Combat Settings will populate from ElevenLabs.

### Assign voices

- **Per-NPC voice**: open the NPC Workspace for any actor → **Voice & AI** sidebar
  section → choose a voice from the dropdown → **Save**.
- **AI Combat Narrator voice**: open **LoreBridge Settings → Combat** → choose a
  **Narrator Voice**.

The ElevenLabs voice list is cached with a 5-minute TTL. Newly created voices
appear within five minutes without restarting the backend.

---

## Embedding providers (semantic search)

Semantic search (`search_campaign_semantic`) requires an embedding provider
separate from the text-generation provider. The same Ollama instance used for
text generation can supply embeddings; no additional service is needed.

### Ollama (recommended — local, no API key)

Pull the recommended embedding model once:

```bash
ollama pull nomic-embed-text
```

`nomic-embed-text` produces 768-dimensional embeddings and is optimized for
retrieval on narrative text. It requires approximately 500 MB of RAM and works
on CPU without a GPU.

No additional environment variable is needed beyond `OLLAMA_BASE_URL`. When
`OLLAMA_BASE_URL` is set, LoreBridge automatically uses Ollama's
`/api/embeddings` endpoint.

### OpenAI / compatible

When `OPENAI_API_KEY` is set (and Ollama is not configured), LoreBridge uses
`/v1/embeddings` with `text-embedding-ada-002` by default. Override with
`OPENAI_EMBEDDING_MODEL`:

```javascript
env: {
  OPENAI_API_KEY: "sk-your-key-here",
  OPENAI_EMBEDDING_MODEL: "text-embedding-3-small"
}
```

### Building the index

Once a provider is configured, call `rebuild_semantic_index` from any MCP
client with the Foundry world open. Use `incremental: true` after the initial
build to re-embed only changed documents:

```
rebuild_semantic_index()                   // full rebuild
rebuild_semantic_index(incremental: true)  // re-embed only changed docs
```

See [Local-First Hybrid Search](Local-First-Hybrid-Search) for detailed
indexing and querying instructions.

---

## Security notes

- Provider credentials are read once at startup and held in memory — they are
  never written to disk by LoreBridge, logged, or returned by any endpoint
- The `/v1/provider/status` endpoint returns only `provider`, `enabled`, and
  `healthy` — the key itself is never included
- Generation requests are authenticated with a pairing token; unauthenticated
  requests are rejected before the provider is called
- Content sent to the provider is bounded at 4000 characters per request
- For Ollama, all traffic stays on your local machine — no data leaves your
  network
