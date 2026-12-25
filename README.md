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
| **⚡ Speed Drill** | 60 seconds, multiple choice, beat your high score. |
| **🔥 Streak** | One wrong = game over. How far can you go? |
| **🧠 Blind Stack** | Recite the segment in order with no mistakes. |
| **⚔️ Boss** | All 52 cards, 3 lives, combo multiplier. Earn the S rank. |

## Features

- **XP & Level system** — earn XP from correct answers (10 × combo multiplier), level up with fanfare
- **Combo multiplier** — 5-streak ×2, 10-streak ×3, 15-streak ×4
- **S/A/B/C/D Rank** — end-of-game rank based on accuracy
- **14 achievements** — unlockable badges with toast notifications
- **Spaced repetition** — weak cards appear more often (weighted by per-card accuracy)
- **Hint system** — 4 levels: color → suit → full card → memory scene. No XP if used.
- **Card picker** — on-screen buttons for rank (Numbers/Face Cards) and suit, with auto-submit
- **Number picker** — 13-column grid (1–52) for Reverse mode, no keyboard needed
- **Segment practice** — drill specific ranges (1–13, 14–26, 27–39, 40–52, 1–16, 1–32, custom)
- **Progress map** — 52-cell grid showing per-card mastery (red → yellow → green)
- **Per-card stats** — seen/correct/wrong counts in localStorage
- **Best records** — best streak and best speed score
- **Sound effects** — Web Audio API beeps, ascending combo pitch, level-up fanfare
- **Haptics** — iPhone vibration on correct/wrong/achievement
- **Particle effects** — confetti on S rank, particle burst on correct multiple-choice
- **Offline** — fully self-contained, works with no internet

## Tech Stack

- Single HTML file, ~1,600 lines
- Inline `<style>` and `<script>` — no external dependencies
- localStorage for persistence (XP, stats, achievements, bests)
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
