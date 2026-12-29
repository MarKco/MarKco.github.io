---
title: "Android API Levels"
tagline: "Every Android version and its API level, even offline."
language: "Kotlin"
tags: ["Android", "Jetpack Compose"]
github: "https://github.com/MarKco/androidapilevels"
order: 5
alt_url: /progetti/androidapilevels/
shots:
  - file: androidapilevels/list.en.webp
    alt: "List of Android versions"
  - file: androidapilevels/detail.en.webp
    alt: "Android 17 details with API level and codename"
  - file: androidapilevels/dark.en.webp
    alt: "Dark theme"
---

"Which API is Android 14?" App developers ask themselves all the time, and phone owners wonder when an
app says their version is too old. Here the answer is one tap away, even offline.

## What it does

- **Every Android version in one list:** number, API level, codename, release date and logo.
- **Your phone is highlighted:** see at once which version you have and whether it still gets updates.
- **Search and filters:** by name or number, only the supported versions or only the abandoned ones.
- **Always up to date:** the list ships inside the app and, when there is a connection, it is completed
  with the versions that have just come out.
- English and Italian, light and dark theme, a layout that suits tablets too.

## How it's built

Kotlin, Jetpack Compose and Retrofit, with local data always coming before the network and a baseline
profile to start fast. Free software, **GNU GPL v3.0**.
