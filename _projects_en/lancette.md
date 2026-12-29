---
title: "Lancette"
tagline: "Never get caught off guard when the clocks change again."
language: "Kotlin"
tags: ["Android", "Jetpack Compose"]
github: "https://github.com/MarKco/lancette"
order: 6
alt_url: /progetti/lancette/
shots:
  - file: lancette/list.en.webp
    alt: "The upcoming clock changes with date and direction"
  - file: lancette/settings.en.webp
    alt: "Notification settings"
---

Twice a year the clocks change, and twice a year we all wonder: when exactly? Forward or back? Do we
sleep more or less? Lancette (Italian for "clock hands") answers on a single screen, and tells you in
time.

## What it does

- **The upcoming changes, already listed:** date, daylight saving or standard time, clocks forward or
  back, an hour of sleep lost or gained.
- **An early warning:** two reminders, as many days ahead as you like, for example ten days before and
  five days before.
- **And on the morning itself:** a notification when you wake up, so you know which clocks around the
  house need fixing.

English and Italian. It does one thing only, with no account, no ads and no Internet.

## How it's built

Kotlin and Jetpack Compose. The dates aren't hard-coded: the app computes them from the European
rule, last Sunday of March and of October, and the reminders survive a phone restart. Open source, **Apache 2.0** license.
