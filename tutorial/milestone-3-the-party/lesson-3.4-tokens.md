# Lesson 3.4 — Tokens: hand-drawn top-down art, loaded and blitted

> **Milestone 3 · Lesson 4 of 4**

## 🎯 Goal
Draw the party's four map tokens — your own art, on your own tablet — and teach the game to
load images the right way: converted once, cached forever, blitted every frame.

## 🧠 New idea: `convert_alpha()` and the image cache — load once, blit forever

`pygame.image.load(path)` reads a PNG from disk into a Surface. Two things about it:

- **`.convert_alpha()`** — a freshly loaded image is stored in the PNG's own pixel format;
  every blit then converts it to the screen's format *on the fly, every frame*. Calling
  `.convert_alpha()` once converts it up front — keeping the transparent background — so blits
  become fast copies. Rule of thumb: every `image.load` gets a `.convert_alpha()` immediately.
- **Disk is slow; do it once.** Loading in a draw function means a file read 60 times a second
  (3.3's portrait hint, now solved properly). The fix is the exact pattern from your 2.3 font
  cache — a module-level dict in front of an expensive call. The pattern has a name worth
  keeping: **cache expensive loads**. First request pays the cost and stores the result; every
  later request is a dict lookup.

So `src/ui.py` grows `load_image(path)`, sibling of the font cache: check the dict, load +
convert on a miss, return the Surface.

**And the art itself** — this is the milestone's drawing lesson. A **token** is the top-down
board piece (the `portrait` is the face; different job, later art). Craft notes for tokens
that *read* on a dungeon floor:

- **Circular miniature style** — a round base, like a piece on a real battle map.
- **Bold silhouette** — Stark's axe, Frieren's long hair, Fern's staff: one shape each,
  readable at a glance. Detail that vanishes at 64 px isn't detail, it's noise.
- **A strong rim** — a thick light outline around the circle so tokens pop on dark floors.
- **Work big, export small** — draw at ~512×512, export at **64×64**, transparent PNG.
- **Your style, their likeness.** Drawing the characters you love in your *own* hand is
  exactly right — never traced or copied, and no copyrighted image file ever enters the repo
  (DESIGN.md's standing rule).

## 👀 See it

Look at any battle-map token image search *conceptually*: what you recognize from across the
table is silhouette + palette, never faces. Squint-test your sketch at thumbnail size — if you
can't tell Stark from Sein while squinting, bolden the shapes before polishing anything.

## ⌨️ Your turn

1. Draw the four tokens (tablet time!) and export to the paths the JSON already promises:
   `assets/tokens/stark.png`, `frieren.png`, `fern.png`, `sein.png` — 64×64, transparent.
   **Your call:** give each hero a signature palette (Stark red, Frieren white-and-silver…) —
   a color per hero can later tint HP bars and turn markers, so choose ones you'd keep.
2. In `src/ui.py`, add the cache: a module-level dict (name it like your font cache, e.g.
   `_images`), and `load_image(path)` that fills it on a miss — with `.convert_alpha()` — and
   returns from it on a hit.
3. Give `src/ui.py` a lineup preview: a `run()` (own small loop, like 3.3's) that fills the
   screen with a placeholder floor color, then blits all four tokens in a row — get the paths
   from `load_party()`, the Surfaces from `load_image(hero.token)` — plus a dunder-main.
4. Run it:
   ```bash
   python3 -m src.ui
   ```
5. Optional polish: swap 3.3's portrait loading to `load_image` too — one cache for every
   image in the game from here on.

**Hints**
- `convert_alpha()` needs the display to exist — call `load_image` after `set_mode`, not at
  import time. (That's part of why lazy cache-on-first-request beats loading at the top of
  the file.)
- A white box around a token means the export wasn't transparent — re-export as PNG with the
  background layer hidden.
- Space the lineup with arithmetic, 3.3-style: `x = start + i * spacing`. Try spacing 80 —
  64 px tokens with breathing room.
- Add a temporary print inside the cache-miss branch: four loads on the first frame, silence
  after. That silence is the cache working. Delete the print when you've seen it.

## ✅ Done when

`python3 -m src.ui` shows all four of *your* heroes standing on a floor — round, rimmed,
recognizable at a squint, transparent corners — and the load-print fires exactly four times.
The party is real: sheets on disk, faces reserved, boots on the board.

Tell Claude **"done with 3.4"**.

---
**Next:** Lesson 4.1 — The map as text: `#` walls, `.` floors, loaded to a grid, drawn as tiles.
