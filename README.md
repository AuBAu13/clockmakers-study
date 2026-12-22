[![make.fun · best-escape-room-game-20261221-1600](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/AuBAu13/clockmakers-study/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/AuBAu13/clockmakers-study/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
# The Clockmaker's Study — an original escape room

Entry for make.fun bounty **“Make the best escape room game”**
(`best-escape-room-game-20261221-1600`, $100 USDC, 50 places paid, ends 2026-12-22 16:00 UTC).

## Play it

Open `game/index.html` in a desktop browser. No build step, no network
request: one self-contained HTML file (inline CSS + JS, no libraries, no
external assets). Or serve it locally: `node serve.ts`, then
http://localhost:8080.

## The game

You wake up locked in a clockmaker's study. One room, one frame.

**The chain (all three locks + the door):**

1. **Desk drawer — 3-digit keypad.** The clue is hidden in plain sight: the
    wall clock stopped at **4:17**, and the note on the desk says the master
    “always left at the time on the clock.” Code **417** → brass key + folded
    note.
2. **Bookshelf — 4-letter dial.** The note says “the books spell the light.”
    The four tall books on the top shelf are *Lanterns, Atlas, Maps, Piano* —
    set the dial to **LAMP** → silver key.
3. **Iron safe — key + 4-digit code.** The safe
    needs the brass and silver keys together, then
    the code from the folded note: the master's
    birth year, **1841** → gold key.

**The door:** the gold key fits the door — **escape in
under 30 minutes** to get the best ending. A
red herring sits on the shelf, and a clock puzzle
waits for a curious player.

## Controls

- **Click** an object to zoom in / inspect it.
- **Click** an interactive control to use it.
- **Esc** or the back arrow to zoom out.
- **Reset** (top-right) to start over.
- **Sound** (top-right) to toggle sound effects.

## How the puzzles are discoverable

- Every clue is on-screen; nothing is hidden in the
source or outside the game.
- Nothing is brute-forceable by design: every lock
needs its clue, and each clue points to exactly one
lock.
- **The hidden clock puzzle** (easter egg): the
clock's hour hand is a button. Hold it down for 2
seconds and a hidden riddle appears.

## Tech

- A single `game/index.html` (~45KB) — no
build step, no dependencies, no backend,
no external assets.
- `serve.ts` (Deno/Bun) serves the game on
http://localhost:8080.
- Game state is in-memory only; reload the
page to start over.

## Structure

```
game/
├── index.html
└── serve.ts
```

## License

This project is not intended for commercial use.
