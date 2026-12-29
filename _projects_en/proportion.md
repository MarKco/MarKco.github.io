---
title: "ProPortion"
tagline: "Rescales recipes: by servings, by an ingredient on hand, by a factor, or by what's in your pantry."
language: "Kotlin"
tags: ["Android", "Jetpack Compose"]
playstore: null
private_repo: true
featured: true
order: 1
alt_url: /progetti/proportion/
shots:
  - file: proportion/home.webp
    alt: "Dashboard with the recipe book"
  - file: proportion/scale.webp
    alt: "Risotto rescaled for 8 people"
  - file: proportion/cook-mode.webp
    alt: "Cooking mode with ingredients and steps"
---

<!-- playstore: add the Play Store link once you have it handy -->

The recipe serves four, there are seven of you at the table, and you only have 300 grams of flour.
ProPortion redoes the math for you, and does it like a cook: it knows that eggs can't be halved, that
"a pinch of salt" doesn't multiply, and that a cake one and a half times as big doesn't bake for one and
a half times as long.

## What it does

- **Four ways to rescale a recipe:** by number of people, by an ingredient you have, by a factor (×0.5,
  ×2, or anything you like), or by what is in your pantry, pointing out the ingredient that limits you.
- **Smart warnings:** it rounds eggs, cloves and slices, and when the batch changes a lot it warns you
  about the oven and suggests a pan diameter.
- **Cooking mode** with the screen kept on, a shopping list, and conversions between weight, volume and
  count, imperial units included.
- **Your recipe book is yours:** saved variants, sharing as text or as a file, full backup.
- **On several devices**, if you like: recipes stay aligned through a folder of your choice.
- English, Italian, Spanish and Catalan. Light and dark themes, Android's dynamic colors.

It works offline. No account and no data collection.

## How it's built

Kotlin, Jetpack Compose, Hilt and Room, in a project split into modules. The calculation engine is pure
Kotlin, separate from Android and developed test-first, because a mistake here ends up on the plate.
Free software, **GNU GPL v3.0**.

The pictures show the Italian version.
