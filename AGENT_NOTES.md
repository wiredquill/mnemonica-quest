# Agent Handoff Notes — Mnemonica Quest

> **Purpose:** This document gives an AI coding agent the context needed to continue developing Mnemonica Quest. Read this before making changes.

## Layout

Everything is in `index.html` (CSS, markup, JS). No dependencies, no build step. Keep it that way.

JS sections, in order: DATA, STORAGE, HELPERS, CARD ART (SVG), SOUND / FX, HOME, STUDY SHEET, GAME, END, BACKUP, INPUT.

## Rules to preserve

- `answer()` is the only place an answer is scored. Clean = right and no hint; only clean earns point, XP, streak, mastery.
- `q.answered` blocks double submits. All delayed calls go through `later()` so leaving a game cancels them.
- The current game is `g` (null when not playing). `prefs.range` is the chosen segment; Boss uses 1–52 without changing it.
- All clicks are delegated from one listener using `data-*` attributes.

## Storage keys

`mnemonica_player`, `mnemonica_stats` (per card: seen, correct, wrong, hinted, box, due), `mnemonica_bests`, `mnemonica_ach`, `mnemonica_prefs`.

## Adding a mode

Add a tile with `data-mode`, a title in `MODES`, and a branch in `ask()` that sets the question type (`card`, `num` or `choice`).

