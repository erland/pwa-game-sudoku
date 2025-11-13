# pwa-game-sudoku – Step‑by‑Step Development Plan

This plan assumes:
- The repo will be named **`pwa-game-sudoku`**.
- You will use **`@erlandlindmark/pwa-game-2d-framework`** as the Phaser/scene/PWA scaffolding layer.
- You will use **Jest** for unit tests (especially for Sudoku logic, generators, and state management).

---

## Phase 0 – Project & Framework Setup

**Goal:** A bootable PWA skeleton using the framework, with scenes wired and Jest ready.

1. **Repo & tooling**
   - Create repo `pwa-game-sudoku`.
   - Initialize with your usual setup (e.g. `pnpm` + Vite + TypeScript) or reuse your existing PWA game template based on the framework.
   - Add basic scripts:
     - `dev`, `build`, `preview`
     - `test`, `test:watch`, `test:coverage`

2. **Install dependencies**
   - Add `@erlandlindmark/pwa-game-2d-framework` as a dependency.
   - Ensure Phaser is available through the framework (no direct Phaser import needed unless framework requires it).
   - Add Jest + ts-jest + testing utilities (React or node-based depending on how you test core logic).

3. **Bootstrap game host**
   - Create `src/main.ts` that uses the framework’s `GameHost` (or equivalent) to launch the game:
     - Define initial scene list: `BootScene`, `MenuScene`, `SudokuPlayScene`, `UIScene`, `PauseScene`, `StatsScene`, `SettingsScene`, `HowToPlayScene` (you can add/remove later).
     - Configure game size, pixelArt, resize mode, background color, and PWA-friendly canvas mounting (similar to your other PWA games).

4. **Create minimal scenes**
   - Implement empty but functional scenes (extending the framework’s base scene classes as appropriate):
     - `BootScene`: preload any core assets (fonts, sounds, basic UI atlas) and jump to `MenuScene`.
     - `MenuScene`: display placeholder “New Game”, “Daily Puzzle”, “Continue”, “Settings”, “Stats”, “How to Play” buttons (can be text buttons initially).
     - `SudokuPlayScene`: currently just shows “Sudoku Play” text and a “Back” button.
     - `UIScene`: overlay HUD stub (time, mistakes – just placeholders for now).
     - `PauseScene`: simple “Paused” overlay with Resume / Restart / Quit buttons.
     - `StatsScene`, `SettingsScene`, `HowToPlayScene`: simple placeholder UIs.
   - Ensure scene transitions work (Menu → Play, Pause overlay, back navigation).

5. **Jest setup**
   - Configure Jest for TypeScript (e.g. `ts-jest`).
   - Create `jest.config.ts` aligned with your other PWA game projects.
   - Add a trivial test (e.g. `sum` function) to verify Jest runs.
   - Optionally add a small shared `testUtils` module for Sudoku-core tests later.

**Exit criteria:**
- `pnpm dev` runs and shows a basic menu + empty Sudoku screen.
- Jest tests run successfully with `pnpm test`.

---

## Phase 1 – Core Sudoku Domain & Rules Engine (Framework‑agnostic)

**Goal:** A robust, fully tested Sudoku engine: validation, solver, and (foundation for) generator.

All of this should live in a **pure TS domain** folder (e.g. `src/game/sudoku/core`) with **no Phaser/framework imports**, so it’s easy to test with Jest.

1. **Data structures & types**
   - Define types:
     - `Cell` (row, col, value, given, candidates, maybe `notes`).
     - `Board` (9×9 grid as `Cell[][]` or linear array with helper accessors).
     - `Position` (`row`, `col`, `boxIndex`).
     - `Difficulty` enum (`Easy | Medium | Hard | Expert`).
     - `VariantFlags` (X-Sudoku, Killer, NoMistakes, etc.).
     - `PuzzleDefinition`: id/seed, given clues, difficulty, variant flags, uniqueness flag.
   - Provide helpers:
     - `getRow(board, row)`, `getCol(board, col)`, `getBox(board, boxIndex)`.
     - Conversions between `(row, col)` and index (0–80).

2. **Rule validation**
   - Implement functions:
     - `isMoveValid(board, row, col, value, variantFlags)` – respects row/col/box and optional diagonal/Killer constraints.
     - `findConflicts(board, row, col)` – returns conflicting positions for highlighting.
     - `isBoardComplete(board)` – all cells filled, no conflicts.
   - Add unit tests:
     - Valid and invalid moves for row, column, box.
     - Edge cases: placing same digit multiple times, filling a row, etc.
     - X-Sudoku and (later) Killer constraints (if enabled).

