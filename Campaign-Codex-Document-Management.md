# Campaign Codex document management

`manage_campaign_codex` lets an authenticated AI client prepare one bounded
Campaign Codex organization change for GM approval in Foundry. It never writes
when the tool is called; a GM must review and approve the exact preview.

## Requirements

- Foundry VTT v14 with a world open in a GM browser
- LoreBridge backend and Foundry module updated to the same release
- Campaign Codex installed and active in the world
- **Enable AI-Proposed Writes** enabled in LoreBridge module settings

Reconnect the MCP client after updating so it refreshes the available tool list.

## Supported operations

| Action | Effect |
| --- | --- |
| `create_folder` | Create one JournalEntry folder at the root or inside a selected JournalEntry folder |
| `rename_folder` | Rename one JournalEntry folder |
| `delete_folder` | Delete one JournalEntry folder; child journals are moved to the root before the folder is removed |
| `rename_record` | Rename one Campaign Codex JournalEntry record |
| `move_record` | Move one Campaign Codex JournalEntry record into a JournalEntry folder or to the root |
| `update_relationship` | Link one Campaign Codex Location to one Campaign Codex Region |
| `set_location_marker` | Place one native Foundry map note for a Campaign Codex Location at finite `x` and `y` coordinates on one world scene |

Use `search_journals`, `list_folders`, `browse_folder`, and `search_scenes` to
find the relevant IDs before requesting a change.

## Approval workflow

1. Ask the AI client to call `manage_campaign_codex` with exactly one action and
   a rationale.
2. LoreBridge validates the target and returns a before/after preview. It sends
   the same request to Foundry's **LoreBridge — Campaign Codex Approval** queue.
3. Review the proposed change, rationale, and expiry in the resizable GM window.
4. Select **Approve Once** to apply it or **Reject** to discard it.
5. LoreBridge reloads the affected state immediately before writing. If it has
   changed since preview, the proposal fails without mutation; request a fresh
   preview.

Approval tokens are bound to the preview, can be used only once, and expire
after five minutes. Rejection and expiry leave the world unchanged.

## Examples

> "Create a JournalEntry folder named Vallaki under this Campaign Codex folder.
> Explain that it will hold the town's location records."

> "Rename the Campaign Codex Location with ID `abc123` to Old Bonegrinder.
> Preview the change for GM approval."

> "Place the Village of Barovia Location marker on scene `scene123` at x 1000,
> y 800."

> "Link the Blood on the Vine Tavern Location to the Village of Barovia Region.
> Show the GM the before/after preview."

> "Delete the empty 'LoreBridge Test' folder. Its contents should be moved to
> the top level and the folder removed."

## Limits and troubleshooting

- The tool supports one operation per proposal. It does not batch writes or
  create Campaign Codex records.
- Location-to-Region linking is the supported relationship action. Other
  Campaign Codex relationship types are not changed by this tool.
- Map marker placement creates a native Foundry Scene Note. It does not edit
  arbitrary scene content.
- These operations do not have rollback. Correct a mistake with a new explicit
  proposal and GM approval.
- If the tool is missing, update both LoreBridge components, reload Foundry, and
  reconnect the MCP client. If approval is unavailable, verify that the active
  Foundry user is a GM and **Enable AI-Proposed Writes** is enabled.
