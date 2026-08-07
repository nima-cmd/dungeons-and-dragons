# Lesson 4.3 — Grid movement & the camera: the party walks, the view follows

> **Milestone 4 · Lesson 3 of 5**

## 🎯 Goal
Put a party token on the map at `@` and walk it around the dungeon — one square per
keypress, walls refusing politely — while the view scrolls to keep the party centered.

## 🧠 New ideas: cells as the source of truth, and the camera you write yourself

Two ideas today, but they're one story: *where the party is* and *where you're looking*.

**Movement: the cell is the truth, pixels are derived.** The party's position is a
`(col, row)` tuple — a cell, not a pixel. When they move, `col` or `row` changes by exactly
1; the pixel position is *computed* at draw time (`px = col * TILE`). Godot's TileMap did
this map-vs-world split for you silently; today you hand-roll it, and it's one multiply.
Keeping the cell as the single source of truth means walkability checks, fog (4.4), and
combat range (M6) all talk in the same clean coordinates — pixels stay a drawing detail.

For input we want *one step per press*, not gliding — this is a battle map, and movement in
D&D is counted in squares. So: `KEYDOWN` events (fires once per press), not
`pygame.key.get_pressed()` (true every frame while held — that's for action games). The move
itself is a two-step ritual you'll reuse forever: compute the **target cell**, then ask
`dungeon.walkable(target)` — move only on yes. The wall check is one `if` because 4.1
already did the work.

**The camera: the whole trick is one line.** Your 40×24 dungeon is 2560×1536 pixels; the
window shows 1280×720. A "camera" sounds like machinery, but it's just an offset subtracted
from *everything you draw*:

```python
camera = party_pixel_pos - screen_center
```

That's it. If the party stands at pixel (1600, 900) and the screen's center is (640, 360),
then camera = (960, 540) — draw every tile and token 960 left and 540 up, and the party
lands dead center. The world doesn't move; the drawing slides. Every scrolling game you've
ever played is this subtraction.

## 👀 See it

One cell of the dungeon, through the camera:

```
cell (25, 14)  →  world pixel (25*64, 14*64) = (1600, 896)
camera (960, 540)
                → screen pixel (1600-960, 896-540) = (640, 356)   ← on screen, centered-ish
cell (2, 2)    →  world (128, 128) → screen (-832, -412)          ← off screen, skip it!
```

That last line is a free performance lesson: cells left of / above / beyond the window land
at silly screen coordinates. Instead of blitting all 960 cells every frame, compute which
columns and rows are visible (`camera_x // TILE` to `(camera_x + 1280) // TILE`, plus one
for the partial tile at the edge) and loop over only those — ~200 blits instead of 960, and
the code *says* what it means.

## ⌨️ Your turn

1. In `run()`, spawn the party at `dungeon.start` (the `@` from 4.1) — position stored as a
   `(col, row)` tuple. For the token, borrow one hero's 3.4 token art for now (the "whole
   party as one token" is how real tables often move through corridors anyway — a marching
   order in one mini).
2. Handle `KEYDOWN` for arrows *and* WASD: map each key to a `(dcol, drow)` step, build the
   target cell, gate it through `dungeon.walkable`, and only then replace the position tuple.
3. Compute the camera each frame from the party's pixel position (their cell's *center*:
   `col * TILE + TILE // 2`) minus the screen center.
4. Change `Dungeon.draw` to `draw(self, surface, camera)`: subtract the camera from every
   blit position, and loop only over the visible rows/cols.
5. Draw the party token with the same subtraction. Walk the whole dungeon.
6. **Your call — the map edge.** Uncammed, walking near the border shows the void beyond
   the map (black nothing sliding into view). Either *clamp* the camera —
   `max(0, min(camera_x, map_pixel_width - 1280))` — so the view never leaves the map, or
   keep the raw center-lock and let the void show. Try it unclamped first and *look*, then
   rule. (Games ship both: zoomed-in tactics games often clamp; some roguelikes don't.)

**Hints**
- A dict is the tidy key map: `{pygame.K_UP: (0, -1), pygame.K_w: (0, -1), ...}` — then the
  handler is three lines with no `elif` ladder. Remember row 0 is the *top*: up is `-1` row.
- Tuples are immutable (4.1's lesson echoes): you don't edit the position, you build a new
  one — `party = (party[0] + dcol, party[1] + drow)` after the walkable check passes.
- Diagonal? No — one key, one axis, one square. (Real 5e allows diagonals; our 5e-lite
  doesn't, and M6's movement rules will match. A rule card will own that difference.)
- Visible-range edges: clamp your loop ranges to `0..width`/`0..height` too, or the grid
  lookup throws `IndexError` at the map border — and remember Python's negative indexing
  means `grid[-1]` *silently wraps around* instead of crashing. The sneakiest bug in this
  lesson.
- If movement feels reversed, you've swapped `(col, row)` somewhere — the 4.1 hint come home
  to roost. Print the tuple on each step and watch it.

## ✅ Done when

You can walk the party from the entrance to the boss door with arrows or WASD: one square
per press, walls and closed doors refuse, and the view scrolls with you across the whole
40×24 dungeon (behaving at the map edges however you ruled).

Tell Claude **"done with 4.3"**.

---
**Next:** Lesson 4.4 — Fog of war: rooms reveal themselves when entered.
