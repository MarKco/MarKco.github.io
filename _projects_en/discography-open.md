---
title: "Discography Open"
tagline: "Your vinyl collection, to browse offline on Android and desktop."
language: "Kotlin"
tags: ["Android", "Desktop", "Compose Multiplatform"]
github: "https://github.com/MarKco/discography-open"
order: 13
alt_url: /progetti/discography-open/
shots:
  - file: discography-open/phone-list.webp
    alt: "The collection as a grid"
  - file: discography-open/phone-crate.webp
    alt: "Records to flip through like in a crate"
  - file: discography-open/phone-detail.webp
    alt: "Record details"
  - file: discography-open/phone-stats.webp
    alt: "Listening statistics"
  - file: discography-open/desktop-list.webp
    alt: "The desktop version"
---

Vinyl collectors spend half their time flipping through records. Discography puts the collection in your
pocket and on your computer: explore it as if you were standing at the shelf, mark what is on the
turntable and find out what you really listen to.

## What it does

- **Browse your way:** grid, list, scrolling covers or "crate digging", one record behind the other.
  Search across artists, titles, tracks and musicians.
- **A listening diary:** mark the record on the turntable and get statistics, streaks and habits.
- **Which record is this?** The app listens to the room for a few seconds and finds the record of your
  collection that is playing.
- **How much did I spend?** Purchases, market value, bargains and rip-offs.
- **Curiosities:** degrees of separation between musicians, listening paths, a quiz on your own
  collection.

The catalog and the covers ship inside the app: browsing needs no account and no network.

## How it's built

Kotlin and Compose Multiplatform: the same code runs on Android and on the desktop. You export your
collection from Discogs and prepare it on your computer with the tool that comes with it; the code
includes a small sample catalog to try it right away. The interface is in Italian. Free software,
**GNU GPL v3.0**.

The covers in the pictures are generated drawings, not the original ones.