3. **Solver engine (for uniqueness & advanced hints)**
   - Implement a backtracking solver that can:
     - Solve a puzzle.
     - Count solutions (stop early if more than 1).
   - Build a **logic-techniques layer** on top of the solver:
     - Start with basic techniques: Naked/Hidden Singles.
     - Extend with pairs/triples/quads and interactions (Pointing, Box-Line).
     - Add at least one advanced technique (e.g. X-Wing) for Expert.
   - Provide APIs like:
     - `solveWithLogic(puzzle, options)` → returns sequence of logical steps.
     - `hasUniqueSolution(puzzle)` → boolean.
   - Write many Jest tests to ensure:
     - Known puzzles with one solution validate correctly.
     - Multi-solution puzzles are detected.
     - Each technique has targeted tests with small example boards.

4. **Candidate management**
   - Implement helpers:
     - `computeCandidates(board)` – recompute all candidates from scratch.
     - `updateCandidatesAfterMove(board, row, col, value)` – for auto pencil updates.
   - Tests:
     - Candidate sets match expected after placing/removing a digit.
     - Edge cases when clearing a cell or undoing moves.

5. **Game state model**
   - Define a `GameState` type:
     - `puzzle`: original `PuzzleDefinition`.
     - `board`: current `Board` (values + pencil marks).
     - `moves`: history stack for undo/redo.
     - `mistakes`, `startTimestamp`, `elapsedMs`, `paused`, etc.
     - Settings snapshot for this game (e.g. aids toggles).
   - Implement pure functions:
     - `applyMove(state, action)` – place digit, update mistakes, candidates, history.
     - `undo(state)` / `redo(state)`.
     - `restartPuzzle(state)` – reset to initial puzzle.
   - Cover with Jest tests for all transitions.

**Exit criteria:**
- You can load a puzzle as JSON, validate moves, solve it, confirm uniqueness, and run hints purely in Node/Jest.
- All core logic is covered by tests and independent of Phaser and the framework.

---

## Phase 2 – Puzzle Generation, Difficulty & Daily Seeding

**Goal:** Generate or import puzzles with unique solutions and difficulty classification, including daily puzzles.

1. **Puzzle generator**
   - Implement a generator that:
     - Starts from a full valid solved board.
     - Removes numbers while ensuring unique solution using `hasUniqueSolution`.
     - Applies heuristics to approximate difficulty:
       - Types and number of logic steps required.
       - Clue count minimums/maximums.
   - Provide API:
     - `generatePuzzle(difficulty, variantFlags, seed?) → PuzzleDefinition`.

2. **Difficulty estimator**
   - Create a scoring function:
     - Based on which techniques are required to solve the puzzle logically.
     - Match score to `Easy/Medium/Hard/Expert` ranges.
   - Tests:
     - Known sample puzzles categorized correctly or approximately.
     - Generator rarely produces puzzles out of requested range (allow tolerance).

3. **Import & validation**
   - Implement `parsePuzzleFromString` and/or `parseFromGridInput` to support custom input.
   - On import:
     - Run uniqueness check.
     - If multiple/no solutions:
       - Mark as `practiceOnly = true` and store reason.
   - Jest tests:
     - Import formats.
     - Edge cases (invalid characters, incomplete grids, etc.).

4. **Daily puzzle seeding**
   - Define a function: `dailySeedForDate(date, timezone)`.
   - Use this seed to call `generatePuzzle` so the same puzzle is produced for a given local date.
   - Implement `getDailyPuzzle(date)` using that seed and difficulty logic (static difficulty or rotating pattern).
   - Tests:
     - Same date & timezone → same puzzle id/seed.
     - Different dates → different seeds.
     - Timezone changes shift daily puzzle at local midnight.

5. **Puzzle repository interface**
   - Define a framework-agnostic interface:
     - `IPuzzleRepository` with methods: `getDailyPuzzle(date)`, `generateNew`, `getById`, etc.
   - Provide an in-memory implementation for Jest tests.

**Exit criteria:**
- Functions exist to generate puzzles per difficulty, validate uniqueness, and reproduce daily puzzles by date/seed in tests.
- Importing custom puzzles is supported and validated purely in core logic.

---

## Phase 3 – Persistence, Stats & Settings (Framework‑Agnostic)

