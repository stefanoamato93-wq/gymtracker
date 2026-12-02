# Gym

> **Maintenance rule (read first): EVERY change the user asks for MUST be
> documented in this README.** No exception. Any time you modify `index.html`
> (a bug fix, a new feature, a layout tweak, a colour/style change, a copy
> tweak, a data-model change, anything at all the user requests), update the
> relevant sections of this README in the same change so the docs never drift
> from the code. Treat "update the README" as the mandatory final step of every
> task, not optional, even for one-line or cosmetic changes. If a request
> touches behaviour or appearance, the matching README section is updated before
> the task is considered done.

A single-file, mobile-first web app to run and log workouts at the gym: pick a
**program** (scheda), then for each exercise record the **weight (kg)**, the
**reps for each set**, and a **note**. Built to be used live during a session,
tap the weight up or down in your own increment, and it prefills what you did last time so you just
update the numbers.

No backend code and no build step: everything (HTML, CSS, JS and the default
programs) lives in `index.html`. State syncs to a Firebase Realtime Database and
is cached in `localStorage`. To deploy: upload `index.html` to GitHub Pages.

## Deploy to GitHub Pages

1. Create a repo (e.g. `gym`) and upload `index.html`.
2. **Settings > Pages**, source "Deploy from a branch", `main`, root `/`.
3. Live at `https://<you>.github.io/gym/`.
4. On iPhone open in Safari and **Share > Add to Home Screen** for an app-like icon.

## Firebase: publish the security rules (one-time, required)

Sync reuses the existing RTDB project `groceries-d6616` (the same one the
calendar and grocery apps use) under a separate top-level node `gymTracker`, so
it never touches their data. The database has **per-node** rules, so until the
`gymTracker` node is granted access every read/write returns **HTTP 401** and
nothing syncs.

Open the Firebase console > project `groceries-d6616` > **Realtime Database** >
**Rules**, make sure the rules include the `gymTracker` node, then **Publish**:

```json
{
  "rules": {
    "lists": { "casa": { ".read": true, ".write": true } },
    "travelCalendar": { ".read": true, ".write": true },
    "gymTracker": { ".read": true, ".write": true }
  }
}
```

(Keep the `lists` and `travelCalendar` lines so the grocery and calendar apps
keep working; just add the `gymTracker` line.) No per-user auth: anyone with the
DB URL can read/write. Fine for personal workout data, do not store anything
sensitive.

Verify it worked (PowerShell):

```powershell
$base = "https://groceries-d6616-default-rtdb.europe-west1.firebasedatabase.app"
Invoke-RestMethod "$base/gymTracker.json"   # null = empty/ready (not 401)
```

`401` = rules not published yet. `null` = node empty and ready (the app will
seed it on first run). JSON = data is syncing.

## Using it

The header has four tabs: **History** (default), **Load**, **Programs** and
**Weight**.

### Weight (body-weight log, v7, Dec 2026)
- **Log weight** card at the top: date (today by default, can backfill a past
  day), a kg field (prefilled with today's value or the last one, accepts `75,2`
  or `75.2`), **−/+** buttons (0.1 kg) and **Save**. Saving a date that already
  has a value overwrites it (one value per day).
- Summary card: latest weight and its date, today's **moving average**, and
  **vs 7 days / vs 30 days / vs 1 year** deltas. Since v8 the deltas are
  **moving average vs moving average**: average on the latest day minus the
  average on the latest logged day on or before (latest − N days).
- **Moving average** (v9): simple only (mean of the entries in the N calendar
  days ending on each day); the exponential option of v8 was dropped.
  **Each chart period has its own window and its own chips**
  (`WT_MA_PRESETS`): 1M = 3/5/7d (default 3), 3M = 5/7/14d (default 7),
  1Y = 7/14/30d (default 14), All = 30/60/90d (default 30, `WT_MA_DEFAULT`).
  Switching period re-renders the whole tab, so the deltas, chart line, legend,
  readout and Excel export all use that period's window.
  The dashed **+** chip asks for any number of days (1-365); typed values
  are added to the chips of every period (`custom`), selected for the current
  one, and removable with their small × (a period using a removed value goes
  back to its default). Saved in Firebase `gymTracker/weightSettings`
  `{ byRange:{'1M','3M','1Y','All'}, custom:[days] }` (cache `gymWeightMA`;
  older `{days,type}` values are ignored). Code: `WT_MA`, `cleanMa`, `maDays`,
  `maChips`, `pickMaDays`, `addMaDays`, `removeMaDays`, `weightAvgMap(dates)`.
