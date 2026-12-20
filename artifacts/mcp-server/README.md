# PIM Ecosystem MCP Server (Cloudflare Worker)

Model Context Protocol (MCP 2024-11-05) gateway for **PIM : th3v4ult — poetry in motion**, deployed on Cloudflare Workers at **`https://mcp.th3scr1b3.art`**.

_Last reviewed against `src/tools.ts` / `src/index.ts`: 2026-12-20. **16 tools**, 7 resources, 2 prompts._

Provides any AI coding assistant or remote client with live access to:
- 365-day track metadata & CDN links
- Full cover artwork variants (square, widescreen/letterbox, Bombshell sets, rarity alternates) — as URLs (`pim_get_cover_artwork`) or as inline image content (`pim_get_cover_image`)
- Full song MP3 streams & stem availability (Bass, Mids/Vocals, Treble/Drums)
- Chart variants across engine versions (v5_flagship, v4_neural, v3_master, v2_minimal, v1_gimmicks)
- Gacha & Collector Packs pricing tiers, drop rate distributions, and cover graphics
- Live daily claim numbers and rarity supply caps
- Economy v2.1 card catalog & Forge mechanics validation
- Gacha probability simulation with Drought Pity & Midnight multipliers
- 3-band Web Audio crossover DSP filters & recovery curves
- Brutalist design system tokens & master logos
- Supabase schema definitions & Edge Function contracts
- Strict Beatstar-Vault-is-Primary workspace verification

Cards and V⚡ sparks are game-database entries (in-game only) — nothing is
deployed onchain, and `PIM.sol` is hardened but not deployed. Claim/edition
counts returned by these tools are database counts.

---

## Tools (16)

| Tool Name | Description |
| :--- | :--- |
| **`pim_get_daily_claims`** | Live daily card claim numbers, edition counts, and rarity supply caps. Pass `day` (1–365) for a per-day rarity breakdown (Common, Uncommon, Rare, Legendary, Mythic, Bombshell), or omit it for global claim telemetry (`source_breakdown`, `top_limit`). |
| **`pim_get_cover_artwork`** | All cover artwork variants for any day (1–365): primary cover URL, rarity alternate covers, square Bombshell variants, letterbox/banner variants, direct CDN links. |
| **`pim_get_cover_image`** | One cover for a day (1–365) returned as MCP **image content** (base64), not a URL — for clients that can't reach `files.th3scr1b3.art`. `source`: `primary` / `alternate` / `square` / `letterbox` (Bombshell variants by `index`, from 0); optional `max_size` 256–2048. |
| **`pim_get_song_audio`** | Full audio assets for any track: master MP3 CDN stream URLs, fallback URLs, stem availability (bass, mids, treble), BPM, duration, valence, preview rules. |
| **`pim_get_chart_variants`** | Beatmap chart variants across engine versions (`v5_flagship`, `v4_neural`, `v3_master`, `v2_minimal`, `v1_gimmicks`): standard and deluxe chart URLs, stage difficulty metadata. |
| **`pim_get_pack_catalog`** | Gacha & Collector Pack configurations: drop rate matrices, price tiers ($0.25–$10.00 / V⚡ spark cost), cover artwork, theme gradients for Free, Bombshell, Taste, Light, and Dark packs. Chapter/hub builds do not sell packs. |
| **`pim_get_song_metadata`** | Rich metadata for any of the 365 daily track releases: BPM, mood, genre, difficulty rating, audioUrl, coverArt, stage count, direct CDN links. |
| **`pim_get_card`** | Collectible card metadata for any day, across Standard Gen-0 and Bombshell Archive sets and all 5 rarity tiers: title, rarity, max supply, V⚡ burn value, preview limit, lore, live claim stats, artwork links. |
| **`pim_simulate_gacha`** | Simulate PIM gacha rolls under Economy v2.1 with Drought Pity (25 pulls guarantees Rare+), Midnight 2× multiplier, and streak bonuses. |
| **`pim_validate_forge_op`** | Validate and calculate costs/yields for Forge operations: Card Burning, Targeted Pull, Rarity Upgrade, Duplicate Fusion, and Echo Card decay. ⚠️ Known mismatch: this tool currently prices Targeted Pull at 500 V⚡; the vault-engine's `TARGETED_PULL_COST` is **275 V⚡** (admin-config overridable) and is authoritative. |
| **`pim_lint_beatmap`** | Lint and validate a rhythm game beatmap: ascending time order, valid lanes (0, 1, 2), valid note types, lane collisions, hold tail durations, swipe directions. |
| **`pim_get_audio_dsp_specs`** | The 3-band Web Audio crossover DSP specifications (300Hz lowpass, 1200Hz bandpass, 3200Hz highpass), muting rates, and recovery time constants. |
| **`pim_get_design_tokens`** | Design tokens: Void Black, Corridor Charcoal, Hot Pink, Neon Orange, Neon Cyan, Neon Green, Power Gold, Prismatic Purple, brutalist clip-paths, and blur recipes. |
| **`pim_get_brand_logos`** | Metadata and asset URLs for the rotating brand logos (Mark I Orange, Mark II Red, Mark III Gold) and current SEO preview configuration. |
| **`pim_get_supabase_schema`** | PostgreSQL table schemas (`profiles`, `vault_collections`, `gameplay_records`, `global_supply`) and Edge Function signatures. |
| **`pim_verify_hierarchy`** | Verifies file paths to enforce that development occurs in `artifacts/beatstar-vault` (Primary — the `lewdview/PIM` submodule) before syncing to `artifacts/rhythm-game` (Secondary). |

