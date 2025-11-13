# pwa-game-sudoku — Step-by-Step Development Plan
**Stack assumptions:** Uses `@erlandlindmark/pwa-game-2d-framework` for scene/lifecycle, layout helpers, input, and persistence utilities; unit tests with **Jest**.  
**Repo:** `pwa-game-sudoku`

> Goal: Build a polished Sudoku PWA (desktop/iPad/iPhone, full-screen) with offline play, daily puzzles, stats, hints, and accessibility. Ship in small, verifiable phases.

---

## Phase 0 — Project Bootstrap
**Outcome:** Runnable skeleton game with framework wiring, CI-ready tests, and PWA shell.

**Tasks**
- [ ] Create repo `pwa-game-sudoku`.
- [ ] Add dependency on `@erlandlindmark/pwa-game-2d-framework`.
- [ ] Base app structure:
  ```text
  /src
    /scenes
      BootScene.ts
      MenuScene.ts
      GameScene.ts
      UIScene.ts
      PauseScene.ts
      GameOverScene.ts
      SettingsScene.ts
    /engine
      index.ts                # barrel
      SudokuTypes.ts
      SudokuBoard.ts
      SudokuValidator.ts
      SudokuCandidates.ts
      SudokuSolver.ts
      SudokuGenerator.ts
      SudokuHintEngine.ts
      DailySeed.ts
      StatsStore.ts
      SettingsStore.ts
      PuzzleStore.ts
    /ui
      NumberPad.ts
      ToggleBar.ts
      Dialogs.ts
    main.ts
    config.ts                 # TILE_SIZE, colors, etc.
  /public
    icons/*                   # PWA icons
    manifest.webmanifest
  ```
- [ ] Wire scenes with `GameHost.launch('app', [...])` (Boot → Menu → Game + UIScene; Pause; GameOver; Settings).
- [ ] Add service registry entries (via framework registry) for: `SudokuEngine`, `PuzzleStore`, `SettingsStore`, `StatsStore`.
- [ ] PWA: manifest with name, theme/splash colors, icons; full-screen display mode.
- [ ] Jest setup: ts-jest or swc/jest config; `npm test`/`pnpm test` script.
- [ ] Sample test proving Jest runs green.

**Acceptance**
- [ ] App launches to Menu and can enter/exit GameScene (board placeholder).
- [ ] Jest runs at least one passing test.
- [ ] PWA manifest loads, install prompt available in supported browsers.

---

## Phase 1 — Core Model (Board, Validation, Candidates)
**Outcome:** Fully functional Sudoku model layer with clean APIs and tests.

**APIs**
- `SudokuBoard`
  - `static fromClues(clues: (number|null)[]): SudokuBoard`
  - `get(row,col): number|null` / `set(row,col,value|null): void`
  - `isGiven(row,col): boolean`
  - `clone(): SudokuBoard`
  - `serialize()/deserialize()`
- `SudokuValidator`
  - `rowConflict(row,value,col?)`
  - `colConflict(col,value,row?)`
  - `boxConflict(row,col,value)`
  - `isMoveValid(row,col,value)`
  - `isSolved()`, `isFilled()`
- `SudokuCandidates`
  - `recomputeAll(board): CandidatesMap`
  - `applyPlacement(board,row,col,value)` → updates candidate map
  - `removeCandidate(row,col,value)` / `toggleCandidate(...)`

**UI (temporary)**
- Render 9×9 grid with givens vs. editable cells.
- Selection + keyboard/touch input (numbers, erase, pencil toggle).
- Conflict highlighting when enabled.

**Tests (Jest)**
- Board set/get invariants, immutability of givens.
- Validator correctness: rows/cols/boxes; parameterized tests for known conflicts.
- Candidates: full recompute; after placements; after clears.

**Acceptance**
- [ ] Can enter valid numbers, erase, and toggle pencil-marks.
- [ ] Real-time conflict checks (optional toggle) work as expected.
- [ ] Unit coverage on model ≥ 80%.

---

## Phase 2 — Solver (Unique Solution Verification)
**Outcome:** Deterministic solver with uniqueness check to support generator, import, and hints.

