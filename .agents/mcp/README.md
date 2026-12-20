# PIM : th3v4ult MCP Server (`pim-ecosystem`)

The **Model Context Protocol (MCP 2024-11-05)** server for **PIM : th3v4ult — Poetry in Motion by th3scr1b3**.

_Last reviewed: 2026-12-20._

There are two builds of the same toolset:

| Build | Transport | Tools | Source |
| :--- | :--- | :--- | :--- |
| **Remote (canonical)** | SSE / streamable HTTP at `https://mcp.th3scr1b3.art` | **16** | `artifacts/mcp-server/` (Cloudflare Worker) |
| **Local** | stdio (JSON-RPC 2.0) | **15** | `.agents/mcp/pim-mcp-server.cjs` (this directory) |

The local build is missing **`pim_get_cover_image`** (added to the remote server
2026-12-01); everything else below is shared. Prefer the remote server unless you
specifically need offline/local catalog access — the local build reads catalog
JSON from the `artifacts/beatstar-vault` submodule checkout, so its data is only
as fresh as that pin.

Cards and V⚡ sparks are game-database entries (in-game only); nothing is
deployed onchain.

---

## Tool Reference

| Tool Name | Parameters | Description |
| :--- | :--- | :--- |
| `pim_get_daily_claims` | `day?`, `source_breakdown?`, `top_limit?` | Live daily card claim numbers, edition counts, and rarity supply caps — per day (1–365) or global telemetry. |
| `pim_get_cover_artwork` | `day`, `rarity?`, `variant_type?` | All cover artwork variants for a day: primary, rarity alternates, square Bombshell, letterbox/banner, CDN links. |
| `pim_get_cover_image` | `day`, `source?`, `index?`, `max_size?` | **Remote only.** One cover returned as MCP image content (base64), not a URL. |
| `pim_get_song_audio` | `day?`, `query?` | Master MP3 CDN URLs, fallbacks, stem availability, BPM, duration, valence, preview rules. |
| `pim_get_chart_variants` | `day`, `engine_version?` | Chart variants across `v5_flagship`, `v4_neural`, `v3_master`, `v2_minimal`, `v1_gimmicks`. |
| `pim_get_pack_catalog` | `category?` | Gacha & Collector Pack drop rates, price tiers, cover artwork, gradients (Free, Bombshell, Taste, Light, Dark). Chapter/hub builds do not sell packs. |
| `pim_get_song_metadata` | `day?`, `query?` | Metadata for any of the 365 daily releases (BPM, mood, genre, difficulty, CDN links). |
| `pim_get_card` | `day?`, `card_id?`, `rarity?`, `card_set?` | Card metadata across Gen-0 and Bombshell sets: rarity, supply caps, V⚡ burn value, preview limit, lore, live claim stats. |
| `pim_simulate_gacha` | `pull_count?`, `pity_count?`, `streak_days?`, `is_midnight?` | Simulate gacha rolls with 25-pull drought pity, midnight 2×, and streak bonuses. |
| `pim_validate_forge_op` | `operation`, `rarity?`, `card_count?`, `echo_generation?` | Validate Card Burning, Targeted Pull, Rarity Upgrade (150 V⚡), 3-card Duplicate Fusion, or Echo decay. ⚠️ Known mismatch: the tool prices Targeted Pull at 500 V⚡; the vault-engine's authoritative `TARGETED_PULL_COST` is **275 V⚡**. |
| `pim_lint_beatmap` | `notes?`, `day?` | Lint note arrays for ascending time order, lanes (0, 1, 2), valid types, collisions, hold tails, and swipe vectors. |
| `pim_get_audio_dsp_specs` | *(none)* | The 3-band crossover filter graph (300Hz LP, 1200Hz BP, 3200Hz HP), miss muting, and recovery constants. |
| `pim_get_design_tokens` | *(none)* | Brutalist color tokens, typography rules (Outfit + Mono), sheared clip-paths, and glassmorphism. |
| `pim_get_brand_logos` | *(none)* | The 3 rotating brand marks (Mark I Orange, Mark II Red, Mark III Gold) and SEO image configuration. |
| `pim_get_supabase_schema` | `table?` | PostgreSQL schemas for `profiles`, `vault_collections`, `gameplay_records`, `global_supply`, and Edge Functions. |
| `pim_verify_hierarchy` | `file_paths` | Enforces that development occurs in `artifacts/beatstar-vault` (Primary, the `lewdview/PIM` submodule) before syncing to `artifacts/rhythm-game`. |

---

## Resources Reference

* `pim://docs/ecosystem`: Master system specification and retention thesis.
* `pim://docs/design-system`: Brutalist UI styling tokens and component recipes.
* `pim://docs/rhythm-engine`: Perspective canvas formulas and timing windows.
* `pim://docs/economy`: Supply cap matrix and V⚡ spark sinks.
* `pim://data/catalog-summary`: Catalog count and statistics.
* `pim://data/packs`: Gacha & Collector Pack price tiers, drop rates, and artwork.
* `pim://data/daily-claims`: Live daily claim numbers and rarity supply caps.

Prompts: `generate_beatmap`, `verify_agent_work`.

---

## Configuration Across IDEs

### Remote server (recommended, 16 tools)

Point any MCP client that supports remote/SSE servers at:

```
https://mcp.th3scr1b3.art/sse
```

See `artifacts/mcp-server/README.md` for per-client JSON snippets.

### Local stdio server (15 tools)

The checked-in `.agents/mcp_config.json` and `.cursor/mcp.json` reference the
local server by an **absolute path from the original dev machine**
(`/Users/studio/…/beatstar/.agents/mcp/pim-mcp-server.cjs`) — that path will not
exist on other machines. Replace it with your own checkout path, e.g.:

```json
{
  "mcpServers": {
    "pim-ecosystem": {
      "command": "node",
      "args": ["<path-to-your-beatstar-checkout>/.agents/mcp/pim-mcp-server.cjs"]
    }
  }
}
```

The same snippet works for Windsurf (`~/.codeium/windsurf/mcp_config.json`) and
Claude Desktop (`claude_desktop_config.json`). There is currently no checked-in
`.vscode/mcp.json` in this repo.
