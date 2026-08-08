# Local-first hybrid search

LoreBridge 0.19.0 improves campaign search by combining three local layers:

1. Spotlight Omnisearch metadata candidates for document names, journal pages,
   table-of-contents headings, and compendium entry names.
2. Foundry VTT v14 native collection search for live world-document names.
3. LoreBridge's existing bounded scanners for journal bodies, actor biographies,
   item descriptions, scene metadata, excerpts, ranking, and citations.

Spotlight Omnisearch 4.0.2 or newer is required and must be enabled in the
world. Dig Down remains optional and LoreBridge never calls its globals, cache,
or fuzzy-search implementation.

## Safety and permissions

Spotlight results are hints, not trusted documents. LoreBridge extracts only a
supported document type and UUID, resolves the UUID again against current
Foundry state, and rejects missing, deleted, renamed, inaccessible, or wrong-type
candidates. It never invokes Spotlight actions, macros, utilities, callbacks,
settings, or keybindings.

After resolution, the normal LoreBridge controls still apply:

- GM authorization and feature gates
- Player Lore publication and effective all-player permissions
- active Context Profile document types, visibility, and maximum-document limit
- global and profile-level compendium exclusions
- bounded text, result counts, excerpts, ranking, and source attribution

## Index lifecycle

If Spotlight's index is empty, unavailable, or rebuilding, LoreBridge continues
with Foundry-native search and its existing scanners. It may request one
non-blocking Spotlight rebuild during the browser lifecycle, but does not force a
cold rebuild for every query.

## File search

LoreBridge does not use Spotlight's file index and does not change Spotlight or
Dig Down settings. The existing `search_assets` capability is unchanged. When
Dig Down already maintains file discovery for a large world, keep Spotlight file
search disabled to avoid a duplicate large index.

## Troubleshooting

If exact-name results are missing:

1. Confirm Spotlight Omnisearch 4.0.2 or newer is installed and enabled.
2. Reload the Foundry world and allow Spotlight's index to finish building.
3. Confirm the source still exists and is permitted by the active Context
   Profile, Player Lore configuration, and compendium exclusions.
4. Retry the query. Content-body searches should remain available while the
   Spotlight index rebuilds.

If a no-context question returns "The lore is silent on that particular
mystery," no authorized matching source remained and LoreBridge intentionally
did not call the AI provider.