**Goal:** Core persistence and stats logic ready to plug into the PWA; still no Phaser coupling.

1. **Data model refinement**
   - Implement models:
     - `Stats` (per difficulty: bestTime, avgTime, totalWins, completionRate, dailyStreaks).
     - `Settings` (aids toggles, appearance, controls, variants, audio/haptics).
     - `HistoryEntry` (puzzle id, mode, difficulty, completion status, duration, techniques used).
   - Keep them in `src/game/sudoku/model` (or similar).

2. **Persistence service (abstract)**
   - Define interfaces:
     - `IStorage` (generic get/set/remove/clear).
     - `IGameStateRepository` (save/load current puzzle progress).
     - `IStatsRepository`, `ISettingsRepository`, `IHistoryRepository`.
   - Provide an **in-memory** adapter for unit tests.
   - Later implement a real adapter using `localStorage`/IndexedDB in a thin wrapper layer.

3. **Stats update logic**
   - Implement pure functions:
     - `updateStatsOnCompletion(stats, gameResult)`.
     - `updateStreaks(stats, dailyResult, date)`.
   - Tests:
     - Streak increments on consecutive daily completions; resets appropriately.
     - Best/average time calculations.

4. **Settings & aids logic**
   - Provide defaults for settings.
   - Implement pure `updateSettings(settings, change)` with tests.
   - Clearly separate UI concerns from logical flags (e.g. `conflictHighlightEnabled`, `realTimeValidation`, etc.).

5. **Share string builder**
   - Implement `formatShareText(result)`:
     - Include difficulty, time, date seed, maybe a simple ASCII/emoji representation of board progress.
   - Tests:
     - Deterministic output for a given `GameResult`.

**Exit criteria:**
- You can fully simulate a playthrough in Jest: start puzzle, make moves, finish, update stats + history, generate share text, and persist everything using an in-memory repository.

---

## Phase 4 – Sudoku Board Rendering & Input Using the Framework

**Goal:** Visual, interactive Sudoku board inside the PWA, wired to the core logic model.

All visual code now lives in `src/game/sudoku/scene` or similar, using the framework’s scene & UI primitives.

1. **Board rendering primitive**
   - Implement a `SudokuBoardView` class or prefab:
     - Draws 9×9 grid with thicker lines for box boundaries.
     - Renders each cell’s:
       - Background (normal, selected, peer highlight, conflict, given, mistake).
       - Main digit (givens vs player entries with distinct style).
       - Pencil-marks (small digits inside cell; handle up to 9).

2. **Selection & highlighting**
   - Track `selectedCell` in scene state.
   - When selection changes:
     - Highlight the cell.
     - Highlight row/column/box peers.
   - Add highlight for same-digit cells when a digit is selected from keypad.

3. **Input mapping (pointer & keyboard)**
   - Pointer (mouse/touch):
     - Tap on cell → set `selectedCell`.
     - Tap on number pad → place digit in selected cell using `applyMove` from core logic.
     - Long-press or toggle pencil button → place candidate instead of final digit.
   - Keyboard (desktop):
     - Arrow keys/WASD for navigation.
     - 1–9 for digit entry.
     - Modifier (e.g. Shift) or a toggle for pencil mode.
     - Backspace/Delete to clear non-given cells.
   - Implement using framework’s input helpers where available.

4. **HUD & toolbar**
   - Use `UIScene` or overlay from framework to show:
     - Timer, mistake count, remaining cells/digits.
     - Buttons: Undo, Redo, Hint, Erase, Pencil toggle, Pause.
   - Connect HUD updates to the core `GameState` in `SudokuPlayScene`.

5. **Undo/Redo integration**
   - Wire Undo/Redo buttons and keyboard shortcuts to `undo`/`redo` functions from core logic.
   - Make sure board view re-renders properly after each change.

6. **Jest tests for scene logic (where reasonable)**
   - Extract non-visual logic (e.g. mapping from pointer coordinates to `(row, col)`) into pure functions and test them.
   - Optionally use any headless/scene helper in the framework for minimal scene tests.

**Exit criteria:**
- You can play a full Sudoku (using a pre-defined puzzle) via the UI: select cells, enter digits, undo/redo moves.
- Visual feedback for selection, peers, and conflicts works.

---

## Phase 5 – Game Modes: Classic, Timed, Daily, Custom

**Goal:** Implement the main game flows defined in the spec.

