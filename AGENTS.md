# AGENTS.md — context for AI agents working on Ball Shooter

Read this before making changes. It contains the architecture, the design
decisions (and *why*), the gotchas, and the deployment workflow.

## What this is

A Ballz/BBTAN-style browser game: aim from the bottom, fire a stream of balls,
break numbered blocks before the wall reaches the launch line. Popped blocks
grow your arsenal; some leave burst bonuses.

- **Single file:** `index.html` (HTML + CSS + JS inline). No dependencies,
  no build step, no framework.
- **Deployed:** GitHub Pages, <https://catsymptote.github.io/ball-shooter/>
  (repo `catsymptote/ball-shooter`, Pages serves from `main` root).
- **Platforms:** desktop browser (primary dev), iPhone home-screen webapp
  (touch + audio need special handling, see below).

## Workflow for every change

1. Edit `index.html`.
2. Syntax check (no bundler, so at least do this):
   ```sh
   node --input-type=module -e "const fs=await import('fs');new Function(fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*)<\/script>/)[1]);console.log('OK')"
   ```
3. **Bump `VERSION`** (const at top of file) — it renders in the HUD so Paul
   can verify the webapp picked up the update on his phone.
4. `git add -A && git commit -m "... (vX.Y.Z)" && git push` — push = deploy.
   Pages serves within ~1 min; CDN cache may serve stale content up to 10 min.
   On iPhone: force-quit the webapp, reopen, check the HUD version.
5. Open the game in the browser after gameplay changes (`open index.html`).

## Architecture

Everything is in logical game coordinates: **480 × 810** (`VIEW_W`/`VIEW_H`).
The canvas backing store is `CSS size × devicePixelRatio` and all drawing goes
through `ctx.setTransform(viewScale, ...)`, so game code never thinks about
pixels or resize. `resize()` recomputes on window resize/orientationchange.

### Phases
`phase`: `'aiming'` → `'flying'` → back to `'aiming'`, or `'over'`.
- **aiming:** press above the launch line starts the volley (fires immediately);
  drag in the bottom strip moves the launcher slider; ←/→ also move it.
- **flying:** each ball reads the *live* aim (`aimAngle()`) at its launch
  moment → the volley is a steerable stream. Pointer can release and re-press
  to re-grab steering while `launchesQueued > 0`. Round ends only when
  `balls.length === 0 && launchesQueued === 0` (or via early end).
  Exceptions from the rules toggles: 🎯 LOCK freezes the angle at press,
  ⏯ HOLD makes release pause the stream (see Rules toggles).

### Entities
- **blocks:** `{col, row, hp, hp0}`. `hp0` = starting HP (used by impact-pitch
  sound). Grid: 7 cols × 64px, rows 40px, 16 usable rows; block bottom at
  `LAUNCH_Y` = game over. Color: `hsl(max(0, 200 - hp*4))` → blue (nearly
  dead) to red (fresh).
- **balls:** `{x, y, vx, vy, age, idleLeft, hits, temp}`. Death: age >
  `BALL_LIFETIME` (10s), or `idleLeft <= 0` (idle timer only starts at first
  block hit; burst balls start theirs at spawn), or `hits >= BALL_HITS` (10)
  → "SPENT" animation. `temp: true` = bonus burst balls (never added to the
  permanent count).
- **tokens** (★ bonus): pulsing gold, 15% drop on pop + guaranteed on full
  board clear. While `blocks.length === 0` they are **dormant** (balls pass
  through) so a clear never wastes them; they ride the wall shift down.
- **carriedBalls**: unfired volley balls saved for the next round when
  `settings.retain` (♻ KEEP) is on. Added to the next `startLaunch`
  (`launchesQueued = ballCount + carriedBalls`); only ever set by
  `endRoundEarly` — a natural round end has an empty queue by definition.
  Saved/restored in the run snapshot.
- **particles, floaters:** cosmetic.

### Round transitions (`endRound`)
1. `round++`; reset `clearAt`.
2. Shift all blocks/tokens down `rowsToAdd` (1, or 2 from `TWO_ROW_ROUND` when
   the board is sparse — see step 3).
3. **Top-up (catch-up):** `rowDebt` accumulator (fractional rows carry over).
   Normal rows spawn at screen-top rows `0..rowsToAdd-1` (always free — old
   blocks were shifted past them); **extra catch-up rows stack directly above
   the wall's topmost block** and are dropped if there's no room. Catch-up
   rows trade HP for count based on board emptiness (`emptyFrac`): on an
   empty board they spawn with HP × `EXTRA_HP_MULT` (0.5) and spread ×
   `EXTRA_SPREAD_MULT` (1.5) — same total HP, more/weaker/more-varied blocks.
   A nearly full board gets no extras (condensed). `rowsToAdd` is 2 only while
   the board is sparser than `TWO_ROW_FULLFRAC` (occupied rows < 2/3 of
   `TARGET_ROWS`) and `round >= TWO_ROW_ROUND`; a crowded wall goes back to
   1 row per round.