- **⬇ Export Excel** (v8): real `.xlsx` built in the browser with SheetJS
  (loaded from cdn.sheetjs.com on first click, needs internet). One sheet
  "Weight": Date (dd/mm/yyyy), Weight (kg), moving average with the current
  setting. File name `weight_YYYY-MM-DD_HHMM.xlsx`. Code: `exportWeightXlsx`.
- **Trend** chart (SVG): light line = daily values, blue line = moving average
  (current setting, computed on the whole history).
  Range **1M / 3M / 1Y / All** (remembered on the device, `gymWeightRange`).
  Tap or drag on the chart to read a day (date, kg, average). Min / average /
  max pills for the range below it.
- **Recent entries**: the last 20 days, each with a red × to delete (asks first).
- The **+ New workout** button is hidden on this tab.
- History was seeded on 2 Dec 2026 from the Apple Health export
  (`HKQuantityTypeIdentifierBodyMass`, source fatsecret): **1,233 days, 12 Jun
  2022 to 1 Dec 2026**, one value per day. Source files kept in
  `Kiro Playground\Personal Health\health-export_2026-12-02` and
  `weight_history_2026-12-02.json`.

#### Siri Shortcut ("Peso")
The Shortcut writes straight to Firebase, no app needed:
1. **Ask for Input** (Chiedi input), type **Number**, prompt "Quanto pesi?".
2. **Format Date** (Formatta data) on **Current Date**, custom format `yyyy-MM-dd`.
3. **Get Contents of URL** (Ottieni contenuti dell'URL):
   `https://groceries-d6616-default-rtdb.europe-west1.firebasedatabase.app/gymTracker/weight.json`,
   method **PATCH**, body **JSON**, one field: key = *Formatted Date*, value =
   *Provided Input* (Number or Text both work, the app cleans `"75,2"`).
4. Optional: **Show Notification** "Salvato".
Name it **Peso** and say "Ehi Siri, Peso". Test from PowerShell:
`Invoke-RestMethod -Method Patch -Uri "$base/gymTracker/weight.json" -Body '{"2026-12-02":75.4}' -ContentType application/json`.

### History (default view)
A reverse-chronological list of every workout, grouped by month. Each card is
kept minimal: the program badge (each program has its own colour, matching the
consistency calendar), the date (day), and a completion meta. The meta shows the
**exercise count** normally, **`✓ N/M done`** while a session is partly done, and
**`✓ done`** with a **green left accent** when every exercise in the session is
done. A 📝 note line shows underneath if the session has one. **Tap a card to
open and edit** that workout. (The old per-exercise recap line was removed to
keep the list clean.)

At the top of History a **Training consistency** card shows how regularly you
train: a continuous week grid (columns = weeks, rows = Mon–Sun) that **starts
from the week of your earliest logged workout** (not a fixed window) and runs to
the current week. The grid is horizontally scrollable and **opens scrolled to
the latest weeks** (the right end, including the current week), so the most
recent boxes show straight away. Month labels sit on top, and to make month boundaries precise
**each day is an outer box tinted by its month**, with the shade alternating
month to month (light grey / lighter grey), so the change of month reads per-day
even mid-week. A **smaller inner square is filled only on days you trained**,
coloured by program (**A red, B blue, C orange, D purple, E teal, F pink,
G yellow, H brown**; other names get a stable colour from PROG_COLORS; green only
when no program is set). The legend lists the programs shown in the grid.
**Tapping a trained day** shows that session's date as a toast and opens the
workout. Below the grid three pills summarise **trainings in the last 30 days**,
**total sessions**, and the **current week streak** (consecutive weeks with at
least one session; an empty in-progress current week does not break the streak).
It is computed inline from your workout data, nothing external.

### Load
The **Load** tab is an overall recap of training load, where load is defined as
the sum of **weight × reps** across every completed set of every exercise. At the
top a card shows the **total load** for the current selection (in `kg·reps`) plus
three pills: **sessions**, **avg / session**, and **best session**.

Below is a **stacked bar trend chart**: one bar per session in chronological order
(oldest left, newest right, horizontally scrollable), the bar height is the
session's total load, and it is **split into coloured segments per exercise** so
you see which movements drive the load. A legend maps each colour to an exercise,
and the value above each bar is its total. Tap a bar to open that session. The
chart **opens scrolled to the most recent sessions** (the right end); scroll left
for older ones.

Exercises flagged **excluded from metrics** (see New workout) are left out of the
load total, the per-exercise segments, and the progression chart entirely.

A **program filter** (All / A / B, shown when more than one program is in your
history) scopes the whole page to one program so you can read the trend within a
scheda. **Bodyweight moves (0 kg) count towards load at a fixed bodyweight of
`BODYWEIGHT_KG` (75 kg)** so calisthenics (pull-ups, push-ups, band work) appear
in the total and the segments instead of counting zero. This applies to the whole
history, so past sessions recompute automatically. The bodyweight value affects
the **Load metric only**, the per-set weight steppers, the `last:`/`🏆 best:` hints and the
next-target suggestion still treat these sets as 0 kg.

**Stretch / mobility / timed-hold moves are auto-excluded from every metric** so
they don't distort the chart (their reps field stores seconds, which at 75 kg
would swamp real weighted work). The list is `STRETCH_NAMES` (currently Dead
Hang, Mucca Gatto, Glute Bridge, 90 degrees legs, Pelvic stretch, Bear plank).
`normalizeWorkout` forces `excluded` true for these on every read, so it covers
both past sessions and future ones, and new workouts built from a program open
with the ∅ flag already active. Edit `STRETCH_NAMES` (top of the CONFIG script)
to change the set. Because they are excluded, these rows no longer prefill the
last-used seconds on a new workout (excluded moves are skipped by the last/best/
suggestion helpers).

