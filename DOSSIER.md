# Dossier — The Clockmaker's Study (source outline for the judge)

**Bounty:** Make the best escape room game (`best-escape-room-game-20261221-1600`)
**Reward:** $100 USDC · 50 places paid (1st $20) · ends 2026-12-22 16:00 UTC
**Originality:** everything is original — own story, names, art (pure CSS/SVG
shapes + emoji glyphs), own puzzles, no copied game, no external assets.

## What the player sees (one room, one frame)

A single 1280×800 frame: moonlit window, portrait of the clockmaker
(plaque “EST. 1847”), a wall clock stopped at 4:17, a bookshelf, a desk with
a drawer and a sticky note, an iron safe, and the exit door. Top bar: timer,
move counter, hint, restart. Bottom: inventory bar + notes log.

## The three locks (all solvable, all clued in plain sight)

1. **Drawer keypad (3 digits) — code 417.** Clue: the stopped clock reads
   4:17; the desk note says the master “always left at the time on the
   clock.” Opens to a brass key + folded note.
2. **Bookshelf dial (4 letters, A–Z wheels) — word LAMP.** Clue: the folded
   note says “the books spell the light.” The four tall books on the top
   shelf are *Lanterns, Atlas, Maps, Piano* — first letters in order.
   Opens to a silver key.
3. **Iron safe (key + 4-digit code) — 1847.** Needs the silver key first
   (the game refuses the keypad without it), then the year from the
   portrait plaque. Opens to a golden key.

**The door** is a fourth, two-stage lock: brass key → deadbolt, golden key
→ main lock → win screen with time, moves and hints used.

## Source layout

- `game/index.html` — the entire game, single self-contained file
  (~27 KB, ~700 lines): inline CSS (the whole room is drawn with CSS, no
  image files) + one `<script>` with the state machine. No libraries, no
  network requests, no build step. Functions: `say` (log), `addItem` /
  `renderInv` (inventory), `openKeypad` / `kpPress` (keypads),
  `openDial` (letter wheels), `trySafe`, `tryDoor`, `winGame`, hints,
  timer, WebAudio beeps, keyboard support, and `?shot=` staging.
- `main.ts` — kit starter, unchanged: copies `game/` + `screenshots/` to
  the output dir and writes `dossier.json` with `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — copied from the official kit, unchanged.
- `serve.ts` — kit's local static server (dev convenience only).
- `screenshots/` — 4 JPEGs, real renders via `?shot=` (see README).

## Screenshots (cover order)

1. `1-start.jpg` — the room at the start, all clues visible.
2. `2-drawer.jpg` — keypad with 417 entered; brass key + note in inventory.
3. `3-dial.jpg` — dial set to LAMP.
4. `4-escape.jpg` — YOU ESCAPED! with all four inventory items.

## How it was verified

Headless Chromium (Playwright) clicked through the whole game like a
player — clock, note, drawer → 417, dial → LAMP, safe → 1847, door —
and reached the win screen with zero console errors. Full log in
`TEST-REPORT.md`. `MAKEFUN_OUTPUT_DIR=out node main.ts` builds
`dossier.json` cleanly (exit 0).
