---
title: "Tracker Porti"
tagline: "The ships of a port in real time, with a risk score for each one."
language: "JavaScript"
tags: ["Web", "PWA", "Node.js"]
github: "https://github.com/MarKco/tracker-porti"
order: 3
alt_url: /progetti/tracker-porti/
shots:
  - file: tracker-porti/live.en.webp
    alt: "Map of the ships present and table with the risk score"
  - file: tracker-porti/replay.en.webp
    alt: "Historical replay of movements on the map"
  - file: tracker-porti/areas.en.webp
    alt: "Choosing an area to monitor on the map"
---

Ships continuously broadcast their position over a radio signal, AIS. Tracker Porti ("port tracker")
collects it, puts it on a map and helps you understand which ships deserve a closer look, in particular
for the possible transport of weapons. It started with the port of Bari, in southern Italy, and now
works for any port or stretch of sea.

## What it does

- **A real-time map** of the ships in one or more areas, drawn right on the map.
- **A risk score from 0 to 100**, with the reasons explained one by one: behavior, flag, inspections,
  international sanctions lists. It is a clue to check, not a verdict.
- **Ships followed anywhere**, with notifications in the app and on Telegram.
- **Replay:** go back in time and watch the movements again, meetings at sea included.
- **Statistics** on port traffic, and data export.
- It runs in the browser and installs like an app, with users, roles and groups. The manual is in
  English and Italian.

## How it's built

Node.js and Express with SQLite, WebSockets for the AIS stream and a JavaScript interface with no
framework. The hard part is real data: signals that vanish, sources that don't answer, information that
disagrees. Free software, **GNU GPL v3.0**.