### New workout
Tap the floating **+ New workout** button. Pick a program (or "Empty workout").
The editor opens pre-filled with that program's exercises, dated today. The
inputs are prefilled with the **⤴ next-target suggestion** (the adaptive
progression, see below) whenever there's enough history to compute one, so you
open ready to beat last time; if no suggestion is available it falls back to your
last-used weight/reps, then to a blank row. Each exercise also shows two hints: a
**`last: ...`** hint with the weight and reps from the most recent time you did
it so you can see what changed, and a **`🏆 best: ...`** hint right next to it
showing your best
set ever for that exercise, scored by **weight × reps** (the heaviest single set
by volume). For bodyweight moves (kg 0) the best falls back to the most reps in
one set. Both hints refresh live when you change the exercise in the dropdown.
For each exercise:

- **Reorder** — drag the **⠿** grip on the left of any exercise to move it up or
  down (works with touch). The order is saved with the workout.
- **Exercise name** — a **dropdown** of exercises you've done before (plus the
  built-in library). No free typing in the row. To use a brand-new movement pick
  **➕ Add new…** at the bottom of the list and type its name once; it's then
  remembered and selectable everywhere.
- **kg / reps per set** — one row per set (1, 2, 3, ...) with **+/−** steppers.
  Each set has a small red **×** on the right to **delete that specific set**
  (the last remaining set can't be deleted). The **+** below the sets adds a new
  one. The +/− stepper buttons no longer trigger iOS double-tap zoom when tapped
  quickly (all buttons use `touch-action: manipulation`). The weight steppers move
  by this exercise's own **kg step** (the selector sits on the exercise card, next
  to "Weight and reps per set", see below); reps always move by 1. Weight is
  clamped to 0..`KG_MAX` (999) and shown to at most 2 decimals.
- **Prefill from last time on the exercise dropdown** — picking an exercise in a
  card **you haven't typed into yet** fills its sets with the **weights and reps
  you logged last time** for that exercise (one row per set from that session).
  This is what makes **+ Add exercise** mid-session useful: the row opens with last
  time's numbers instead of blank, so you only adjust them. A card counts as
  untouched only when every set has empty reps and weight 0, so a value you typed
  is never overwritten; changing the name later in a filled card leaves it alone
  (use **Apply** on the ⤴ next-target line to force a refill). No history for that
  exercise, or a stretch/auto-excluded movement, leaves the row blank.
- **Set done ✓** — each set has a **done toggle** (turns green with a tick). An
  exercise auto-flags **done when all its sets are done**, and a session shows as
  done in History when all its exercises are done. The **exercise ✓** button in
  the header toggles every set of that exercise at once.
- **Exclude from metrics ∅** — the per-exercise **∅** button flags the exercise
  as excluded. Excluded exercises are dropped from the Load view, the progression
  chart, the best-ever / last-used hints and the next-target suggestion, and show
  an "Excluded from metrics" tag. Use it for warm-ups, tests, or injury-affected
  work you don't want polluting the numbers. **Stretch / mobility movements are
  auto-excluded** (see `STRETCH_NAMES`): Dead Hang, Mucca Gatto, 90 degrees legs
  and Pelvic stretch always show ∅ active and never enter the metrics, because
  their reps are logged as seconds and would otherwise dominate the load.
