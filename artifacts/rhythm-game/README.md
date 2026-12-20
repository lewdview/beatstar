# @workspace/rhythm-game

> **Standalone Rhythm Game Client Package for PIM : th3v4ult - poetry in motion**

[![React 19](https://img.shields.io/badge/React-19.1.0-61DAFB?style=flat-square&logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-7.x-646CFF?style=flat-square&logo=vite)](https://vitejs.dev)
[![Supabase](https://img.shields.io/badge/Supabase-Auth-3ECF8E?style=flat-square&logo=supabase)](https://supabase.com)

_Last reviewed: 2026-12-20._

---

## 🧭 Role & Synchronization Protocol

`rhythm-game` is the secondary standalone rhythm client package. The live game
at [pim.th3scr1b3.art](https://pim.th3scr1b3.art) is the primary client
(`beatstar-vault`, i.e. the `lewdview/PIM` repo — in this repo it appears as the
`artifacts/beatstar-vault` git submodule, whose pin lags PIM `main`).

> [!NOTE]
> ### Synchronization Protocol
> - **Primary Source of Truth**: `artifacts/beatstar-vault` (the `lewdview/PIM` submodule; PIM `main` is authoritative).
> - Feature development, UI redesigns, audio filter adjustments, and new note taxonomy implementations occur first in `beatstar-vault`.
> - Rhythm engine updates, campaign chapters, stage maps, calibration offsets, and tutorials are synced back to `rhythm-game` **AFTER** verification in `beatstar-vault`.

Cards and V⚡ sparks are game-database entries (in-game only); nothing is
deployed onchain. Chapter/hub builds do not sell packs.

---

## 🎮 Features

* **3D Perspective Canvas Highway**: 60fps HTML5 Canvas rendering loop with approach time scaling.
* **3-Lane Layout**:
  - Lane 0 (Bass $<300\text{Hz}$, Lowpass filter)
  - Lane 1 (Mids $\approx 1200\text{Hz}$, Bandpass filter)
  - Lane 2 (Treble $>3200\text{Hz}$, Highpass filter)
* **Full Note Mechanics**: Tap, Hold, 8-directional Swipe, Hold+Swipe End, Double Tap, Slide/Drag, Zigzag Slide, Mine/Ghost hazards, Lift, Scratch, and Remix Notes.
* **Flow State Overdrives**: FEVER ($2\times$), SURGE ($3\times$ with autoplay assist), SIGNAL LOCK ($4\times$).
* **Audio Calibration & Options (`Options.tsx`)**: Millisecond audio offset calibration, custom keybinds, and miss limit toggles.
* **Interactive Tutorial (`Tutorial.tsx`)**: Step-by-step interactive onboarding for new players.
* **Campaign & Winding Road Chapters (`Campaign.tsx`, `Chapter.tsx`)**: Constellation maps, star rating thresholds ($70\%, 85\%, 95\%$), and milestone reward progress.
* **Authentication**: Supabase Auth integration.

---

## 🛠️ Development

```bash
# Start standalone development server
pnpm dev

# Build standalone production bundle
pnpm build

# Preview the production build locally
pnpm serve

# Typecheck
pnpm typecheck
```

---

## 📄 License

Created by **th3scr1b3** ([th3scr1b3.art](https://th3scr1b3.art)). All rights reserved.
