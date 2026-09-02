# Campaign backups

LoreBridge can back up and restore Foundry VTT campaign content to a private
GitHub repository. Backups use the
[Raven's Eye](https://github.com/Jonwh25/the-ravens-eye) portable format so
the exported files are readable outside Foundry. Every restore shows a preview
dialog before writing anything.

---

## Requirements

- A private GitHub repository (or any repository you own)
- A GitHub personal access token with **Contents: Read and Write** permission
  scoped to that repository
- The five GitHub environment variables set on the backend (see below)

---

## Backend configuration

Add these variables to your backend environment alongside your existing
`LOREBRIDGE_*` and AI provider variables:

| Variable | Description |
| --- | --- |
| `GITHUB_TOKEN` | Personal access token with Contents read/write on the target repo |
| `GITHUB_OWNER` | GitHub username or organisation that owns the repository |
| `GITHUB_REPO` | Repository name (not the full URL) |
| `GITHUB_BRANCH` | Branch to commit to (e.g. `main`) |
| `GITHUB_CAMPAIGN_ROOT` | Path prefix inside the repository (e.g. `campaigns/curse-of-strahd`). Use `.` for the repo root. |

**Linux (pm2 ecosystem config):**

```js
env: {
  GITHUB_TOKEN: "ghp_...",
  GITHUB_OWNER: "your-username",
  GITHUB_REPO: "my-campaign-backup",
  GITHUB_BRANCH: "main",
  GITHUB_CAMPAIGN_ROOT: ".",
}
```

For PM2, reload the existing process from its server-owned ecosystem config after
adding variables (substitute the actual config path):

```bash
pm2 startOrRestart <PM2_CONFIG_PATH> --only lorebridge-backend --update-env
pm2 logs lorebridge-backend --lines 20 --nostream
```

Verify it worked — the `/lb backup commits` command in Foundry chat should
return a list of commits (or a "no commits yet" message on a fresh repository).

---

## Backing up content

The commands below are typed in the Foundry chat bar. The Session Command Center
also provides per-category Markdown backup buttons and **Export CC**. They are
GM-only; see [incremental Campaign Codex export](#incremental-campaign-codex-export).

### Scene folders

```
/lb backup scenes Barovia
```

Serializes every scene in the named folder and all subfolders to the GitHub
repository. The backup includes:

- Full scene properties (name, dimensions, background, lighting, weather, etc.)
- All embedded collections: tokens, walls, lights, tiles, drawings, sounds,
  notes, and regions
- The complete folder hierarchy with parent-child relationships
- Folder IDs — used on restore to prevent duplicate folders across multiple runs

Only Scene-type folders are included. Actor, JournalEntry, Item, and RollTable
folders that happen to share a parent are automatically excluded.

A preview dialog appears showing all files that will be committed. Click
**Commit to GitHub** to proceed.

### Journal folders

```
/lb backup journals Campaign Notes
```

### Actor folders

```
/lb backup actors Player Characters
```

### Roll table folders

```
/lb backup rolltables Encounter Tables
```

---

## Restoring scenes

```
/lb restore scenes Barovia
```

Fetches the latest backup and shows a GM-only preview dialog listing:

- Scenes to **create** (not found in this world)
- Scenes to **update** (matched by their LoreBridge flag from a previous restore)
- Scenes to **skip** (name collision with a different scene — manual resolution required)
- Folders to **create**

Click **Restore** to apply. Thumbnails are regenerated automatically after restore.

### Restore from a specific commit

```
/lb backup commits
/lb restore scenes Barovia from a1b2c3d
```

Use `/lb backup commits` to browse recent backup commits, then pass a short
SHA to restore from that point in time.

### Duplicate prevention

The first restore creates Foundry folders using the original folder IDs from
the backup. Subsequent restores detect those existing folders by their ID and
skip creating new ones. Running restore twice on the same world produces the
same folder structure as running it once.

---

## Deleting a backup from GitHub

```
/lb backup delete scenes Barovia
```

Permanently removes all backup files for the named folder from the GitHub
repository — folder YAML files, scene YAML files, and place markdown files.
A confirmation dialog warns that this cannot be undone.

**The scenes in Foundry are not affected.** Only the GitHub backup is deleted.

---

## Stale file cleanup

Each backup automatically deletes any folder YAML files in the repository that
were not part of the current backup run. This prevents stale entries (for
example, from folders that were renamed or removed) from accumulating over time.

---

## Repository layout

After a backup the repository will contain:

```
ravens-eye.yaml                                  ← campaign manifest
extensions/
  org.ravens-eye.foundry-vtt/
    folders/
      foundry-folder-<id>.yaml                   ← one file per subfolder
    scenes/
      foundry-scene-<uuid>.yaml                  ← one file per scene
place/
  <scene-name-slug>.md                           ← portable place records
```

The `extensions/` files hold Foundry-specific reconstruction data (tokens,
walls, embedded collections). The `place/` files are the portable Raven's Eye
records — readable by any tool that supports the spec.

---

## Security

- `GITHUB_TOKEN` is read at startup and never returned by any API endpoint,
  logged, or stored in Foundry settings
- The repository should be **private**; scene data (tokens, maps, backgrounds)
  may include content from commercial modules
- Asset binaries (map images, audio) are **not** copied to GitHub — only their
  paths are recorded. Moving assets between servers requires separate handling.

---

## Troubleshooting

**"GitHub backup is not configured on this backend."**
The backend is running without the `GITHUB_TOKEN` (or other GitHub) environment
variables. Check your server-owned PM2 ecosystem config and reload it with
`pm2 startOrRestart <PM2_CONFIG_PATH> --only lorebridge-backend --update-env`.
Do not delete and recreate the process to refresh environment variables.

**"No folder named X found in Scenes."**
The folder name must match exactly, including capitalisation. Use the Foundry
folder tree to confirm the exact name.

**Folders are created on restore but scenes say "0 created".**
The scene names in the backup conflict with existing scenes in this world.
Check the preview dialog — conflicting scenes are listed under **Conflicts —
will skip**. Rename or delete the existing scenes, then restore again.

**Duplicate folders after restore.**
Run `/lb backup delete scenes <folderName>`, delete the folders from Foundry,
do a fresh backup, and restore again. This clears any accumulated stale folder
files from previous backup runs.

## Incremental Campaign Codex export

In **Session Command Center → GitHub Backups → Export CC**, select the sections
to export. Files use the configured per-section paths and preserve subfolders.
Session Logs have their own backup button. Requests contain at most 25 files per
chunk; unchanged files are filtered by the backend before GitHub writes.

The result dialog shows **X committed, Y unchanged** with separate per-folder
counts. It links to the last actual commit only when a commit occurred. Stale-file
deletion remains active for selected sections, including an empty selected folder.
The existing GitHub path lookups for stale-file discovery still occur; hash
comparison itself adds no GitHub API requests.

The cache is `cc-export-hashes.json` under `LOREBRIDGE_DATA_DIR` (default:
`.lorebridge` under the backend working directory). It stores hashes of content
and repository/branch/resolved-path keys, not campaign text, filenames, or tokens.
No new environment variables are required. Use one backend process per data
directory/destination. All its adapter writes share a queue and maintain cache
validity; only the lore-files endpoint skips unchanged content.

Missing or malformed caches cause a full export. To recover after changing the
GitHub files externally or resetting the branch, stop the backend, remove only
`cc-export-hashes.json` from its configured data directory, and restart it. Do
not remove the identity file. The next export rebuilds the cache. External edits
are not detected automatically. A cache read/invalidation failure stops the
request before mutation; a failed save after a successful commit may cause a
redundant write on the next export.

Reload Foundry after deploying a new module bundle. If the dialog still says
“files exported” with a single Files column, the browser may still be running
the old UI. The new dialog has Committed and Unchanged columns.

**Verification:** export twice unchanged, then edit one journal and repeat. Expect
all unchanged on the second run, and one committed after the edit. Check deletion
and recreation, backend restart persistence, and the result dialog at smaller
and larger sizes. See the [complete runbook](https://github.com/Jonwh25/lorebridge/blob/main/docs/CC_EXPORT_CACHE.md).

The Markdown export is not a lossless dossier backup. Complete export to ordinary
GM-only pages is deferred in [#260](https://github.com/Jonwh25/lorebridge/issues/260).
Keep normal Foundry world backups for complete recovery.