- **⤴ next target** — under each exercise a suggestion line proposes the next
  session's sets, an increase of the load (kg × reps) sized to your **recent
  session-over-session growth** (adaptive, clamped ~1.5–5%), built with double
  progression (add reps up to a cap of **12**, then +2.5 kg and reset reps). New
  workouts open with this target already prefilled into the sets; the **Apply**
  button re-fills the sets with the target if you've changed them. The suggestion
  ignores the session being edited and any excluded entries.
- **Note** — optional, per exercise (e.g. "Fastidio spalla dx", "Machine").
- **×** removes the exercise from this session.
- **+ Add exercise** adds another (dropdown selection, same as above).
- **Workout note** at the bottom for the whole session.

**kg step is per exercise.** Each exercise card has its own **kg step** selector
(on the card, beside "Weight and reps per set") that picks how much that
exercise's per-set weight **+/−** buttons move: **0,5 / 1 / 2,5 / 5 kg**. This
lets you keep a coarse step on big lifts (e.g. 5 kg on squat) and a fine one on
small ones (e.g. 0,5 kg on lateral raise) in the same session. A choice takes
effect immediately on that card (no reopening) and is **remembered on this
device only**, keyed by exercise name (`localStorage` key `gymKgStepByEx`), so
the next time you log that movement it opens at your step. An exercise with no
remembered step falls back to the **global default** (`gymKgStep`), which is just
the last step you picked anywhere, so a device that always uses one increment
still only sets it once. Both keys are deliberately **not** synced, so each
device keeps its own steps. Changing a step never alters a weight already
entered, and the ⤴ next-target suggestion keeps its own fixed 2,5 kg increment
(`SUGGEST_KG_STEP`) regardless.

Tap **Save workout** (or **Save** in the header). **Delete** removes the session.

**The editor survives a page reload.** If a workout is open and the page
reloads (an iOS pull-to-refresh, a browser restart, a crash), it **re-opens
automatically with your in-progress edits intact** instead of dropping the
session. The open editor is stashed device-locally (`localStorage` key
`gymOpenEditor`) as you edit and flushed just before the page unloads; it is
cleared the moment you save, delete, or close the editor, so a reload only
restores a session you were actually in the middle of. The stash is device-local
and never synced.

**Save as new program** (below Save workout) turns **the exercise list currently
on screen** into a new program, so a session you started from a base scheda and
then edited (exercises added, removed, reordered, sets changed) can be reused as
its own scheda without rebuilding it by hand in the Programs tab. It reads the
editor, not the stored workout, so unsaved mid-session edits are included. Each
program exercise takes its default set count from how many sets that card shows;
cards with no exercise picked are skipped. It asks for a name and refuses a blank
one, a name over 60 characters, or one that already exists (case-insensitive).
The workout itself is **not saved and not closed** and nothing in the form
changes: the new program is just added to the Programs list and offered in this
workout's program dropdown, with the current selection left as it was.

### Programs
Switch to the **Programs** tab to manage your schede. Tap a program to rename it,
add/remove/reorder exercises (▲▼), and set the default number of sets per
exercise. **+ New program** creates one. Deleting a program keeps your past
workouts. The built-in defaults **A** and **B** match the current sheet.

### Backup / Sync
The dot next to the title shows the connection (**green = online**, **grey =
offline**); edits made offline are queued and pushed on reconnect. Tap
**Backup** in the header to **Copy** or **Download** a JSON snapshot, **Import** a
JSON (becomes the shared truth, pushed to all devices), or **Reset** everything
to the built-in defaults.

## Default programs (from the sheet)

- **A**: Dead Hang, Mucca Gatto, Glute Bridge, Hip thrust, Elastici, Panca
  manubri, Lat Machine, Dead Bug, 90 degrees legs, Pelvic stretch.
- **B**: Dead Hang, Mucca Gatto, Glute Bridge, Bulgarian, Row chest supported,
  Elastici, Lateral raises seated, Pallof press, Biceps, 90 degrees legs,
  Pelvic stretch.

## Seeded history (from the sheet screenshot)

On a device's **first run** (no local data yet) the app preloads four sessions
transcribed from the tracking sheet, so History is not empty and the `last:`
hints work straight away: **23 May (A)**, **25 May (B)**, **28 May (A)** and
**1 Jun (B)**. The 28 May Panca manubri keeps the "Fastidio spalla dx" note.
These are pushed to the cloud on the first sync. After that the cloud is the
source of truth; edit or delete them like any other workout.

