# @workspace/api-server

> **Express 5 + TypeScript API Server for PIM : th3v4ult - poetry in motion**

[![Node.js](https://img.shields.io/badge/Node.js-20.x-339933?style=flat-square&logo=nodedotjs)](https://nodejs.org)
[![Express](https://img.shields.io/badge/Express-5.x-000000?style=flat-square&logo=express)](https://expressjs.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org)

_Last reviewed against `src/`: 2026-12-20._

---

## 🏛️ Architecture & Role

`api-server` is an **auxiliary** local/desktop companion service. It is not the
PIM platform backend — profiles, collections, gameplay telemetry, and the card
economy live in Supabase (PostgreSQL + the `vault-engine` Edge Function, whose
source of truth is `lewdview/PIM` `main`). This service exposes a small set of
routes under `/api`:

* **`GET /api/healthz`** — health check (`{ status: "ok" }`, validated with the
  shared `@workspace/api-zod` schema).
* **`/api/gamesense/*`** — SteelSeries GameSense integration: discovers the local
  GameSense engine endpoint (`coreProps.json`) and registers/forwards PIM
  hit/miss events for keyboard/peripheral lighting.
* **`GET /api/slideshow-images`** / **`POST /api/upload-slideshow`** — list and
  upload slideshow images in the `beatstar-vault` submodule's
  `public/data/slideshow` directory.

Cross-cutting: CORS, `pino` request logging, 25 MB JSON/urlencoded body limits.
There are no database routes in this service; the `@workspace/db` /
`@workspace/api-zod` workspace dependencies are used for shared schemas/types.

---

## 🛠️ Development

```bash
# Build, then start (watch-style dev loop)
pnpm dev

# Bundle with esbuild (build.mjs → dist/index.mjs)
pnpm build

# Start the compiled production server
pnpm start

# Typecheck
pnpm typecheck
```

---

## 🔐 Environment Variables

```env
# Required — the server throws on startup if PORT is missing or invalid
PORT=3000
```

No Supabase or database credentials are read by this service.

---

## 📄 License

Created by **th3scr1b3** ([th3scr1b3.art](https://th3scr1b3.art)). All rights reserved.
