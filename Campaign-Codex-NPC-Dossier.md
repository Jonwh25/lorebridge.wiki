# Campaign Codex NPC Dossier

LoreBridge optionally integrates with [Campaign Codex](https://foundryvtt.com/packages/campaign-codex) to add four structured NPC Dossier tabs to every Campaign Codex NPC journal. The integration is disabled automatically when Campaign Codex is absent.

## Requirements

- Campaign Codex installed and enabled in your Foundry world
- LoreBridge v0.24.0 or newer
- The **Campaign Codex NPC Dossier** toggle enabled in LoreBridge Settings → Features (default: on)

## What it adds

When active, LoreBridge registers four Campaign Codex widgets that appear as sidebar tabs on every NPC journal:

| Tab | Contents |
|-----|----------|
| **LB: NPC Info** | Source book and page, stat block reference, discovery region and location, race, alignment, sex/gender, age, height, weight, eyes, hair, occupation |
| **LB: NPC Profile** | Player knowledge summary, profile tagline, overview bullets, relationship entries, GM Secrets list |
| **LB: NPC Roleplaying** | First impression, personality, motivation, fear, mannerisms, voice/speech, conversational approach, at-the-table guidance, current goals |
| **LB: NPC Knowledge** | Conditional information, Q&A entries, general knowledge statements, knowledge limits |

All four tabs share a single data store (`lorebridge.npcDossier` flag on the journal). Editing any section updates the same underlying object — there is no sync step.

## GM Secrets

The Profile tab includes a repeatable **GM Secrets** list. Each entry has a heading and a text body. In the read view, all entries are rendered inside a single native Foundry secret block — the gold-bordered block with a Reveal button that players cannot see. Secret headings are styled in gold uppercase to match other dossier labels.

Players never see secret content, and it is excluded from player-safe LoreBridge context (e.g., Player Lore queries).

## Auto-add behavior

LoreBridge automatically adds all four widgets and the three custom sidebar tabs to NPC journals:

- **Existing NPC journals** — injected 2 seconds after Foundry finishes loading. Already-present widgets and tabs are not duplicated.
- **New NPC journals** — injected within 500 ms of the journal being created or updated with a Campaign Codex NPC sheet type.

NPC journals are identified by `getFlag("campaign-codex", "type") === "npc"`, with a fallback check on the sheet class.

## Enabling and disabling

The **Campaign Codex NPC Dossier** toggle in LoreBridge Settings → Features controls the entire integration:

- **On** (default): widgets are registered and auto-added on startup.
- **Off**: widget registration and auto-add are skipped entirely. LoreBridge loads normally and all other features continue to work.

Changing this setting triggers a reload dialog. You must reload Foundry for the change to take effect.

> **Data is preserved when disabled.** Turning the feature off does not delete any dossier data. All content stored in the `lorebridge.npcDossier` flag remains on the journal and is fully restored when the feature is re-enabled and Foundry is reloaded.

Complete export to ordinary GM-only journal pages is deferred backlog work ([#260](https://github.com/Jonwh25/lorebridge/issues/260)), not a delivered feature. Its future scope preserves original flags and excludes deletion and re-import. Re-enable the integration to recover widget access. GitHub Markdown export does not include every dossier field and is not a lossless dossier backup.

## How LoreBridge uses dossier data

When a GM queries or generates NPC context (roleplay, profile generation, `/lb npc`, `@NPC` mention responses), LoreBridge checks for a dossier flag on the relevant Campaign Codex journal. When present, dossier data takes precedence over the legacy LoreBridge NPC Profile for that NPC. The context is bounded and source-attributed as with all LoreBridge retrieval.

Player-safe context strips all GM secret content, conditional entries marked secret, and Q&A entries with `visibility: "secret"`.

## Troubleshooting

**Widgets do not appear on an NPC journal**

- Confirm Campaign Codex is installed and enabled.
- Confirm the journal has the Campaign Codex NPC sheet type (check its Configuration tab).
- Confirm the LoreBridge **Campaign Codex NPC Dossier** toggle is on in LoreBridge Settings → Features, and that you reloaded after changing it.
- Open the browser console and look for LoreBridge log lines starting with `LoreBridge | CC`. Any error there will identify the cause.
- If the journal was created before LoreBridge loaded, the 2-second startup auto-add may not have fired. Reload Foundry or trigger a world reload.

**Widgets appear but the save button does nothing**

- Check the browser console for errors from the widget's `saveData` call.
- Confirm the GM has Owner permission on the journal.

**The Campaign Codex toggle is missing from LoreBridge settings**

- This means LoreBridge v0.24.0 or newer is not installed. Update via Foundry's Add-on Modules manager using the stable manifest URL.
