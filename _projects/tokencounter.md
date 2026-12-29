---
alt_url: /en/projects/tokencounter/
title: "TokenCounter"
tagline: "Quanti token ti restano questo mese? Un grafico nel terminale, con la previsione."
language: "Python"
tags: ["TUI", "CLI"]
github: "https://github.com/MarKco/tokencounter"
order: 2
shots:
  - file: tokencounter/overrun.webp
    alt: "Grafico con il consumo oltre il ritmo ideale e l'avviso di esaurimento"
  - file: tokencounter/on-budget.webp
    alt: "Grafico con il consumo rientrato nel budget"
---

Chi usa strumenti di intelligenza artificiale ha spesso un tetto mensile, e scopre di averlo superato
quando è tardi. TokenCounter mostra in un grafico, dentro il terminale, se stai andando troppo veloce e
in che giorno finirai la scorta.

## Cosa fa

- **Consumo contro ritmo ideale:** inserisci ogni tanto il valore attuale e vedi subito se sei sopra o
  sotto il budget.
- **Una previsione:** la tendenza, con il suo margine di incertezza, dice se e quando arriverai al
  limite.
- **Quanto puoi usare oggi** senza sforare.
- **In percentuale o in dollari**, con un tetto a scelta. Le due modalità hanno dati separati e si passa
  dall'una all'altra con `Ctrl+M`.
- **Grafici** a linee o a barre, consumo giornaliero, giorno di azzeramento configurabile.

Per provarla c'è una demo con dati simulati (`Ctrl+D`), che non tocca quelli reali. I dati restano in un
file sul tuo computer.

## Com'è fatto

Python con Textual, per un'interfaccia a colori che vive nel terminale. La previsione è una regressione
che dà più peso ai giorni recenti. L'interfaccia è in italiano.
