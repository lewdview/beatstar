# PIM & 365 Discord Bot (`@workspace/discord-bot`)

A specialized Discord bot for the **PIM : th3v4ult - poetry in motion** ecosystem and the **365 Calendar Track Releases**.

_Last reviewed against `src/`: 2026-12-20._

Cards and V⚡ sparks are game-database entries (in-game only); nothing is
deployed onchain. Supply/claim numbers shown by the bot are database counts.

## ⚡ Features
- **365 Daily Drops**: Automatically posts the daily track release to your announcements channel at 00:00 UTC with direct links to the playable HTML5 canvas highway.
- **`/today`**: View today's track drop, artwork, BPM, mood, and card unlock.
- **`/song [day] [query]`**: Search and inspect any of the 365 calendar tracks with direct CDN MP3 streams.
- **`/card [day]`**: View collectible card holographic rarities, V⚡ spark burn yield, and live claimed supply.
- **`/gacha [pack]`**: Simulate opening a PIM Collector Pack (Free, Bombshell, Taste, Light, and Dark) with Economy v2.1 drop rates. Simulation only — no real cards or packs change hands, and chapter/hub builds do not sell packs.
- **`/forge`**: Look up burn yields, rarity upgrades, and duplicate fusion formulas.
- **`/leaderboard [day]`**: Global high score leaderboard and Platinum medals.
- **`/drop`**: Manually trigger the 365 daily track announcement in the current channel.
- **`/help`**: List all available commands.

Slash commands are auto-deployed on startup; `pnpm deploy` (`src/deploy-commands.ts`) registers them explicitly.

---

## 🚀 Setup & Installation

### 1. Developer Portal Configuration
1. In the **Discord Developer Portal** under your application (`1554837255514755092`):
   - **OAuth2 / Installation**:
     - Check **Guild Install**.
     - Guild Install Scopes: Select `bot` and `applications.commands`.
     - Permissions: Select `Send Messages`, `Embed Links`, `Attach Files`, `Read Message History`, `Use External Emojis`, `Add Reactions`.
   - **Bot Tab**:
     - Click **Reset Token** and copy your **Bot Token**.
     - No privileged gateway intents are required: the client requests only the
       `Guilds` and `GuildMessages` intents (slash-command interactions do not
       need Message Content or Server Members intents).

2. **Invite the Bot to your Discord Server**:
   [Click here to invite the bot with one click](https://discord.com/oauth2/authorize?client_id=1554837255514755092&permissions=277025778752&scope=bot%20applications.commands)

### 2. Configure `.env`
Copy `artifacts/discord-bot/.env.example` to `artifacts/discord-bot/.env` and fill in:

```env
DISCORD_BOT_TOKEN=your_bot_token_here
DISCORD_CLIENT_ID=1554837255514755092
DISCORD_GUILD_ID=your_discord_server_id_here
DAILY_ANNOUNCEMENT_CHANNEL_ID=your_announcement_channel_id_here
# Optional (read by src/config.ts when set):
DISCORD_PUBLIC_KEY=
PIM_WEB_URL=
SUPABASE_URL=
SUPABASE_ANON_KEY=
```

### 3. Run the Bot
```bash
# From workspace root:
pnpm --filter @workspace/discord-bot dev

# Or direct:
cd artifacts/discord-bot
pnpm dev

# Production build + start:
pnpm build
pnpm start
```
