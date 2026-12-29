---
alt_url: /en/projects/workitout/
title: "WorkItOut"
tagline: "Ti dice a che ora puoi uscire dal lavoro, pause comprese."
language: "Kotlin"
tags: ["Android", "Jetpack Compose"]
github: "https://github.com/MarKco/workItOut"
order: 8
shots:
  - file: workitout/home.it.webp
    alt: "Giornata in corso: 4 ore e 40 su 8, con l'uscita stimata"
  - file: workitout/notification.it.webp
    alt: "La notifica con il tempo che manca e i bottoni per pausa e uscita"
  - file: workitout/history.it.webp
    alt: "Storico delle giornate con gli straordinari"
  - file: workitout/statistics.it.webp
    alt: "Statistiche: ore lavorate, saldo e ultimi 14 giorni"
  - file: workitout/dark.it.webp
    alt: "Tema scuro"
---

"Se sono entrato alle 8:47 e ho fatto cinquanta minuti di pausa, a che ora posso uscire?" WorkItOut
risponde a questa domanda per tutta la giornata, senza calcoli a mente e senza fogli di calcolo.

## Cosa fa

- **L'ora di uscita sempre in vista:** segni ingresso e pause con un tocco e vedi quanto manca, con
  l'uscita che si aggiorna a ogni pausa.
- **Anche senza aprire l'app:** la notifica della giornata mostra il tempo rimasto e ha i bottoni per
  iniziare la pausa o uscire.
- **Storico modificabile:** hai dimenticato di segnare qualcosa? Correggi orari e pause di qualsiasi
  giorno.
- **Statistiche e straordinari:** ore lavorate, media e saldo per settimana, mese o in totale.
- **Su misura:** ore giornaliere e giorni lavorativi si scelgono; backup e ripristino con un file.

Italiano e inglese, tema chiaro e scuro. I dati restano sul telefono: l'app non chiede nemmeno il
permesso di usare Internet.

## Com'è fatta

Kotlin, Jetpack Compose e DataStore. Il cuore è un calcolo del tempo che deve reggere i casi reali
(sessioni dimenticate, più pause, turni oltre la mezzanotte), scritto separato dall'interfaccia e
coperto da test.
