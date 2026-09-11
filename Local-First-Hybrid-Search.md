# Local-first hybrid search

LoreBridge combines three keyword-based local layers for the `search_campaign`
family of tools, and adds an optional vector/embedding layer for
natural-language semantic search.

## Keyword search layers (always available)

1. Spotlight Omnisearch metadata candidates for document names, journal pages,
   table-of-contents headings, and compendium entry names.
2. Foundry VTT v14 native collection search for live world-document names.
3. LoreBridge's existing bounded scanners for journal bodies, actor biographies,
   item descriptions, scene metadata, excerpts, ranking, and citations.

Spotlight Omnisearch 4.0.2 or newer is required and must be enabled in the
world. Dig Down remains optional and LoreBridge never calls its globals, cache,
or fuzzy-search implementation.

## Semantic search (opt-in, requires embedding provider)

`search_campaign_semantic` performs vector-similarity search over an
embedding index built from journals, actors, and session logs. It answers
natural-language questions that share no keywords with the source material —
for example "who is afraid of fire?" or "where did the party first hear about
the amber vaults?" — and returns cosine-similarity scores alongside excerpts
and source citations.

### Requirements

Configure one embedding provider on the backend:

| Provider | Environment variable | Recommended model |
| --- | --- | --- |
| Ollama (local, no key) | `OLLAMA_BASE_URL=http://localhost:11434` | `nomic-embed-text` |
| OpenAI / compatible | `OPENAI_API_KEY` (+ optional `OPENAI_BASE_URL`) | `text-embedding-3-small` |

Ollama `nomic-embed-text` is recommended: it runs locally on modest hardware
(~500 MB RAM), requires no API key, and produces 768-dimensional embeddings
that score 0.65–0.70 on rich narrative text.

Pull the model once before indexing:

```bash
ollama pull nomic-embed-text
```

### Building the index

Call `rebuild_semantic_index` from any MCP client once the embedding provider
is configured and the Foundry world is open:

```
rebuild_semantic_index()
```

The rebuild runs in the background without blocking the Foundry adapter
WebSocket. Progress is logged to the backend console in batches. A world with
~1,900 items takes roughly 25 minutes with Ollama on CPU.

#### Incremental updates

For routine maintenance — after adding or editing a few documents — use
`incremental: true`:

```
rebuild_semantic_index(incremental: true)
```

Incremental mode computes a SHA-256 content hash for each document and
re-embeds only those whose hash has changed since the last build. A
formatting-only change produces zero embedding calls; a prose edit to one
document out of 1,900 produces one call and completes in ~1–2 seconds.

### Querying

```
search_campaign_semantic(query: "who is afraid of fire?")
search_campaign_semantic(query: "locations connected to the amber vaults", limit: 5)
```

Results include document ID, name, type, similarity score, and a bounded
excerpt. Scores range from 0.0 to 1.0; useful results typically score 0.60 or
higher on well-indexed text.

## Safety and permissions

Keyword search and semantic search both pass through the same LoreBridge
permission and safety controls:

- GM authorization and feature gates
- Player Lore publication and effective all-player permissions
- active Context Profile document types, visibility, and maximum-document limit
- global and profile-level compendium exclusions
- bounded text, result counts, excerpts, ranking, and source attribution

Spotlight results are hints, not trusted documents. LoreBridge extracts only a
supported document type and UUID, resolves the UUID again against current
Foundry state, and rejects missing, deleted, renamed, inaccessible, or
wrong-type candidates. It never invokes Spotlight actions, macros, utilities,
callbacks, settings, or keybindings.

## Index lifecycle

If Spotlight's index is empty, unavailable, or rebuilding, LoreBridge continues
with Foundry-native search and its existing scanners. It may request one
non-blocking Spotlight rebuild during the browser lifecycle, but does not force
a cold rebuild for every query.

The semantic index persists in `lorebridge-data/semantic-index.json` in the
backend data directory. If the file is deleted, a full `rebuild_semantic_index`
is required. The index is not shared between worlds; rebuild after switching
worlds.

## File search

LoreBridge does not use Spotlight's file index and does not change Spotlight or
Dig Down settings. The existing `search_assets` capability is unchanged. When
Dig Down already maintains file discovery for a large world, keep Spotlight file
search disabled to avoid a duplicate large index.

## Troubleshooting

**Exact-name results are missing:**

1. Confirm Spotlight Omnisearch 4.0.2 or newer is installed and enabled.
2. Reload the Foundry world and allow Spotlight's index to finish building.
3. Confirm the source still exists and is permitted by the active Context
   Profile, Player Lore configuration, and compendium exclusions.
4. Retry the query. Content-body searches remain available while the Spotlight
   index rebuilds.

**`search_campaign_semantic` returns an error or empty results:**

1. Confirm the embedding provider is running (`ollama list` or check the API
   key).
2. Confirm `rebuild_semantic_index` has been called at least once with the
   world open.
3. Check backend logs for embedding errors or timeouts.
4. If the index file is corrupted, delete `lorebridge-data/semantic-index.json`
   and run a full `rebuild_semantic_index`.

**If a no-context question returns "The lore is silent on that particular
mystery,"** no authorized matching source remained and LoreBridge intentionally
did not call the AI provider.
