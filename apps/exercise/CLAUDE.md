# CLAUDE.md — EXERCISE

Standing context for working on **EXERCISE** in Claude Code. Read this first.

## What it is
EXERCISE is a single-file, offline-capable **workout PWA**. It began as "Vigor", a gift app
for the owner's father; a copy of Vigor was handed off for separate development, and this
copy was renamed Exercise and is being reshaped into the owner's own training app. It is
**not** connected to any professional/work project — keep it entirely separate and free of
any business branding.

You pick a **body area** (Legs & glutes, Upper body, Core, Full body) and a **level** (Easy,
Medium, Hard) on the Today screen and start. Any day, no weekly schedule. Equipment: dumbbells,
pull-up bar, dip bar, push-up bars, bodyweight (no kettlebell). A workout is warm-up → the area
work → cooldown; **lymph activation** and **Pilates & Yoga** are optional add-ons (Settings,
off by default). Easy = bodyweight moves and regressions with fewer sets; Medium = dumbbells and
bar basics; Hard = single-leg, heavier and bar skills with 3–4 sets. The aesthetic is a
deliberately calm "well-made instrument": warm stone canvas, brass + deep-pine accents,
large legible type, big tap targets. Not a neon gym-bro app.

## Hard constraints (do not break these)
- **Single file at runtime.** The whole app ships as one `index.html` (CSS + HTML + JS
  inline) plus a tiny `sw.js`. No build step at runtime, no frameworks, no bundler.
- **No runtime dependencies** except Google Fonts (Archivo / JetBrains Mono / Hanken
  Grotesk) loaded from the CDN. UI text uses the native system font first
  (`-apple-system` → SF on iPhone, Roboto on Android), fonts are the fallback.
- **State is localStorage only.** Key = `vigor.v1`. Currently **no** Firebase / network
  sync (single user, one device). If sync is ever added, use **Firebase REST via `fetch()`**,
  never the SDK (the SDK trips iOS content blockers) — this is the owner's standing rule
  across their other apps.
