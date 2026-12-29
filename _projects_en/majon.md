---
title: "Majon"
tagline: "The knitting row counter that reminds you of the pattern at the right moment."
language: "Kotlin"
tags: ["Android", "Jetpack Compose"]
github: "https://github.com/MarKco/Majon"
order: 4
alt_url: /progetti/majon/
shots:
  - file: majon/counter.en.webp
    alt: "Counter: row 19 of 120 with the note to follow"
  - file: majon/projects.en.webp
    alt: "Project list with progress"
  - file: majon/parts.en.webp
    alt: "The parts of a sweater: front, back, sleeve"
  - file: majon/notes.en.webp
    alt: "Notes tied to a row or a range of rows"
---

Every knitter knows it: one phone call is enough to lose count. Majon keeps your place for you, with
one big button to tap at the end of each row, and reminds you of the pattern's instructions exactly
when you need them.

## What it does

- **Counting without thinking:** one tap per row, with a confirming vibration. The screen stays on
  while you knit, and a wrong tap can be undone.
- **Instructions at the right moment:** write "decrease 2 stitches at row 20" or "odd rows in
  stockinette" and the note shows up when you reach that row, with a preview of the next one.
- **Hands-free:** voice commands ("next", "go to row 40", "how many rows left") and volume keys that
  work as + and −.
- **Projects and parts:** front, back, sleeves, each with its own percentage, plus the yarn and needles
  you used.
- English and Italian, light and dark theme, export and import of all your data.

No ads, no account: the app doesn't use the Internet and never saves audio.

## How it's built

Kotlin and Jetpack Compose, with Hilt, Room and DataStore. The delicate part is never losing a row:
counting and notes are covered by automated tests, on both the logic and the interface.
Free software, **GNU GPL v3.0**.
