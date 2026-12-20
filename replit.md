# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

> [!CAUTION]
> **DEVELOPMENT PRIORITY RULE:**
> Always work on **`artifacts/beatstar-vault`** as the **PRIMARY** target.
> It is a **git submodule of `lewdview/PIM`** — PIM `main` is the source of
> truth for the client and the vault-engine, and the submodule pin in this repo
> lags it (pinned 2026-10-14 as of 2026-12-20). Initialize it with
> `git submodule update --init --recursive` and check the pin before relying on
> the checked-out copy.
> Pop back to **`artifacts/rhythm-game`** (`@workspace/rhythm-game`) as a secondary option to sync features back after completing work in `beatstar-vault`.

Nothing is deployed onchain: `lib/contracts/PIM.sol` (ERC-721) is hardened but
not deployed, and cards/V⚡ sparks are game-database entries (in-game only).

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Packages

- `artifacts/beatstar-vault` — [PRIMARY] live client (git submodule → `lewdview/PIM`)
- `artifacts/rhythm-game` — [SECONDARY] standalone rhythm client
- `artifacts/mcp-server` — PIM Ecosystem MCP server (Cloudflare Worker, 16 tools, `https://mcp.th3scr1b3.art`)
- `artifacts/discord-bot` — PIM & 365 Discord bot
- `artifacts/api-server` — auxiliary Express 5 API service
- `artifacts/mockup-sandbox` — prototype/UI sandbox
- `lib/contracts` — Hardhat contracts (`PIM.sol`, not deployed)
- `lib/db`, `lib/api-spec`, `lib/api-zod`, `lib/api-client-react` — shared DB/API libraries
- `supabase/` — migrations + Edge Functions (`vault-engine`, `auth-smart-wallet`, `stripe-webhook`, `farcaster-webhook`)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages (initializes the submodule if needed)
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.
