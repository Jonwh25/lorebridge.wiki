# Using LoreBridge with your AI

Once LoreBridge is connected, your AI client can answer questions, look things
up, write content, roll dice, and propose journal updates — all using the live
content from your Foundry world.

This page shows real examples of how to get the most out of it at every stage
of your game.

LoreBridge 0.19.0 uses [local-first hybrid search](Local-First-Hybrid-Search):
Spotlight Omnisearch and Foundry-native name candidates are live-resolved and
combined with LoreBridge's existing bounded content search. This improves exact
and partial name discovery without weakening permissions or replacing body-text
search.

---

## Session prep

These are the questions you'd normally spend 20 minutes digging through notes
to answer. Ask them while you're getting ready for the session.

**Get a full briefing on an NPC**
> *"Tell me everything about Strahd. Personality, goals, what he wants from the players, and where things stand after last session."*

**Catch up on the story so far**
> *"Summarize the last four sessions in a few bullet points. Focus on what the players discovered, who they made enemies of, and what they still haven't followed up on."*

**Preview a location before they arrive**
> *"The party is heading to the Village of Barovia tonight. What do I have in my journals about it — layout, key NPCs, any notes I've written about mood or secrets?"*

**Find a thing you half-remember writing**
> *"I wrote something about a hidden passage in the basement of the Death House. Can you find it?"*

**Check party readiness**
> *"What level is the party, and what are they carrying? I want to know if they have anything that could hurt Strahd before we start."*

---

## Mid-session lookups

These work best when you're at the table and a player does something you didn't
expect.

**Quick lore lookup**
> *"The players just found a symbol carved above the door. It looks like a sun with an eye in the center. Search my journals for anything matching that."*

**NPC details on the fly**
> *"Remind me who Ismark Kolyanovich is. Relationship to Ireena, personality, what he's asked the players to do."*

**Check a character's current mechanical state**
> *"What's Ireena's current HP and AC? Does she have any conditions right now?"*

> *"How many spell slots does Rictavio have left? What movement speeds does he have?"*

`get_actor` returns a normalized mechanical snapshot: AC with breakdown, current
and max HP, all six ability scores and modifiers, movement speeds, passive
perception, senses, spell slots by level with used/remaining counts, limited-use
feature and item resources, active conditions, and exhaustion level.

**Scene context**
> *"What's currently active in the Amber Temple scene? Any notes I've pinned to the map?"*

**Check what the party knows**
> *"Have the players encountered Kasimir Velikov before? What do my journals say happened?"*

**Cross-reference a clue**
> *"A player just said their character remembers hearing the name 'Argynvostholt' from someone in Vallaki. Search everything — journals, actors, scenes — and tell me what I have on it."*

**Narrow a search to one folder or journal**
> *"Search only the Vallaki actor folder for names containing 'guard'."*

> *"Search this journal for references to the Amber Temple."*

Journal, actor, scene, and item searches return their Foundry folder context and
accept an optional folder ID. Journal search also accepts a journal ID, so an AI
client can combine full-text search with a precise Foundry scope.

**Semantic natural-language search (requires embedding provider)**
> *"Which NPCs are described as being afraid of fire?"*

> *"What locations are connected to the amber vaults?"*

> *"Find everything in my campaign about betrayal and broken oaths."*

When an embedding provider is configured and the index is built, `search_campaign_semantic`
answers these conceptual queries even when the exact words "afraid of fire"
or "amber vaults" do not appear verbatim in the source. Results include
similarity scores; scores above 0.60 are generally relevant.

To build or update the index:
> *"Rebuild the semantic index."*

> *"Run an incremental semantic index update."*

See [Local-First Hybrid Search](Local-First-Hybrid-Search) for setup instructions.

**Navigate folders before searching**
> *"Show me the top-level actor folders in my world so I can pick one to search."*

> *"Browse the NPCs folder and show me what actors are inside it."*

`list_folders` returns the complete folder tree for a document type — IDs,
names, depths, parent IDs, and document counts — so you can identify a folder
ID for scoped searches or `browse_folder`. `browse_folder` returns child folders
and document summaries at a given folder, or at the root when no folder is
specified, enabling step-by-step navigation without scanning the full collection.

**Retrieve a world item's full stats**
> *"What are the full stats for the Flame Tongue longsword in my world?"*

> *"What spell components and casting time does the Fireball item entry have?"*

`get_item` returns bounded D&D 5e mechanical data for a world item — weapon
damage, properties, and range; spell school, level, and components; feat and
feature text; equipment AC; consumable effects; and more. Use `search_items` to
find the ID first, then `get_item` for the full entry.

**Look up a compendium entry's full content**
> *"Get the full text and stats for the Beholder entry in the Monster Manual compendium."*

`get_compendium_entry` now performs a full document load, so Item, Actor,
JournalEntry, and JournalEntryPage compendium entries return the same bounded
field sets as their world counterparts rather than truncated index data.

**Find existing tables and current audio context**
> *"Find roll tables whose name or description mentions wilderness encounters."*

> *"Which playlists are currently playing, and which folders are they in?"*

`search_roll_tables` discovers existing tables without rolling or changing them.
`list_playlists` and `search_playlists` report current playback state and track
counts but cannot play, stop, or advance audio.

---

## Player questions in Foundry

