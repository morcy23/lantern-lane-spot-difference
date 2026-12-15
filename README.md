# Lantern Lane — Spot the Difference

[![make.fun bounty](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/morcy23/lantern-lane-spot-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/morcy23/lantern-lane-spot-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400)

An original spot-the-difference game built for the make.fun bounty
[Make the best spot the difference game](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400).

A little lantern town has quietly changed overnight. Two near-identical
pictures sit side by side; click a difference on either one and both are
ringed with a marker while the big counter ticks down how many are still
hidden.

## Play

Open `game/index.html` in a desktop browser. One static file, no network
requests, no build step. Mouse or keyboard (arrows + Enter move a mirrored
cursor, H hint, R restart, 1–3 switch scene). Hovering shows a mirrored
2× magnifier on both pictures at once, so a detail and its twin can be
compared without crossing the stage.

## What's inside

- Three hand-drawn canvas scenes — Dawn Market (7 differences),
  Lantern Lane at night (8), Harbour Festival (10) — each painted twice
  from one painter, the changed copy applying its list of small switches:
  a waning moon, a missing lantern, a vanished cat, a swapped lighthouse
- Found markers on both pictures, progress dots, a still-hidden counter,
  timer, streak scoring, wrong-click penalty, three lamp-keeper hints
- Synthesized chimes (Web Audio, mutable), win overlay with time and hint
  bonuses, score carried across scenes
- `#demo`, `#demo2`, `#demo3` URL states pre-find a few differences, the
  states the screenshots were captured from

## Build the entry output

```sh
node main.ts   # Node 22.18+
```

MIT licensed.