- **Stable identifiers are non-negotiable.** Never change the localStorage key `vigor.v1`
  (it keeps the app's old name on purpose) or reshape saved fields incompatibly — doing so
  wipes real history. `load()`
  merges new defaults over old saves; keep that pattern when adding fields.
- **Offline + installable.** `sw.js` (service worker) provides offline + the Android
  install prompt. It must sit next to `index.html` in its **own folder** (its scope is the
  folder it lives in). Bump the cache name (`exercise-v2` in `src/sw.js`) when you want to force-refresh.

## Repo layout & build
```
exercise/
  build.py            # assembles the single file; run this to build
  CLAUDE.md           # this file
  HANDOFF.md          # current state + feature roadmap
  README.md           # quickstart
  src/
    app_template.html # THE SOURCE — full app with __ICON180/192/512__ placeholders
    icons_b64.py      # committed base64 icons (source of truth for the icon)
    make_icons.py     # regenerates icons_b64.py (Pillow) — only if changing the icon
    sw.js             # service worker (copied verbatim to the build)
  dist/               # build output: index.html + sw.js  (this is what you deploy)
```
Build:  `python3 build.py`  → writes `dist/index.html` + `dist/sw.js`.
Override output dir: `EXERCISE_OUT=/path python3 build.py`.
`build.py` extracts the inline `<script>`, runs `node --check` on it, injects the icons,
and asserts no placeholder was left behind.

**Edit `src/app_template.html`** for all app changes, then rebuild. Do not hand-edit
`dist/`. The base64 icons live only in `icons_b64.py` (kept out of the template so diffs
stay readable) and are injected at build time.

## Deploy
Static HTTPS host (owner uses **Netlify**). Put `dist/index.html` + `dist/sw.js` in a
dedicated folder/site. HTTPS is required for the service worker and the install prompt.
On Android: open in Chrome → "Install app". The manifest is injected inline via a Blob URL
(`injectManifest()`), background color matches the launch screen for a continuous splash.

## Architecture of app_template.html
One file, three regions:
1. **`<style>`** — CSS custom properties in `:root` (palette, `--ease-ios`, `--spring`,
   safe-area vars, `--scale` for the text-size control). iOS-flavored: system font,
   spring transitions, translucent nav, segmented controls, bottom-sheet modals.
2. **HTML** — `#splash` (launch screen), `#app` with three `.screen`s (Today / Moves /
   You), the full-screen `#player`, bottom `.nav`, and the demo modal (`#demo-modal`).
3. **`<script>`** — one IIFE-free top-level module. Rough map:
   - **Data/util:** `KEY`, `DEFAULT`, `load`/`save`, date helpers (`todayKey`, `dayStr`,
     `dowKey`, `DAY_FULL`).
   - **Program:** `hold`/`reps`/`flow` exercise factories; shared blocks (`warmupBlock`,
     `lymphBlock`, `pilatesBlock`, `cooldownBlock`); `AREAS` × `LEVELS`; `EX` (each exercise
     defined once) → `PROGRAM[area][level]` (ordered lists — length trimming cuts from the
     end); `MAIN_TYPE`; `buildWorkout(area, level)`. To add or change a workout, edit `EX` and
     `PROGRAM`; give new exercises a `PATTERN` demo entry and, if useful, an `ALT` easier/harder.
   - **Session length:** `DURATIONS` (10/30/45/60) are *"up to N minutes"*. Minutes are
     estimated from the exercises (`stepSecs`/`blockSecs`); `fitSession` walks `LADDER`
     (fewer sets → fewer moves → optional blocks drop) until the estimate fits. Blocks carry a
     `role` (0 warm-up, 1 lymph, 2 area work, 3 Pilates & Yoga, 5 cooldown). `blockLabel`.
   - **Rendering:** `renderToday` (+ `renderAreaPicker`/`setArea`, `renderLevelPicker`/
     `setLevel`, `renderDurationPicker`/`setDuration`), `renderGauge`/`arcPath`,
     `renderBlocks`, `renderStreak`, `renderMoves` (browse by area; `LIB`), `renderYou`
     (records, weight card + `weightChart`/`logWeight`, calendar), `renderSettings`/`toggleSet`.
   - **Player:** `startToday`/`startDayObj`, `buildSteps`, `renderStep`
     (+ the `_origRenderStep` wrapper — see gotchas), `renderTools`, `effReps`, `announce`,
     `rxLine`, `setMain`, `setRing`, `startTimer`/`tick`/`pauseResume`/`stopTimer`,
     `timerDone`/`afterWork`/`advance`/`nextStep`/`prevStep`, `finishSession`,
     `closePlayer`, `showRate`/`hideRate`/`applyRate` (progression check-in).
   - **Feature module:** swaps (`ALT`, `applySwap`, `setSwap`), demos (`PATTERN`,
     `*_FIG`, `demoFigure`, `openDemo`), voice (`speak`/`stopSpeak`), wake lock,
     reminders, `applyContrast`, `dismissSplash`, `registerSW`, audio
     (`getCtx`/`beep`/`tickSound`), `init`.

## Data model (`S`, persisted under `vigor.v1`)
```
history:{ 'YYYY-MM-DD': true }          # completed sessions (date-keyed)
weights:{ 'YYYY-MM-DD': lbs }           # body-weight log
prog:{ dumbbell, bodyweight }            # progression (bodyweight = rep offset; weights nudge settings)
swaps:{ 'Exercise name': 'easier'|'harder' }
area:'legs'|'upper'|'core'|'full'        # what Today is set to
level:'easy'|'medium'|'hard'
settings:{ sound, vibrate, autoAdvance, scale, dumbbell, voice, wakelock, contrast,
           streakFreeze, addLymph, addPilates, reminderOn, reminderTime, duration, ticks }
```
Old saves may still carry `schedule`, `override`, `settings.weekend`, `settings.kettlebell` and
`prog.kettlebell` from the weekly-program days; they are ignored and harmless.
History/weights are date-keyed, so area/level/duration changes never disturb progress. A streak
counts training days in a row; with `streakFreeze` ("rest-day grace") one rest day between
sessions is forgiven, two in a row break it.

## Conventions & gotchas
- **Always `node --check` the JS after editing** (build.py does this; if it fails it
  aborts). Prefer exact-anchor edits over big rewrites in this large file.
- **`renderStep` is wrapped.** `const _origRenderStep = renderStep; renderStep = function(){…}`
  restores control-bar visibility, hides the finish view, resets the main button, then
  calls the original. The progression overlay (`showRate`) hides the side buttons; the
  wrapper is what brings them back. Don't remove it.
- **Player must stay scroll-safe.** `#player` is a fixed full-height flex column;
  `.pl-mid` scrolls (`overflow-y:auto; justify-content:safe center`) and the control bar is
  `flex:none`. This is what keeps Next reachable under large text / small screens. A past
  bug hid Next on the push-up screen because content overflowed a fixed-height layout.
- **Accessibility/zoom:** the viewport intentionally allows pinch-zoom (no
  `user-scalable=no`). Buttons use `min-height`+padding, not fixed heights; tight rows
  wrap. Keep new UI reflow-safe — the owner relies on larger system text / screen zoom.
- **Avoid fragile glyphs in text.** Some symbol glyphs (e.g. ⇄, ↺) render as tofu boxes
  on some Android fonts. Use inline SVG icons (`TYPE_ICON`, `AREA_ICON`) or single-
  codepoint emoji instead — never multi-codepoint ZWJ emoji in UI copy.
- **Audio needs a user gesture.** `getCtx()` lazily creates/resumes the AudioContext;
  it works because playback starts from the Start-button tap. `beep()` = end chime,
  `tickSound(strong)` = per-second countdown tick (strong = final 3s), gated on
  `settings.sound` / `settings.ticks`.
- **Respect `prefers-reduced-motion`** — a global rule disables animations; the splash
  falls back to a quick JS dismiss.
- **Cite nothing / no external state.** Everything is inline; don't add `localStorage`
  usage inside artifacts-style code beyond the single `S` store.

## Current feature set (already built)
Three screens (Today / Moves / You) + full-screen guided player + animated launch screen.
Pick a body area and a level; "I have up to" 10/30/45/60 min trims the session to fit.
Warm-up and cooldown lead with moves for the chosen area. Optional lymph and Pilates & Yoga
add-ons. Per-exercise easier/harder swaps (e.g. pull-up ⇄ negative pull-up). Looping movement-pattern demos. Spoken coaching (announce move,
"halfway"/"switch sides"). Screen wake-lock, daily reminder, high-contrast mode, streak
forgiveness. Body-weight log with trend line, records, monthly summary. Coarse
progression check-in after the strength block. Per-second countdown ticks with a 3·2·1.
iOS-style visuals/transitions and accessibility/zoom hardening throughout.