4. Game-over check, then `phase = 'aiming'`.

**CRITICAL (bug history):** never spawn a block into a cell that may already
contain one. Overlapping blocks hide each other (last-drawn wins, collision
scans from array end), which produced the infamous "popped block turns into a
fresh red one" illusion — fixed in v1.7.5. Blocks are only ever created in
`spawnRow` (called from `endRound`/`reset`).

### Board-clear
When `blocks.length === 0`: celebration text + guaranteed token, but the round
still ends the normal way (all balls gone). No timers. `endRoundEarly()`
(P / End button) discards in-flight balls (saving the queue if ♻ KEEP is on)
and flashes "ROUND ENDED" when it fires.

### Rules toggles (settings.retain / settings.staticAim / settings.hold)
Three independent on/off toggles in the top bar, changeable **anytime** (even
mid-stream), persisted as `bs_retain` / `bs_static` / `bs_hold`. They are
rules modifiers, not modes — leaderboard entries record them as a bit flag
`m` (1 = retain, 2 = static aim, 4 = hold) shown as an asterisk on the
game-over screen.
- **♻ KEEP (`settings.retain`):** ending a round early keeps balls that never
  left the launcher (`carriedBalls += ...`) and adds them to the next volley.
  Mid-stream that's whatever is still queued (`launchesQueued`); skipping a
  round you never fired (phase still `aiming`) banks the **whole volley**
  (`ballCount`) — N skipped rounds = N+1 volleys' worth of balls, paid for by
  the wall creeping closer each skip. Balls already in flight are lost.
- **🎯 LOCK (`settings.staticAim`):** the aim is frozen at the moment the
  volley starts (`lockedAngle` captured in `startLaunch`); all balls of the
  volley fire at that exact angle, no steering. `fireAngle()` is the single
  source of truth for what the balls (and the aim preview) use. The launcher
  slider stays movable mid-stream — only the direction is locked. Toggling
  LOCK on mid-stream freezes remaining balls at the press-time angle; off
  returns to live steering.
- **⏯ HOLD (`settings.hold`):** the stream only fires while the aim pointer
  is held down. Release pauses it (in-flight balls keep bouncing), pressing
  above the line resumes while balls remain queued. If all in-flight balls
  are gone while paused, the stream resumes by itself (otherwise a held
  pause with a full queue would dead-lock the round). `firingHeld` tracks
  the aim pointer's state, set at volley start and on mid-stream re-grab,
  cleared on pointerup/cancel; launchTimer only ticks while actually firing.
- The volley indicator drains as a fraction of the **current volley**
  (`ballsLaunched + launchesQueued`), so a banked ♻ KEEP volley - which is
  bigger than `ballCount` - drains all the way to empty.
- Active toggles are shown as small "KEEP"/"LOCK"/"HOLD" text in the HUD
  (top-left, under the counters) so you always know which game you're playing.

### Top bar (HTML, above the canvas)
All sizes in `#bar` are em-based (buttons, paddings, gaps, slider width), so
scaling the bar's font-size scales the whole row. `fitBar()` (called from
`resize()`) measures the bar at its natural 16px size and rescales the font so
the row fits the canvas width — full size on desktop, proportionally shrunk on
phones. resize() fits the bar *before* computing the canvas size (the bar's
height feeds the available-height calculation); shrinking only frees vertical
space, so the two-pass sizing can't overflow the window.

### Audio
WebAudio beeps (`beep(freq, dur, vol, type)`), gated by `settings.sound` and
scaled by `settings.volume` (persisted in localStorage: `bs_sound`, `bs_vol`,
`bs_mix`). iOS requires the context to be created/resumed **inside a user
gesture** — `unlockAudio()` is called from `pointerdown`/`keydown` and plays a
silent buffer. `navigator.audioSession.type`: `"playback"` (default; ignores
silent switch, takes over phone audio) vs `"ambient"` (mixes with background
music, obeys silent switch) — toggled by the 🎵 SOLO/MIX button (`bs_mix`).
Impact pitch rises with block wear (`1 - hp/hp0`), duller for spent balls.

### Input (Pointer Events — mouse and touch unified)
- pointerdown above line: aim + `startLaunch()` (press = fire; with ⏯ HOLD,
  release pauses and re-press resumes — see Rules toggles).
- pointerdown during flying above line while balls remain queued: re-grab
  steering.
