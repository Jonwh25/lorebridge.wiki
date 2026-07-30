# Developer guide

## Prerequisites

- Node.js 20 or newer
- npm 10 or newer
- Git

## Clone and install

```bash
git clone https://github.com/Jonwh25/lorebridge.git
cd lorebridge
npm install
```

## Validate and build

Run all checks (type checking, tests, and package validation):

```bash
npm run validate
```

Build individual packages:

```bash
# Backend only
npm run build --workspace=@lorebridge/backend

# Foundry module only
npm run build:foundry
```

## Package the Foundry module

Produces a zip file suitable for manual installation:

```bash
npm run package:foundry
```

## Run tests

```bash
npm test
```

Tests are co-located with source files (`*.test.ts`) in each package and in
`test/` directories in the shared and foundry-module packages.

## Repository structure

```
lorebridge/
├── packages/
│   ├── backend/          Node.js service (authentication, MCP, routing)
│   ├── foundry-module/   Foundry VTT module (adapter, settings UI)
│   └── shared/           Shared TypeScript types, schemas, and contracts
├── scripts/              Utility scripts (e.g. mcp-proxy.mjs for Claude Desktop)
├── docs/                 Protocol and capability reference documentation
└── .github/workflows/    CI validation and release automation
```

## Key documents

- [Architecture](https://github.com/Jonwh25/lorebridge/blob/main/ARCHITECTURE.md)
- [Capability reference](https://github.com/Jonwh25/lorebridge/blob/main/docs/CAPABILITIES.md)
- [Internal protocol](https://github.com/Jonwh25/lorebridge/blob/main/docs/LOREBRIDGE_PROTOCOL.md)
- [Contributing](https://github.com/Jonwh25/lorebridge/blob/main/CONTRIBUTING.md)
- [Releasing](https://github.com/Jonwh25/lorebridge/blob/main/docs/RELEASING.md)

## Adding a capability

1. Define input and output schemas in `packages/shared/src/capabilities/`.
2. Export validators and the capability name from `packages/shared/src/capabilities.ts`.
3. Implement the handler in the Foundry module under
   `packages/foundry-module/src/capabilities/`.
4. Register the MCP tool in `packages/backend/src/mcp.ts`.
5. Add tests in the shared and foundry-module test directories.
6. Update `docs/CAPABILITIES.md`.
