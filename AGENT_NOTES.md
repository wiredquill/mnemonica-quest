# Agent Handoff Notes — Mnemonica Quest

> **Purpose:** This document gives an AI coding agent the context needed to continue developing Mnemonica Quest. Read this before making changes.

## Project Location

```
/data/mnemonica-quest/
├── index.html      # The ENTIRE app — ~1,600 lines, single file
├── README.md       # User-facing readme
├── PRD.md          # Product requirements document
└── AGENT_NOTES.md  # This file
```

## Architecture

Everything is in `index.html`. There are no external files, no build step, no dependencies. The file has three sections:

1. **`<style>` block** (lines ~1–420) — all CSS
2. **`<body>` HTML** (lines ~420–480) — screen containers (home, game, end, stack view)
3. **`<script>` block** (lines ~480–1598) — all JavaScript

### CSS Organization

CSS is organized by component:
- `:root` — CSS custom properties (colors, spacing)
- `.screen` — screen switching (`.active` class shows)
- `.home` — home screen layout
- `.level-badge`, `.xp-bar`, `.mastery-*` — XP/mastery UI
- `.progress-map`, `.map-cell` — 52-cell mastery grid
- `.segment-*`, `.seg-chip` — segment selector
- `.mode-grid`, `.mode-card` — game mode buttons
- `.game`, `.game-header` — in-game UI
- `.flip-container`, `.flip-inner`, `.playing-card` — 3D card flip
- `.picker-*`, `.p-btn` — card picker (rank/suit buttons)
- `.np-*` — number picker (Reverse mode position grid)
- `.hint-*` — hint button and display
- `.choice-*` — multiple choice buttons
- `.end-*` — end screen (rank, score, stats)
- `.stack-*` — stack view (full list with scenes)

### JS Organization

The JS is organized in sections marked by `// ===== SECTION =====` comments:

1. **DATA** — `STACK` array (52 cards with pos, rank, suit, color, scene), `RANK_NAMES`
2. **STATE** — `state` object, `playerData`, `cardStats`, `bests`, `achievements`
3. **AUDIO** — `audioCtx`, `beep()`, `sndCorrect()`, `sndWrong()`, `sndLevelUp()`, `haptic()`
4. **CARD RENDERING** — `cardHTML()`, `fullCardName()`
5. **NAVIGATION** — `showScreen()`, `goHome()`
6. **HOME** — `updateHome()` (renders XP, mastery, progress map, achievements)
7. **SEGMENT SELECTOR** — `setRange()`, `setCustomRange()`
8. **QUEUE** — `buildQueue(count)` (weighted, no repeats), `pickRandomCard(exclude)`
9. **GAME** — `startGame(mode)`, `nextCard()`, `renderCard()`, `updateScore()`, `getComboMult()`
10. **HINT** — `useHint()` (4 levels), `useChoiceHint()` (eliminate 2 wrong)
11. **CARD PICKER** — `pickerHTML()`, `pickRank()`, `pickSuit()`, `submitPickerAnswer()`
12. **NUMBER PICKER** — `numberPickerHTML()`, `pickNumber()`, `submitNumberPicked()`
13. **ANSWER SUBMISSION** — `submitTextAnswer()`, `submitNumberAnswer()`, `submitChoice()`, `submitBlindAnswer()`, `submitPickerAnswer()`, `submitNumberPicked()`
14. **RECORDING** — `recordResult(pos, isCorrect)` — updates stats, streak, combo
15. **XP** — `gainXP(amount)`, `getLevelInfo()`, `onCorrect()` (no XP if hint used)
16. **FEEDBACK** — `showFeedback()`, `showScorePopup()`, `burstParticles()`, `confetti()`
17. **END SCREEN** — `endGame()`, `getRank(acc)`, `restartGame()`
18. **ACHIEVEMENTS** — `ACHIEVEMENTS` array, `unlockAch()`, `showAchievementToast()`
19. **STACK VIEW** — `showStack()` (full list with scenes)
20. **INIT** — `updateHome()`, touch event handlers, audio resume

