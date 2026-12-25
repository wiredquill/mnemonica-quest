# 🃏 Mnemonica Quest

A gamified flashcard trainer for learning the **Rick Lax Mnemonica** playing card stack — a 52-card memorized deck order used by magicians and mentalists.

Built as a single self-contained HTML file. No dependencies, no build step, no server. Works offline on Mac, iPhone, and any modern browser.

## Play Now

Open `index.html` in any browser. On iPhone, tap **Share → Add to Home Screen** for a full-screen PWA-like experience with sound and haptics.

## Game Modes

| Mode | How it works |
|------|-------------|
| **🎴 Flashcards** | See a position number, type or tap the card. Spaced repetition weighted. |
| **🔄 Reverse** | See the card, tap the position number (1–52 grid). Bidirectional recall. |
| **🎯 Multiple Choice** | 4 options, pick the right card for each position. |
| **🃏 Daily Deal** | Spaced review: due cards first, then up to 5 new ones, each introduced with its scene. |
| **↔️ Neighbours** | See a card, name the one before or after it. |
| **✂️ Any Card, Any Number** | Work out how many cards to cut to move a card to a given position. |
| **⚡ Speed Drill** | 60 seconds, multiple choice, beat your high score. |
| **🔥 Streak** | One wrong = game over. How far can you go? |
| **🧠 Blind Stack** | Recite the segment in order with no mistakes. |
| **⚔️ Boss** | All 52 cards in order, multiple choice, 3 lives, combo multiplier. |

## Features

- **Scoring** — only a clean answer earns a point, XP (10 × combo: 5-streak ×2, 10 ×3, 15 ×4) and streak credit. A hinted answer earns nothing and neither breaks nor extends the streak.
- **Hints** — 4 steps, suited to the direction of the question (multiple choice removes two options)
- **Drawn playing cards** — SVG cards with real pip layouts, no image files
- **Deck heat map** — tap any position to study its card and scene, with read-aloud
- **End of round** — S–D rank, missed cards, and a one-tap drill of just those
- **Keyboard play** — type `4c`, `10h`, `qs`; keys 1–4 for choices; `?` for a hint; Esc to leave
- **Back up / restore** — move progress between devices as a JSON file
- **14 achievements**, sound (mutable), particle effects, reduced-motion support
- **Haptics** — on browsers that support vibration (iPhone Safari does not)
- **Offline** — no dependencies, no network

## Tech Stack

- Single HTML file, ~950 lines
- Inline `<style>` and `<script>` — no external dependencies
- localStorage for persistence (XP, stats, achievements, bests, preferences)
- Web Audio API for sound
- CSS Grid + Flexbox for responsive layout
- PWA meta tags for iOS Add to Home Screen

## File Structure

```
mnemonica-quest/
├── index.html      # The entire app — HTML, CSS, and JS in one file
├── README.md       # This file
├── PRD.md          # Product Requirements Document
└── AGENT_NOTES.md  # Handoff notes for AI coding agents
```

## License

Personal project. The Rick Lax Mnemonica stack and mnemonic scenes are proprietary to Rick Lax.
