# Player Lore Assistant

The Player Lore Assistant lets players ask campaign questions in Foundry chat
using only lore that the GM has explicitly published and the player can
currently view. It is read-only and disabled by default.

## Security model

Every player question must pass two independent checks:

1. The journal is selected in the GM-managed Player Lore publication list.
2. The requesting player currently has Foundry Observer permission or higher.

Both checks run for every request. Removing a journal from the publication
list, lowering its Foundry ownership, or disabling the feature takes effect on
the next question. No search index needs to be rebuilt.

Player requests are sent through the Foundry module socket to the connected GM
browser. The GM browser performs the backend request, so players never receive
the LoreBridge client token. Player Lore does not expose writes, custom macros,
GM retrieval, generation utilities, or arbitrary JavaScript execution.

## GM setup

1. Open **Game Settings → Configure Settings → Module Settings**.
2. Open **Configure Features**.
3. Enable **Player Lore Assistant** and save.
4. Give players Observer permission or higher on each journal you intend to
   publish. The journal's Ownership Configuration must make it player-visible.
5. Open **Configure Player Lore**.
6. Select the player-visible journals LoreBridge may use and save.

Only journals that are both player-visible and selected are eligible. If no
eligible journals exist, LoreBridge warns the GM instead of publishing hidden
content.

## Player use

Players ask questions in Foundry chat:

```text
/lb Tell me about Sir Sonnet
/lb ask What does the party know about the Amber Temple?
```

Both forms use the Player Lore Assistant for non-GM users. Successful answers
are posted to public chat, identify the player who asked, and cite the visible
Foundry sources used. If no published source matches, LoreBridge responds:

> The lore is silent on that particular mystery.

That no-results response is produced without calling the configured AI provider.

## Revoking access

Use any of these controls when lore should no longer be available:

- Clear **Player Lore Assistant** in **Configure Features** to remove the player
  entry point entirely.
- Clear a journal in **Configure Player Lore** to unpublish it from LoreBridge.
- Change the journal's Foundry ownership to remove the player's view permission.

The next request uses the new settings. Previous public chat messages are not
automatically deleted; remove them through Foundry chat moderation if needed.

## Troubleshooting

### Configure Player Lore shows no journals

The publication dialog lists only player-visible journals. Set the intended
journal's default ownership to Observer or higher, then reopen the dialog.

### Players see that Player Lore is unavailable

Confirm **Player Lore Assistant** is enabled in **Configure Features** and that
a GM browser is connected to the LoreBridge backend.

### A question returns no lore

Confirm the relevant journal is published, the player can view it, and the
question contains a name or phrase present in the journal. Player Lore uses
bounded keyword retrieval rather than unrestricted world access.

### The answer appears publicly

That is expected for player questions so the table can share the answer and
avoid duplicate AI requests. GM `/lb` answers remain whispered to the GM.

## Current limits

- Published sources are world journals; compendium entries are not included.
- Player Lore has no persistent player question history.
- Discord and other external chat adapters are deferred.
- Rate limiting is not currently built into `/lb` player questions.