The optional [Player Lore Assistant](Player-Lore-Assistant) lets players ask
questions with `/lb <question>` or `/lb ask <question>`. Answers can use only
journals that the GM explicitly published and that every non-GM world user can
currently view in Foundry. Player answers appear in public chat with source
citations so the table can see both the answer and its basis.

This is separate from the GM assistant. Players cannot use it to invoke writes,
macros, generation utilities, or hidden campaign retrieval.

---

## Combat and dice

**Check initiative and turn order**
> *"What's the current initiative order? Whose turn is it?"*

**Look up a combatant**
> *"Who's the goblin boss in this fight? What's his HP and AC?"*

**Propose a controlled combat action**
> *"Advance the active combat to the next turn because the current combatant has finished."*

> *"Set this combatant's initiative to 18 to correct the recorded roll."*

> *"End the active combat because the encounter is complete."*

These three writes are disabled by default and require a short-lived, single-use
GM approval against an unchanged combat snapshot. Ending combat also uses
Foundry's native destructive confirmation. See [Controlled Combat Writes](Controlled-Combat-Writes).

**Roll dice**
> *"Roll initiative for a group of four goblins."*

> *"Roll 4d6 and drop the lowest four times for ability scores."*

> *"Roll a DC 15 Perception check using a +4 modifier."*

Dice are rolled by Foundry itself using its native formula engine, so results
are consistent with what your players see at the table.

---

## Campaign Codex document management

**Organize Campaign Codex records safely**

> *"Rename the Village of Barovia Location to Old Village of Barovia and explain that this matches my campaign notes."*

> *"Move this Campaign Codex journal into the Vallaki folder. Preview it for my approval first."*

> *"Link the Blood on the Vine Tavern Location to the Village of Barovia Region."*

`manage_campaign_codex` previews one operation and sends it to a GM-only
approval window in Foundry. The window shows the before/after result, rationale,
and clear Approve Once or Reject actions. Each proposal expires after five
minutes and is invalidated if the affected Foundry state changes before approval.

See [Campaign Codex document management](Campaign-Codex-Document-Management) for
the supported operations and requirements.

---

## AI Combat Narrator

The Combat Narrator generates a short dramatic sentence whenever a meaningful
hit, critical, or killing blow lands during active combat. It fires automatically
from Foundry's actor update hook — no chat commands needed.

### Enable and configure

Open **LoreBridge Settings → Combat**. Three dropdowns control the narrator:

| Setting | Options |
| --- | --- |
| **Mode** | Off / NPCs Only / All Combatants |
| **Style** | Dramatic / Gritty / Humorous / Heroic / Gothic Horror |
| **Narrator Voice** | Any ElevenLabs voice, or Off for text-only |

All settings take effect immediately — no Foundry reload required.

**Gothic Horror** style is tuned for dark, dread-filled campaigns like Curse of
Strahd, producing prose steeped in the macabre and ancient evil.

### How it works

- **Hits and crits**: a short flavor sentence appears in chat inside a styled
  dark-red card.
- **Killing blows**: a distinct sentence with a finality tone is generated when
  the target drops to 0 HP.
