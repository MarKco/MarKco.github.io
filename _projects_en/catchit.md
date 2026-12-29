---
title: "Catchit"
tagline: "When is the next bus? For me and my wife, at a glance."
language: "Kotlin"
tags: ["Android", "Jetpack Compose"]
github: "https://github.com/MarKco/Catchit"
order: 10
alt_url: /progetti/catchit/
shots:
  - file: catchit/departures.webp
    alt: "Next departures to the station, with delays"
  - file: catchit/trip.webp
    alt: "Trip details: expected arrival and stops"
  - file: catchit/map.webp
    alt: "Map with the position of the bus"
---

Transit apps show you the whole network. I wanted to know just one thing: how long until the next ride
I need? Catchit was made for two people, my wife and me, and for our trips between Venice and Mestre:
open it and the answer is already there.

## What it does

- **Next departures in real time:** minutes left, delays, cancelled trips, with the arrival time at your
  destination.
- **Only the useful lines:** those that connect our places without changes, each with its own color.
- **Where is the bus?** A map shows the vehicles on the move, their route and the stops.
- **Other days:** the timetable for a future date, to plan ahead.
- **It works offline too**, with the scheduled times, which update themselves.

## How it's built

Kotlin, Jetpack Compose, Hilt and WorkManager, on the open data published by AVM/ACTV in the GTFS and
GTFS Realtime formats. The app downloads the full timetable, filters it on the phone down to what is
needed and merges it with live predictions, without duplicates. Anyone can adapt it to their own stops:
it is free software, **GNU GPL v3.0**. The interface is in Italian.