---

# Developer handoff

## What this is

A single-file vanilla-JS app (`index.html`, no framework, no build). Default
programs are baked into a compact `SEED_PROGRAMS` string and an initial history
is baked into `SEED_WORKOUTS` (transcribed from the sheet). All data (workouts,
programs, custom exercise names) syncs to a **Firebase Realtime Database** and is
cached in `localStorage`. Bump `VERSION` (top of the CONFIG `<script>`) on
functional changes.

The file has 5 `<script>` blocks: (1) a banner comment, (2) CONFIG + SEED +
DATA MODEL, (3) RENDERING + WORKOUT EDITOR, (4) PROGRAM PICKER/EDITOR + BACKUP +
CLOUD SYNC GLUE + INIT, and (5) a `<script type="module">` at the very end that
is the Firebase transport. Classic scripts share one global scope; the module
talks to them only through `window.*` hooks.

## Data model

```js
// Program (scheda) — a template
{ id:'p_a', name:'A', exercises:[ { name:'Hip thrust', sets:3 }, ... ] }

// Workout (session), keyed by id under WORKOUTS
{
  id:'w_xxx', date:'2026-06-15', program:'A', note:'',
  exercises:[
    { name:'Hip thrust', kg:20, sets:[12,12,12], weights:[20,20,20],
      setsDone:[true,true,false], excluded:false, note:'', done:false },
    { name:'Dead Hang',  kg:0,  sets:[45,45], weights:[0,0],
      setsDone:[true,true], excluded:false, note:'', done:true }
  ]
}
```

`sets` is an array of reps per set (numbers; `''` for a blank set, also used for
seconds on holds like Dead Hang). `weights` is the per-set kg (parallel to
`sets`; legacy records without it fall back to the exercise-level `kg`). `kg` is a
number (0.5 steps, decimals allowed) kept for backward compatibility (first set's
weight).

`setsDone` is a parallel bool array of per-set completion. `excluded` flags the
exercise out of all metrics; `normalizeWorkout` also **force-excludes any
exercise whose name is in `STRETCH_NAMES`** (stretch/mobility/hold moves), so the
stored value can be false yet the move is dropped from metrics on read.
**`done` is derived, not authoritative:**
`normalizeWorkout` recomputes it as `setsDone.every(...)` (all series done);
legacy records lacking `setsDone` inherit the old per-exercise `done` for every
set so nothing is lost. Completion rolls up: set → exercise (`done`) → session
(all named exercises done, shown as `✓ done` in History).

## Firebase (Realtime Database)

- Config is inline in the final module. It **reuses the grocery/calendar project**
  `groceries-d6616`, under a separate top-level node `gymTracker`.
- Node layout: `gymTracker/workouts/<id>`, `gymTracker/programs` (array),
  `gymTracker/exLib` (array of custom exercise names), `gymTracker/meta` (object
  holding one-time migration flags), `gymTracker/weight` (`{ 'YYYY-MM-DD': kg }`,
  body-weight log; values may arrive as strings from Siri, `cleanWeights()` /
  `parseKg()` normalise them to numbers 20..300 kg, 1 decimal, and drop bad keys).
- Weight code: block "WEIGHT" just above `setView()` (`renderWeight`,
  `wireWeightView`, `saveWeightEntry`, `drawWeightChart`). Local cache key
  `gymWeights`. Transport: `fb.setWeight(date,kg)`, `fb.removeWeight(date)`,
  `fb.setWeights(obj)`, hook `window.onRemoteWeight` (does not re-render while the
  kg/date field has focus).
- **Reset keeps the weight history**: `fb.removeAll()` nulls only `workouts`,
  `programs`, `exLib`, `meta`. Backup JSON now includes `weight`; Import replaces
  the weight history only when the JSON has a `weight` object.
- **Security rules required** — see the deploy section above. If reads/writes
  401, the `gymTracker` rule is missing.
- The module is a thin transport exposing `window.fb`:
  `setWorkout(id,val)`, `removeWorkout(id)`, `setWorkouts(obj)`,
  `setPrograms(arr)`, `setExlib(arr)`, `setMeta(obj)`, `removeAll()`.
- It calls back via `window.on*` hooks: `onRemoteWorkouts`, `onRemotePrograms`,
  `onRemoteExlib`, `onRemoteMeta`, `onSyncStatus`. Migration helpers
  `localWorkouts` / `localPrograms` / `localExlib` push this device's data up on
  the first snapshot when the cloud node is `null`.

