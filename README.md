# ALFABACK

**Local-first futures trading journal, performance analytics suite, and synchronized NQ / MNQ / GC / MGC tick-by-tick chart replay application.**

## Overview

ALFABACK combines a TradeZella-style futures trading journal, automated broker PDF/CSV trade importing, prop-firm evaluation rule tracking, and a multi-chart tick-by-tick futures replay simulator into a single fast, login-free web and Windows Electron desktop application. All trade logs, journals, playbooks, notes, and replay sessions persist locally in the browser (`localStorage`) with full JSON backup and restore.

## Screenshots

### Trading Journal & Analytics Dashboard

![ALFABACK Trading Journal Dashboard](./docs/screenshots/dashboard.png)

*Performance overview featuring net P&L, win rate, profit factor, daily & cumulative P&L curve, calendar heatmap, recent trades log, streaks & risk metrics, and the composite ALFABACK score.*

### Futures Chart Replay & Prop-Firm Rules

![ALFABACK Futures Chart Replay](./docs/screenshots/replay-chart.png)

*Synchronized NQ/GC chart replay workspace with live prop-firm evaluation tracking (Topstep / Apex drawdown floor, daily loss limit, profit target), order ticket (Market / Limit / Stop, TP & SL ticks, R:R calculation), and playback speed controls.*

## Key Features

- **Performance Analytics & ALFABACK Score:** Tracks net profit, gross vs. fee breakdown, win rate, profit factor, expectancy, day win rate, streaks, and max drawdown across customizable date ranges and accounts.
- **Daily Journal, Trade Log, Calendar, Reports, Playbooks & Notebook:** Complete post-trade review workflow with calendar P&L heatmaps, setup tagging, structured playbooks, and rich session notes.
- **Multi-Broker Trade Import:** Parses **NinjaTrader Performance PDF**, **CSV**, and **Tradovate fills** exports with automatic commission/fee reconciliation, timezone alignment, and duplicate-report deduplication.
- **Multi-Chart Synchronized Replay (`/replay`):** Replay `NQ`, `MNQ`, `GC`, and `MGC` futures side-by-side on a unified clock with custom starting date/balance, simulated Market/Limit/Stop orders, draggable TP/SL chart overlays, and session-scoped journals.
- **Prop-Firm Evaluation Tracker:** Built-in rules engine supporting **Topstep**, **Apex Trader Funding**, **LucidFlex**, **FundedNext**, **Take Profit Trader**, and **TradeDay** (trailing drawdown, daily loss limits, profit targets, and consistency rules).
- **Custom Pine Script Runtime & Fractal Model Overlay:** Worker-isolated Pine Script indicator evaluation alongside a dedicated Fractal Model market structure overlay.
- **Bilingual Interface & Local-First Storage:** Instant switching between **English** and **Traditional Chinese (`zh-Hant`)**, with zero backend login required and full backup/restore validation.

## Tech Stack

- **Frontend:** React 19, TypeScript, TanStack Router, Vite, Tailwind CSS, Zustand, Recharts, Radix UI, Lucide Icons
- **Desktop:** Electron (Windows packager + local tick/sync servers)
- **Testing:** Node Test Runner (`--experimental-strip-types`), Playwright (E2E)

## Project Structure

- `src/webapp/` — React + TypeScript + Vite web application, journal store, parsers, and replay engine
- `desktop/` — Electron desktop wrapper, local tick/sync servers, and Windows packaging scripts
- `docs/screenshots/` — Verified dashboard and chart replay previews
- `rebuild_market_from_parquet.py` — Helper script to rebuild compressed binary market data from Parquet files

## Quick Start

Clone the repository and start the web app:

```bash
git clone https://github.com/wingjkie1206/ALFABACK.git
cd ALFABACK/src/webapp
npm install
npm run dev
```

Open the local URL printed by Vite (default `http://localhost:3000`). All trading journal, analytics, calendar, reports, playbooks, notebook, prop-firm tracking, and trade import features work immediately out of the box.

Run typechecking, unit tests, and production build:

```bash
npm run typecheck
npm test
npm run build
```

### Desktop App (Electron)

```bash
cd desktop
npm install
npm run pack
```

## TradingView Charting Library Note

> **Note:** TradingView's proprietary **Advanced Charts (`charting_library`)** is **excluded** from this public repository for licensing compliance.
> The web app builds and runs without it for all journal and analytics routes; to render the interactive chart inside `/replay`, place your licensed `charting_library` files into:
>
> `src/webapp/public/charting_library/`

## Sample Market Data

`src/webapp/public/market/` includes compact binary sample market tapes (`index.json`, `YYYY-MM.bin.gz`, and `h1.bin.gz` for `NQ` and `GC`) so replay sessions can be tested without a full historical dataset.
