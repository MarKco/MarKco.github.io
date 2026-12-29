---
alt_url: /en/projects/majon/
title: "Majon"
tagline: "Il contarighe per la maglia che ti ricorda lo schema al momento giusto."
language: "Kotlin"
tags: ["Android", "Jetpack Compose"]
github: "https://github.com/MarKco/Majon"
order: 4
shots:
  - file: majon/counter.it.webp
    alt: "Contatore: riga 19 di 120 con la nota da seguire"
  - file: majon/projects.it.webp
    alt: "Elenco dei progetti con l'avanzamento"
  - file: majon/parts.it.webp
    alt: "Le parti di un maglione: davanti, dietro, manica"
  - file: majon/notes.it.webp
    alt: "Note legate a una riga o a un intervallo"
---

Chi lavora a maglia lo sa: basta una telefonata per perdere il conto. Majon tiene il segno al posto
tuo, con un unico grande pulsante da toccare a fine riga, e ti ricorda le istruzioni dello schema
proprio quando servono.

## Cosa fa

- **Conta senza pensarci:** un tocco per ogni riga, con vibrazione di conferma. Lo schermo resta
  acceso mentre lavori e un tocco sbagliato si annulla.
- **Le istruzioni al momento giusto:** scrivi "diminuisci di 2 maglie alla riga 20" o "righe dispari
  a punto diritto" e la nota compare quando arrivi a quella riga, con un'anteprima della prossima.
- **A mani libere:** comandi vocali ("avanti", "vai alla riga 40", "quante righe mancano") e tasti del
  volume usati come + e −.
- **Progetti e parti:** davanti, dietro, maniche, ognuno con la sua percentuale, più filato e ferri
  usati.
- Italiano e inglese, tema chiaro e scuro, esportazione e importazione di tutti i dati.

Niente pubblicità, niente account: l'app non usa Internet e non salva mai l'audio.

## Com'è fatta

Kotlin e Jetpack Compose, con Hilt, Room e DataStore. La parte più delicata è non perdere mai una
riga: il conteggio e le note sono coperti da test automatici, sia sulla logica sia sull'interfaccia.
Software libero, licenza **GNU GPL v3.0**.