### One-time data migrations

Guarded by `MIGRATION_KEY` (currently `setsDoneV2`) stored in `gymTracker/meta`
and mirrored locally under `gymMigrations`. The classic side coordinates the run
in `maybeRunCloudMigration()` (fires once both the workouts snapshot and the meta
flag have loaded and the flag is absent), with an offline fallback timer in
`init()`. The current migration (`markAllPastSeriesDone`) marks **every series of
workouts dated before today** as done (today's / future sessions untouched); it
only changes the `done` state, never reps/weights/notes. **To force a migration
to re-run on all devices, bump the key** (e.g. `setsDoneV2` → `setsDoneV3`).
- **`SEED_WORKOUTS`** is loaded only on the very first run (when `localStorage`
  has no workouts key); ids are deterministic (`w_seed_YYYYMMDD_<prog>`) so
  re-seeding never duplicates. Programs fall back to `DEFAULT_PROGRAMS` when the
  cloud `programs` node is empty/null.

## Debugging sync

```powershell
$base = "https://groceries-d6616-default-rtdb.europe-west1.firebasedatabase.app"
Invoke-RestMethod "$base/gymTracker.json"            # whole node (null if empty)
Invoke-RestMethod "$base/gymTracker/workouts.json"   # just the workouts
Invoke-RestMethod "$base/gymTracker/programs.json"   # just the programs
```

- HTTP **401** = security rules don't allow the node (fix the rules).
- `null` = node empty (no successful write yet; open the app, dot should go green).
- Returns JSON = sync is working.

## Common edits

- **Change the default programs**: edit `SEED_PROGRAMS` (format
  `Name | Exercise*sets ; ...`). Only used when the cloud `programs` node is empty.
- **Change the seeded history**: edit the `SEED_WORKOUTS` array (each exercise is
  `[name, kg, [reps...], note?]`). Only applied on a fresh device/first run.
- **Add exercises to the dropdown**: append to `DEFAULT_EXLIB`. At runtime the
  workout-editor name field is a `<select>` built by `fullExLib()`, which unions
  exercises done in past workouts + program exercises + `DEFAULT_EXLIB` + custom
  `EXLIB`. Picking **➕ Add new…** prompts for a name and remembers it in `EXLIB`.
- **Per-set weight/reps steppers**: `setBoxHtml(reps, kg, si, done, step)` renders
  each set row as two `.stp` steppers. Each button carries its increment in
  `data-d`, read by the delegated click handler in `wireExerciseCard()`. The kg
  buttons (`.kg-step`) are stamped with the **exercise's own `step`** (passed in by
  `exerciseCardHtml`, and by `cardKgStep(card)` for sets added later); the reps
  buttons (`.rep-step`) are fixed at ±1.
- **Per-exercise kg step**: the step is chosen **per exercise**, not once for the
  whole editor. `KG_STEP_OPTIONS` is `[0.5, 1, 2.5, 5]`. State lives in two
  device-local keys (never synced): `gymKgStep` holds the **global default**
  (`kgStep`, default `KG_STEP_DEFAULT` 2,5) and `gymKgStepByEx` holds a
  `{ exerciseNameLower: step }` map of **per-exercise overrides** (`kgStepByEx`).
  `resolveKgStep(name)` returns the per-name step if set, else the global default;
  it decides the active button and the steppers' `data-d` when a card renders.
  Each card has its own `.seg.exc-kgstep` selector (built in `exerciseCardHtml`,
  inside `.sets-head` next to `.sets-lab`). Its click handler in
  `wireExerciseCard()` calls `setKgStepForEx(name, v)` (remembers it by name **and**
  updates the global default) then `applyCardKgStep(card, step)` to re-stamp that
  card's active button and every `.kg-step` `data-d` live, no re-render. Changing
  the exercise name re-resolves the step via `applyCardKgStep(card, resolveKgStep(name))`
  in the `.exc-name` change handler. `cardKgStep(card)` reads a card's current step
  (from its active button) for `applySuggestionToCard` and the add-set handler. To
  add a step option, extend `KG_STEP_OPTIONS`.
