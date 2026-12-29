---
alt_url: /en/projects/tracker-porti/
title: "Tracker Porti"
tagline: "Le navi di un porto in tempo reale, con un punteggio di rischio per ciascuna."
language: "JavaScript"
tags: ["Web", "PWA", "Node.js"]
github: "https://github.com/MarKco/tracker-porti"
order: 3
shots:
  - file: tracker-porti/live.it.webp
    alt: "Mappa delle navi presenti e tabella con il punteggio di rischio"
  - file: tracker-porti/replay.it.webp
    alt: "Replay storico dei movimenti sulla mappa"
  - file: tracker-porti/areas.it.webp
    alt: "Scelta di un'area da sorvegliare sulla mappa"
---

Le navi trasmettono di continuo la loro posizione con un segnale radio, l'AIS. Tracker Porti lo
raccoglie, lo mette su una mappa e aiuta a capire quali navi meritano uno sguardo in più, in particolare
per il possibile trasporto di armi. È partito dal porto di Bari e oggi funziona per qualsiasi porto o
tratto di mare.

## Cosa fa

- **Mappa in tempo reale** delle navi presenti in una o più aree, disegnate direttamente sulla mappa.
- **Punteggio di rischio da 0 a 100**, con i motivi spiegati uno per uno: comportamento, bandiera,
  ispezioni, liste di sanzioni internazionali. È un indizio da verificare, non un verdetto.
- **Navi seguite ovunque**, con notifiche nell'app e su Telegram.
- **Replay:** si torna indietro nel tempo e si rivedono i movimenti, incontri in mare compresi.
- **Statistiche** sul traffico del porto ed esportazione dei dati.
- Si usa dal browser e si installa come un'app, con utenti, ruoli e gruppi. Manuale in italiano e
  inglese.

## Com'è fatto

Node.js ed Express con SQLite, WebSocket per il flusso AIS e un'interfaccia in JavaScript senza
framework. Il difficile sono i dati veri: segnali che spariscono, fonti che non rispondono, informazioni
in contrasto tra loro. Software libero, licenza **GNU GPL v3.0**.