- **Healing and zero-damage events** are silently skipped.
- **Player-owned PCs** are referred to by first name only ("Syrren", not "Syrren
  Dark"). NPCs use their full name ("Gibbering Mouther").
- **TTS**: when a Narrator Voice is chosen, the sentence is spoken aloud via
  ElevenLabs using that voice. Requires `ELEVENLABS_API_KEY` on the backend and
  the Starter plan (not the free tier).

### Per-NPC voice profiles

Each NPC can have its own dedicated ElevenLabs voice for read-aloud and TTS
responses. Assign a voice from the **NPC Workspace → Voice & AI** sidebar
section. The assigned voice is used whenever that NPC speaks via `@mention`
chat triggers. If no voice is assigned, TTS falls back to the world-level default.

The Combat Narrator uses its own **Narrator Voice** setting rather than the
attacker's NPC voice.

---

## Generating content

LoreBridge can ask the AI to write new content using your world as context. The
AI reads your existing notes before it writes, so the output fits what you've
already established. Requires an AI provider configured on the backend — see
[Provider setup](Provider-Setup).

**Room descriptions (read-aloud boxed text)**
> *"Write me a gothic, atmospheric description of the entrance hall of Castle Ravenloft. Use whatever is in my journal about the layout and mood. Keep it to about three sentences for reading aloud."*

> *"Give me a short, eerie description of the Amber Temple's main chamber. Players are entering for the first time. Heroic tone, medium length."*

**NPC dialogue prompts**
> *"I need something for Strahd to say when he first addresses the players at dinner. He's cordial but menacing. Three or four lines."*

**Session hooks**
> *"Based on where the players left things last session, suggest three possible ways to open tonight. Give me a hook for each one."*

**Roll tables**
> *"Generate a loot table with 10 entries for a level 5 dungeon. Gothic atmosphere."*

> *"Create a d8 table of rumors the players might hear in a seedy tavern."*

The AI generates the table and sends an approval request to Foundry. A dialog
appears showing all the entries — click **Approve** to create the RollTable
document in your world.

### In-Foundry generation controls

| Where | Control | Result |
| --- | --- | --- |
| Journal page header | Feather icon | Read-aloud boxed text appended to the active page after review |
| Session log header | Scroll icon | Second-person narrative recap |
| Session log header | Wizard-hat icon | Lazy DM session prep saved to the "Lazy DM Prep" journal |
| Session log header | Users icon | Player-safe Discord-formatted Party Recap with copy and download |
| NPC actor header | Portrait icon | AI portrait preview with Apply, Regenerate, and Discard |
| NPC actor ⋮ menu | NPC Workspace | Full independently generated and editable NPC profile |
| Create Actor dialog | Generate Full Stat Block with AI | Previewed D&D 5e NPC and embedded actions |
| Scene sheet header | Dice icon | Encounter hooks grounded in the scene and linked sources |
| Journal page footer | Question input | Inline question answering grounded in the active page |

### Foundry chat commands

Ask a GM-only campaign question:

```text
/lb Who is Strahd and where did the party last see him?
```

Start and end a private in-character conversation grounded in an actor's
biography:

```text
/lb roleplay Strahd von Zarovich
/lb What do you want from us?
/lb end
```

Generate a city/location profile or a cast of NPCs grounded in existing
campaign lore:

```text
/lb city a corrupt port city on the edge of a cursed forest
/lb npcs 5 the village of Barovia
```

The preview can be saved as a page in the "Generated Locations" or "Generated
NPCs" journal. `/lb npcs` defaults to five NPCs and accepts a leading count up
to ten.

---

## External world building (v0.32.0+)

Build complete NPCs, items, and encounters from your AI client and push them into Foundry through the standard GM approval flow — without opening the Foundry UI.

All write operations require **Enable AI-Proposed Writes** to be on in module settings and route through a single-use GM approval dialog.

### Generate and create an NPC

```
"Generate a vampire spawn named Esmeralda — charismatic but predatory, CR 5. Create her as a Foundry actor."
```

The AI calls `generate_npc` to produce a D&D 5e stat block (ability scores, AC, HP, speed, skills, traits, actions), then `create_actor` to send it to Foundry. A preview dialog appears in Foundry; the GM clicks **Approve** to create the actor.

To update an existing actor:

```
"Update the actor Esmeralda — change her HP to 82 and add the Misty Escape trait."
```

### Generate and create an item

`generate_item` supports 12 D&D 5e item types: weapon, spell, feat, consumable, equipment, loot, tool, background, race, container, class, and subclass.

```
"Generate a cursed longsword called the Blade of Sorrow — a +1 weapon that deals an extra 1d6 necrotic damage and can't be dropped."

"Create a Haunted Noble background for D&D 5e with Arcana and History proficiencies."

"Generate a Lycanthrope subclass for the Druid class."
```

Add `actorId` to place the item directly in a character's inventory:

```
"Generate a potion of healing and add it to Thalindra's inventory."
```

### Generate and create an encounter

```
"Build a Hard encounter for a level 5 party of 4 in a swamp. Include undead and use the Mire scene."
```

The AI calls `generate_encounter` for a preview — combatants, quantities, XP budget, difficulty rating, zone placement hints, and tactical notes. After GM review, `create_encounter` places tokens on the scene, registers combatants, and optionally starts combat.

### Edit a scene

```
"Update the Mire scene — change the grid size to 100 and enable fog exploration."
```

`update_scene` generates a JSON diff for supported fields (name, nav visibility, grid type/size/units, fog exploration, global illumination, environment description) and shows a preview before applying the change.

### Scope searches with excludeFolderIds

All MCP search tools (`search_journals`, `search_actors`, `search_scenes`, `search_items`, `search_roll_tables`, `search_campaign`, `list_macro_tools`, `list_macros`) accept an optional `excludeFolderIds` array. Documents in those folders are omitted from results — useful for keeping archive or trash folders out of AI context.

```
"Search my journals for the Amber Temple — exclude the Archive folder."
```

---

## Custom macro tools

If your GM has set up custom LoreBridge macro tools, you can ask the AI to use
them. See [Macro Tools](Macro-Tools) for how to create them.

**Discover what tools are available**
> *"What custom tools do you have access to in this world?"*

**Use a custom tool**
> *"Use the random_encounter tool. The party is in a forest at level 6."*

> *"Run the faction_standing tool for the Harpers."*

---

## Updating your journals

When you want the AI to actually write something into your Foundry world, use a
`propose_journal_update` request. The AI prepares the change, and a dialog
appears in Foundry showing a character-level diff of exactly what will be
added or changed. Nothing happens until you click **Approve**. A **Rollback**
button appears after approval if you change your mind — no backup required.

Requires **Enable AI-Proposed Writes** to be turned on in the module's Feature
Settings.

**Adding notes after the session**
> *"Update my Blue Water Inn journal page. Add a note that the players burned down the kitchen during the fight with the werewolf and are now banned from the common room. Append it under a new heading called 'Player History'."*

**Refining NPC descriptions**
> *"The Strahd actor description is pretty bare. Update it with the personality notes from my Strahd journal page — his obsession with Ireena, his boredom with immortality, his respect for strong adversaries. Keep the existing text and add to it."*

**Writing new content into an existing journal**
> *"I want to add a new section to my Castle Ravenloft journal called 'The Chapel'. Write a paragraph describing a ruined chapel where the players can see traces of a wedding ceremony that went horribly wrong. Gothic tone."*

When the AI proposes a change you don't want, click **Reject** and tell it what
to do differently. The token expires in five minutes either way, so nothing is
ever written without your say-so.

---

## Campaign backups

Requires the GitHub backup variables to be set on the backend — see
[Campaign backups](Campaign-Backups).

### GitHub Backups (per-category)

The **Session Command Center** has a **GitHub Backups** section with dedicated
buttons for each content category. Configure the destination paths once in
**LoreBridge Settings → Backup Config**, then click a button to back up that
category on demand.

| Button | What it backs up |
| --- | --- |
| Backup NPCs | All NPC actors as Markdown files |
| Backup Players | All player character actors as Markdown files |
| Backup Journals | Non-CC, non-session-log journals as Markdown files |
| Backup Macros | All world macros as `.js` files |
| Backup Session Logs | All session log pages as Markdown files |

**Folder picker:** actor and journal backups open a scrollable dialog showing
all Foundry folders with checkboxes — all checked by default. Select All /
Select None shortcuts are available. Selecting a parent folder automatically
includes all descendant subfolders (recursive). Click **Backup** to proceed or
**Cancel** to abort with no network activity.

**Progress dialog:** a live-updating window shows file count and chunk progress
while the backup runs.

**Folder hierarchy:** files are committed under the full Foundry folder path,
e.g. `04-world/Barovia/Strahd.md`.

No automatic backup runs without a button press.

### Raven's Eye scene/actor/journal/roll table backups

The `/lb backup` and `/lb restore` commands back up and restore structured
Foundry content using the Raven's Eye portable format:

**Back up a scene folder to GitHub**
```
/lb backup scenes Barovia
```
Shows a preview of all files, then commits them to your GitHub repository on
confirmation.

**Restore scenes from the latest backup**
```
/lb restore scenes Barovia
```
Shows a preview of what will be created, updated, or skipped before writing
anything.

**Browse recent backup commits**
```
/lb backup commits
```

**Restore from a specific point in time**
```
/lb restore scenes Barovia from a1b2c3d
```

**Delete a backup from GitHub**
```
/lb backup delete scenes Barovia
```
Removes all backup files for that folder from GitHub. Scenes in Foundry are
not affected.

---

## Tips

**Give it context when you need precision.** The AI reads your world, but a
little direction helps.
> *"Focus on what I've written in my journals, not general knowledge about the published module."*

**Ask follow-up questions.** LoreBridge keeps the conversation going.
> *"Good. Now look at the session logs and tell me the last time the players interacted with him."*

**Use it to catch inconsistencies.**
> *"I've described Ireena's eye color as both blue and green in different journals. Can you find both references?"*

**Scope your questions to what matters.**
> *"Just give me the NPCs in Vallaki, not every actor in the world."*

---

## Post-session workflow

After a session, LoreBridge can help you close the loop between what happened
at the table and what lives in your campaign world.

### Detect new names and places with `/lb cleanup`

```
/lb cleanup
/lb cleanup Session 7 - The Crypts
```

Scans the most recent session log (or the named page) for proper nouns — NPCs,
locations, factions, items — that don't yet appear in your campaign. A
resizable review panel lists every candidate with a checkbox. Uncheck anything
that isn't actually new, then click **Create Stubs** to generate placeholder
journal pages in a "Session Cleanup" journal for every checked entry.

Use this right after writing up your session notes to make sure nothing
important slips through without a world entry.

### Generate a player-safe session recap (Party Recap)

The **Party Recap** button (users icon) in session log journal headers
generates a third-person narrative recap of the session formatted for Discord
markdown. It automatically excludes any GM-only content from the player version
— an orange note in the share panel tells you how many hidden entries were left
out.

From the share panel you can:
- **Copy to Clipboard** — paste directly into Discord or any messaging app
- **Download as .md** — save as a file to share elsewhere

### Review a batch of proposed writes

When the AI has proposed multiple journal updates (for example, after a `/lb`
question that produces several stubs), click **Review Batch** in any approval
whisper to open the batch panel. Every pending write is listed with its journal
name, page, and rationale. You can approve or reject each one individually, or
use **Select All / None** to act on the whole batch at once.

Only one batch panel is open at a time; opening a new one replaces the old.

### Diff preview and rollback

Every write-approval dialog now shows a **character-level diff** instead of
just the new content. Additions are highlighted in green and removals in red so
you can see precisely what the AI is changing before you approve.

After approving, a **Rollback** button appears in the result message. Click it
to revert the page to the version that existed before the AI wrote to it — no
backup required.

---

## NPC Creation (v0.16.0+)

### D&D 5e NPC Stat Block Generator

Create a complete, combat-ready D&D 5e NPC without leaving Foundry.

1. Open the **Create Actor** dialog (Actors sidebar → **Create Actor**)
2. Select **AI NPC** from the type list — it appears after Vehicle, matching the style of the native options
3. Click **Create Actor** to open **LoreBridge — Generate NPC**
4. Describe the NPC in plain text — name, role, personality, challenge rating, any special traits
5. Choose **Modern Rules (2024)** or **Legacy Rules (2014)**
6. Click **Generate** to produce the stat block
7. Review the preview — ability scores, AC, HP, speed, traits, actions, and special abilities
8. Click **Create Actor** to drop the NPC into a "LoreBridge NPCs" folder in Foundry

Actions, features, and natural attacks are sourced from dnd5e compendiums first (Claw, Bite, Multiattack, Legendary Resistance, etc.). Synthetic items are generated only when no compendium match is found.

Requires a text AI provider configured on the backend — see [Provider setup](Provider-Setup).

### AI Portrait Generation

Generate an AI portrait for any NPC actor and apply it directly to the actor sheet and token.

1. Open an NPC actor sheet
2. Click the **portrait icon** in the sheet header (GM only)
3. Review the pre-filled subject (name + gender + race) and context (biography Appearance)
4. Choose an art style — **Semi-Realistic Fantasy** is the default
5. Click **Generate** — the image is sent to your configured image provider
6. Preview the result, then **Apply** (saves to Foundry and sets the portrait), **Regenerate** for a different image, or **Discard**

**Tips:**
- Fill in the **Appearance** section of the NPC's biography before generating — that text becomes the portrait context automatically
- Each **Regenerate** uses a random seed so you get genuinely different results
- The **Portrait Save Directory** setting (LoreBridge module settings) controls where images are saved. Default: `modules/lorebridge/images`

Requires a separate image provider configured on the backend — see [Image provider setup](Image-Provider-Setup).

### Generation History

Every AI generation — stat blocks, journal content, NPC profiles — is saved to a world-scoped history log. Click **Generation History** in the LoreBridge panel (GM only) to browse previous outputs and reopen any of them without regenerating.

### NPC Profiles & AI Workspace (v0.17.0+)

Generate a full narrative profile for any NPC actor without leaving Foundry.

**Opening the workspace:**

1. Open any NPC actor sheet
2. Click the **⋮ menu** in the sheet header → **NPC Workspace**
3. The workspace window opens alongside the sheet

**Profile sections generated:**

| Section | Contents |
|---|---|
| Identity & Appearance | Name, age, gender, physical description |
| Personality | Traits, mannerisms, quirks, speech patterns |
| Personality & Motivation | Ideal, bond, flaw (D&D 5e format) |
| Background & History | Origin, backstory, formative events |
| Roleplay Guide | How to voice the NPC, example phrases |
| Secrets & Hooks | Hidden knowledge, plot hooks |
| Relationships | Key allies, rivals, family |
| Current Situation | Goals, immediate concerns, location |

**Generating profile data:**

- Generate each section individually with the **Generate** button next to it
- Use **Generate Full Profile** (⋮ menu) to populate all sections at once
- Generated text lands in editable text fields — revise freely before saving

**Syncing to native dnd5e fields:**

Click **Save to Actor** to write the profile back to the NPC sheet. Fields sync automatically:

| Profile field | dnd5e field |
|---|---|
| Name | Token name |
| Gender / Pronouns | Biography Gender / Pronouns |
| Appearance | Biography Appearance |
| Languages | Traits → Languages (known) + Special |
| Personality Trait | Biography Personality Trait |
| Ideal | Biography Ideal |
| Bond | Biography Bond |
| Flaw | Biography Flaw |
| Background & History | Biography Background |

Languages are parsed from the AI-generated comma-separated list and mapped to the dnd5e checkbox values automatically. Any language not in the standard list goes into the **Special** field, separated by semicolons.

**Gender-aware generation:**

The workspace includes a **Gender** field at the top. When set, the AI uses correct pronouns throughout all generated sections. Click **Hold Gender** to lock the value so it persists across full-profile regenerations.

**Inline panel:**

A compact read-only summary of the NPC profile is injected directly into the actor sheet (below the biography tabs). This lets you read key profile data at a glance without opening the workspace window.

Requires a text AI provider configured on the backend — see [Provider setup](Provider-Setup).

---

## Live session tools

These features are designed to be used while the session is running.

### Session Command Center (v0.15.0+)

Click the `⚔️` button in the Foundry scene controls sidebar (GM only) to open
the **Session Command Center** — a floating panel showing:

- Active scene name
- Current combat tracker state (round, current turn, initiative order)
- Recent chat messages
- Quick links to common GM actions
- **GitHub Backups** section with per-category backup buttons

The panel stays open while you work in Foundry. Close it with the `✕` button or
by clicking the `⚔️` button again.

---

### @NPC Mention — live in-character dialogue (v0.15.0+)

Address an AI-enabled NPC directly in the Foundry chat bar:

```
@Morgantha Are you really just a pie merchant?
@Vistani What do you know about the castle?
```

The NPC's response is posted publicly in chat, attributed to the NPC by name.
Conversation history is maintained per actor for the session (up to 20 turns).

**One-time setup:**

1. Enable **@NPC Mention Responses** in LoreBridge Feature Settings (GM only, off by default)
2. Open an actor sheet → ⋮ menu → **Configure NPC Preamble**
3. Check **Enable AI responses for this NPC**
4. Optionally write a personality preamble (voice, mannerisms, speech patterns)
5. Optionally paste an ElevenLabs Voice ID to enable spoken audio for this NPC (see [ElevenLabs TTS](#elevenlabs-tts-for-npc-dialogue-v0150))

Players or GM can now address the NPC in chat with `@ActorName message`.

**GM chat commands:**

```
/lb npc enable Morgantha       — enable AI responses for an actor
/lb npc disable Morgantha      — disable AI responses
/lb npc preamble Morgantha | She speaks in riddles and half-truths
/lb npc clear Morgantha        — reset conversation history
/lb npc list                   — show all AI-enabled actors
```

> **Note:** The NPC actor must have an AI provider configured on the backend (see [Provider setup](Provider-Setup)) and must be enabled in Configure NPC Preamble.

---

### ElevenLabs TTS for NPC dialogue (v0.15.0+)

When configured, AI NPC responses are spoken aloud automatically after
appearing in chat.

**Requirements:**

- An [ElevenLabs](https://elevenlabs.io) account at **Starter plan or higher** — the free tier does not allow voice API access
- `ELEVENLABS_API_KEY` set as a backend environment variable (key never leaves the server)
- A Voice ID set per actor in **Configure NPC Preamble**

**Backend setup:**

Add `ELEVENLABS_API_KEY` to your pm2 ecosystem config env block and reload:

```bash
pm2 startOrRestart /path/to/ecosystem.config.cjs --update-env
```

See [Environment variables](Environment-Variables) for the full variable reference.

**Per-actor voice assignment:**

1. Go to your [ElevenLabs Voices](https://elevenlabs.io/app/voices) page and copy the Voice ID for the voice you want
2. Open the actor sheet → ⋮ menu → **Configure NPC Preamble**
3. Paste the Voice ID into the **ElevenLabs Voice ID** field and save

Each NPC can have a distinct voice. If no voice ID is set, responses appear in
chat but are not spoken aloud.

---


### NPC Persistent Memory (v0.23.0+)

Every time a player uses `@NPC` to address an NPC, LoreBridge automatically
saves that exchange to the actor's persistent memory. In future sessions those
memories are fed back into the roleplay prompt so the NPC stays consistent with
previous conversations — recalling promises, grudges, gifts, or names.

**How it works:**

- Each completed `@NPC` exchange (player message + NPC response) is saved as a
  memory entry on the actor.
- Up to **50 entries** are kept per NPC (oldest are pruned automatically).
- The **20 most recent memories** are injected into every future roleplay prompt
  so the AI has context without hitting token limits.
- Memories persist across sessions — they are stored in actor flags, not in
  browser memory.

**Managing memories (GM only):**

Open an NPC actor sheet and choose one of:

| Path | What it opens |
|---|---|
| Actor sheet inline panel → **Memories** tab | Read-only list, newest first, per-entry delete |
| ⋮ menu → **NPC Workspace** → **Memories** nav item | Full management view with delete and Clear All |

From either view you can delete individual entries or clear all memories for the NPC.

> **Note:** Memories accumulate automatically — no setup beyond enabling @NPC
> Mention Responses is required. The feature is always on once @NPC mentions are
> enabled.

---

## Campaign curation and integrity

These tools help you keep a long-running campaign healthy and internally
consistent. All findings are read-only — nothing is changed without your
explicit approval.

### Check for broken links with `/lb health`

```
/lb health
/lb health full
```

Scans every journal page, actor, and scene for broken Foundry UUID links and
empty document stubs. A resizable GM panel lists every finding with the document
name, location, and issue type. Add `full` for a deeper scan across all
document types.

Your AI client can also call `check_campaign_health` directly. It returns a
structured list of findings so the AI can describe what it found and suggest
which documents to review.

### Audit for contradictions with `/lb audit`

```
/lb audit
/lb audit Strahd
/lb audit Village of Barovia
```

Asks the AI to read your campaign documents and flag internal contradictions,
timeline gaps, and inconsistencies in how named entities are described. Every
finding includes a source citation so you can open the specific document and
verify the claim yourself.

The optional argument scopes the audit to a particular character, location, or
topic. Without an argument the audit covers the full campaign.

Your AI client can call `audit_campaign_consistency` directly. It returns
structured findings with severity, description, and source citations.

### Scope searches with context profiles

Context profiles let you define a reusable boundary for LoreBridge searches.
Open **Configure Profiles** in the LoreBridge module settings (GM-only) to
create a profile. Each profile sets:

- **Document types** — which of journals, actors, and scenes are included
- **Visibility mode** — all documents, player-safe only, or GM-only
- **Document cap** — maximum number of documents gathered (10–200)
- **Always include active scene** — when checked, the currently viewed scene is
  always included in audits and related-document lookups even if scenes are not
  in the allowed document types
- **Excluded Compendiums** — a comma-separated list of compendium pack IDs
  (e.g. `dnd5e.spells, world.secret`) excluded by this profile in addition to
  the global Excluded Compendiums setting

Activate a profile with the `/lb profile` chat command:

```
/lb profile
/lb profile Barovia Region
/lb profile off
```

Without an argument, `/lb profile` shows the currently active profile. Pass a
profile name to activate it (case-insensitive prefix match). Pass `off` to
clear it and return to unrestricted search.

An active profile scopes all of the following automatically:

- **`search_campaign`** — only searches within the configured document types and
  visibility mode, up to the document cap
- **`audit_campaign_consistency` / `/lb audit`** — gathers only the allowed
  document types for analysis; the active scene is added if the toggle is set
- **`get_related_documents`** — filters returned related documents to the
  allowed types and caps results at the profile's document limit
- **Compendium tools** — merges the profile's excluded pack IDs with the global
  setting for `list_compendiums`, `search_compendium`, and `get_compendium_entry`

To reuse a profile as a starting point, click **Duplicate** in the profiles
list. The copy gets a new ID and a ` (copy)` suffix and is not automatically
activated.

---

## Session Tracking & Campaign Intelligence (v0.27.0+)

LoreBridge analyses your session logs using AI extraction to automatically keep tracker files in sync with what actually happened at the table. All tracker data is committed to your GitHub campaign repository so it's versioned and recoverable.

### Session Log Creator — Add Session button

Create a new session log page without leaving Foundry.

1. Open the **Session Logs** journal (or the **Session Command Center**)
2. Click **Add Session** in the journal header (or in the SCC quick actions)
3. A dialog appears pre-filled with the next session number (auto-detected) and today's date
4. Edit either field, then click **Create Session** to add the page to the journal

The new page is pre-populated with the standard structured template — Region/Locations/NPCs/Quests header, story sections, and an End of Session footer — and the journal opens to the new page automatically.

### Post-Session Checklist

Run the full end-of-session workflow in one click.

Open the **Session Command Center** (⚔️ in scene controls) → **Post-Session Checklist**

The checklist runs these steps in sequence and shows a per-step result summary:

1. **NPC Status Tracker** — reads recent session logs and updates `npc_status.json` with current alive/dead/ghost/undead state for each NPC mentioned. A GM confirmation dialog appears before any status is written; existing entries are preserved and only changed states are updated.
2. **NPC Encounter Tracker** — appends every newly mentioned NPC to `encountered_npcs.json`. Existing entries are never removed.
3. **Quest Status Tracker** — updates `quest_status_summary.json` with per-quest status (`available`, `in_progress`, `completed`, `failed`) extracted from session log content. Status is never regressed by a later tracker run.
4. **Region Visit Tracker** — appends newly visited regions to `region_visits.json` with `visited`, `sessions`, and `firstSeen` fields.
5. **Campaign Timeline** — extracts major story events from the latest session log and merges them into `campaign_timeline.json`. A preview dialog shows detected events (type, title, description) before anything is written. Eight event types are recognised: NPC Death, Quest Complete, Quest Start, Faction Shift, Location Discovered, Major Decision, Item Acquired, Notable Combat.
6. **Player Permissions Sync** — bulk sets Foundry **Observer** permission (`ownership.default = 2`) on all Campaign Codex journals matching entries in the tracker files. NPCs and regions always sync; quests with `available` status are excluded. Missing-journal names are reported without failing the sync.
7. **GitHub Backup All** — commits all LoreBridge tracker JSON files and every Foundry macro to GitHub in a single authenticated commit.

Each step shows its result (or error) inline so you can see exactly what changed.

### Running trackers individually

Each tracker and utility is also available as a standalone button in the **Session Command Center**:

| Button | What it does |
|---|---|
| NPC Status | AI extraction of NPC status changes from session logs |
| Encounters | Append newly mentioned NPCs to the encounter list |
| Quest Status | Sync quest statuses from session log content |
| Region Visits | Append newly visited regions |
| Timeline | Extract major story events and merge into `campaign_timeline.json` |
| View Timeline | Open the Campaign Timeline viewer (filterable by event type) |
| Sync Permissions | Bulk-set Observer on all tracked Campaign Codex journals |
| Match Portraits | Fuzzy-match existing artwork to NPC journals by name |
| Backup All | Commit tracker JSON files and macros to GitHub |
| CC Baseline | Snapshot Campaign Codex journal names and pre-populate tracker files |
| Export CC | Export all Campaign Codex journals to GitHub |

### Portrait Auto-Match

Match existing portrait images to NPC journals without manual lookup.

Open the **Session Command Center** → **Match Portraits**

LoreBridge scans the `Data/portraits/` directory (configurable in LoreBridge Settings → Advanced) and compares image filenames to Campaign Codex NPC journal names using fuzzy name matching. A preview dialog appears showing:

- **Exact matches** — portrait filename is an exact or near-exact name match
- **Close matches** — portrait filename is similar (shown for GM review)
- **Unmatched** — NPC journals without a candidate portrait

Click **Apply** to set the portrait field on all matched NPC journals. Close matches are shown but not applied unless you approve them individually.

### Campaign Timeline

Build and browse a chronological log of major story events across all sessions.

Open the **Session Command Center** → **Session Trackers** → **Timeline** row

- **All** — processes every session log page from oldest to newest and extracts major events. A progress notification appears as pages are processed. When complete, a preview dialog lists all detected events for GM review before anything is written.
- **Latest** — processes only the most recent session log page and shows a preview dialog.
- **View Timeline** — opens the Campaign Timeline viewer: a scrollable list of colour-coded event cards ordered chronologically. Use the **Filter by type** dropdown to narrow the view to a specific event type (NPC Death, Quest Complete, Quest Start, Faction Shift, Location Discovered, Major Decision, Item Acquired, Notable Combat).

Timeline data is stored in `campaign_timeline.json` inside your configured lore folder and is committed to GitHub as part of the existing backup flow. The file is created on the first approved extraction; opening the viewer before any extraction shows a help message.

Each timeline event records:
- **Type** — one of the eight event categories
- **Title** — a short label for the event
- **Description** — a one-sentence summary
- **Session** — the session number the event occurred in
- **In-world date** — extracted from the log if the GM notes calendar dates (free text)
- **Actors** — NPC or PC names involved (when mentioned in the log)
- **Location** — the place where the event occurred (when mentioned)

Events are deduplicated by session number and title on each extraction run, so running Latest multiple times for the same session does not add duplicates.

### CC Baseline

Snapshot Campaign Codex journal names and pre-populate empty tracker files before running the first AI tracker pass.

Open the **Session Command Center** → **CC Baseline**

Reads all journals from the Campaign Codex NPC, Location, Quest, and Region folders, commits `cc_baseline.json` to GitHub as a versioned snapshot, and writes empty entries into any tracker JSON file that doesn't already have data for those names. This lets the session trackers start from the known Campaign Codex state without requiring a full AI Initialize pass.

### CC Journal Export

Export all Campaign Codex journal content to GitHub in one click.

Open the **Session Command Center** → **Export CC**

Select the Campaign Codex sections to export (Factions, Groups, Locations, NPCs, Quests, Regions, Entries). Each selected folder tree is exported under its configured backup path, preserving subfolders. Session Logs use the separate **Session Logs** backup button.

Files are submitted in chunks of 25 with a progress dialog. The backend skips unchanged content using a persistent hash cache. Results show **X committed, Y unchanged** and per-folder counts. A link appears only if this export created a commit; stale-file deletions are reported separately, including cleanup of an empty selected folder. See [incremental export and cache recovery](Campaign-Backups#incremental-campaign-codex-export).

This is useful for:
- Keeping a human-readable mirror of your campaign world on GitHub
- Providing context to AI clients that can read GitHub repositories
- Backing up journal content separate from Foundry's world data

### GitHub Backup All

Back up all LoreBridge tracker JSON files and Foundry macros to GitHub.

Open the **Session Command Center** → **Backup All** (or the last step of the **Post-Session Checklist** runs it automatically)

All files are committed under `campaign/<lorefolderPath>/` in your configured GitHub campaign repository. This is separate from the CC Journal Export — Backup All targets tracker data and macros, not journal content.

---

## Session Tools (v0.25.0+)

LoreBridge places session setup and reset controls in the Foundry locations where GMs naturally reach for them — the Create Actor dialog, the Macros sidebar, and the Session Command Center.

### Player Party — bulk user and actor creation

Provision a full group for a one-shot or new campaign in one step.

1. Open the Actors sidebar → **Create Actor**
2. Select **Player Party** from the type list
3. Click **Create Actor** to open **LoreBridge — Create Player Party**
4. Enter one player name per line. Optionally append `+N` to create extra actors per user (e.g. `Thalindra+2` creates one user and three actors — one default character plus two extras)
5. Set a **Folder** name (default: Heroes)
6. Choose **Password strength**: Simple (pronounceable, easier to type) or Strong (random alphanumeric)
7. Click **Create Party**

LoreBridge creates one Foundry User and one linked Actor per name (plus any `+N` extras), assigns the Player role, and shows a copyable credential table you can share with your players.

### Distribute Hotbar to Players

Send your configured hotbar pages to all connected players at once.

1. Open the **Macros** sidebar tab
2. Click **Distribute Hotbar to Players** at the bottom of the sidebar
3. Select which hotbar pages (1–5) to broadcast
4. Confirm

Connected players overwrite only the selected pages. Disconnected players are not affected and will not receive stale data when they reconnect.

### Remove All Players

Reset non-GM accounts between campaigns or sessions.

Open the **Session Command Center** (⚔️ in scene controls) → **Quick Actions** → **Remove All Players…**

A confirmation dialog lists every Player and Trusted account that will be deleted. GM (role 4) and Assistant GM (role 3) accounts are never affected.

> **Warning:** This is permanent. Deleted accounts cannot be recovered. The dialog shows you exactly who will be removed before you confirm.

### Import from Backup — player character restore

Players can restore their own character from the GitHub backup without GM involvement.

**Player steps:**

1. Open your character actor sheet
2. Click the **⋮** (three-dot) menu in the sheet header
3. Select **Import from Backup**
4. Choose the backup entry from the list
5. Confirm the import

The import overwrites the actor's Foundry data fields with the backup version. The actor's Foundry ID is never changed.

**Requirements and limits:**

- The player must have OWNER permission on the actor
- Only character-type actors (`type: "character"`) are listed — NPC backups are never exposed to players
- The backend must be connected and the player's Foundry session must be authenticated (paired)

## Campaign Codex quest objectives

Ask an MCP assistant to read a quest's checklist, then propose additions, edits,
completion, failure, or removal. `get_quest_objectives` retrieves the first quest
entry's objectives and overall status. `propose_quest_objectives_update` supplies
the full intended list for a GM-reviewed checklist diff, with individual or batch
Approve/Reject controls. Applying changes requires **Enable AI-Proposed Writes**.

Preserve unchanged objectives in the proposed array. The operation does not edit
journal page text or change overall quest status. Rejection leaves the quest
unchanged; approval tokens last five minutes and can be used once. See
[Campaign Codex quest objectives](Campaign-Codex-Quest-Objectives) for the complete
workflow and troubleshooting.