- **Keep the editor open across a reload**: the open workout editor is stashed in
  `localStorage` under `gymOpenEditor` (`{ isNew, w, snapshot }`, device-local,
  never synced). `persistOpenEditor()` writes it (guarded by `workoutModalOpen()`,
  storing `collectWorkoutFromEditor()` plus the dirty-check `workoutSnapshot`);
  `openWorkout`/`openNewWorkout` call it on open and set `woIsNew`, delegated
  `input`/`change`/`click` listeners on `#woBody` call the 300 ms-debounced
  `scheduleOpenEditorSave()`, and `visibilitychange`/`pagehide`/`beforeunload`
  flush it. `restoreOpenEditor()` (called at the end of `init()`, after `setView`)
  re-renders + re-opens the editor from the stash and restores the exact dirty
  state. `clearOpenEditor()` runs from `closeModal('workoutModal')`, so saving,
  deleting, discarding, or backdrop-closing all drop the stash. To stash a
  different modal too, generalise the `kind` field (currently workout-only).
- **Prefill an untouched card**: `cardIsUntouched(card)` is true only when every
  set row has empty reps and weight 0. `prefillCardFromLast(card, name)` (called
  from the `.exc-name` change handler) bails on an empty/`__new__`/stretch name, a
  touched card, or no history, then rebuilds the rows via `applySuggestionToCard()`
  from `lastEntryFor()`, falling back per set to the exercise-level `kg` and then 0.
- **Save session as a program**: `saveWorkoutAsProgram()` reads `#excList` in the
  DOM (so unsaved edits count), derives each exercise's `sets` from its `.set-box`
  count (min 1), validates the prompted name (non-empty, ≤60 chars, no
  case-insensitive duplicate), then pushes to `PROGRAMS` and persists with
  `saveProgramsLocal()` + `cloudSyncPrograms()` exactly as `saveProgram()` does.
  It appends the new name to `#woProgram` **without changing the selected value**,
  so the click-away dirty check (`workoutSnapshot`) is not falsely tripped.
- **Drag-to-reorder**: `wireDragHandle()` runs a pointer-based drag from the
  `.exc-grip` handle (touch-friendly, uses `setPointerCapture` + a placeholder).
  Exercise order is taken from DOM order at save time.
- **`lastEntryFor(name)`**: finds the most recent prior workout containing that
  exercise; powers the `last:` hints and the fallback prefill on new workouts when
  no suggestion is available.
- **New-workout prefill**: `buildWorkoutFromProgram` prefills each exercise from
  `suggestNextFor` (the adaptive next target) when history allows one, else from
  `lastEntryFor`, else a blank row.
- **`bestEverFor(name)`**: scans the whole history and returns the best single
  set `{ score, kg, reps, date }`, scored by `kg*reps` (falls back to max reps
  when `kg` is 0). **`exHintHtml(name)`** builds the combined `last: ... · 🏆
  best: ...` line shown under each exercise (used by `exerciseCardHtml` and
  `updateLastHint`, the latter called when the name dropdown changes). All of
  `lastEntryFor` / `bestEverFor` / `exerciseProgression` / `exerciseLoad` **skip
  exercises flagged `excluded`**.
- **Per-set done / roll-up**: each `.set-box` has a `.set-done` toggle; `setSetDone`
  flips one set, `syncExerciseDone(card)` rolls per-set state up to the exercise
  (`.exc.done` + the header `.exc-done` button), and `collectWorkoutFromEditor`
  derives `done = setsDone.every(...)`. The header ✓ toggles all sets at once.
  `renderHistory` computes `sessionDone` (all named exercises done) for the card
  accent + `✓ done` meta.
- **Exclude from metrics**: the `.exc-exclude` (∅) button toggles `.exc.excluded`
  on the card; `collectWorkoutFromEditor` reads it into `excluded`. See the metric
  functions above that skip it. In addition, `normalizeWorkout` force-excludes any
  exercise whose name matches `STRETCH_NAMES` (`isStretchName`), and
  `buildWorkoutFromProgram` seeds new stretch rows with `excluded:true` so the ∅
  flag shows active at creation. Edit `STRETCH_NAMES` to change the auto-excluded
  set. **`normalizeWorkout` also forces `excluded=true`
  for any exercise whose name is in `STRETCH_NAMES`** (`isStretchName`, matched
  lowercase), so stretches are excluded across all past + future sessions from a
  single choke point (all metrics and the editor read normalized data). To
  change which movements auto-exclude, edit the `STRETCH_NAMES` set in CONFIG.
