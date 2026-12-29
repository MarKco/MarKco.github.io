---
title: "Kotlitaliano"
tagline: "What if you could program in Italian? Kotlin's functions, translated."
language: "Kotlin"
tags: ["Library"]
github: "https://github.com/MarKco/kotlitaliano"
order: 9
cover_code: 'listaDi("ciao", "mondo").perOgni { stampaLinea(it) }'
alt_url: /progetti/kotlitaliano/
---

Kotlitaliano is a playful experiment: it gives Italian names to
Kotlin's most common functions, so that a program reads almost like a sentence.

```kotlin
val nomi = listaDi("Ada", "Grace", "Margherita")

nomi.filtra { it.length > 3 }
    .ordina()
    .perOgni { stampaLinea("Ciao, $it!") }
```

(It takes a list of names, keeps those longer than three letters, sorts them and says hello to each.)

## What it's for

- **Teaching:** beginners can focus on the logic, without having to learn the English words at the same
  time.
- **Playing with the language:** lists, maps, conditions, loops and operations, all with an Italian name.
- **Not for real work:** in production code it's better to speak everyone's language.

## How it's built

It is a library of extension functions, almost all of them `inline`: the compiler replaces them with the originals, so
the Italian doesn't slow the program down.