**Features**
- Search strategy: logic-first (singles, subsets) → limited backtracking.
- APIs:
  - `solve(board, opts): { solvedBoard, steps, multipleSolutions: boolean }`
  - `checkUnique(board): boolean`
- Step trace format for hint engine to consume (technique labels, affected cells).

**Tests**
- Known solvable/unsolvable fixtures.
- Multiple-solution fixture → `multipleSolutions = true`.
- Determinism + performance guard (e.g., each solve < 200ms on fixtures).

**Acceptance**
- [ ] Solver returns a solved board for valid puzzles and flags multiples.
- [ ] Uniqueness check exposed to UI in import dialog (mock UI okay).

---

## Phase 3 — Generator (Difficulties + Offline)
**Outcome:** Offline-capable puzzle generator with Easy/Medium/Hard/Expert targets.

**Features**
- Start from full solution grid → remove clues under constraints:
  - Always maintains unique solution (use `checkUnique`).
  - Difficulty heuristic: minimal techniques required, branching depth, clue count.
- Seeded RNG for reproducibility (store seed with puzzle id).
- API: `generate(seed?, difficulty): { clues, solution, difficulty, seed }`.

**Tests**
- For 10–20 generated puzzles per difficulty:
  - Unique solution.
  - Clue count within bands per difficulty.
  - Average solver “technique budget” matches level.
- Snapshot tests for generator determinism with fixed seeds.

**Acceptance**
- [ ] “New Game” creates a fresh unique-solution puzzle per selected difficulty offline.
- [ ] Generation under 300ms median on local dev machine (document baseline).

---

## Phase 4 — GameScreen + HUD + Controls
**Outcome:** Playable loop with responsive UI and Undo/Redo.

**Tasks**
- Grid rendering with peer highlighting (row/col/box) and same-digit highlight.
- NumberPad (1–9), Pencil toggle, Erase, Undo/Redo.
- HUD: timer, mistakes (if enabled), remaining counts.
- Pause overlay; confirm Restart.
- Accessibility: focus order, screen-reader cell labels, keyboard shortcuts.
- Persistence: auto-save on move; resume on launch via `PuzzleStore`.

**Tests**
- Reducer/state machine unit tests for actions: select, place, erase, pencil toggle, undo/redo.
- Persistence round-trip test: serialize/deserialize restores identical state.

**Acceptance**
- [ ] Full playthrough possible; completion state triggers when solved.
- [ ] Undo/Redo works across placements and candidate edits.
- [ ] Auto-save/restore works seamlessly.

---

## Phase 5 — Hints Engine (Logic-First)
**Outcome:** Smart hints that reveal the next deducible step (no guessing).

**Techniques**
- Singles: Naked/Hidden.
- Interactions: Pointing Pair/Triple, Box-Line reduction (claiming).
- Subsets: Naked/Hidden Pairs & Triples.
- (Expert+) Add at least one advanced: X-Wing.

**APIs**
- `findNextHint(board,candidates,settings): Hint | null`
- `applyHint(hint): StateUpdate`
- Explain hint with technique name and short description.

**Tests**
- Fixtures for each technique; ensure first-found hint is correct.
- Idempotence: applying a hint reduces search space without breaking validity.

**Acceptance**
- [ ] Hint button highlights cells/peers and offers optional “apply” action.
- [ ] Techniques gated by difficulty (Hard/Expert unlock advanced).

---

## Phase 6 — Daily Puzzle, Stats, and History
**Outcome:** Date-seeded daily puzzle; per-difficulty stats and history.

**Features**
- `DailySeed`: local-date (device TZ) → deterministic seed; rollover at local midnight.
- History list with finished/in-progress items, durations, aids used.
- Stats: best time, average time, wins, streaks (for Daily).

**Tests**
- Date rollover logic (mock timers/timezone).
- Stats accumulation; streak continuity; history serialization.
- “Daily already completed” behavior (replay tagged, no stat override).

**Acceptance**
- [ ] Daily puzzle appears and is stable for the calendar day.
- [ ] Stats and history visible; export/import saves (JSON) manually.

---

## Phase 7 — Settings, A11y, Theming, and Polish
**Outcome:** Player-configurable toggles and visual polish.

