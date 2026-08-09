# Controlled Combat Writes

LoreBridge can propose three narrowly scoped changes to the active Foundry
combat. These operations are intended for a GM using an authenticated AI client
during live play:

| Tool | Effect |
| --- | --- |
| `next_turn` | Advances the active, started combat by exactly one turn |
| `set_initiative` | Sets one identified combatant to one bounded initiative value |
| `end_combat` | Ends only the active combat after Foundry's destructive confirmation |

## Enable the feature

Combat writes are disabled by default. In Foundry, open **Game Settings →
Configure Settings → Module Settings → LoreBridge Feature Settings**, enable
**Controlled Combat Writes**, and save.

Only an active GM browser can expose or approve these operations. Player Lore
cannot use them.

## Approval flow

1. The AI client asks LoreBridge to propose one exact action and supplies a
   rationale.
2. LoreBridge captures the active combat UUID, round, turn, current combatant,
   complete bounded roster, and initiative values.
3. Foundry opens the LoreBridge combat approval window with the before/after
   preview. The proposal expires after 60 seconds and can be used only once.
4. The GM approves or rejects the proposal. Ending combat also uses Foundry's
   native destructive confirmation.
5. Immediately before mutation, LoreBridge captures the combat again. A changed
   combat, round, turn, roster, or relevant initiative produces a stale result
   and no mutation.
6. LoreBridge reports a bounded audit result in Foundry.

## Example requests

> "Get the current combat state and propose advancing to the next turn because
> the current combatant has finished."

> "Set the selected combatant's initiative to 18 with the rationale 'Correcting
> the recorded initiative roll.'"

> "Propose ending the active combat because the encounter is complete."

Use combatant IDs returned by `get_combat_state` when requesting an initiative
change. Initiative values must be finite and between -1000 and 1000.

## Safety boundaries

- LoreBridge cannot start combat, skip multiple turns, roll initiative
  automatically, change initiatives in bulk, or end every combat in the world.
- Inactive and historical combats cannot be targeted.
- Approval tokens are authenticated, short-lived, single-use, and bound to the
  exact previewed proposal.
- Rejected, expired, reused, mismatched, or stale proposals do nothing.
- LoreBridge exposes no arbitrary Foundry method or JavaScript execution.
- Ending combat does not delete existing chat messages.

## Troubleshooting

If a proposal does not appear, confirm that Controlled Combat Writes is enabled,
the world is open in a GM browser, the LoreBridge adapter is connected, and an
active started combat exists.

"The active combat changed after preview" is an intentional safety result.
Request a fresh proposal against the current tracker state.

For `end_combat`, answer Foundry's native confirmation within 60 seconds. Choosing
**No** leaves combat active and records cancellation without mutation.
