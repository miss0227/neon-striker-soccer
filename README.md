# Neon Striker — Arcade Soccer

An original 5-a-side arcade soccer game in a **single self-contained HTML file**.
No external assets, no CDN, no network — just open `index.html` in any modern
desktop or mobile browser and play, fully offline.

## How to play

You are the blue team and attack the goal on the **right**. Outscore the CPU
before the clock runs out.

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

- Full 5v5 match: goalkeeper + 4 outfielders per side, formation AI for
  teammates, pressing/dribbling/passing/shooting AI opponents
- Dribbling, lead passes, charged shots, tackles with stumble, goalkeeper
  saves and deflections, shots off the post
- Throw-ins, corners and goal kicks; kickoff reset after every goal
- Three difficulty levels (Amateur / Pro / Legend) and 1/2/3-minute matches
- Score + clock HUD, stamina bar, shot-charge meter, control ring/arrow
- Animated pitch with crowd, striped grass, player shadows and run bobbing,
  confetti and screen shake on goals
- Procedural WebAudio sound (kicks, whistle, crowd/goal jingle, post ping)
  with mute toggle — no audio files needed
- Responsive canvas scaling; keyboard, mouse-drag and touch controls

## Tech

- Vanilla HTML/CSS/JavaScript, Canvas 2D rendering, `requestAnimationFrame`
  game loop with delta-time physics
- Runs from `file://` with no build step and no dependencies
  (Node.js 22.18+ is not required to play; any modern browser works)

## Submission notes (make.fun bounty)

- Entry: "Make the best soccer game" — submit this repo at a single commit
  together with the AI session transcript that built it, per make.fun rules.
- The game code and artwork are original and generated for this bounty.
