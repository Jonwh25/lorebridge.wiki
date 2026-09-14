# Connecting an AI client

Each AI client needs its own dedicated pairing token. Do not copy the token
used by the Foundry browser.

## 1. Generate a token

Run the following commands on the backend host, replacing the `clientName` with
the name of the client you are pairing:

**Linux:**

```bash
PAIRING_CODE=$(
  curl -s -X POST http://127.0.0.1:3210/v1/pairing/start |
  node -pe 'JSON.parse(require("fs").readFileSync(0, "utf8")).code'
)

PAIRING_RESULT=$(
  curl -s -X POST http://127.0.0.1:3210/v1/pairing/complete \
    -H 'Content-Type: application/json' \
    -d "{\"code\":\"${PAIRING_CODE}\",\"clientName\":\"Claude Desktop\"}"
)

printf '%s' "$PAIRING_RESULT" |
  node -pe 'JSON.parse(require("fs").readFileSync(0, "utf8")).token'
```

**Windows (PowerShell):**

```powershell
$code = (Invoke-RestMethod -Method Post http://127.0.0.1:3210/v1/pairing/start).code
$result = Invoke-RestMethod -Method Post http://127.0.0.1:3210/v1/pairing/complete `
  -ContentType 'application/json' `
  -Body (ConvertTo-Json @{ code = $code; clientName = "Claude Desktop" })
$result.token
```

Copy the token immediately. Pairing codes are one-time values that expire after
the configured TTL (five minutes by default).

> [!WARNING]
> Treat the token like a password. Do not paste it into chat, screenshots,
> issue reports, shell history, or repository files.

---

## Configure Claude Desktop

Claude Desktop supports MCP servers configured as local processes. LoreBridge
includes a proxy script (`scripts/mcp-proxy.mjs`) that bridges Claude Desktop's
stdio transport to the LoreBridge HTTP endpoint.

Edit `%APPDATA%\Claude\claude_desktop_config.json` on Windows (create the file
if it does not exist) and add the `lorebridge` entry inside `mcpServers`:

```json
{
  "mcpServers": {
    "lorebridge": {
      "command": "node",
      "args": ["C:\\path\\to\\lorebridge\\scripts\\mcp-proxy.mjs"],
      "env": {
        "LOREBRIDGE_URL": "https://<YOUR_DOMAIN>/lorebridge-api/mcp",
        "LOREBRIDGE_TOKEN": "PASTE_TOKEN_HERE"
      }
    }
  }
}
```

Replace `C:\\path\\to\\lorebridge` with the absolute path to your local clone
of the repository. The proxy script requires Node.js 18 or newer.

Fully quit and restart Claude Desktop after saving.

---

## Configure Claude Code

Claude Code (the CLI) supports MCP servers over HTTP with Bearer token
authentication. Add the server once with the `mcp add` command:

```bash
claude mcp add lorebridge \
  --transport http \
  --url "https://<YOUR_DOMAIN>/lorebridge-api/mcp" \
  --header "Authorization: Bearer PASTE_TOKEN_HERE"
```

Verify the server is connected:

```bash
claude mcp list
```

The LoreBridge tools are available in any Claude Code session after this.

---

## Configure Codex

Store the token as a user environment variable:

**Windows (PowerShell):**

```powershell
[Environment]::SetEnvironmentVariable(
  "LOREBRIDGE_CODEX_TOKEN",
  "PASTE_TOKEN_HERE",
  "User"
)
```

**Linux/macOS:**

Add to your shell profile (e.g. `~/.bashrc` or `~/.zshrc`):

```bash
export LOREBRIDGE_CODEX_TOKEN="PASTE_TOKEN_HERE"
```

Close and reopen Codex after setting the variable.

Add this project-scoped configuration to `.codex/config.toml`:

```toml
[mcp_servers.lorebridge]
url = "https://<YOUR_DOMAIN>/lorebridge-api/mcp"
bearer_token_env_var = "LOREBRIDGE_CODEX_TOKEN"
enabled = true
required = false
enabled_tools = [
  "get_world_summary",
  "search_journals",
  "get_journal_page",
  "search_actors",
  "get_actor",
  "search_scenes",
  "get_scene",
  "get_active_scene",
  "get_combat_state",
  "next_turn",
  "set_initiative",
  "end_combat",
  "roll_dice",
  "get_chat_messages",
  "search_assets",
  "resolve_uuid",
  "search_campaign",
  "get_related_documents",
  "search_items",
  "get_actor_inventory",
  "search_session_logs",
  "get_session_log",
  "list_compendiums",
  "search_compendium",
  "get_compendium_entry",
  "propose_journal_update",
  "generate_roll_table",
  "search_roll_tables",
  "list_playlists",
  "search_playlists",
  "list_macro_tools",
  "list_macros",
  "call_macro_tool",
  "check_campaign_health",
  "audit_campaign_consistency",
  "generate_npc",
  "create_actor",
  "update_actor",
  "generate_item",
  "create_item",
  "update_item",
  "generate_encounter",
  "create_encounter",
  "update_scene",
  "get_item",
  "list_folders",
  "browse_folder",
  "search_campaign_semantic",
  "rebuild_semantic_index",
  "generate_npc_dossier_roleplay",
  "generate_npc_dossier_overview",
  "generate_npc_dossier_knowledge",
  "generate_faction",
  "manage_campaign_codex",
]
default_tools_approval_mode = "auto"
```

