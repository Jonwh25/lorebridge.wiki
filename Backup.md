# Backup and recovery

> **Looking for campaign backups?** This page covers protecting the LoreBridge
> backend identity file and tokens. For backing up and restoring your Foundry
> scenes, journals, and actors to GitHub, see [Campaign backups](Campaign-Backups).



## What to back up

Critical persistent state includes the **identity file** in the
data directory (`<DATA_DIR>`). This file contains the secret used to sign and
verify all pairing tokens.

Back up the entire data directory. It also contains `cc-export-hashes.json`
after GitHub exports. The export cache can be rebuilt: losing it causes the next
export to rewrite files but does not invalidate pairing. Do not remove the
identity file when resetting export hashes. See [cache recovery](Campaign-Backups#incremental-campaign-codex-export).

## Why it matters

If the identity file is lost:

- All existing pairing tokens become invalid
- The Foundry module, Codex, Claude Desktop, and any other paired client must
  all pair again with new tokens
- The backend will generate a new identity on next start

## Backup approach

Include `<DATA_DIR>` in whatever backup solution you use for your Foundry data.
If you already back up your Foundry `Data` directory, add the LoreBridge data
directory to the same job.

Restrict read access to the data directory to the user that runs the backend:

**Linux:**

```bash
chmod 700 <DATA_DIR>
```

**Windows:**

LoreBridge automatically applies a restrictive ACL to the data directory and
identity file on first run using `icacls`, removing inherited permissions and
granting access only to the current user. You can verify this in folder
properties — only your account should be listed under Security.

If the automatic step fails (a warning is printed to the console), restrict
access manually:

```powershell
icacls "<DATA_DIR>" /inheritance:r /grant:r "$env:USERNAME:(OI)(CI)F"
```

## Emergency token invalidation

If a token is compromised, the only way to invalidate it is to rotate the
backend identity, which invalidates **all** tokens:

1. Back up the current data directory.
2. Delete or rename the identity file inside `<DATA_DIR>`.
3. Restart the backend. It will generate a new identity.
4. Re-pair the Foundry module and every AI client with fresh tokens.

Individual token revocation is not yet supported. See the
[roadmap](https://github.com/Jonwh25/lorebridge/blob/main/ROADMAP.md) for
planned improvements.