1. **MenuScene – mode & difficulty selection**
   - Options:
     - Classic: Easy/Medium/Hard/Expert.
     - Timed: same as Classic but timer more prominent.
     - Daily Puzzle.
     - Custom Puzzle / Import.
     - Continue current puzzle (if saved state exists).
   - On selection:
     - Request suitable `PuzzleDefinition` from puzzle repository (generator or daily provider).
     - Initialize `GameState` and transition to `SudokuPlayScene`.

2. **Classic & Timed modes**
   - In `SudokuPlayScene`:
     - Start timer for both; in Timed mode, emphasize timer visually.
     - Respect `NoMistakes` and `ErrorLimit` settings where enabled.
   - On mistake:
     - Increment mistake count in state.
     - For ErrorLimit mode: if threshold reached, trigger failure state.

3. **Daily puzzle flow**
   - Menu entry “Daily Puzzle” calls `getDailyPuzzle(today)`.
   - Enforce one canonical run per day for stats & streak tracking:
     - If already finished, allow replay but mark as replay-only (no streak changes).
   - Track daily streaks on completion.

4. **Custom puzzle/import flow**
   - Implement `CustomPuzzleScene` or sub-scene in menu:
     - Allows paste of text representation or manual grid input.
     - Provide “Validate” button:
       - Runs uniqueness check.
       - Shows warnings if multiple/no solutions (“Practice only” label).
     - Start game with `practiceOnly` mode if non-unique.
   - Ensure such puzzles are excluded from difficulty stats if `practiceOnly`.

5. **Pause & resume**
   - `PauseScene` or overlay:
     - Timer pauses on entry; resumes on exit.
     - Options: Resume, Restart (with confirmation), Quit to Menu.
   - On app backgrounding:
     - Use framework hooks / browser visibility events to pause timer and auto-save.

6. **Completion & failure states**
   - On valid completion (`isBoardComplete` true and no constraints violated):
     - Show completion overlay:
       - Time, mistakes, difficulty, mode, techniques used (if tracked).
       - Buttons: Share, Play Again (same difficulty/mode), Back to Menu.
     - Update stats/history via persistence layer.
   - On failure (ErrorLimit reached or user abort):
     - Show failure overlay with options to replay, view mistakes, or return to menu.

**Exit criteria:**
- All four modes (Classic, Timed, Daily, Custom) are playable end-to-end.
- Stats & daily streaks update correctly for valid completions.

---

## Phase 6 – Player Aids, Smart Hints & Variants

**Goal:** Implement all key player aids, hooking them to the core logic, and enable variants like X-Sudoku and Killer (optionally).

1. **Player aids toggles**
   - From `Settings` or an in-game overlay, wire UI toggles to flags in `Settings`/`GameState`:
     - Conflict highlighting.
     - Real-time validation.
     - Auto pencil updates.
     - Highlight same digits.
     - Remaining counts.
     - Error limit (with N).
   - Ensure toggles can be changed mid-game and respected by rendering logic.

2. **Conflict highlighting & real-time validation**
   - Use `findConflicts` to highlight contradictory cells while typing.
   - Real-time validation: optionally mark digits as wrong immediately when they cannot be part of any solution.
   - Tests:
     - Core logic already covered; verify mapping from conflict output to cell states is consistent.

3. **Remaining counts & digit highlighting**
   - Maintain counts of remaining digits 1–9 derived from `board`.
   - Number pad shows these counts and a disabled style when count reaches 0.
   - Tap/view selected digit to highlight all cells with that value and their peers.

4. **Auto-update pencil marks**
   - On a successful move in `applyMove`, call `updateCandidatesAfterMove` if enabled.
   - Board view shows updated candidates for all cells automatically.

5. **Smart hints**
   - Implement hint service atop solver logic:
     - API: `getNextHint(board, settings, variantFlags) → HintStep | null`.
     - Each hint step includes:
       - Technique name.
       - Cells involved.
       - Recommended move (place digit or remove candidates).
   - Integrate in-game:
     - Hint button in HUD.
     - When pressed:
       - Highlight cells involved and optionally show an explanation text.
       - Optionally auto-apply the recommended move or require user confirmation.
   - Tests:
     - Given known board positions, hints match expected technique and target cell(s).

6. **Variants: X-Sudoku & Killer (optional, behind settings)**
   - Extend core validation and solver to respect variant constraints if enabled.
   - Add simple visual indicators:
     - X-Sudoku: maybe highlight diagonals.
     - Killer: show cage outlines and sums overlay.
   - Ensure variants can be disabled entirely in settings to keep scope manageable.

