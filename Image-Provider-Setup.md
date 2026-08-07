# Image provider setup

AI portrait generation uses a dedicated image provider, independent of the text AI provider. You can mix and match — for example, Anthropic for text generation and Stability AI for portraits.

Provider credentials are **never** stored in Foundry settings or returned by any API. They are set as environment variables on the backend only.

## Supported providers

| Provider | How to enable | Default model | Free tier |
| --- | --- | --- | --- |
| Stability AI | Set `STABILITY_API_KEY` | `stable-image-core` | No — credits required |
| FLUX (Black Forest Labs) | Set `FLUX_API_KEY` | `flux-pro-1.1` | No |
| Cloudflare Workers AI | Set `CLOUDFLARE_ACCOUNT_ID` + `CLOUDFLARE_API_TOKEN` | `@cf/black-forest-labs/flux-1-schnell` | Yes |
| Ideogram | Set `IDEOGRAM_API_KEY` | `V_3` | Limited free tier |
| OpenAI DALL-E | Set `IMAGE_PROVIDER=openai` + `OPENAI_API_KEY` | `dall-e-3` | No — credits required |

**Auto-detection order:** stability → flux → workersai → ideogram → openai. Set `IMAGE_PROVIDER=<name>` to override.

Check which provider is active:

```bash
curl -s https://<YOUR_DOMAIN>/lorebridge-api/v1/image-provider/status \
  -H "Authorization: Bearer YOUR_TOKEN_HERE"
```

---

## Cloudflare Workers AI (recommended — free tier)

Cloudflare Workers AI has a generous free tier and requires no billing setup to get started.

### Get credentials

1. Sign in at [dash.cloudflare.com](https://dash.cloudflare.com)
2. Copy your **Account ID** from the right sidebar on the Overview page
3. Go to **My Profile → API Tokens → Create Token**
4. Use the **Workers AI** template — it grants the AI read permission
5. Copy the generated token

### Configure

Edit your PM2 ecosystem config:

```javascript
env: {
  CLOUDFLARE_ACCOUNT_ID: "your-account-id",
  CLOUDFLARE_API_TOKEN: "your-api-token",
  // Optional — override the default model:
  CLOUDFLARE_IMAGE_MODEL: "@cf/bytedance/stable-diffusion-xl-lightning"
}
```

Reload the backend:

```bash
pm2 delete lorebridge-backend
pm2 start /home/azureuser/lorebridge-backend.config.cjs
pm2 save
```

### Available models

| Model | Notes |
| --- | --- |
| `@cf/black-forest-labs/flux-1-schnell` | Default. Fast, good quality. |
| `@cf/bytedance/stable-diffusion-xl-lightning` | Alternative; reliable color output. |

---

## Stability AI

### Get an API key

Sign in at [platform.stability.ai](https://platform.stability.ai), go to **Account → API Keys**, and create a key. Requires credits.

### Configure

```javascript
env: {
  STABILITY_API_KEY: "sk-your-key-here",
  // Optional — use Ultra for higher quality (costs more credits):
  STABILITY_MODEL: "stable-image-ultra"
}
```

---

## FLUX (Black Forest Labs)

### Get an API key

Sign up at [api.bfl.ml](https://api.bfl.ml) and create an API key. Requires credits.

### Configure

```javascript
env: {
  FLUX_API_KEY: "your-key-here",
  FLUX_MODEL: "flux-pro-1.1"
}
```

> **Note:** FLUX uses an async submit → poll workflow and may be blocked by firewall rules (outbound TCP 443 to `api.bfl.ml`). If you're on a restricted host, use Cloudflare Workers AI instead.

---

## Ideogram

### Get an API key

Sign up at [ideogram.ai](https://ideogram.ai), go to **API**, and create a key.

### Configure

```javascript
env: {
  IDEOGRAM_API_KEY: "your-key-here",
  IDEOGRAM_MODEL: "V_3"
}
```

---

## OpenAI DALL-E

OpenAI requires an explicit opt-in because `OPENAI_API_KEY` is already used for text generation. Set `IMAGE_PROVIDER=openai` to route portrait requests to DALL-E.

```javascript
env: {
  IMAGE_PROVIDER: "openai",
  OPENAI_API_KEY: "sk-your-key-here",
  OPENAI_IMAGE_MODEL: "dall-e-3"
}
```

---

## Art style presets

The Generate Portrait dialog offers 21 art-style presets. **Semi-Realistic Fantasy** is the default — a painterly realism style close to PHB and fantasy novel cover art. Other notable presets:

- **D&D 5E** — classic illustrated tabletop art style
- **Magic: The Gathering** — jewel-toned painted card art
- **Pathfinder** — Paizo publishing aesthetic
- **Dark Fantasy / Grimdark** — moody, atmospheric illustration
- **Cinematic Realism / Hyper Realistic** — photorealistic portrait styles

## Security notes

- Image provider credentials are read once at startup and held in memory — never written to disk, logged, or returned by any endpoint
- The `/v1/image-provider/status` endpoint returns only `provider`, `enabled`, and `model` — the key itself is never included
- Generated images are saved to Foundry's data directory by the GM's browser; the base64 payload never leaves your Foundry session
