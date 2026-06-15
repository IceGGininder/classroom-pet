# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## What this is

**課堂自制電子寵物 (Classroom Self-Control Pet)** — a web tool that uses
microphone volume detection plus a virtual-pet metaphor to help elementary
school students develop self-control over classroom noise. The pet reacts to
classroom volume (happy → calm → worried → scared) and grows over time as the
class stays quiet, turning the abstract idea of "being quiet" into the concrete
goal of "protecting and growing our pet."

The UI and most content are in **Traditional Chinese (zh-Hant)**. Keep that
convention — new user-facing strings, code comments, and commit messages in the
existing style should match the surrounding language (comments are predominantly
zh-Hant).

### Core design philosophy (read before changing logic)

> **「偵測不到的音量，也就表示音量是可接受的安靜。」**
> "Volume we can't detect counts as acceptable quiet."

This shapes the whole tolerance model:
- This is **not a noise meter** — it's a gentle self-control companion.
- Prefer under-detecting noise over punishing a single cough.
- No guilt, no negative scores, the pet never "dies" — it just hides.
- **Natural consequences > punishment.** The pet "hides," it isn't "killed."

When `db` or `baselineDb` is `null` (mic unavailable / not calibrated),
`classifyVolume` returns `'quiet'` by design — do not "fix" this.

The authoritative spec is `docs/design.md`; the Phase 1 build plan is
`docs/plan-phase1.md`. Consult them before changing core mechanics.

## Tech stack & architecture

- **Pure front-end, no build step.** Vanilla JS ES Modules + Alpine.js 3.x +
  Tailwind CSS — both pulled from CDN in `index.html`. There is no bundler, no
  transpile, no `dist/`. Files are served as-is.
- **Persistence:** `localStorage` (key `classroom-pet-state-v1`) + manual JSON
  export/import for backup and device migration.
