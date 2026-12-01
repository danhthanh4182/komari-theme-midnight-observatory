# Midnight Observatory — Komari Theme

A midnight-glass observatory theme for [Komari Monitor](https://github.com/komari-monitor/komari). Single static page, no build step, no external requests except Google Fonts.

## Features
- Hero panel with a fleet-wide signal chart (CPU / RAM / traffic, 1–24 h window)
- Animated starfield background (twinkling stars + occasional meteors), circuit-grid or plain gradient alternatives; honors `prefers-reduced-motion`
- Live leaderboard ranking nodes by CPU, RAM, disk, speed, traffic, connections, processes, load or uptime
- Per-node rings or bars, history sparklines, load bar, network totals
- Alert thresholds — a node over its CPU/RAM/disk limit gets a red "OVER LIMIT" badge and hot bars
- Node search + grid density switch (auto / 2 / 4 columns), node sorting
- Announcement bar, custom hero texts, 6 color themes, dark/light appearance
- Vietnamese / English UI (visitor toggle + configurable default)
- Incremental rendering: cards are built once and values update in place — no rebuild flicker
- All settings are managed from the Komari admin panel (25 options)

## Install
Download the theme ZIP from the latest Release and upload it in Komari admin → Theme Management, or place the unzipped folder under the Komari `data/theme/` directory and activate it.

## Data
The theme only reads Komari's public RPC API (`public:getNodesInformation`, `common:getNodesLatestStatus`, `common:getRecords`, `public:getPublicSettings`, `common:getVersion`). Missing fields render as "–"; nothing is fabricated.
