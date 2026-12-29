---
alt_url: /en/projects/parakeet/
title: "Parakeet"
tagline: "Una sveglia intelligente, che sa quanto tempo hai per fare quello che devi fare."
language: "Kotlin"
tags: ["Android", "Jetpack Compose"]
github: "https://github.com/MarKco/parakeet"
order: 11
shots:
  - file: parakeet/main.it.webp
    alt: "Schermata principale: prossima sveglia alle 7:00"
  - file: parakeet/activities.it.webp
    alt: "Scelta delle attività del mattino e dei minuti"
  - file: parakeet/routines.it.webp
    alt: "Routine per i feriali e per il weekend"
  - file: parakeet/ringing.it.webp
    alt: "La sveglia che suona, si spegne scorrendo"
  - file: parakeet/dark.it.webp
    alt: "Tema scuro"
---

A che ora devi svegliarti domani? Dipende da quello che devi fare prima di uscire: doccia,
colazione, caffè, il cane. L'unica cosa che sai davvero è a che ora devi essere fuori di casa.
Parakeet parte da lì e fa il conto al posto tuo.

## Cosa fa

- **Calcola la sveglia:** imposti l'ora di uscita, tocchi le attività del mattino, ognuna con la sua
  durata, e vedi subito a che ora ti sveglierai.
- **Routine settimanali:** feriali, weekend, palestra. La sveglia si riprogramma da sola, e se un
  giorno è diverso cambi solo quello.
- **Si spegne come vuoi tu:** scorrendo, risolvendo un calcolo, scuotendo il telefono o inquadrando un
  codice QR, magari quello appeso vicino alla caffettiera.
- **Promemoria facoltativi:** il riepilogo della sera, un avviso prima della sveglia per saltarla se
  sei già in piedi, e "è ora di uscire".
- **Più telefoni, un solo piano:** attività e routine si allineano attraverso una cartella scelta da te.

Nessun account, nessuna pubblicità, nessuna connessione a Internet.

## Com'è fatta

È nata anni fa in Java e oggi è riscritta in Kotlin, con Jetpack Compose, Hilt, Room e DataStore. Una sveglia
non può sbagliare: deve suonare all'ora esatta anche a telefono bloccato o dopo un riavvio, e su
questo si concentra buona parte del lavoro e dei test.
