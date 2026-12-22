# The Lantern Tower Escape · 燃灯塔密室

[![make.fun](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/baixinlei567-lgtm/lantern-tower-escape/rank.svg)
![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/baixinlei567-lgtm/lantern-tower-escape/reward.svg)

参赛单：https://make.fun/bounty/best-escape-room-game-20261221-1600

A complete one-room point-and-click escape game, set in the keeper's
study of the Lantern Tower (Randeng Fo Shelita) in Tongzhou, Beijing,
overlooking the Grand Canal. Locked in at midnight, explore the room,
chain six puzzles across **three locks**, and escape before dawn.

午夜被锁在燃灯塔守夜人的书房里：探索一间房，解开三把锁，在天亮前逃出去。

![The study](screenshots/2-play.jpg)

## The three locks

1. **The desk drawer** — a small key hides behind the sunset painting
   (the clue in plain sight). Inside: the keeper's memo naming the
   tower-bell hour, and a screwdriver.
2. **The safe keypad** — set the study clock to the bell hour and
   strike it; a hidden compartment holds a battery. Power the old
   radio and it broadcasts the safe's four-digit code.
3. **The oak door** — the brass key inside the safe opens it onto
   dawn over the canal.

Along the way: a clue journal (J), contextual hints (H), an inventory
bar, a lock tracker, timer and score, a sleeping tower cat, and a
window view of the tower's 2,248 bronze bells.

## How to play

- Click objects to explore them up close; hover shows labels.
- Select an item in the inventory bar, then click where to use it.
- Clock: H/M buttons or arrow keys, then **Strike**.
- Safe: on-screen keypad or number keys.
- `H` hint · `J` clue journal · `M` mute · `Esc` back · `Enter` start.
- Mouse, keyboard and touch are all supported.

## Run it

Static files, no build step, no network:

```sh
node serve.ts          # then open http://localhost:8080
# or open game/index.html directly in desktop Chrome
```

Entry point for the bounty harness (Node 22.18+):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `game/` and `screenshots/` into `out/` and writes
`out/dossier.json` via `vendor/makefun-game.ts` (copied unchanged
from the kit). Running it twice produces byte-identical output.

## Tech

- Single self-contained `game/index.html` — Canvas 2D, no assets.
  All art is drawn in code: moonlit tower, canal reflections, dust
  motes, lamp flicker, pendulum clock, combination dial, dawn ending.
- All sound is synthesized with WebAudio: clicks, pickups, unlocks,
  the tower bell, radio code tones, a cat purr, the win chime.
- Deterministic seeds: `?seed=N` changes the safe code, the bell
  hour and the bookshelf palette.
- Screenshot scenes for reproducible captures:
  `?shot=start|play|clock|radio|safe|end` (combine with `?seed=`).
  `shots.json` is the recipe for the four screenshots in
  `screenshots/` (1280×800 JPEGs of the game's own rendering).

## License

MIT — see [LICENSE](LICENSE).
