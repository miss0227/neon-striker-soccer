# Neon Striker — Arcade Soccer

An original 5-a-side arcade soccer game, entered in make.fun's
"Make the best soccer game" bounty. The game is a single self-contained
HTML file under `game/` — no external assets, no CDN, no network.
Open `game/index.html` in any modern desktop browser and play, fully offline,
or serve the folder with any static HTTP server.

## How to play

You are the blue team and attack the goal on the **right**. Outscore the CPU
before the clock runs out; the match ends at full time with a result card.

| Action | Keys |
| --- | --- |
| Move | `WASD` or Arrow keys |
| Sprint | `Shift` (uses stamina) |
| Pass / Tackle | `X` or `J` |
| Shoot | `Space` or `K` — hold to charge power, release to shoot |
| Switch player | `C` or `L` |
| Pause | `P` or `Esc` |
| Restart | `R` |
| Mute | `M` |

On touch devices: drag on the left half of the pitch for a virtual joystick,
use the on-screen **PASS** and **SHOOT** buttons (hold SHOOT to charge).

## Features

- Complete match: pitch with marked boxes and centre circle, two goals,
  two 5-player teams (goalkeeper + 4 outfielders), ball, on-canvas
  scoreboard and clock, kickoff resets, and a full-time result
- Dribbling, lead passes, charged shots, tackles with stumble, goalkeeper
  saves and deflections, shots off the post
- Throw-ins, corners and goal kicks; formation AI for teammates,
  pressing/dribbling/passing/shooting AI opponents
- Three difficulty levels (Amateur / Pro / Legend) and 1/2/3-minute matches
- Stamina bar, shot-charge meter, control ring/arrow, goal banner,
  confetti and screen shake on goals, animated crowd and striped pitch
- Procedural WebAudio sound (kicks, whistle, goal jingle, post ping)
  with mute toggle — no audio files

## Repository layout (make.fun entry)

- `main.ts` — Node 22, standard library only; copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json`
  via `vendor/makefun-game.ts` (the kit's library, unchanged)
- `game/index.html` — the whole game (vanilla HTML/CSS/JS, Canvas 2D)
- `screenshots/` — 4 screenshots of the game (first by name is the cover)
- `LICENSE` — MIT

Verify locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This writes `out/game/`, `out/screenshots/` and `out/dossier.json`,
byte-identical on every run.
