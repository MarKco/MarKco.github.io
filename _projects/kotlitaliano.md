---
alt_url: /en/projects/kotlitaliano/
title: "Kotlitaliano"
tagline: "E se si potesse programmare in italiano? Le funzioni di Kotlin, tradotte."
language: "Kotlin"
tags: ["Libreria"]
github: "https://github.com/MarKco/kotlitaliano"
order: 9
cover_code: 'listaDi("ciao", "mondo").perOgni { stampaLinea(it) }'
---

Kotlitaliano è un esperimento giocoso: dà un nome italiano alle
funzioni più comuni di Kotlin, così che un programma si legga quasi come una frase.

```kotlin
val nomi = listaDi("Ada", "Grace", "Margherita")

nomi.filtra { it.length > 3 }
    .ordina()
    .perOgni { stampaLinea("Ciao, $it!") }
```

## A cosa serve

- **A insegnare:** chi muove i primi passi può concentrarsi sulla logica, senza dover imparare insieme
  anche le parole inglesi.
- **A giocare con il linguaggio:** liste, mappe, condizioni, cicli e operazioni, tutti con un nome
  italiano.
- **Non serve** per il lavoro vero: nel codice di produzione è meglio parlare la lingua di tutti.

## Com'è fatta

È una libreria di funzioni di estensione, quasi tutte `inline`: il compilatore le sostituisce con le originali, quindi
l'italiano non rallenta il programma.
