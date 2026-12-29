---
title: "TokenCounter"
tagline: "How many tokens do you have left this month? A chart in the terminal, with a forecast."
language: "Python"
tags: ["TUI", "CLI"]
github: "https://github.com/MarKco/tokencounter"
order: 2
alt_url: /progetti/tokencounter/
shots:
  - file: tokencounter/overrun.webp
    alt: "Chart with usage above the ideal pace and a run-out warning"
  - file: tokencounter/on-budget.webp
    alt: "Chart with usage back within budget"
---

People who use AI tools often have a monthly allowance, and find out they have exceeded it when it's too
late. TokenCounter shows you on a chart, inside the terminal, whether you are going too fast and on
which day you will run out.

## What it does

- **Usage against the ideal pace:** enter the current value now and then and see at once whether you are
  above or below budget.
- **A forecast:** the trend, with its margin of uncertainty, tells you if and when you will hit the
  limit.
- **How much you can use today** without going over.
- **In percentage or in dollars**, with a ceiling of your choice. The two modes keep separate data and
  you switch between them with `Ctrl+M`.
- **Charts** as lines or bars, daily usage, a configurable reset day.

To try it out there is a demo with simulated data (`Ctrl+D`) that doesn't touch the real one. Your data
stays in a file on your computer.

## How it's built

Python with Textual, for a colorful interface that lives in the terminal. The forecast is a regression
that gives more weight to recent days. The interface is in Italian.
