# Milestone 11 — Extensibility & Configuration

Released 2026-08-04 as **v0.11.0**.

Milestone 11 adds three independent extensibility features: per-category
feature toggles, GM-authored macros exposed as MCP tools, and support for
local AI models via Ollama and any OpenAI-compatible endpoint.

---

## Per-category feature toggles

Each LoreBridge tool category can now be independently enabled or disabled from
the Foundry module settings. This lets GMs give AI clients access to only the
capabilities that make sense for their campaign.

**World settings (GM only):**

| Setting | Default | Controls |
| --- | --- | --- |
| Enable Actors | On | `get_actor`, `search_actors`, `get_actor_inventory` |
| Enable Chat | On | `get_chat_messages` |
| Enable Combat | On | `get_combat_state` |
| Enable Dice | On | `roll_dice` |
| Enable Items | On | `search_items` |
| Enable Journals | On | `get_journal_page`, `search_journals`, `propose_journal_update` |
| Enable Macro Tools | Off | `list_macro_tools`, `call_macro_tool` |
| Enable Scenes | On | `get_scene`, `get_active_scene`, `search_scenes` |

When a category is disabled, tools in that category return a structured error
rather than data. The error message tells the AI client the feature is disabled
so it can surface a meaningful response to the user.

Macro Tools default to **off** because they execute arbitrary GM-authored
JavaScript — enable them only after reviewing your macros.

---

## GM-authored macros as MCP tools

GMs can publish any Foundry macro as an MCP tool by adding a `@lorebridge`
block to the macro description. This lets you extend LoreBridge with campaign-
or system-specific capabilities without modifying backend code.

### Define a macro tool

Add a JSON block inside `@lorebridge` to the macro's **Description** field in
Foundry:

```
@lorebridge
{
  "description": "Generates a random encounter for the given terrain type.",
  "parameters": {
    "terrain": {
      "type": "string",
      "description": "Terrain type: forest, desert, mountain, or swamp"
    }
  }
}
```

The macro body receives the parameters as `args.terrain` (or whichever names
you define). Return a plain string — LoreBridge sends it back to the AI client
as the tool result.

### Enable macro tools

In Foundry **Settings → LoreBridge → Enable Macro Tools**, toggle the setting
on. Only macros owned by the GM are eligible; player-owned macros are never
exposed regardless of the setting.

### MCP tools

| Tool | Description |
| --- | --- |
| `list_macro_tools` | Returns names and descriptions of all exposed macros |
| `call_macro_tool` | Executes a named macro and returns its output |

See [Capability reference](https://github.com/Jonwh25/lorebridge/blob/main/docs/CAPABILITIES.md)
for full parameter documentation.

---

## Local AI providers (Ollama and OpenAI-compatible)

LoreBridge now supports running AI generation entirely on your own hardware, or
routing requests to any server that speaks the OpenAI chat completions API.

### Provider priority

When multiple providers are configured, the backend uses the highest-priority
one and ignores the rest:

1. **Anthropic** (cloud) — set `ANTHROPIC_API_KEY`
2. **OpenAI / compatible** (cloud or local) — set `OPENAI_API_KEY`
3. **Ollama** (local) — set `OLLAMA_BASE_URL`

### Ollama (fully local, no API key)

Ollama runs open-source models on your own hardware with no data leaving your
network.

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.2
```

PM2 config:

```javascript
env: {
  LOREBRIDGE_PAIRING_ENABLED: "true",
  OLLAMA_BASE_URL: "http://localhost:11434",
  OLLAMA_MODEL: "llama3.2"
}
```

`OLLAMA_MODEL` is optional; `llama3.2` is the default. You can use any model
you have pulled (e.g. `mistral`, `gemma3`, `phi4`).

CPU-only operation is supported. `llama3.2` (3B) needs roughly 4 GB of free
RAM; `llama3.2:1b` needs roughly 2 GB and is a good choice on memory-
constrained servers. Expect 20–60 seconds per generation on modest hardware.

### OpenAI-compatible endpoints

LM Studio, text-generation-webui, and similar servers that expose the
`/v1/chat/completions` API are supported via `OPENAI_BASE_URL`:

```javascript
env: {
  LOREBRIDGE_PAIRING_ENABLED: "true",
  OPENAI_API_KEY: "lm-studio",
  OPENAI_BASE_URL: "http://localhost:1234/v1",
  OPENAI_MODEL: "mistral-7b-instruct"
}
```

`OPENAI_BASE_URL` must include `/v1`. `OPENAI_API_KEY` must be set to a non-
empty value even when the local server does not require authentication.

For full setup instructions, RAM requirements, and health-check commands, see
[Provider setup](Provider-Setup).

---

## Upgrading to v0.11.0

Follow the standard [updating guide](Updating). No database migrations or
pairing re-registration are required.

After the backend restarts, the new provider variables are picked up
automatically. The `/v1/provider/status` endpoint will reflect the active
provider.

---

## Changelog

Full entry: [CHANGELOG.md](https://github.com/Jonwh25/lorebridge/blob/main/CHANGELOG.md#0110---2026-08-04)
