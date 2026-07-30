# Installation overview

LoreBridge has three components that must all be running for live tools to work:

| Component | What it is | Where it runs |
| --- | --- | --- |
| **Foundry module** | Installed in Foundry; executes capability requests | GM browser session |
| **LoreBridge backend** | Node.js service; authenticates clients, routes requests | Host running Foundry (or nearby) |
| **Reverse proxy** | Provides public HTTPS for the backend | Same host or a separate edge server |

## Prerequisites

- Foundry Virtual Tabletop v14
- Node.js 20 or newer and npm 10 or newer
- A domain name with a valid TLS certificate (your reverse proxy can obtain one automatically)
- An MCP-capable AI client (Claude Desktop, Codex, or any client that supports MCP over HTTP with Bearer token authentication)

## Supported platforms

The LoreBridge backend is a standard Node.js process and runs on any platform
Node.js supports. The following platforms are documented:

- **Linux** (any distribution with systemd or PM2)
- **Windows** (Windows 10/11 or Windows Server 2019+)

**macOS** is not documented separately but follows the same steps as Linux — use the [Backend setup — Linux](Backend-Linux) guide and manage the process with PM2 or launchd. Open an issue if you encounter platform-specific problems.

## Installation steps

Follow these guides in order:

1. [Install the Foundry module](#install-the-foundry-module) (below)
2. Install and start the backend — [Linux](Backend-Linux) or [Windows](Backend-Windows)
3. Configure a reverse proxy — [Caddy](Reverse-Proxy-Caddy), [Nginx](Reverse-Proxy-Nginx), or [IIS](Reverse-Proxy-IIS)
4. [Pair the Foundry module](Foundry-Pairing)
5. [Connect an AI client](AI-Client-Setup)

## Install the Foundry module

In Foundry's Setup screen:

1. Open **Add-on Modules**.
2. Select **Install Module**.
3. Paste this manifest URL:

   ```
   https://github.com/Jonwh25/lorebridge/releases/latest/download/module.json
   ```

4. Select **Install**.
5. Open the target world, choose **Manage Modules**, and enable LoreBridge.
6. Reload the world when Foundry asks.

The Foundry package manager can install later released versions from the same
manifest URL.

## Path placeholders

The guides on this wiki use these placeholders in commands and paths. Replace
them with the actual values for your deployment:

| Placeholder | Meaning |
| --- | --- |
| `<LOREBRIDGE_DIR>` | Directory where you cloned the lorebridge repository |
| `<DATA_DIR>` | Directory for persistent backend identity data |
| `<YOUR_DOMAIN>` | Your public domain name (e.g. `foundry.example.com`) |
| `<YOUR_USER>` | The OS user account that runs Foundry and LoreBridge |
