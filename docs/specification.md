# Sudoku PWA – Functional Specification (No Technology Choices)

## 1) Product Scope & Goals
- **Platforms:** Desktop, iPad, iPhone. The game **must support full‑screen** play on all.
- **Core Goal:** Provide a smooth, fair, and accessible Sudoku experience with robust offline play and persistent progress.
- **Out of Scope:** Implementation technologies, frameworks, libraries, hosting, and deployment choices.

## 2) Game Rules & Board
- **Grid:** Standard 9×9 grid subdivided into nine 3×3 boxes.
- **Symbols:** Digits 1–9.
- **Objective:** Fill empty cells so each row, column, and 3×3 box contains all digits 1–9 exactly once.
- **Given Clues:** Immutable (cannot be edited) and visually distinct from player entries.
- **Validity:** A move is valid if it does **not** duplicate a digit in the same row, column, or 3×3 box.
- **Completion:** Puzzle is complete when all cells are filled and valid; trigger a completion state (see §7).

## 3) Game Modes & Variants
- **Classic Mode:** Standard rules only.
- **Timed Mode:** Same as Classic, but track elapsed time; optionally display best times per difficulty.
- **Daily Puzzle:** One new puzzle per calendar day (seeded by date); can be played later.
- **Custom Puzzle:** User can input/import a puzzle (via text or simple UI) and play it.
- **Pencil‑Marks (Candidates) Toggle:** Allow players to add small candidate digits to cells.
- **Optional Variants (disable by default):**
  - **X‑Sudoku (Diagonals):** Both main diagonals must also contain 1–9.
  - **Killer Sudoku (Cages):** Show cage sums; digits in a cage may not repeat. (If enabled, applies to relevant puzzles only.)
  - **No‑Mistakes Mode:** Disallow committing an invalid digit (hard block).

## 4) Difficulty & Puzzle Quality
- **Difficulty Levels:** Easy, Medium, Hard, Expert.
- **Generation Requirements (functional):**
  - Each puzzle has a **unique solution**.
  - Difficulty approximates required logical techniques (see §5) and clue count.
  - Generator produces puzzles quickly and supports **offline** generation.
- **Import/Validation:** On importing puzzles, verify **unique solution**; otherwise warn and allow cancel/continue.

## 5) Player Aids & Logic Techniques
- **Optional Aids (each can be toggled in Settings):**
  - **Conflict Highlighting:** Visually mark conflicts in row/column/box when a digit is entered.
  - **Real‑Time Validation:** Flag incorrect final digits immediately (does not apply to pencil‑marks).
  - **Show Remaining Counts:** For digits 1–9, show how many remain to be placed.
  - **Highlight Same Digits:** Tap a digit to highlight all instances and related peers.
  - **Auto‑Update Pencil‑Marks:** When a digit is placed, remove that candidate from peers.
  - **Smart Hints:** Provide the next **logically deducible** step (never guess). Indicate the technique used.
  - **Undo/Redo:** Unlimited step‑based history for the current puzzle.
  - **Error Limit (optional):** Track mistakes; optionally end run at N mistakes (for Timed/Challenge modes).
- **Recognized Techniques (for Hint/Validation logic):**
  - Singles: **Naked Single**, **Hidden Single**
  - Subsets: **Naked Pair/Triple/Quad**, **Hidden Pair/Triple/Quad**
  - Interactions: **Pointing Pair/Triple**, **Box‑Line Reduction**
  - Line/Box: **Claiming**
  - Advanced (Expert): **X‑Wing**, **Swordfish**, **Simple Coloring** (at least one advanced technique supported)

## 6) Inputs & Controls
- **Pointer (Mouse/Touch):**
  - Tap/click a cell to select. Tap a digit (1–9) on an on‑screen number pad to place; long‑press or a toggle to place pencil‑marks.
  - Double‑tap or long‑press to clear a cell (if not a clue).
- **Keyboard (Desktop):**
  - Arrow keys / WASD to move selection. Number keys 1–9 to place digits. Shift (or a dedicated toggle) for pencil‑marks. Delete/Backspace clears.
  - Shortcuts: Z/Y for Undo/Redo, H for Hint, P for Pencil‑Marks toggle, R for restart puzzle confirmation.
- **Gamepad (optional):**
  - D‑pad moves; A confirms digit; X toggles pencil‑marks; B clears; shoulder buttons cycle digits.
- **Multi‑Select (optional):** Allow dragging to select multiple cells for batch candidate edits.

## 7) Game States & Feedback
- **New Game Flow:** Choose mode and difficulty (or Daily/Custom). Confirm start.
- **In‑Game HUD:** Shows time, mistakes (if enabled), remaining cells/digits, and selected aid toggles.
- **Pause:** Pause overlay with resume/restart/quit options; timer pauses.
- **Completion State:**
  - Show **time**, **mistakes**, **difficulty**, and **techniques used** (if tracked).
  - Offer **share** (copy text/emoji grid with time & date seed), **play again**, **rate difficulty** prompt.
  - Record stats (see §8).

## 8) Progress, Stats & Persistence
- **Auto‑Save:** Persist board, notes, settings, and timer **offline**; restore on next launch.
- **Per‑Difficulty Stats:** Best time, average time, total wins, completion rate, streaks (for Daily).
- **History:** Recent puzzles with finish status and time; allow resuming in‑progress puzzles.
- **Cloud‑Agnostic Sync (optional):** Export/import saves as a portable file or code; manual only.