- **Next-target suggestion**: `suggestNextFor(name, excludeId)` builds it from
  `exerciseHistoryRows` (oldest→newest, non-excluded, excluding the edited
  workout); `adaptiveGrowthPct` sizes the target from recent geometric growth
  (clamped 1.5–5%); double-progression consts `SUGGEST_REP_CAP` / `SUGGEST_REP_FLOOR`
  / `SUGGEST_KG_STEP`. `suggestHtml(name)` renders the line + Apply button (sets
  carried as JSON in `data-sets`); `applySuggestionToCard` rewrites the set boxes.
  `updateSuggest(card,name)` refreshes it when the exercise dropdown changes.
- **One-time migrations**: see the Firebase section. Bump `MIGRATION_KEY` to
  re-run; `markAllPastSeriesDone` is the current migration body.
- **Load recap page**: `viewMode` can be `history` | `load` | `programs`
  (persisted in `localStorage` under `gymView`; the header `#viewSeg` has a
  `data-view="load"` button). `render()` routes `load` to `renderLoad()`. Load
  helpers: `exerciseLoad(ex)` = Σ `kg × reps` over an exercise's completed sets
  (reuses `completedSetDetails`), where **0 kg sets use the `BODYWEIGHT_KG`
  constant (75 kg)** so bodyweight moves contribute, and `sessionLoad(w)` sums
  that over the session. The bodyweight fallback lives only in `exerciseLoad`
  (not in `completedSetDetails.score`), so best-ever / suggestions still treat
  0 kg as bodyweight-by-reps and the stored weights are untouched. Change
  `BODYWEIGHT_KG` (top of the CONFIG script) to re-weight all bodyweight load.
  `renderLoad()` shows a total/avg/best summary card, an optional program filter
  (`#loadFilter` seg control, state in module-level `loadProgFilter`, rebuilds on
  click), and a **stacked bar chart** built with flexbox divs: `.load-chart` is
  `align-items:flex-end`; each `.load-col` holds a value label, a `.load-stack`
  (`flex-direction:column-reverse`, fixed height = `load/maxLoad*CHART_H`) whose
  `.load-seg` children are per-exercise heights, and an x-label. Exercise colours
  come from `EX_PALETTE` mapped by first-appearance order (`colorOf`). It
  re-renders on remote workout updates (`onRemoteWorkouts` refreshes for both
  `history` and `load`). `fmtInt` formats values with thousands separators;
  `.load-*` / `.chart-*` CSS styles it. To change the palette edit `EX_PALETTE`;
  to change chart height edit the `CHART_H` const. After render, `renderLoad`
  scrolls `.chart-scroll` to its right end (twice: immediately + on the next
  `requestAnimationFrame`) so the chart opens on the latest sessions.
- **Training-consistency heatmap**: `renderConsistency(list)` builds the week
  grid + stat pills at the top of History; `renderHistory` prepends its output.
  `ymdLocal(date)` formats a local `Date` to `YYYY-MM-DD`. The window is
  **dynamic**: `start` is the Monday of the earliest workout's week (falls back
  to ~8 weeks when there's no data), and `WEEKS` runs to the current week
  (capped at 104). Each cell is an **outer box** with class `m0`/`m1` by
  `month % 2` (the alternating month shade) plus `on` and `pcN` (program colour index from `progColorIndex`) when trained; the
  inner `<span class="hm-in">` is the coloured training square. Trained cells get
  `clk` + `data-id`/`data-date`; `renderHistory` wires `.hm-cell.clk` clicks to
  `toast(date)` + `openWorkout(id)`. Month labels are emitted at the column that
  contains the 1st of a month. Cell/label sizing and the month shades
  (`.hm-cell.m0` / `.m1`) live in the `.hm-*` CSS. Streak is computed by walking
  weeks back with `weekHas(mondayDate)` and skips an empty in-progress current
  week so it does not reset mid-week. The `.hm-weeks` container is
  `overflow-x:auto` and the columns run oldest→newest, so `renderHistory` scrolls
  it to its right end after render (`scrollLeft = scrollWidth`, immediately plus
  once more on `requestAnimationFrame` for layout settle, the same pattern the
  Load chart uses) so the latest weeks are visible on open instead of the oldest.
- **`.row2` layout**: the Date/Program editor row is `display:flex`; its
  children use `flex:1 1 0; min-width:0`. The native **`<input type="date">`**
  also gets `-webkit-appearance:none; appearance:none` (plus a fixed `height`)
  in CSS, because iOS otherwise renders it at a fixed intrinsic size, ignores
  `width:100%`, and paints over the Program `<select>`. Keep both the
  `min-width:0` and the `appearance:none` on the date input if you touch this row.
