---
alt_url: /en/projects/androidapilevels/
title: "Android API Levels"
tagline: "Tutte le versioni di Android e i loro livelli API, anche offline."
language: "Kotlin"
tags: ["Android", "Jetpack Compose"]
github: "https://github.com/MarKco/androidapilevels"
order: 5
shots:
  - file: androidapilevels/list.it.webp
    alt: "Elenco delle versioni di Android"
  - file: androidapilevels/detail.it.webp
    alt: "Scheda di Android 17 con livello API e nome in codice"
  - file: androidapilevels/dark.it.webp
    alt: "Tema scuro"
---

"Android 14 che API è?" Chi sviluppa app se lo chiede di continuo, e chi ha un telefono se lo chiede
quando un'app gli dice che la sua versione è troppo vecchia. Qui la risposta è a portata di dito, anche
senza rete.

## Cosa fa

- **Tutte le versioni di Android in un elenco:** numero, livello API, nome in codice, data di uscita e
  logo.
- **Il tuo telefono è evidenziato:** vedi subito quale versione hai e se riceve ancora aggiornamenti.
- **Ricerca e filtri:** per nome o numero, solo le versioni supportate o solo quelle abbandonate.
- **Sempre aggiornata:** l'elenco è dentro l'app e, quando c'è rete, si completa con le versioni appena
  uscite.
- Italiano e inglese, tema chiaro e scuro, impaginazione adatta anche ai tablet.

## Com'è fatta

Kotlin, Jetpack Compose e Retrofit, con i dati locali che vengono sempre prima della rete e un profilo
di avvio (baseline profile) per aprirsi in fretta. Software libero, licenza **GNU GPL v3.0**.
