# Quarter — 3‑Month Task Manager

A lightweight, offline-first personal task manager (PWA) for tracking habits over a 3-month (13-week) quarter, plus a savings goal tracker with a chart.

## Features
- 3-month (13-week) task tracking with per-week check-ins
- Add / edit / delete tasks
- Savings goal: target amount, deadline, contribution log, progress chart
- Import / Export JSON backup
- Offline-capable PWA with install prompt/support
- Data stored locally in your browser (localStorage)
- Bilingual UI: English / فارسی (RTL), switchable from the header
- iOS-style liquid glass panels with specular gradient rims

## Files
- `index.html` — the app (Vue 3 via CDN)
- `manifest.webmanifest` — PWA manifest
- `sw.js` — service worker for offline support
- `naeem-tasks.json` — Mohammad Naeem Karimzadeh's tasks (import this in the app)

## Use
1. Open `index.html` in a browser (or serve the folder with any static server).
2. Add your tasks, or click **Import** and select `naeem-tasks.json`.
3. Use **Export** to back up your data.

## Credit
Built by **Mohammad Naeem Karimzadeh** — naeemkarimzadeh@gmail.com