### Resources (7)

`pim://docs/ecosystem`, `pim://docs/design-system`, `pim://docs/rhythm-engine`,
`pim://docs/economy`, `pim://data/catalog-summary`, `pim://data/packs`,
`pim://data/daily-claims`

### Prompts (2)

`generate_beatmap` (`day`, `difficulty`), `verify_agent_work` (`modified_files`)

### Endpoints

| Route | Purpose |
| :--- | :--- |
| `GET /` | Human landing page |
| `GET /health` | Health/telemetry JSON (includes live `toolsCount`) |
| `GET /sse` + `POST /message?sessionId=…` | MCP over SSE (2024-11-05) |
| `POST /mcp` (or `POST /`) | Direct streamable-HTTP JSON-RPC |

If the `PIM_API_KEY` Worker secret is set, `/sse`, `/message`, and `/mcp`
require `Authorization: Bearer <key>` (or `?token=`); otherwise the server runs
in public read mode.

> **Local variant:** `.agents/mcp/pim-mcp-server.cjs` is a stdio version with
> **15 tools** — it does not yet have `pim_get_cover_image`. See
> `.agents/mcp/README.md`.

---

## Deploying Updates to Cloudflare

From inside `artifacts/mcp-server`:

```bash
cd artifacts/mcp-server
npx wrangler deploy
```

`wrangler.toml` carries the custom-domain route (`mcp.th3scr1b3.art`),
`compatibility_date`, `compatibility_flags = ["nodejs_compat"]`, and `[vars]`.
Deploy with that full configuration intact — a deploy that sends only the main
module resets compatibility settings and bindings — and verify
`GET https://mcp.th3scr1b3.art/health` afterwards (`toolsCount` should read 16).

---

## Connecting AI Assistants

### Antigravity / Gemini (`~/.gemini/config/mcp_config.json`)
```json
{
  "mcpServers": {
    "pim-ecosystem": {
      "serverUrl": "https://mcp.th3scr1b3.art/sse"
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)
```json
{
  "mcpServers": {
    "pim-ecosystem": {
      "serverUrl": "https://mcp.th3scr1b3.art/sse"
    }
  }
}
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "pim-ecosystem": {
      "url": "https://mcp.th3scr1b3.art/sse"
    }
  }
}
```

Note: this repo's checked-in `.cursor/mcp.json` and `.agents/mcp_config.json`
currently point at the local stdio server (`.agents/mcp/pim-mcp-server.cjs`, 15
tools) via an absolute path from the original dev machine — adjust the path, or
switch to the remote `/sse` URL above for all 16 tools.
