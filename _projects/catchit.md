---
alt_url: /en/projects/catchit/
title: "Catchit"
tagline: "Tra quanto passa il prossimo bus? Per me e mia moglie, in un colpo d'occhio."
language: "Kotlin"
tags: ["Android", "Jetpack Compose"]
github: "https://github.com/MarKco/Catchit"
order: 10
shots:
  - file: catchit/departures.webp
    alt: "Prossimi passaggi verso la stazione, con i ritardi"
  - file: catchit/trip.webp
    alt: "Dettaglio di una corsa: arrivo previsto e fermate"
  - file: catchit/map.webp
    alt: "Mappa con la posizione del bus"
---

Le app dei trasporti mostrano tutta la rete. Io volevo sapere una cosa sola: tra quanto passa il
prossimo mezzo che mi serve? Catchit è nata per due persone, mia moglie e me, e per i nostri tragitti
tra Venezia e Mestre: la apri e la risposta è già lì.

## Cosa fa

- **Prossimi passaggi in tempo reale:** minuti mancanti, ritardi, corse soppresse, con l'ora di arrivo
  a destinazione.
- **Solo le linee utili:** quelle che collegano i nostri posti senza cambi, ognuna con il suo colore.
- **Dov'è il bus?** Una mappa mostra i mezzi in movimento, il percorso e le fermate.
- **Altri giorni:** gli orari di una data futura, per organizzarsi.
- **Funziona anche senza rete**, con gli orari programmati, che si aggiornano da soli.

## Com'è fatta

Kotlin, Jetpack Compose, Hilt e WorkManager, sui dati aperti di AVM/ACTV nei formati GTFS e GTFS
Realtime. L'app scarica l'orario completo, lo filtra sul telefono fino a tenere solo quello che serve e
lo unisce alle previsioni in diretta, senza doppioni. Chi vuole può adattarla alle proprie fermate: è
software libero, licenza **GNU GPL v3.0**. L'interfaccia è in italiano.
