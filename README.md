# Midnight Observatory — Komari Theme

[![CI](https://github.com/danhthanh4182/komari-theme-midnight-observatory/actions/workflows/ci.yml/badge.svg)](https://github.com/danhthanh4182/komari-theme-midnight-observatory/actions/workflows/ci.yml)

A midnight-glass observatory theme for [Komari Monitor](https://github.com/komari-monitor/komari). Single static page, no build step; the only external requests are Google Fonts and the flag-icons CDN (with a graceful fallback to region code chips).

## Screenshots

All screenshots and the demo video are generated from fictional demo data — no real server is shown.

![Fleet overview](docs/shot-main.png)

![Per-node detail view](docs/shot-detail.png)

![Cursor spotlight](docs/shot-spotlight.png)

![Mobile view](docs/shot-mobile.png)

**Demo video:** [demo.mp4](https://github.com/danhthanh4182/komari-theme-midnight-observatory/releases/download/v1.3.11/demo.mp4) (attached to the v1.3.11 release)

## Features
- Hero panel with a fleet-wide signal chart (CPU / RAM / traffic, 1–24 h window) and a configurable hero title word
- Animated starfield background (twinkling stars + occasional meteors), circuit-grid or plain gradient alternatives; honors `prefers-reduced-motion`
- Live leaderboard ranking nodes by CPU, RAM, disk, speed, traffic, connections, processes, load or uptime
- Per-node detail view: live stats plus history charts (CPU, RAM, disk, network, load, connections, processes, ping) over 1 h / 4 h / 24 h / 7 d ranges
- Per-node rings or bars, history sparklines, load bar, network totals
- Real SVG country flags (flag-icons) with an automatic fallback to region code chips
- Alert thresholds — a node over its CPU/RAM/disk limit gets a red "OVER LIMIT" badge and hot bars
- Cursor spotlight that follows the pointer across cards (can be disabled in settings)
- Node search + grid density switch (auto / 2 / 4 columns), node sorting
- Announcement bar, custom hero intro lines per language, 6 color themes, dark/light appearance
- Vietnamese / English / 简体中文 UI (visitor toggle + configurable default)
- Incremental rendering: cards are built once and values update in place — no rebuild flicker
- All settings are managed from the Komari admin panel (28 options)

## Install
Download the theme ZIP from the latest Release and upload it in Komari admin → Theme Management, or place the unzipped folder under the Komari `data/theme/` directory and activate it.

## Data
The theme only reads Komari's public RPC API (`public:getNodesInformation`, `common:getNodesLatestStatus`, `common:getRecords`, `public:getPingRecords`, `public:getPublicSettings`, `common:getVersion`). Missing fields render as "–"; nothing is fabricated.
