# Browser console API

LoreBridge exposes a frozen `globalThis.LoreBridge` object in the loaded
Foundry GM browser for local development, diagnostics, and carefully scoped
testing. It contains only explicitly approved LoreBridge capabilities; it is
not an arbitrary Foundry execution API.

For normal use, connect an AI client through the authenticated backend instead.
Console calls run with the permissions of the current browser user, and
GM-authorized capabilities reject non-GM callers.

## Inspect the runtime

Open the Foundry browser developer console and run:

```javascript
LoreBridge.version
LoreBridge.protocolVersion
LoreBridge.settings
LoreBridge.capabilities
LoreBridge.getConnectionStatus()
```

`settings.backendUrl` reports only whether a URL is configured, and
`settings.paired` reports only a boolean. Pairing tokens and provider secrets
are not returned.

## Call an approved read capability

The object exposes the same normalized, bounded read capabilities used by the
adapter. For example:

```javascript
const summary = await LoreBridge.getWorldSummary();
const actors = await LoreBridge.searchActors({ query: "Strahd", limit: 5 });
const page = await LoreBridge.getJournalPage({
  journalId: "JOURNAL_ID",
  pageId: "PAGE_ID",
});
```

See [AI Client Setup](AI-Client-Setup#available-tools) for the capability
catalog and [Capability Reference](https://github.com/Jonwh25/lorebridge/blob/main/docs/CAPABILITIES.md)
for the canonical contracts.

## Generate boxed text

Generation requires a configured backend AI provider:

```javascript
const page = await LoreBridge.getJournalPage({
  journalId: "JOURNAL_ID",
  pageId: "PAGE_ID",
});

const result = await LoreBridge.generateBoxedText({
  content: page.page.text.plainText.slice(0, 2000),
  documentName: page.page.name,
  documentType: "journalPage",
  sourceId: page.sourceId,
  sourceName: page.sourceName,
  tone: "gothic",    // gothic | neutral | heroic | mysterious
  length: "medium",  // short | medium | long
  audience: "players",
});

console.log(result.preview);
```

Provider credentials remain backend environment variables and are never stored
in Foundry or returned by this API. See [Provider Setup](Provider-Setup).

## Write safeguards

The console object also exposes the narrow approval, rejection, and rollback
operations used by LoreBridge's write workflow. They do not provide a generic
document-write API. Normal writes still require feature enablement, an exact
pending proposal, and a valid single-use approval or audit token.

Do not paste untrusted code into the Foundry console. The browser console itself
can execute arbitrary JavaScript even though the LoreBridge API cannot.

## Quest objective proposal fallback

For an existing proposal token, the GM can use
`LoreBridge.approveQuestObjectivesWrite(token)` or
`LoreBridge.rejectQuestObjectivesWrite(token)`. These consume the same single-use
proposal as the approval panel and retain GM/pairing checks; approval also checks
the write setting. They do not accept arbitrary objective data. See
[quest objectives](Campaign-Codex-Quest-Objectives).