Restart Codex so it reloads the environment and MCP configuration.

---

## Verify

With the Foundry world open in a GM browser, ask your AI client:

- "How many actors, scenes, and journals are in the loaded world?"
- "Search my Foundry journals for [a location in your world]."
- "Search for NPCs named [a character in your world]."
- "What items is [character name] carrying?"
- "What happened in session 5?"
- "Find the Fireball spell in the compendium."
- "What's the current initiative order in combat?"
- "Roll 4d6 and drop the lowest."
- "What custom tools are available?"
- "Propose an update to the [journal page name] page to add a summary of last session."

The client should call the appropriate LoreBridge tool and return results from
your live world.

---

## Available tools

| Tool | Description |
| --- | --- |
| `get_world_summary` | World identity, game system, and document counts |
| `search_journals` | Full-text journal search with optional `folderId`, `journalId`, and `excludeFolderIds`; results include folder context |
| `get_journal_page` | Retrieve one journal page by ID |
| `get_quest_objectives` | Read the first Campaign Codex quest entry's objectives, nested checklist, and overall status (GM-only) |
| `propose_quest_objectives_update` | Propose a full objective-list replacement for GM review; applying requires Enable AI-Proposed Writes. See [quest objectives](Campaign-Codex-Quest-Objectives). |
| `manage_campaign_codex` | Preview one Campaign Codex folder, record, Location-to-Region relationship, or Location marker operation and send it to Foundry for GM approval. Requires Campaign Codex and **Enable AI-Proposed Writes**. See [Campaign Codex document management](Campaign-Codex-Document-Management). |
| `search_actors` | Search actors by name or description with optional `folderId` and `excludeFolderIds`; results include folder context |
| `get_actor` | Identity, descriptive information, and bounded D&D 5e mechanical state for one actor: AC (value and breakdown), HP (current/max/temp), six ability scores and modifiers, movement speeds, passive perception, senses, spell slots by level with used/remaining counts, limited-use resources, active conditions, and exhaustion level |
| `search_scenes` | Search scenes by name with optional `folderId` and `excludeFolderIds`; results include folder context |
| `get_scene` | One scene with linked journal, map notes, and placed tokens |
| `get_active_scene` | The scene currently viewed by the GM |
| `get_combat_state` | Active encounter round, turn, initiative order, and combatants |
| `next_turn` | Propose advancing the active combat by exactly one turn; requires Controlled Combat Writes and GM approval |
| `set_initiative` | Propose one bounded initiative value for one combatant; requires Controlled Combat Writes and GM approval |
| `end_combat` | Propose ending the active combat through Foundry's destructive confirmation; requires Controlled Combat Writes and GM approval |
| `roll_dice` | Roll Foundry-native dice formulas (`1d20+5`, `4d6kh3`, etc.) |
| `get_chat_messages` | Recent Foundry chat history |
| `search_assets` | Filename search across configured Foundry asset directories |
| `resolve_uuid` | Resolve any Foundry UUID to a normalized document |
| `search_campaign` | Cross-type search across actors, journals, and scenes; accepts `folderId` and `excludeFolderIds` |
| `search_campaign_semantic` | Vector/embedding natural-language search across journals, actors, and session logs; returns cosine-similarity scores. Requires an embedding provider configured on the backend and a built semantic index. See [Local-First Hybrid Search](Local-First-Hybrid-Search). |
| `rebuild_semantic_index` | Build or refresh the semantic embedding index in the background. Pass `incremental: true` to re-embed only changed documents (hash-based, ~1–2 s for a single document). Requires an embedding provider. |
| `get_related_documents` | Documents directly related to a UUID, one hop away |
| `search_items` | Search world items by name or description with optional `folderId` and `excludeFolderIds`; results include folder context |
| `get_actor_inventory` | All items carried by a named actor |
| `search_session_logs` | Keyword search across session log journal pages |
| `get_session_log` | Full text of one session log page |
| `list_compendiums` | Available compendium packs with document type and entry count |
| `search_compendium` | Search compendium indexes by entry name |
| `get_compendium_entry` | A specific compendium entry by pack and entry ID; performs a full async document load for Item, Actor, JournalEntry, and JournalEntryPage entries so the result contains the same bounded field sets as their world counterparts |
| `propose_journal_update` | Propose a journal page content change; GM sees a preview and must approve before anything is written. Requires **Enable AI-Proposed Writes** to be on in module settings. |
| `generate_roll_table` | Ask the AI to generate a themed roll table and propose it for creation in Foundry. GM must approve before the RollTable document is created. Requires an AI provider configured on the backend. |
| `search_roll_tables` | Search existing world roll tables by name or description with optional folder and visibility filters |
| `list_playlists` | List playlists with current playback state, track counts, folder context, and visibility filtering |
| `search_playlists` | Search playlist names with optional folder and visibility filters |
| `list_macro_tools` | List callable GM-authored macro tools with optional `folderId` and `excludeFolderIds` |
| `list_macros` | List all world script macros with folder context and an `isCallable` indicator; accepts optional `folderId` and `excludeFolderIds`; does not execute them |
| `call_macro_tool` | Execute a GM-authored macro tool by name |
| `check_campaign_health` | Scan campaign documents for broken UUID links, missing targets, and empty stubs |
| `audit_campaign_consistency` | Identify contradictions, timeline gaps, and naming inconsistencies with source citations |
| `generate_npc` | Generate a complete D&D 5e NPC stat block from a natural-language description; read-only preview, no write |
| `create_actor` | Create a new actor in Foundry from a stat block; routes through GM approval dialog. Requires **Enable AI-Proposed Writes**. |
| `update_actor` | Propose targeted field edits to an existing actor by UUID; routes through GM approval dialog. Requires **Enable AI-Proposed Writes**. |
| `generate_item` | Generate a D&D 5e item stat block (weapon, spell, feat, consumable, equipment, loot, tool, background, race, container, class, subclass) from a natural-language prompt; read-only preview |
| `create_item` | Create a new item in Foundry from a stat block, optionally placed in an actor's inventory; routes through GM approval dialog. Requires **Enable AI-Proposed Writes**. |
| `update_item` | Propose targeted field edits to an existing item by UUID; routes through GM approval dialog. Requires **Enable AI-Proposed Writes**. |
| `generate_encounter` | Generate a balanced encounter preview — combatants, XP budget, difficulty rating, zone placement hints, and tactical notes — from a natural-language prompt; read-only |
| `create_encounter` | Place a generated encounter onto a scene: resolve actors, place tokens with zone mapping, register combatants, optionally start combat. Routes through GM approval dialog. Requires **Enable AI-Proposed Writes**. |
| `update_scene` | Propose edits to supported scene fields (name, grid, fog, lighting, environment); routes through GM approval dialog. Requires **Enable AI-Proposed Writes**. |
| `get_item` | Retrieve one world item by ID with full bounded D&D 5e mechanical data: weapon properties, damage dice, range, and attack bonus; spell school, level, casting time, range, components, duration, concentration, and ritual flag; feat, feature, and consumable descriptions; container capacity; background and race features; equipment armor class |
| `list_folders` | Return the flat folder tree for a Foundry document type (Actor, Item, JournalEntry, Scene, Macro, RollTable, Playlist) with each folder's ID, name, depth, parent ID, and document count |
| `browse_folder` | Return immediate child folders and bounded document summaries at a given folder ID, or at the root when no folder is specified; enables step-by-step navigation without scanning the entire collection |
| `generate_npc_dossier_roleplay` | Generate AI content for the Campaign Codex NPC Dossier Roleplaying tab (tagline, first impression, voice patterns, conversational approach, at-the-table tips, goals); routes through GM approval before writing. Requires an AI provider and Enable AI-Proposed Writes. |
| `generate_npc_dossier_overview` | Generate AI content for the Campaign Codex NPC Dossier Overview tab (profile tagline, summary bullets, relationships, secrets, player knowledge summary); routes through GM approval before writing. Requires an AI provider and Enable AI-Proposed Writes. |
| `generate_npc_dossier_knowledge` | Generate AI content for the Campaign Codex NPC Dossier Knowledge tab (conditional information, Q&A pairs, knowledge topics, knowledge limits); routes through GM approval before writing. Requires an AI provider and Enable AI-Proposed Writes. |
| `generate_faction` | Generate AI content for a Campaign Codex Group/Faction journal (overview page HTML, goals, history, structure, reputation, secrets, adventure hooks); validates the journal is a CC Group type; routes through GM approval. Requires an AI provider and Enable AI-Proposed Writes. |

Read tools that expose visibility-sensitive Foundry documents accept an optional
`mode` parameter (`"gm"` or `"player"`). In player mode, results are filtered
to documents with Observer or higher world-level ownership. Folder-aware search
and discovery tools accept `folderId` and `excludeFolderIds`; `search_journals`
also accepts `journalId`.

See [Macro Tools](Macro-Tools) for instructions on creating GM-authored tools.