**Settings**
- Aids toggles: conflict highlight, real-time validation, auto-pencil updates, highlight same digits, remaining counts, error limit.
- Appearance: light/dark/system, high contrast, font size, reduced motion.
- Controls: long-press duration, default pencil mode.
- Data: reset stats, clear saves (confirm), import/export progress.

**Polish**
- Animations (respect reduced motion).
- Sound/haptics toggles (optional).

**Tests**
- Settings persistence and application to running game state.
- Accessibility audit checklist (keyboard-only, SR labels).

**Acceptance**
- [ ] Settings immediately affect UI/logic.
- [ ] A11y acceptance passes: tabbable, visible focus, SR announcements for moves/conflicts.

---

## Phase 8 — PWA Hardening & Release
**Outcome:** Reliable installable app with offline behavior and version migration.

**Tasks**
- Cache core assets and last N puzzles; background update flow with “Update available” toast.
- Data migrations for versioned saves (if schema changes).
- Icons & splash for iOS/Android desktop-class PWAs; safe-area UI.
- Basic telemetry (opt-in, local-aggregate only) if desired.

**Tests**
- Offline smoke test: new game, resume, complete.
- Migration tests for older save snapshots.
- Lighthouse PWA checks (manual step).

**Acceptance**
- [ ] Installable on desktop and mobile; resumes fine offline.
- [ ] Update does not lose ongoing puzzle/progress.

---

## Scene & Service Wiring (Reference)
- **BootScene**: preload fonts/assets; init registry services (stores, engine).
- **MenuScene**: New Game (difficulty), Continue, Daily, Settings, Stats.
- **GameScene**: Core playfield; dispatches actions to engine/store; emits completion.
- **UIScene**: HUD, keypad, overlays; listens to GameScene events.
- **PauseScene**: Resume/Restart/Quit.
- **GameOverScene**: Completion summary, share, play again.
- **SettingsScene**: Toggles + theme.

**Services (via framework registry)**
- `PuzzleStore`: holds current puzzle state; `save()`, `load()`, `clear()`.
- `SettingsStore`: user settings; notifies listeners.
- `StatsStore`: aggregates stats/history; import/export JSON.
- `SudokuEngine`: orchestrates model, candidates, hints; exposes reducers and selectors.
- `DailySeed`: provides date→seed mapping.

---

## Testing Strategy (Jest)
**Unit (high coverage)**
- `SudokuBoard`, `SudokuValidator`, `SudokuCandidates`
- `SudokuSolver` (logic steps + backtracking, uniqueness)
- `SudokuGenerator` (uniqueness, difficulty heuristics, determinism via seeds)
- `SudokuHintEngine` (technique correctness)
- Reducers/selectors in `SudokuEngine`
- `DailySeed`, `StatsStore`, `SettingsStore`, `PuzzleStore`

**Component/Integration (lightweight)**
- Scene presenters: simulate actions and assert state transitions (using test doubles for scene context).
- Persistence round-trip tests (serialize/deserialize).

**Fixtures**
- Minimal puzzles per technique.
- Edge cases: nearly solved, empty (invalid), multi-solution trap, unsolvable import.

**CI Considerations**
- Split long-running generator checks under a `slow` tag.
- Use deterministic RNG seeds for reproducible tests.

---

## Milestones & Deliverables
1. **M1** (P0–P1): Bootable app + validated model (board/validator/candidates).
2. **M2** (P2): Solver + uniqueness.
3. **M3** (P3): Generator (4 difficulties).
4. **M4** (P4): Playable UX with Undo/Redo + persistence.
5. **M5** (P5): Hint engine (core techniques).
6. **M6** (P6): Daily, Stats, History.
7. **M7** (P7–P8): Settings, A11y, PWA hardening, release.

---

## Definition of Done (Global)
- [ ] 90%+ unit test coverage on model/engine.
- [ ] All listed acceptance criteria met per phase.
- [ ] Installable PWA; works offline; no data loss across updates.
- [ ] A11y checks pass (keyboard-only + SR basics).
- [ ] Performance: generator median < 300ms; interaction < 16ms per input on target devices.
