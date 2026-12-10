# Ball Shooter

Aim, fire, bounce. Break the wall of numbered blocks before it reaches the
bottom line. Every block you pop adds a ball to your next volley — and
sometimes leaves a ★ bonus that bursts extra balls in all directions.

**Play:** https://catsymptote.github.io/ball-shooter/

## Controls

| Action | Mouse / touch | Keyboard |
|---|---|---|
| Aim & fire | Press above the line, drag to steer the stream | — |
| Move launcher | Drag the slider at the bottom | ← / → |
| End a stalled round | — | P |
| Restart | — | R |

## Rules

- Each ball hit deals 1 damage; a block pops when its counter reaches 0.
- Every pop gives +1 permanent ball.
- ~15% of popped blocks leave a ★ bonus: balls that touch it burst 8 balls outward.
- Clearing the whole board = guaranteed bonus and a "BOARD CLEARED!" celebration.
- A new row slides in each round (two per round from round 15); if the board is
  sparse, extra catch-up rows are added.
- Balls die of old age (10 s) or after going 4 s without hitting a block.
- Game over when a block reaches the launch line.

## Install on iPhone

Open the link in **Safari**, tap **Share → Add to Home Screen**. It launches
full-screen with its own icon, like a native app.

## Tech

Single `index.html`, vanilla JS on `<canvas>`, no dependencies, no build step.
