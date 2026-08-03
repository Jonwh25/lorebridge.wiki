# Milestone 10 — MCP Tool Expansion

LoreBridge now provides authenticated MCP clients with live combat, dice, chat, and asset context.

## Tools

- `get_combat_state`: active encounter round, turn, initiative, and combatants. `mode: "player"` omits hidden combatants and hit points.
- `roll_dice`: Foundry-native formulas such as `1d20+5` and `4d6kh3`. `postToChat: true` explicitly creates a public LoreBridge chat card.
- `get_chat_messages`: bounded recent chat history. `mode: "player"` excludes whispers and blind messages.
- `search_assets`: filename search across configured Foundry data assets; returns at most 20 Foundry-relative paths.

## Asset-search setup

Asset search is read-only and runs on the LoreBridge backend. Configure the Foundry `Data` directory on the backend host:

```bash
export LOREBRIDGE_FOUNDRY_DATA_DIR=/path/to/foundry/Data
pm2 restart lorebridge-backend --update-env
pm2 save
```

Search results are relative to the configured directory, for example `Tokens/Creatures/Beast/Giant_Coral_Snake_Large_Beast_01.webp`. Use `folder` to narrow a search, such as `Tokens/Creatures/Beast`. Matching treats spaces, underscores, and punctuation equivalently; result output is capped at 20.
