---
alt_url: /en/projects/proportion/
title: "ProPortion"
tagline: "Ricalcola le dosi delle ricette: per persone, ingrediente, fattore o dispensa."
language: "Kotlin"
tags: ["Android", "Jetpack Compose"]
playstore: null
private_repo: true
featured: true
order: 1
shots:
  - file: proportion/home.webp
    alt: "Dashboard con il ricettario"
  - file: proportion/scale.webp
    alt: "Risotto ricalcolato per 8 persone"
  - file: proportion/cook-mode.webp
    alt: "Modalità cucina con ingredienti e procedimento"
---

<!-- playstore: aggiungi il link Play Store quando lo hai a portata di mano -->

La ricetta è per quattro, a tavola siete in sette, e di farina ne avete solo 300 grammi. ProPortion
rifà i conti al posto vostro, e li fa da cuoca: sa che le uova non si possono dimezzare, che "un pizzico
di sale" non si moltiplica e che una torta grande una volta e mezza non cuoce per una volta e mezza il
tempo.

## Cosa fa

- **Quattro modi per ricalcolare una ricetta:** per numero di persone, per un ingrediente che avete, per
  un fattore (×0,5, ×2, o a piacere), oppure per quello che c'è in dispensa, indicando l'ingrediente
  che vi limita.
- **Avvisi intelligenti:** arrotonda uova, spicchi e fette, e quando la dose cambia molto avvisa per il
  forno e suggerisce il diametro della teglia.
- **Modalità cucina** a schermo acceso, lista della spesa, conversioni tra peso, volume e quantità,
  unità imperiali comprese.
- **Il ricettario è vostro:** varianti salvate, condivisione come testo o come file, backup completo.
- **Su più dispositivi**, se volete: le ricette si allineano attraverso una cartella scelta da voi.
- Italiano, inglese, spagnolo e catalano. Temi chiari e scuri, colori dinamici di Android.

Funziona senza rete. Nessun account e nessuna raccolta di dati.

## Com'è fatta

Kotlin, Jetpack Compose, Hilt e Room, in un progetto diviso in moduli. Il motore di calcolo è Kotlin puro,
separato da Android e sviluppato a partire dai test, perché un errore qui finisce nel piatto.
Software libero, licenza **GNU GPL v3.0**.
