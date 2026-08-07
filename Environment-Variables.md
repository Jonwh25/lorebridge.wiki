# Environment variables

All LoreBridge backend configuration is provided through environment variables.

## Core variables

| Variable | Default | Description |
| --- | --- | --- |
| `LOREBRIDGE_HOST` | `127.0.0.1` | Address the backend listens on. Keep this set to `127.0.0.1` (loopback) in production and let the reverse proxy handle public traffic. |
| `LOREBRIDGE_PORT` | `3210` | Port the backend listens on. |
| `LOREBRIDGE_PAIRING_ENABLED` | `false` | Set to `true` to allow new clients to pair. Pairing codes are one-time values that expire after the TTL. |
| `LOREBRIDGE_PAIRING_TTL_SECONDS` | `300` | How long a pairing code remains valid (in seconds). Five minutes is the default. |
| `LOREBRIDGE_DATA_DIR` | `.lorebridge` | Directory where the backend stores its persistent identity file. |

## AI provider variables (optional)

Setting any one of these enables the AI generation feature. When multiple
providers are configured, Anthropic takes priority over OpenAI, which takes
priority over Ollama.

| Variable | Description |
| --- | --- |
| `ANTHROPIC_API_KEY` | Anthropic API key. Enables generation using `claude-haiku-4-5-20251001`. |
| `OPENAI_API_KEY` | OpenAI API key (or any non-empty value for local servers). Enables generation using `gpt-4o-mini`. |
| `OPENAI_BASE_URL` | Base URL for an OpenAI-compatible endpoint, **including `/v1`** (e.g. `http://localhost:1234/v1`). When set, requests go to this server instead of `api.openai.com`. |
| `OPENAI_MODEL` | Model to use with the OpenAI provider. Overrides the default `gpt-4o-mini`. |
| `OLLAMA_BASE_URL` | Base URL of a running Ollama instance (e.g. `http://localhost:11434`). When set with no Anthropic or OpenAI key, Ollama is used for generation. |
| `OLLAMA_MODEL` | Model to use with Ollama. Overrides the default `llama3.2`. |

These values are read at startup, cached, and **never** returned by any API
endpoint or logged. See [Provider setup](Provider-Setup) for full instructions.

## Image provider variables (optional)

Setting any one of these enables the **AI Portrait Generation** feature (v0.16.0+). The image provider is separate from the text AI provider — they can be mixed freely.

| Variable | Description |
| --- | --- |
| `IMAGE_PROVIDER` | Force a specific image provider: `stability`, `flux`, `workersai`, `ideogram`, or `openai`. Auto-detected from API keys when not set. |
| `STABILITY_API_KEY` | Stability AI API key. Enables portrait generation via Stable Image Core or Ultra. |
| `STABILITY_MODEL` | Stability model override. Default `stable-image-core`; also supports `stable-image-ultra`. |
| `FLUX_API_KEY` | FLUX (Black Forest Labs) API key. Enables portrait generation via async FLUX Pro. |
| `FLUX_MODEL` | FLUX model override. Default `flux-pro-1.1`. |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare account ID for Workers AI. Required together with `CLOUDFLARE_API_TOKEN`. |
| `CLOUDFLARE_API_TOKEN` | Cloudflare API token with AI permissions. Required together with `CLOUDFLARE_ACCOUNT_ID`. |
| `CLOUDFLARE_IMAGE_MODEL` | Workers AI model. Default `@cf/black-forest-labs/flux-1-schnell`. |
| `IDEOGRAM_API_KEY` | Ideogram API key. Enables portrait generation via Ideogram. |
| `IDEOGRAM_MODEL` | Ideogram model override. Default `V_3`. |
| `OPENAI_IMAGE_MODEL` | OpenAI image model. Default `dall-e-3`. Only active when `IMAGE_PROVIDER=openai`. |

Auto-detection order when `IMAGE_PROVIDER` is not set: stability → flux → workersai → ideogram → openai.

See [Image provider setup](Image-Provider-Setup) for full configuration instructions.

## ElevenLabs TTS variable (optional)

Set this to enable spoken audio for AI NPC dialogue. Requires an ElevenLabs
Starter plan or higher — the free tier does not allow voice API access.

| Variable | Description |
| --- | --- |
| `ELEVENLABS_API_KEY` | ElevenLabs API key. Enables the `/v1/tts/speak` endpoint used by the @NPC Mention feature. Per-actor Voice IDs are configured in the actor sheet, not here. |

`ELEVENLABS_API_KEY` is never returned by any API endpoint, logged, or stored
in Foundry.

## GitHub campaign backup variables (optional)

Set these to enable the `/lb backup` and `/lb restore` commands. All five are
required together — the feature is disabled if any are missing.

| Variable | Description |
| --- | --- |
| `GITHUB_TOKEN` | Personal access token with Contents read/write permission on the target repository |
| `GITHUB_OWNER` | GitHub username or organisation that owns the repository |
| `GITHUB_REPO` | Repository name |
| `GITHUB_BRANCH` | Branch to commit backups to (e.g. `main`) |
| `GITHUB_CAMPAIGN_ROOT` | Path prefix inside the repository (e.g. `campaigns/my-world`). Use `.` for the repo root. |

`GITHUB_TOKEN` is never returned by any API endpoint, logged, or stored in
Foundry. See [Campaign backups](Campaign-Backups) for full setup instructions.

## Data directory

The data directory contains the backend's identity file, which holds the secret
used to sign and verify pairing tokens. Keep this directory:

- **Private**: readable only by the user that runs the backend
- **Backed up**: losing it invalidates all existing tokens and requires every
  client to pair again
- **Outside source control**: never commit it to the repository

See [Backup and recovery](Backup) for guidance on protecting this directory.