- **Audio:** Web Audio API (browser built-in), RMS + 3-second moving average.
- **PWA:** `manifest.webmanifest` + `service-worker.js` for offline use.
- **Deployment:** Cloudflare Pages (static) → classroom-pet.pages.dev.
- **Tests:** Vitest + happy-dom (dev-only).
- **Target browsers:** Chrome / Edge (desktop, teacher's laptop + projector).

### Layering rule (important)

- `src/state/**` — **pure logic, no DOM, no browser APIs.** Independently unit
  testable. This is where mood/exp/stage/skill rules live.
- `src/audio/**` — wraps the Web Audio API so upper layers never touch browser
  audio internals.
- `src/ui/**` — Alpine component factories. Each exports a function returning a
  plain Alpine data object. UI components receive a `deps` object (callbacks +
  getters) and never import `state` modules directly for mutation — `main.js`
  wires them.
- `src/main.js` — composition root. Loads state, creates the engine/detector,
  registers Alpine components on `alpine:init`, owns the 1-second tick loop, and
  is the only place that mutates `state` and calls `saveState`.

Keep this separation: business logic stays pure and tested in `state/`; DOM and
side effects stay in `ui/`, `audio/`, and `main.js`.

## File map

```
index.html                 # Single-page entry. main.js MUST load BEFORE the
                           #   Alpine CDN script (registers components pre-init).
manifest.webmanifest       # PWA manifest
service-worker.js          # Cache-first SW (currently auto-unregistered, see below)
src/
  main.js                  # Composition root + tick loop + Alpine registration
  audio/
    volumeDetector.js      # Web Audio RMS + 3s moving average → getCurrentDb()
    calibration.js         # 10s baseline calibration → average dB
  state/                   # PURE logic, unit-tested
    storage.js             # load/save/reset + default schema + deepMerge
    moodEngine.js          # Mood value engine: hysteresis + asymmetric debounce
    petState.js            # exp → stage (6 stages) + progress
    skillSystem.js         # N-tier skill unlock per stage
    modeConfig.js          # focus/discuss/free volume thresholds + classifyVolume
    exportImport.js        # JSON backup export / restore import
  ui/                      # Alpine component factories
    petDisplay.js          # Pet image (24 PNGs) + mood/stage info
    controls.js            # Teacher control bar (mode/sensitivity/pause/mute/reset)
    settings.js            # Settings modal (rename/presets/recalibrate/backup)
    notifications.js       # Toast queue + notify() helper
tests/                     # Vitest specs (state modules + smoke)
tools/                     # Python scripts to generate/compress pet art (Gemini)
assets/pets/               # 24 PNGs: {stage}_{mood}.png
docs/design.md             # Authoritative design spec v1.0
docs/plan-phase1.md        # Phase 1 MVP build plan (checkbox tasks)
```

## Key domain model

**6 stages** (`petState.js` / `STAGES`):
`egg → newborn → young → growth → advanced → final`, driven by `totalExp`
against `settings.stageThresholds`.

**4 visual moods** (`moodEngine.js`):
`happy → calm → worried → scared`. The pet image is
`assets/pets/{stage}_{mood}.png` — all 24 combinations exist and are preloaded.

**3 modes** (`modeConfig.js`): `focus` (專心), `discuss` (討論), `free` (自由),
plus an internal `paused` mode. Each mode has its own dB offset triplet
`[low, mid, high]` over the calibrated baseline, classifying volume into
`quiet / acceptable / loud / veryLoud`. Per-mode teacher `adjustment`: each `+1`
is stricter (thresholds drop 1 dB).

**MoodEngine debounce** (the trickiest code — see header comment in
`moodEngine.js`): mood is 0–100, starts at 60. Three anti-flicker layers:
1. Hysteresis thresholds (different enter/exit per state).
2. Asymmetric dwell time — 10s to get sadder, 6s to get happier (~5s effective).
3. A spike mid-recovery (loud/veryLoud) resets the happier-transition timer.

Quiet ticks in `focus`/`discuss` accumulate session exp (`free`/`paused` do
not). `main.js` consumes session exp each tick into `pet.totalExp` and detects
stage-ups → unlocks the stage's skill → toasts (unless muted).

**Skills** (`skillSystem.js`): MVP has one N-tier skill per stage. R/SR/SSR
gacha is deferred to Phase 2.

## Development workflow

```bash
npm install        # required before first test run (node_modules not committed)
npm test           # vitest run (one-shot)
npm run test:watch # vitest watch mode
npm run dev        # npx serve -p 5173 .  → http://localhost:5173
```

- **Always run `npm install` first** in a fresh checkout — `vitest` is not on
  PATH otherwise.
- Tests only cover `src/state/**` pure logic. `audio/` and `ui/` (Web Audio +
  DOM) are verified manually in the browser.
- Test files live in `tests/**/*.test.js` (see `vitest.config.js`, env
  `happy-dom`, globals enabled). Mirror the existing zh-Hant `describe`/`it`
  naming style.
- New pure logic in `state/` should get a unit test (project follows TDD for
  the engine/skill/state layers).

### Service worker caveat

The SW is currently **disabled during development**: `main.js` actively
unregisters any existing service worker and clears caches on load, because cache
got in the way of seeing edits. When re-enabling for production (Cloudflare
Pages), revert that block in `main.js` and keep `service-worker.js`'s asset list
in sync with the real `src/` files.

### Pet art (`tools/`)

`tools/*.py` generate the 24 pet PNGs via the Gemini image model and compress
them. They require `GEMINI_API_KEY` as an **environment variable** — never
hardcode keys (a key was previously committed and had to be revoked). Note these
scripts contain hardcoded Windows paths (`D:/CCdesk/...`, also in
`.claude/launch.json`) from the original author's machine; adjust paths if you
run them. Running them is rarely needed — the generated assets are committed.

## Conventions

- **No build tooling / no framework migration** without explicit ask — the
  no-build, CDN-based simplicity is intentional (teachers bookmark a static
  page).
- Each module starts with a short zh-Hant comment describing its job; keep that.
- UI components are factory functions `xxxComponent(deps)` returning an Alpine
  data object; mutations flow through `deps` callbacks defined in `main.js`.
- `storage.js` `loadState()` deep-merges the saved blob over `defaultState()`,
  so adding a new settings field is backward-compatible — add it to
  `defaultState()` and it appears for existing users. Bump `STORAGE_KEY` only
  for breaking schema changes.
- Notifications: call `notify(title, message)` (dispatches `pet-notify`); the
  **caller** must check `state.settings.isMuted` before notifying.
- Keep `STAGES`, mood names, mode keys, and the `assets/pets/{stage}_{mood}.png`
  filename scheme consistent across `petState.js`, `moodEngine.js`,
  `petDisplay.js`, and `service-worker.js`.

## Git

- Active development branch (per current task config): `claude/claude-md-docs-3rjgw5`.
- Do **not** open a pull request unless explicitly asked.
- Commit messages follow Conventional Commits style with zh-Hant bodies, e.g.
  `feat(ui): ...`, `fix: ...`, `docs: ...`, `chore: ...`, `security: ...`.
- Never commit secrets (API keys go in env vars). `.gitignore` already excludes
  `node_modules/`, `dist/`, `coverage/`, `__pycache__/`, and `.claude/`.
