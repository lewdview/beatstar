# Agent Development Guidelines & Rules — PIM : th3v4ult - poetry in motion

_Last reviewed: 2026-12-20._

## CRITICAL WORKFLOW DIRECTIVE: BEATSTAR-VAULT IS PRIMARY

All AI assistants, developers, and autonomous subagents working on this repository MUST strictly follow this workflow hierarchy:

> [!CAUTION]
> ### 1. Primary Focus: `beatstar-vault` (`artifacts/beatstar-vault`)
> - `artifacts/beatstar-vault` is a **git submodule of `lewdview/PIM`** (see
>   `.gitmodules`). **PIM `main` is the source of truth** for the live-service
>   client and for the vault-engine — not this repo, and not the submodule pin.
> - **ALWAYS** perform development, code modifications, UI features, rhythm engine updates, database logic, gacha tuning, audio filter adjustments, and documentation directly in **`artifacts/beatstar-vault`** — i.e. in the PIM repo, on PIM `main`.
> - The submodule pin in this repo lags PIM `main` (pinned 2026-10-14 as of
>   2026-12-20). Check the pin before treating the checked-out submodule as
>   current, and bump it deliberately, never as a side effect.
> - This repo's `supabase/functions/vault-engine` copy can likewise lag PIM
>   `main`; verify against PIM before editing or documenting vault-engine behavior.

> [!NOTE]
> ### 2. Secondary Sync: `rhythm-game` (`artifacts/rhythm-game`)
> - **`artifacts/rhythm-game`** (`@workspace/rhythm-game`) is a secondary standalone client package.
> - Only pop back to `rhythm-game` to sync features, maps, tutorials, or fixes **AFTER** they have been fully built, tested, and validated in `beatstar-vault`.

---

## Truth guardrails (do not document otherwise)

- **Nothing is deployed onchain.** The only contract is `PIM.sol` (ERC-721) in
  `lib/contracts/` — hardened, not deployed. Cards and V⚡ sparks are
  game-database entries (in-game only): never call them NFTs, tokens, or
  "minted" in copy. When backend minting is wired, it must use EIP-712
  `signTypedData`, not `personal_sign`.
- **Revenue/traction, if cited:** pack sales $0; $0.09 Playgama ad revenue only.
  Traction verified 2026-12-09: 2,110 players, 2,984 collectibles. Do not cite a
  runs number.
- **Chapter/hub builds do not sell packs.** Never describe them as pack-selling
  surfaces.
- The waifu base-layer toggle is **"Real Mode"** in all copy — never any other name.
- Bonus codes are easter eggs: never document code names or hints anywhere.
- Artist name is **th3scr1b3** (numeral 3 twice, numeral 1 once).

---

## Workspace Layout Overview

- **Primary Client**: `artifacts/beatstar-vault` (git submodule → `lewdview/PIM`)
- **Secondary Client**: `artifacts/rhythm-game`
- **MCP Server**: `artifacts/mcp-server` (Cloudflare Worker, 16 tools, public at
  `https://mcp.th3scr1b3.art`; local stdio variant in `.agents/mcp/`, 15 tools)
- **Discord Bot**: `artifacts/discord-bot`
- **API Server**: `artifacts/api-server` (auxiliary Express 5 service)
- **Shared Docs & Dossiers**: `project_dossier.md` (root; the client copy lives in
  the PIM repo at `artifacts/beatstar-vault/project_dossier.md` when the submodule
  is checked out)
- **Smart Contracts**: `lib/contracts` (`PIM.sol`, hardened, not deployed)
- **Backend / DB**: `supabase/` + Supabase Edge Functions (`vault-engine`,
  `auth-smart-wallet`, `stripe-webhook`, `farcaster-webhook`)
