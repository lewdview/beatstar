# PIM : th3v4ult - poetry in motion

> **A hybrid HTML5 Canvas rhythm game & digital collectible card ecosystem under a technical brutalist cyberpunk aesthetic.**

[![React 19](https://img.shields.io/badge/React-19.1.0-61DAFB?style=flat-square&logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-7.x-646CFF?style=flat-square&logo=vite)](https://vitejs.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-38B2AC?style=flat-square&logo=tailwind-css)](https://tailwindcss.com)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL%20%2B%20Edge-3ECF8E?style=flat-square&logo=supabase)](https://supabase.com)
[![Tauri 2.0](https://img.shields.io/badge/Tauri-2.0-FFC131?style=flat-square&logo=tauri)](https://tauri.app)

Live game: [pim.th3scr1b3.art](https://pim.th3scr1b3.art) · MCP server: [mcp.th3scr1b3.art](https://mcp.th3scr1b3.art)

---

## Status snapshot (2026-12-20)

- **This repo (`lewdview/beatstar`) is the artifacts/monorepo wrapper.** The primary
  client, `artifacts/beatstar-vault`, is a **git submodule of
  [`lewdview/PIM`](https://github.com/lewdview/PIM)** — PIM `main` is the source of
  truth for the client and the vault-engine. The submodule pin in this repo lags PIM
  `main` (pinned 2026-10-14 as of this writing), so check the pin before treating the
  checked-out submodule as current.
- **Nothing is deployed onchain.** The only contract is `PIM.sol` (ERC-721) in
  `lib/contracts/` — hardened, **not deployed**. Cards and V⚡ sparks are
  game-database entries (in-game only), not NFTs or tokens. Wallet sign-in exists;
  onchain ownership is on the roadmap. The vault-engine's `requestNftMint` action
  refuses rather than fabricating a transaction.
- **Traction (verified 2026-12-09):** 2,110 players, 2,984 collectibles.
  Pack sales: $0 so far; $0.09 in Playgama ad revenue is the only revenue to date.
- **MCP server:** 16 tools, public at `https://mcp.th3scr1b3.art`
  (source: `artifacts/mcp-server/`, see its README).
- Chapter/hub builds do not sell packs.

---

## ⚡ The Retention Thesis

$$\textbf{Music Unlocks Gameplay} \longrightarrow \textbf{Gameplay Unlocks Ownership} \longrightarrow \textbf{Ownership Unlocks Status}$$

1. **Music Unlocks Gameplay**: Players engage daily with 365 unique track releases (one for every day of the calendar year) accessed via deep links and chapter roadmaps.
2. **Gameplay Unlocks Ownership**: High accuracy ($>70\%$ Bronze, $>85\%$ Silver, $>95\%$ Gold, $100\%$ Platinum) earns collectible card drops containing session stems, registry proofs, and card burn assets.
3. **Ownership Unlocks Status**: Players forge cards, elevate global prestige scores, showcase streaks, unlock first-discoverer certifications, and connect a Base wallet to sign in — collections live in the vault today; onchain ownership is on the roadmap.

---

## 🏛️ Monorepo Architecture & Critical Hierarchy

This repository is managed with **pnpm workspaces** (`pnpm-workspace.yaml`).

> [!CAUTION]
> ### STRICT WORKFLOW DIRECTIVE: BEATSTAR-VAULT IS PRIMARY
> - **Primary Target (`artifacts/beatstar-vault`)** — a git submodule of
>   `lewdview/PIM` (see `.gitmodules`):
>   - **ALWAYS** perform all development, code modifications, UI features, rhythm engine updates, database logic, gacha tuning, audio DSP filters, and documentation directly in **`artifacts/beatstar-vault`** — i.e. in the PIM repo, on PIM `main`.
>   - PIM `main` is the single source of truth for the live-service client and the vault-engine. This repo's copy of `supabase/functions/vault-engine` and the submodule pin can lag it.
> - **Secondary Target (`@workspace/rhythm-game`)** at `artifacts/rhythm-game`:
>   - Standalone rhythm client package. Only sync features, maps, tutorials, or fixes back to `rhythm-game` **AFTER** they have been fully built, tested, and validated in `beatstar-vault`.

### Workspace Layout

```
beatstar/
├── AGENTS.md                                # AI agent rules & workflow directives
├── project_dossier.md                       # Master system specification
├── pnpm-workspace.yaml                      # Monorepo workspace configuration & supply-chain safety
├── schema.sql                               # PostgreSQL production schema definition
│
├── artifacts/
│   ├── beatstar-vault/                      # [PRIMARY] git submodule → lewdview/PIM (live client)
│   │   ├── src/                             # React 19 + TypeScript + Canvas engine source
│   │   ├── src-tauri/                       # Desktop native cross-platform core (Tauri 2.0)
│   │   ├── public/                          # Static assets, covers, audio samples, pitch deck
│   │   └── project_dossier.md               # Client specification (in the PIM repo)
│   ├── rhythm-game/                         # [SECONDARY] Standalone rhythm game package
│   ├── mcp-server/                          # PIM Ecosystem MCP server (Cloudflare Worker, 16 tools)
│   ├── discord-bot/                         # PIM & 365 Discord bot (slash commands, daily drops)
│   ├── api-server/                          # Express 5 + TypeScript API backend (auxiliary)
│   └── mockup-sandbox/                      # Prototype and UI visual testing suite
│
├── lib/
│   ├── contracts/                           # Hardhat Solidity contracts (PIM.sol — hardened, NOT deployed)
│   ├── db/                                  # Drizzle ORM schemas & database initializers
│   ├── api-spec/                            # OpenAPI contract definitions
│   ├── api-zod/                             # Auto-generated runtime Zod validation schemas
│   └── api-client-react/                    # Typed React Query hooks for client apps
│
├── supabase/
│   ├── migrations/                          # Versioned PostgreSQL migrations & seed scripts
│   └── functions/                           # Deno serverless Edge Functions
│       ├── vault-engine/                    # Server-authoritative drops, gacha, forge, claw (source of truth: PIM main)
│       ├── auth-smart-wallet/               # Base EVM & Coinbase Smart Wallet EIP-1271 auth
│       ├── stripe-webhook/                  # Fiat payment processing & pack fulfillment
│       └── farcaster-webhook/               # Farcaster daily-drop notifications
│
└── scripts/                                 # Migration, data import, and maintenance utilities
```

---

## 🎮 Core System Highlights

### 1. Rhythm Highway & Canvas Subsystem
- **3D Perspective Projection**: Real-time canvas projection highway calculating speed approach curves based on difficulty.
- **3-Lane Layout**: Lane 0 (Bass $<300\text{Hz}$), Lane 1 (Mids $\approx 1200\text{Hz}$), Lane 2 (Treble $>3200\text{Hz}$).
- **Rich Note Taxonomy**: Tap, Hold, 8-directional Swipe (`↑`, `↓`, `←`, `→`, diagonals), Hold+Swipe End, Double Tap, Slide/Drag lerp, Zigzag, Mine/Ghost hazards, Lift, Scratch, and **Remix Note ⚡** (live stem mutations).
- **Overdrive Flow States**: **FEVER** ($2\times$ combo $\ge 20$), **SURGE** ($3\times$ combo $\ge 40$ with **Autoplay Assist**), **SIGNAL LOCK** ($4\times$ combo $\ge 60$).
- **Audio Rewind & Continues**: 3-miss failure limit triggers 2.5s audio rewind, 1.2s highway reverse scroll, and up to 3 continues per run.

### 2. Sonic Punishment (3-Band Web Audio Crossover)
- Missed notes instantly mute their respective frequency lane ($0.04$ gain over $0.12\text{s}$).
- Clean hits instantly un-silence the band ($1.0$ gain over $0.25\text{s}$).
- $3.5\text{s}$ passive auto-recovery prevents audio deadlocks.

### 3. Economy Rebalance v2.1 & The Forge
- **Hard Supply Caps**: Common ($2{,}000$), Uncommon ($500$ cap / $50$ future-onchain), Rare ($100$ cap / $25$ future-onchain), Legendary ($10$ cap / $3$ future-onchain), Mythic ($1$ cap / $1$ future-onchain). All copies are game-database entries today; the onchain split applies only if/when `PIM.sol` is deployed.
- **V⚡ Spark Sinks** (in-game currency only): Targeted Pulls ($275\text{ }V\text{⚡}$, released days only), Rarity Upgrades ($150\text{ }V\text{⚡}$), Duplicate Fusions ($3:1$).
- **Echo Cards & Generational Decay**: $15\%$ gacha roll rate, decaying prestige yield from Gen 0 ($1.0\times$) to Gen 3+ ($0.1\times$ Entropy Death).
- **Pity Protections**: 25 consecutive pull drought protection, Midnight Drop $2\times$ Legendary rate, and 7-day streak boosts.
- **Bonus claw** (`/bonus-claw`): server-side prize roll in the vault-engine (`createClawPullCheckout`, `verifyClawPullCheckout`, `clawPull`); the client never names its own prize.
- **Verified gameplay rewards**: a pack reward can name the `gameplay_records` row that earned it; the vault-engine validates ownership, claim window, and medal/accuracy tier before paying out.

### 4. Web3 & Progressive Decentralization
- **Wallet sign-in today**: Base EVM / Coinbase Smart Wallet (EIP-1271) plus Web2 email fallback.
- **Smart Contract (`PIM.sol`)**: ERC-721 with on-chain dynamic Base64 metadata, ERC-2981 royalties, and EIP-712 signature-based mint authorization — **hardened but not deployed** (see `lib/contracts/README.md`). When backend minting is wired it must use EIP-712 `signTypedData`, not `personal_sign`.
- **Dual Auth**: Web3 EVM sign-in + Web2 email fallback with local ephemeral keypair generation in encrypted LocalStorage for frictionless onboarding.

---

## 🚀 Quickstart & Development

### Prerequisites
- Node.js $\ge 20.0.0$
- `pnpm` $\ge 9.0.0$
- Supabase CLI (optional, for local Edge Functions)

### 1. Clone with the submodule & install dependencies
```bash
git clone --recurse-submodules https://github.com/lewdview/beatstar.git
# or, in an existing clone:
git submodule update --init --recursive
pnpm install
```

> **Note on Supply-Chain Security**: `pnpm-workspace.yaml` enforces `minimumReleaseAge: 1440` (packages must be published for at least 24 hours).

> **Note on the submodule pin**: `artifacts/beatstar-vault` is pinned to a specific
> PIM commit and lags PIM `main`. For primary-client work, work in the PIM repo
> itself; bump the pin here deliberately, not as a side effect.

### 2. Run the primary client (`beatstar-vault`, i.e. the PIM submodule)
```bash
# Start Vite development server on http://localhost:5173
pnpm --filter @workspace/beatstar-vault dev
```

### 3. Build client & native desktop
```bash
# Build web production bundle
pnpm --filter @workspace/beatstar-vault build

# Build Tauri desktop bundle (macOS, Windows, Linux)
pnpm --filter @workspace/beatstar-vault tauri build
```

### 4. Run the smart contracts suite
```bash
cd lib/contracts
pnpm install
npx hardhat test
```

---

## 🔒 Security Posture & Database State

- **Row Level Security (RLS)** enabled across public PostgreSQL tables (`profiles`, `vault_collections`, `gameplay_records`, `releases`, `global_supply`).
- **Server-Authoritative Transactions**: V⚡ spark balances, card issuance/burns, gacha rate calculations, claw prize rolls, and claim limits execute within Supabase Deno Edge Functions — never trusted from the client.
- **Guest merge**: guest play history, visits, and collections merge server-side into the signed-in account (`migrateGuestProfile` / `migrateGuestCollection`).
- **Catalog**: 365 daily release tracks served from Cloudflare R2 / CDN (`files.th3scr1b3.art`).

---

## 📄 License & Attribution

Designed, engineered, and composed by **th3scr1b3** ([th3scr1b3.art](https://th3scr1b3.art)).
All rights reserved. Smart contracts licensed under MIT.