**Exit criteria:**
- All primary aids from the spec are implemented and can be toggled.
- Hints produce logically valid suggestions and are used in at least one difficulty level (e.g. Hard/Expert).

---

## Phase 7 – UI/UX, Accessibility & PWA Polish

**Goal:** Make the Sudoku PWA pleasant and accessible on desktop, iPad, and iPhone.

1. **Responsive layout & safe areas**
   - Ensure the board scales to fit available space while keeping square cells.
   - On mobile:
     - Sticky number pad at bottom.
     - HUD arranged above the board.
   - Account for safe-area insets (notches, home indicator) using CSS or framework utilities.

2. **Themes & visual clarity**
   - Implement at least:
     - Light theme.
     - Dark theme.
     - High-contrast theme.
   - Differentiate clearly between:
     - Givens vs player digits vs pencil marks.
     - Selected cell and its peers.
     - Conflicts and mistakes.

3. **Animations & sound**
   - Add subtle animations (respect reduced-motion):
     - Cell selection.
     - Hint highlight.
     - Completion “confetti” or glow.
   - Sounds (if enabled):
     - Soft click for valid inputs.
     - Error buzz for mistakes.
     - Completion jingle.
   - Provide sound and haptics toggles in settings.

4. **Accessibility**
   - Add screen-reader labels for cells:
     - e.g. “Row 4, Column 7: 5, given” or “empty, candidates 1,3,8”.
   - Ensure full keyboard navigation:
     - A clear focus order for buttons and grid cells.
     - Visible focus outlines.
   - Support adjustable text size for digits/candidates within layout constraints.
   - Validate contrast ratios meet accessibility standards, especially in high-contrast theme.

5. **How to Play & techniques glossary**
   - Populate `HowToPlay` scene with:
     - Basic rules of Sudoku.
     - Explanation of each player aid.
     - Short demos or diagrams for core techniques (even if static).

6. **PWA enhancements**
   - Configure `manifest.webmanifest`:
     - Name, short_name, description.
     - Icons for different sizes (reuse your 2048/Hitori pipelines).
     - Display mode `standalone` or `fullscreen`.
   - Service worker via framework/Vite plugin:
     - Cache game shell and core assets.
     - Cache current puzzle and last N puzzles for offline gameplay.
   - In-app install prompt or “Install” button on home/menu scene.

**Exit criteria:**
- App runs full-screen and feels native-like on desktop, iPad, and iPhone.
- Accessibility checks (manual) pass for keyboard navigation, screen readers, and contrast.
- PWA is installable and works offline.

---

## Phase 8 – Hardening, Edge Cases & Acceptance Checklist

**Goal:** Stabilize, cover edge cases, and ensure spec compliance.

1. **Edge cases & error handling**
   - Invalid imports:
     - Show clear messages and “Practice only” option.
   - Daily puzzle already finished:
     - Allow replay but mark appropriately; do not overwrite best time.
   - Timer integrity:
     - Pause on backgrounding and during Pause scene; resume correctly.
   - Version updates:
     - Implement simple migration layer for saved data structures.

2. **Testing & coverage**
   - Expand Jest coverage on core logic (solver, generator, hints, persistence logic).
   - Add snapshot or integration-style tests for serialized `GameState`/`Stats`.
   - Add tests for daily seed determinism and streak calculations.

3. **Performance & memory**
   - Profile generator & solver for heavy puzzles.
   - Cache or reuse solver structures where helpful.
   - Ensure no memory leaks from scenes (e.g. event listeners cleaned up).

4. **Final acceptance pass**
   - Use the spec’s acceptance criteria (§17) as a checklist:
     - Verify each item manually and, where feasible, back with tests.
   - Log any conscious deviations from the spec as “Known limitations” in a `docs/KNOWN_ISSUES.md` file.

5. **Docs**
   - Add `docs/` contents:
     - `specification.md` (your original spec).
     - `development-plan.md` (this document).
     - Short “Architecture overview” describing where core logic, scenes, and persistence live.
   - Add a brief `README.md` with instructions for:
     - `pnpm dev`
     - `pnpm test`
     - `pnpm build` and deployment notes.

**Exit criteria:**
- All critical acceptance criteria are met.
- Test suite is stable and provides good safety nets for refactoring.
- The game is ready for public play-testing or release.
