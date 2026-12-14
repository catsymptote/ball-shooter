# Ball Shooter

Aim, fire, bounce. Break the wall of numbered blocks before it reaches the
bottom line. Every block you pop adds a ball to your next volley — and some
leave a ★ bonus that bursts extra balls in all directions.

**Play online:** <https://catsymptote.github.io/ball-shooter/>

No install, no build, no dependencies — the whole game is one file
(`index.html`). You can also just double-click `index.html` to play locally.

## Controls

| Action | Mouse / touch | Keyboard |
|---|---|---|
| Fire | **Press** above the launch line — the volley starts immediately | — |
| Steer the stream | Keep holding and drag; release and press again to re-grab (while balls remain to fire) | Move the mouse |
| Move launcher | Drag the slider below the launch line — works during the stream too | ← / → (also during the stream) |
| End round early | Tap **End (P)** button (bottom-right, always visible during flight) | P |
| Skip a round (add rows, raise difficulty) | — | P while aiming |
| Restart | — | R |

## Rules

- Each ball hit deals 1 damage; a block pops when its counter reaches 0.
- Every pop gives +1 permanent ball (Score and ball count are the same thing).
- ~15% of popped blocks leave a ★ bonus; a ball touching it bursts extra balls
  in all directions. Burst strength grows with the round. Clearing the whole
  board guarantees one, and unused bonuses survive to the next round.
- A new row slides in each round (two per round from round 15). If the board
  gets sparse, extra catch-up rows are added — on a very empty board these are
  **weaker and more numerous** (same total HP, more variety); a nearly full
  board just gets the normal rows. Block HP grows and its spread widens as
  rounds progress.
- Balls die of old age (10 s), after 4 s without hitting anything (once they
  have hit something), or after 10 block hits ("SPENT").
- Game over when a block reaches the launch line.

## Settings

The bar above the game has a 🔊/🔇 sound toggle and a volume slider (both
remembered). The 🎵 **SOLO/MIX** button chooses how sound integrates with the
phone: SOLO plays over the silent switch but pauses background music; MIX
lets your music keep playing but obeys the silent switch.

## Saving

Runs save automatically at each round boundary and resume when you reopen the
game (mid-round physics is not saved — you resume from the last completed
round). Finishing a run records it in the **local top-10 leaderboard**, shown
on the game-over screen; your best score is always in the HUD. Everything is
stored in the browser's localStorage on your device — it survives app updates,
but there is no server-side storage, and clearing website data erases it.
Starting a new run (R / tapping after game over) discards the saved run.

## Install on iPhone

Open the link in **Safari**, tap **Share → Add to Home Screen**. It launches
full-screen with its own icon, like a native app. Updates deploy
automatically — force-quit and reopen the app, and check the small version
number under the score to confirm you have the latest build.
