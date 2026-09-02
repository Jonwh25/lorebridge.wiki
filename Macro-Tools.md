# Macro Tools

GM-authored Foundry script macros can be published as MCP tools. Once
published, AI clients discover them via `list_macro_tools` and invoke them via
`call_macro_tool` — alongside the built-in LoreBridge tools.

AI clients can also call `list_macros` to inventory every world script macro.
That read-only result includes folder context and `isCallable`; it does not make
an unconfigured macro executable. Both discovery tools accept an optional
`folderId` filter.

This lets you extend LoreBridge with campaign-specific or system-specific
capabilities without modifying backend code.

---

## How it works

LoreBridge scans GM-owned script macros for a `const loreBridgeTool = { ... }`
declaration at the top level of the script body. Any macro that contains this
declaration is automatically exposed as an MCP tool when the AI client calls
`list_macro_tools`.

---

## Defining a macro tool

### Step 1 — Create a script macro

In Foundry, open the **Macros** directory and create a new **Script** macro.

### Step 2 — Add the loreBridgeTool declaration

At the top of the script body, define a `const loreBridgeTool` object with
three fields:

```javascript
const loreBridgeTool = {
  name: "random_encounter",
  description: "Generate a random encounter appropriate for the party's current location and level.",
  parameters: {
    type: "object",
    properties: {
      location: {
        type: "string",
        description: "The type of location: dungeon, forest, town, or road."
      },
      partyLevel: {
        type: "number",
        description: "Average party level, used to scale the encounter difficulty."
      }
    },
    required: ["location"]
  }
};

// Your actual macro logic below
const location = loreBridgeArgs?.location ?? "dungeon";
const partyLevel = loreBridgeArgs?.partyLevel ?? 5;

const encounters = {
  dungeon: ["Giant Spider (CR 1)", "Goblin Ambush (CR 2)", "Zombie Horde (CR 3)"],
  forest: ["Dire Wolf Pack (CR 2)", "Bandit Camp (CR 3)", "Green Dragon Wyrmling (CR 2)"],
  town: ["Thieves' Guild Contact", "City Guard Patrol", "Disguised Doppelganger"],
  road: ["Bandit Toll", "Wandering Merchant (NPC)", "Refugee Family (quest hook)"],
};

const list = encounters[location] ?? encounters.dungeon;
const pick = list[Math.floor(Math.random() * list.length)];

return `${pick} — suitable for level ${partyLevel} characters.`;
```

### Step 3 — Test the macro manually

Run the macro in Foundry to confirm it executes without errors. Macro errors
surfaced through `call_macro_tool` return as tool errors to the AI client, so
fixing them in advance avoids confusing failures.

---

## Declaration fields

| Field | Required | Description |
| --- | --- | --- |
| `name` | Yes | Tool identifier used in `call_macro_tool`. Must be unique across all exposed macros. Lowercase with underscores recommended. |
| `description` | Yes | Human-readable description shown to the AI client when it discovers tools. Write this for the AI — it is used to decide when to call the tool. |
| `parameters` | No | JSON Schema object describing accepted arguments. Omit if the macro takes no arguments. |

If two macros share the same `name`, only the first one found is exposed. Names
are case-sensitive.

---

## Receiving arguments

Arguments passed by the AI client are available as `loreBridgeArgs` inside the
macro body:

```javascript
const loreBridgeTool = {
  name: "lookup_faction_standing",
  description: "Return the party's current standing with a named faction.",
  parameters: {
    type: "object",
    properties: {
      faction: { type: "string", description: "Faction name, e.g. 'Harpers' or 'Zhentarim'." }
    },
    required: ["faction"]
  }
};

const faction = loreBridgeArgs?.faction;
if (!faction) return "No faction specified.";

// Look up standing in a world flag or journal
const standings = game.settings.get("lorebridge", "factionStandings") ?? {};
const standing = standings[faction] ?? "Unknown";

return `The party's standing with the ${faction} is: ${standing}.`;
```

`loreBridgeArgs` is `undefined` when no arguments are passed, so always use
optional chaining (`?.`) or provide a default.

---

## Return values

The macro result is converted to a string and returned to the AI client:

- A returned **string** is sent as-is.
- A returned **object** is serialized with `JSON.stringify`.
- `undefined` or `null` returns `"Macro completed successfully with no return value."`
- Any **thrown error** is caught and returned as a tool error; the AI client
  receives the error message.

---

## Ownership

Only macros owned by the currently connected GM are exposed. Player-owned
macros are never included in `list_macro_tools` output regardless of visibility.

---

## Examples

### No-argument macro

```javascript
const loreBridgeTool = {
  name: "current_weather",
  description: "Return the current in-world weather conditions.",
};

const weather = game.settings.get("lorebridge", "currentWeather") ?? "Clear skies";
return weather;
```

### Macro that queries a journal

```javascript
const loreBridgeTool = {
  name: "get_faction_info",
  description: "Return lore about a named faction from the Factions journal.",
  parameters: {
    type: "object",
    properties: {
      faction: { type: "string", description: "Exact faction name as it appears in the journal." }
    },
    required: ["faction"]
  }
};

const factionName = loreBridgeArgs?.faction;
if (!factionName) return "No faction name provided.";

const journal = game.journal.getName("Factions");
if (!journal) return "Factions journal not found.";

const page = journal.pages.getName(factionName);
if (!page) return `No page found for faction '${factionName}'.`;

return page.text?.content?.replace(/<[^>]+>/g, "") ?? "Page has no text content.";
```

---

## Discovering and invoking macro tools

Ask your AI client:

> *"What custom tools are available?"*

The client calls `list_macro_tools` and shows you the names and descriptions of
all exposed macros.

To inspect all script macros, including those not configured as tools, ask:

> *"List the world macros and tell me which ones are callable."*

The client calls `list_macros`. Only entries with `isCallable: true` can be
passed to `call_macro_tool`.

> *"Use the random_encounter tool with location: forest and party level 6."*

The client calls `call_macro_tool` with the tool name and arguments, then
returns the result in the conversation.

---

## Security notes

- Macro tools execute with full Foundry API access — treat them the same as any
  other script macro you run as GM
- Only GMs can expose and invoke macro tools (the remote integration requires a
  paired GM browser)
- The AI client cannot call a macro that does not have a `loreBridgeTool`
  declaration; arbitrary macro execution is not possible
