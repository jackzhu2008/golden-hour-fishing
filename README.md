# 🎣 Golden Hour Fishing

[![make.fun](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/jackzhu2008/golden-hour-fishing/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/jackzhu2008/golden-hour-fishing/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

A complete, original browser fishing game built for the make.fun bounty
"Make the best fishing game". It plays offline in a desktop (or mobile)
browser from static files — no network requests, no dependencies.

## How to play

Open `game/index.html` in Chrome (or any modern browser).

You have **90 seconds** on a golden-hour lake. The sun sets as time runs out.

1. **Cast** — hold `SPACE` (or press-and-hold mouse/touch) to charge power,
   release to cast. Farther casts reach deeper water and rarer fish.
2. **Hook** — watch the bobber. When it plunges and **❗** appears, tap fast
   (you have under a second) to set the hook. Tapping too early scares the fish.
3. **Reel** — hold to reel in, release to ease off. Keep the line-tension
   marker in the green zone: max tension snaps the line, and letting the fish
   run too far lets it shake the hook.

## Fish & scoring

| Fish | Points | Market value | Notes |
|---|---|---|---|
| 🐟 Minnow | 10 | 3 🪙 | everywhere, gentle |
| 🐠 Bluegill | 25 | 8 🪙 | mid-depth |
| 🐡 Puffer | 60 | 20 🪙 | deeper, stubborn |
| 🦈 Pike | 120 | 45 🪙 | deep, strong surges |
| 👑 Golden Koi | 300 | 150 🪙 | deepest casts only, hardest fight |

Every catch is weighed, added to the **catch log**, and sold at market value.
At sunset you get a full day report and a personal-best score (saved locally).

## Features

- Timing/power cast, bite-reaction hook, tension-management reel fight
- 5 species with rarity tied to cast depth, each with its own strength
- Animated lake: day-to-sunset cycle, sun glitter, clouds, birds, hills,
  seaweed, bubbles, ripples, ambient fish that gather around your bobber
- Procedural WebAudio sound (cast, splash, bite, reel, snap, catch jingle) — `M` to mute
- Keyboard, mouse and touch controls; responsive HUD

## Project layout

- `game/index.html` — the whole game (single file, HTML5 canvas + WebAudio)
- `main.ts` — Node 22 entry point; copies `game/` to `out/` for packaging
- `vendor/makefun-game.ts` — to be copied unchanged from the official make.fun kit
- `screenshots/` — real renders of the game
- `LICENSE` — MIT

## Run

```bash
node main.ts        # Node 22.18+; writes out/index.html
# or simply open game/index.html in a browser
```