### Key Data Structures

```javascript
// Each card in STACK
{ pos: 1, card: '4♣', rank: '4', suit: '♣', color: 'black', scene: "Ford truck clubs a Toyota truck that won a 1st-place blue ribbon" }

// state object
{
  mode: 'flashcard',         // current game mode
  range: { start: 1, end: 13 }, // selected segment
  queue: [],                 // upcoming cards
  current: null,             // current card object
  correct: 0, wrong: 0,     // score
  streak: 0, combo: 0,      // streak tracking
  xpGained: 0,              // XP this session
  lives: 3,                  // boss mode lives
  timer: null, timeLeft: 60, // speed mode
  gameActive: false,        // game in progress?
  hintLevel: 0,             // 0-4 hint levels used
}

// Per-card stats (localStorage 'mnemonica_stats')
{ 1: { seen: 5, correct: 3, wrong: 2 }, ... }

// Player data (localStorage 'mnemonica_player')
{ xp: 50, totalXP: 1250 }

// Bests (localStorage 'mnemonica_bests')
{ streak: 12, speed: 18 }

// Achievements (localStorage 'mnemonica_ach')
['first_correct', 'streak_5', ...]
```

### Key Design Decisions

1. **No back-to-back repeats** — `buildQueue()` filters out the last card's position before weighted random selection. `nextCard()` also rotates if the front of the queue matches the current card.

2. **Hint penalty** — if `state.hintLevel > 0` when a correct answer is submitted, `onCorrect()` returns early (no XP, no streak increment). `recordResult()` also checks `state.hintLevel` to skip streak increment.

3. **Card picker auto-submit** — when both `pickerRank` and `pickerSuit` are set, `tryAutoSubmit()` fires after 250ms. Same for number picker (300ms).

4. **Boss mode forces full range** — `startGame('boss')` sets `state.range = { start: 1, end: 52 }` regardless of segment selector.

5. **Segment selector affects all modes** — `buildQueue()` and `pickRandomCard()` both filter by `state.range.start`/`state.range.end`.

6. **Reverse mode uses number picker** — no keyboard. 13-column grid with in-range highlighting.

7. **3D card flip** — `.flip-inner` with `transform: rotateY(180deg)` on `.flipped` class. Only used in Reverse mode (without the flipped class — just shows the face).

## Known Issues / Edge Cases

- If the range is very small (e.g. 1–3), `buildQueue()` may struggle to avoid repeats. The adjacency filter handles this by falling back to the full weighted list if no non-repeating cards are available.
- `pickRandomCard()` can return `null` if the range is too small and all cards are excluded. The choice mode handles this with a `while` loop that checks `if (r)`.
- iOS Safari requires `AudioContext.resume()` on user interaction — handled by the `click`/`touchstart` listeners at the bottom of the script.
- localStorage is per-device — no sync between Mac and iPhone.

## How to Make Changes

### Add a new game mode
1. Add it to the mode grid in the HTML (`<div class="mode-card" onclick="startGame('newmode')">`)
2. Add a title in the `titles` object in `startGame()`
3. Add rendering logic in `renderCard()` under `else if (m === 'newmode')`
4. Add answer submission function
5. Add to `endGame()` titles object

### Add a new achievement
1. Add to `ACHIEVEMENTS` array
2. Add unlock check in `endGame()` or wherever appropriate
3. `unlockAch(id)` handles the rest (toast, save)

### Change the stack
Replace the `STACK` array with your own card order. Each entry needs: `pos`, `card`, `rank`, `suit`, `color` (`'red'` or `'black'`), `scene` (mnemonic).

### Modify CSS
All CSS is in the `<style>` block. Uses CSS custom properties (`--accent`, `--bg`, etc.) defined in `:root`.

## Git

```bash
cd /data/mnemonica-quest
git remote add origin https://github.com/wiredquill/mnemonica-quest.git
git add -A
git commit -m "Initial commit: Mnemonica Quest flashcard trainer"
git push -u origin main
```
