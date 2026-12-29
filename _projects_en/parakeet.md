---
title: "Parakeet"
tagline: "A clever alarm clock that knows how much time you have to do what you need to do."
language: "Kotlin"
tags: ["Android", "Jetpack Compose"]
github: "https://github.com/MarKco/parakeet"
order: 11
alt_url: /progetti/parakeet/
shots:
  - file: parakeet/main.en.webp
    alt: "Main screen: next alarm at 7:00"
  - file: parakeet/activities.en.webp
    alt: "Choosing the morning activities and their minutes"
  - file: parakeet/routines.en.webp
    alt: "Workday and weekend routines"
  - file: parakeet/ringing.en.webp
    alt: "The ringing alarm, dismissed by sliding"
  - file: parakeet/dark.en.webp
    alt: "Dark theme"
---

What time should you get up tomorrow? It depends on what you have to do before leaving: a shower,
breakfast, coffee, the dog. The only thing you really know is when you need to be out of the door.
Parakeet starts from there and does the math for you.

## What it does

- **Works out your alarm:** set the time you leave, tap your morning activities, each with its own
  duration, and see right away when you will wake up.
- **Weekly routines:** workdays, weekend, gym. The alarm re-arms itself, and if one day is different
  you change just that one.
- **Turn it off your way:** by sliding, solving a sum, shaking the phone or scanning a QR code, maybe
  the one hanging next to the coffee pot.
- **Optional reminders:** an evening summary, a notice before the alarm so you can skip it if you are
  already up, and "time to leave".
- **More phones, one plan:** activities and routines stay aligned through a folder of your choice.

No account, no ads, no Internet connection.

## How it's built

It was born years ago in Java and is now rewritten in Kotlin, with Jetpack Compose, Hilt, Room and
DataStore. An alarm clock can't get it wrong: it has to ring at the exact time even with the phone
locked or after a restart, and that is where much of the work and testing goes.
