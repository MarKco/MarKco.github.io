---
title: "WorkItOut"
tagline: "Tells you what time you can leave work, breaks included."
language: "Kotlin"
tags: ["Android", "Jetpack Compose"]
github: "https://github.com/MarKco/workItOut"
order: 8
alt_url: /progetti/workitout/
shots:
  - file: workitout/home.en.webp
    alt: "Day in progress: 4 hours 40 of 8, with the estimated exit time"
  - file: workitout/notification.en.webp
    alt: "The notification with the time left and the break and exit buttons"
  - file: workitout/history.en.webp
    alt: "History of the days with overtime"
  - file: workitout/statistics.en.webp
    alt: "Statistics: hours worked, balance and the last 14 days"
  - file: workitout/dark.en.webp
    alt: "Dark theme"
---

"If I got in at 8:47 and took a fifty-minute break, when can I leave?" WorkItOut answers that question
all day long, with no mental math and no spreadsheets.

## What it does

- **Your exit time always in sight:** record your arrival and breaks with one tap and see how long is
  left, with the exit time updating after every break.
- **Without even opening the app:** the day's notification shows the time left and has buttons to start
  a break or leave.
- **An editable history:** forgot to record something? Fix the times and breaks of any day.
- **Statistics and overtime:** hours worked, average and balance by week, by month or in total.
- **Made to measure:** choose your daily hours and working days; back up and restore with a file.

English and Italian, light and dark theme. Your data stays on your phone: the app doesn't even ask for
permission to use the Internet.

## How it's built

Kotlin, Jetpack Compose and DataStore. At its heart is a time calculation that has to survive real life
(forgotten sessions, several breaks, shifts past midnight), kept separate from the interface and
covered by tests.
