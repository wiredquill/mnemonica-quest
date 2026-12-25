# PRD — Mnemonica Quest

## Product Overview

Mnemonica Quest is a gamified flashcard trainer for memorizing the Rick Lax Mnemonica playing card stack (52 cards). The app helps magicians and mentalists learn the memorized deck order through spaced repetition, active recall, and game mechanics.

## Target Users

- **Primary:** A single user (the repo owner) learning the Rick Lax Mnemonica stack on their Mac and iPhone
- **Secondary:** Any magician/mentalist who wants to practice a memorized deck

## Platforms

- **Mac** — Safari, Chrome (desktop browser)
- **iPhone** — Safari with "Add to Home Screen" (PWA meta tags, full-screen mode)
- **Offline** — fully self-contained, no server or internet required

## Goals

1. **Learn the 52-card stack** — know which card is at each position (1–52) and vice versa
2. **Learn the mnemonic scenes** — each card has a memory scene (e.g. "Dwarfs' bracelet shows a batter getting 3 strikes" for 7♦)
3. **Practice in segments** — drill ranges like 1–13, 14–26, 1–16, 1–32, or custom
4. **Make it fun** — XP, levels, combos, ranks, achievements, sound, particles, haptics

## Non-Goals

- Not a general-purpose flashcard app
- Not a deck stacking trainer (no cut/shuffle simulation)
- Not a mobile native app (web only, PWA-style)
- No backend, no sync, no multi-user

## Functional Requirements

### FR-1: Card Stack Data
- 52 cards, each with: position (1–52), card code (e.g. "4♣"), rank, suit, color, mnemonic scene
- Hardcoded in the HTML file as a JavaScript array

### FR-2: Game Modes
- **Flashcards** — see position, type/tap card → spaced repetition
- **Reverse** — see card, enter position on a keypad
- **Daily Deal** — spaced review (Leitner intervals: now, 10m, 1d, 3d, 7d, 21d)
- **Neighbours** — name the card before/after
- **Any Card, Any Number** — cards to cut to move a card to a position
- **Multiple Choice** — 4 card options per position
- **Speed Drill** — 60-second timed multiple choice
- **Streak** — one wrong = game over
- **Blind Stack** — recite segment in order
- **Boss** — all 52, 3 lives, combo multiplier

### FR-3: Segment Selector
- Preset ranges: 1–13 (Q1), 14–26 (Q2), 27–39 (Q3), 40–52 (Q4), 1–16, 1–32, All 52
- Custom range: two number inputs (start, end) with Set button
- All game modes respect the selected range

### FR-4: Hint System
- 4 progressive levels: color → suit → full card name → mnemonic scene
- A hinted answer earns no point, XP, streak or mastery credit (includes multiple-choice elimination)
- Position-answer modes use their own steps: quarter → odd/even → scene → position
- Hint button disables after level 4
- Resets on each new card

### FR-5: Card Picker (Touch Input)
- Rank buttons split into "Numbers" (A, 2–10) and "Face Cards" (J, Q, K)
- Suit buttons (♠ ♥ ♦ ♣) with red/black coloring
- Auto-submit when both rank and suit are selected
- Minimum 44px touch target per Apple HIG

### FR-6: Number Entry (Reverse, Any Card Any Number)
- On-screen keypad and physical keyboard
- Auto-submits once no longer number is possible; OK / Enter otherwise

### FR-7: XP & Level System
- 10 XP per correct answer × combo multiplier
- Combo: 5-streak=×2, 10-streak=×3, 15-streak=×4
- Level thresholds scale by ×1.3 per level
- Level-up triggers fanfare sound + haptic
- No XP if hint was used

### FR-8: Rank System
- S (95%+), A (80%+), B (60%+), C (40%+), D (below 40%)
- Confetti on S rank or perfect blind stack

### FR-9: Achievements
- 14 achievements with toast notifications
- Categories: first correct, streak milestones, speed milestones, blind completion, boss S rank, level milestones, mastery milestones

### FR-10: Spaced Repetition
- Per-card stats: seen, correct, wrong (stored in localStorage)
- Weighted queue: unseen cards weight 10, <50% accuracy weight 8, <80% weight 4, ≥80% weight 1
- No back-to-back repeats (adjacency constraint in buildQueue)

### FR-11: Persistence
- `mnemonica_player` — XP, totalXP
- `mnemonica_stats` — per-card seen/correct/wrong
- `mnemonica_bests` — best streak, best speed score
- `mnemonica_ach` — unlocked achievement IDs
- Per-device localStorage (no sync)

### FR-12: Audio & Haptics
- Web Audio API oscillator beeps
- Ascending pitch on combo, descending on wrong
- Level-up 4-note arpeggio
- Haptic vibration on correct (10ms), wrong (30ms), achievement (50ms)

### FR-13: Visual Polish
- Animated gradient background
- 3D card flip animation (Reverse mode)
- Particle burst on correct multiple-choice
- Floating score popups
- Confetti on S rank
- Dark theme with accent colors

## Technical Constraints

- **Single HTML file** — all HTML, CSS, JS inline
- **No dependencies** — no CDN, no npm, no frameworks
- **No build step** — open and play
- **Offline capable** — works with no internet
- **iOS Safari compatible** — PWA meta tags, touch events, haptics
- **No back-to-back repeats** — same card cannot appear twice in a row

## Future Enhancements (Not Implemented)

- Custom stack support (user enters their own card order)
- Timer per card (not just 60s global)
- Streak leaderboard
- Export/import stats
- Dark/light theme toggle
- Multiple stack systems (Aronson, Memorandum, etc.)
