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
3. **Iron safe — key + 4-digit code.** The safe needs the silver key *and* a
   year. The portrait's plaque reads **EST. 1847**. Code **1847** → golden key.
4. **Exit door — two locks.** Brass key opens the deadbolt, golden key opens
   the main lock → **YOU ESCAPED!**

Also in the room: an inventory bar (click an item to hold it), a notes log,
a timer, a move counter, a 5-step hint button, restart, keyboard support
(digits + Enter in keypads, Esc closes panels), and tiny WebAudio beeps
(no audio files).

## Files

- `main.ts` — kit starter (Node 22): copies `game/` + `screenshots/` to the
  output dir and builds `dossier.json` via `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — copied from the official kit, unchanged.
- `game/index.html` — the whole game (single file, ~27 KB).
- `screenshots/` — 4 real renders of the game's own code (see below).
- `serve.ts` — kit's local static server.
- `LICENSE` — MIT (kit starter licence).

## Screenshots

Taken with headless Chromium (Playwright) at 1280×800, each under the
256 KiB cap, staged through the game's own `?shot=` states (real game
logic, not mockups):

| file | scene |
|---|---|
| `1-start.jpg` (68 KB) | fresh room: clock, portrait, bookshelf, desk, safe, door |
| `2-drawer.jpg` (57 KB) | drawer keypad open, code 417 entered, brass key + note in inventory |
| `3-dial.jpg` (57 KB) | bookshelf dial set to LAMP |
| `4-escape.jpg` (40 KB) | win screen — YOU ESCAPED!, all four items in inventory |

`?shot=start|drawer|dial|end` is implemented in the game itself
(`game/index.html`, bottom of the script) and drives the real unlock
functions, so every shot is a genuine render of the shipped code.

## Test

See `TEST-REPORT.md`. A full playthrough was driven by real mouse clicks
in headless Chromium: clock → note → drawer 417 → dial LAMP → safe 1847 →
door, ending on the win screen, with **zero console errors**. The test
script is `../shot-test.py` (outside the repo; it also takes the shots).

## Still to do (parent / submitter)

- Create the public GitHub repo (after the competition opened), push this
  directory, MIT licence.
- `node cli/makefun.mjs` from the kit to bundle transcripts and submit —
  **no account, login, wallet or submission was done from this side.**