- pointerdown in bottom strip (`y > LAUNCH_Y - 12`) during aiming **or flying**:
  launcher slider drag (the launcher can be moved mid-stream — it is read at
  each ball's fire moment).
- The End/Skip button (`ENDROUND_BTN`, top-right, 100×32 — moved off the
  bottom strip so it can't collide with the launcher slider) hit-tests on
  pointerdown in BOTH phases: flying = end the round early, aiming = skip the
  round (wall shifts down, new blocks spawn, so repeated taps raise the
  stakes). It is always drawn (label "End (P)" in flight, "Skip ▶" while
  aiming); a stall brightens it.
- Mouse always steers on hover. `heldKeys` set drives ←/→ at 340 px/s (also
  during flight); A/D are normalized onto the arrows at keydown AND keyup.
  P key: flying = end round early, aiming = skip round (both via
  `endRoundEarly`, so ♻ KEEP banks balls in either phase).

## Tunables (const block, top of file)

| Constant | Meaning |
|---|---|
| `ROW_SPAWN_CHANCE` / `SPAWN_GROWTH` / `MAX_SPAWN_CHANCE` | fill rate of new rows, growth/round, cap |
| `HP_GROWTH` / `HP_SPREAD` | HP center per round; spread growth (triangular distribution around center) |
| `TARGET_ROWS` / `MAX_EXTRA_ROWS` | catch-up: occupied-row level the game maintains; max extra rows/round |
| `EXTRA_HP_MULT` / `EXTRA_SPREAD_MULT` | catch-up rows on an empty board: HP ×0.5, spread ×1.5 (full board = ×1) |
| `TWO_ROW_ROUND` / `TWO_ROW_FULLFRAC` | round from which 2 rows shift in per round — but only while occupied rows < `TWO_ROW_FULLFRAC` × `TARGET_ROWS`; a 2/3-full board goes back to 1 row |
| `START_ROWS` | rows at run start (no catch-up) |
| `BALL_SPEED` / `LAUNCH_STAGGER` | px/s; ms between balls (steering window = count × stagger) |
| `BALL_LIFETIME` / `BALL_IDLE_TIME` / `BALL_HITS` | ball age cap; idle-after-hit timer; hits before "SPENT" |
| `BONUS_CHANCE` / `BONUS_BALLS` / `BONUS_BALLS_GROWTH` / `BONUS_BALLS_MAX` | token drop rate; burst size (scales with round, capped) |
| `CLEAR_TIME` — *removed* | board-clear timers were removed in v1.7.5's predecessor; round ends when balls are gone |
| `STALL_TIMEOUT` | seconds without hits before End button brightens |
| `CLEAR_*`/celebration | board-clear overlay is informational only |

## Conventions
- All tunables live in the const block at the top with a comment each.
- Comments explain *why*, not *what*.
- Bump `VERSION` on every gameplay-affecting push; put the version in the
  commit message.
- **End every reply with the version transition on its own line**, e.g.
  `v1.8.0 → v1.8.1` — even for non-gameplay changes (use the current version
  on both sides if nothing was bumped).
- **Update AGENTS.md and README.md in the same commit** whenever a change
  affects behavior, controls, rules, or tunables — AGENTS.md for mechanics/
  architecture, README.md for anything a player would notice.
- `score === ballCount - 1` always (both +1 per pop). HUD shows Score, Balls
  (= `ballCount + carriedBalls`, i.e. what the next volley would fire) and
  Round in one left-aligned cluster; Best sits right, next to End/Skip.
- Paul tests on Mac (mouse + touchscreen laptop) and iPhone webapp; changes
  should be usable one-handed on a phone.

### Persistence (localStorage — client-side only, Pages has no backend)
- Keys: `bs_save` (resumable run snapshot), `bs_scores` (top-10 leaderboard),
  plus the settings keys above. `SAVE_VERSION` guards the save schema; a
  mismatched/invalid save is discarded on resume.
- `persistRun()` snapshots the run at round boundaries (called from `endRound`
  and on `visibilitychange` while aiming). `tryResume()` restores it at boot
  (after `reset()`, so entities are initialized). Mid-round physics (ball
  positions) is NOT saved — resuming means "start of the round you were in".
- `recordRun()` (game over only) inserts the run into the top-10, computes the
  rank, stores `lastRun` for the game-over overlay, and clears `bs_save`.
- `reset()` clears `bs_save` (a new run invalidates the old one).
- localStorage is origin-keyed: survives app updates and reboots; wiped only
  by clearing website data. Home-screen webapp storage is separate from
  Safari's.

## Environment notes
- Working dir: `/Users/paul/src/Ball-Shooter` (git repo, remote `origin`
  via SSH). `gh` CLI authenticated as `catsymptote`.
- macOS; `open index.html` opens the default browser for quick testing.
