# LoreBridge Wiki

Welcome to the LoreBridge documentation. LoreBridge is a secure, GM-controlled
bridge that lets an AI assistant retrieve live campaign information from a loaded
Foundry Virtual Tabletop world.

## Using LoreBridge

- [Using LoreBridge with your AI](Using-LoreBridge) — example prompts for session prep, mid-session lookups, content generation, dice rolling, and journal updates
- [Campaign Codex NPC Dossier](Campaign-Codex-NPC-Dossier) — optional integration that adds four structured NPC Dossier tabs to Campaign Codex NPC journals
- [Campaign Codex document management](Campaign-Codex-Document-Management) — preview and approve folder, record, relationship, and map-marker changes from an MCP client
- [Player Lore Assistant](Player-Lore-Assistant) — safely publish selected journals for player questions in Foundry chat
- [Local-first hybrid search](Local-First-Hybrid-Search) — Spotlight requirements, search behavior, safety boundaries, and troubleshooting
- [Controlled combat writes](Controlled-Combat-Writes) — opt-in next-turn, initiative, and end-combat proposals with GM approval and stale-state checks
- [Browser console API](Browser-Console-API) — inspect the connection and call approved local capabilities for development and testing
- [NPC creation](Using-LoreBridge#npc-creation-v0160) — stat block generator, AI portrait generation, generation history
- [Live session tools](Using-LoreBridge#live-session-tools) — Session Command Center, @NPC Mention in-character dialogue, ElevenLabs TTS
- [Post-session workflow](Using-LoreBridge#post-session-workflow) — entity cleanup, Party Recap, batch approval, diff preview, and rollback
- [Campaign curation and integrity](Using-LoreBridge#campaign-curation-and-integrity) — health checks, consistency audits, and context profiles

## Installation

- [Installation overview](Installation) — start here
- [Backend setup — Linux](Backend-Linux)
- [Backend setup — Windows](Backend-Windows)

## Reverse proxy

- [Caddy](Reverse-Proxy-Caddy)
- [Nginx](Reverse-Proxy-Nginx)
- [IIS (Windows)](Reverse-Proxy-IIS)

## Configuration and pairing

- [Pairing the Foundry module](Foundry-Pairing)
- [Connecting an AI client](AI-Client-Setup)
- [Environment variables](Environment-Variables)
- [AI provider setup](Provider-Setup)
- [Image provider setup](Image-Provider-Setup) — configure Stability AI, Cloudflare Workers AI, FLUX, Ideogram, or OpenAI for NPC portrait generation
- [Macro Tools](Macro-Tools) — extend LoreBridge with GM-authored Foundry macros

## Campaign backups

- [Campaign backups](Campaign-Backups) — back up and restore scenes, journals, actors, and roll tables to a private GitHub repository

## Operations

- [Updating LoreBridge](Updating)
- [Backup and recovery](Backup) — protecting the LoreBridge identity file and tokens
- [Uninstalling](Uninstalling)
- [Troubleshooting](Troubleshooting) — run the GM-only system diagnostics and
  resolve backend, pairing, adapter, provider, or GitHub backup problems

## Developer documentation

- [Building and validating the monorepo](Developer-Guide)

## Repository links

- [Source code](https://github.com/Jonwh25/lorebridge)
- [Architecture](https://github.com/Jonwh25/lorebridge/blob/main/ARCHITECTURE.md)
- [Capability reference](https://github.com/Jonwh25/lorebridge/blob/main/docs/CAPABILITIES.md)
- [Internal protocol](https://github.com/Jonwh25/lorebridge/blob/main/docs/LOREBRIDGE_PROTOCOL.md)
- [Roadmap](https://github.com/Jonwh25/lorebridge/blob/main/ROADMAP.md)
- [Contributing](https://github.com/Jonwh25/lorebridge/blob/main/CONTRIBUTING.md)

## Campaign Codex workflows

- [Quest objectives](Campaign-Codex-Quest-Objectives) — read checklists and review
  AI-proposed replacements through explicit GM approval.
- [Incremental CC export](Campaign-Backups#incremental-campaign-codex-export) — skip
  unchanged content, interpret result counts, and recover the disk cache.
- [NPC Dossier](Campaign-Codex-NPC-Dossier) — integration access, AI generation for
  all three dossier tabs and factions, preserved data when disabled.
- [Campaign Codex document management](Campaign-Codex-Document-Management) — GM-approved
  Campaign Codex organization and Location map-marker operations from an MCP client.