## 9) UI/UX Requirements
- **Responsive Layout:**
  - **Full‑Screen** on all platforms; safe‑area awareness (notch/home indicator).
  - Grid scales to available space; digits remain readable and tappable.
  - On small screens, provide a compact toolbar and sticky number pad.
- **Visual Clarity:**
  - Distinguish **givens**, **final digits**, and **pencil‑marks** clearly.
  - Indicate current selection and its row/column/box peers.
  - Provide light/dark themes and high‑contrast mode.
- **Animations (subtle):** Selection changes, conflicts, hint highlights, and completion confetti (reduced‑motion respects system setting).
- **Sound (optional):** Ticks on entry, error buzz on conflicts, success chime on completion; mute toggle.

## 10) Settings
- **Toggles:** Conflict highlighting, real‑time validation, auto‑pencil updates, highlight same digits, remaining counts, error limit (with N), sound, haptics (mobile), reduced motion.
- **Appearance:** Theme (light/dark/system/high‑contrast), digit font size, candidate style (centered vs corner).
- **Controls:** Enable keyboard shortcuts; long‑press duration for touch; default pencil‑mark mode.
- **Data:** Reset stats, clear saves (with confirmation), export/import progress.
- **Variants:** Enable/disable X‑Sudoku, Killer Sudoku; No‑Mistakes mode.

## 11) Accessibility & Internationalization
- **Accessibility:**
  - Screen‑reader labels for cells (e.g., “Row 4, Column 7: empty. Candidates: 1,3,8”). Announce conflicts.
  - Full keyboard support. Focus order and visible focus outlines.
  - Adjustable text size; high‑contrast theme; reduced motion support.
  - Large tap targets for keypad and controls.
- **Internationalization:**
  - Localizable strings (including date formats and share text).
  - Digit set remains 1–9; locale affects only text and formats.

## 12) PWA Functional Requirements
- **Installable:** Web app manifest and icons; provide an **Add to Home Screen** entry point and in‑app install prompt.
- **Offline‑First:** Core game, generator, assets, and current puzzle work offline.
- **Caching Behavior:** Cache static assets and last N puzzles; update content when a new version is available.
- **Persistence:** Save data and settings remain available offline.
- **Launch Modes:** Full‑screen display; support standalone display with appropriate splash and theme colors.
- **Daily Puzzle Clock:** Uses local calendar date; switching timezones changes the daily seed at local midnight.

## 13) Data Model (Functional, Tech‑Agnostic)
- **Puzzle:** id, seed, difficulty, variant flags, given clues (immutable), unique solution flag.
- **Game State:** cell values, candidates, mistakes, elapsed time, paused, aids toggles, start timestamp.
- **Stats:** per difficulty totals, best/avg times, streaks, last played timestamps.
- **Settings:** UI, accessibility, controls, variants, audio, haptics.
- **History:** recent puzzle ids, completion state, duration, technique summary.

## 14) Navigation & Screens
- **Home:** Continue current puzzle; start new (difficulty/variant picker); Daily Puzzle entry; stats; settings.
- **Game Screen:** Grid, keypad, HUD, toolbar (undo/redo/hint/pencil/erase/pause).
- **Stats Screen:** Records by difficulty and daily streaks; filters.
- **Settings Screen:** All toggles and options (see §10).
- **Import/Custom Screen:** Enter puzzle; validate unique solution; start play.
- **How to Play:** Rules, controls, techniques glossary with small examples.

## 15) Error Handling & Edge Cases
- Invalid import (multiple/no solutions): warn and allow cancel/continue as “Practice” (no stats).
- Daily puzzle already finished: allow replay but do not overwrite best time; mark as replay.
- Switching aids mid‑game: permitted; log in history for fairness notes.
- Timer integrity: pauses on backgrounding; resumes on foreground.
- Version updates: migrating saved data should preserve ongoing puzzle.
- Input conflicts: prevent editing given clues; confirm before restart/clear.
- Large digits/candidates overflow: scale UI to prevent overlap.

## 16) Telemetry (Optional, Privacy‑Friendly)
- Locally aggregated counters for starts, finishes, average times, aids usage; no personal data.
- Opt‑in share of anonymous, aggregated stats for difficulty tuning (off by default).

## 17) Acceptance Criteria (Checklist)
- [ ] Full‑screen on desktop/iPad/iPhone; responsive, safe‑area aware.
- [ ] Puzzles generate **offline**, with unique solutions, across four difficulties.
- [ ] Gameplay supports pencil‑marks, undo/redo, hints (at least up to Hidden/Naked subsets and one advanced).
- [ ] Optional aids togglable individually; no hard dependency on them.
- [ ] Auto‑save and restore of in‑progress puzzles; stats tracked per difficulty and for Daily.
- [ ] Daily puzzle seeded by local date; playable offline after first load.
- [ ] Completion screen with time, mistakes, technique summary, share.
- [ ] Accessibility: keyboard navigation, screen‑reader labels, high‑contrast mode, reduced motion.
- [ ] Installable PWA with offline cache of core assets and current puzzle.
- [ ] Import/Custom puzzles validated for unique solution or clearly marked practice.
