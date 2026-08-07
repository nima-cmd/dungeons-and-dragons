# Lesson 2.2 — Drawing — surfaces, rects, blit, and the coordinate system

> **Milestone 2 · Lesson 2 of 5**

## 🎯 Goal
Learn how Pygame thinks about drawing — Surfaces, Rects, and a coordinate system that's upside
down from math class — and use it to paint a placeholder battle map: a proper 64-pixel grid,
the board every later milestone plays on.

## 🧠 New idea: the Surface, and where things go

**Everything drawable in Pygame is a `Surface`** — a rectangle of pixels living in memory. An
image you load: a Surface. Text you render (next lesson): a Surface. And the `screen` you've
been filling? Also just a Surface — the one special Surface that's *visible*. Learn to draw on
one, you can draw on all of them. (Copying one Surface onto another is called **blitting** —
you'll do it formally in 2.3.)

Where on a Surface? Screen coordinates:

- The **origin `(0, 0)` is the top-left corner.**
- x grows right — fine. **y grows DOWN** — this trips *everyone*, because math class taught you
  y grows up. On screens, "y = 700" is near the *bottom* of our 720-tall window. It's a leftover
  from how old monitors scanned lines top to bottom, and every 2D system inherited it (Godot's
  2D coordinates work the same way — you just never had to think about it).

Two tools for putting rectangles at coordinates:

- **`pygame.Rect(x, y, width, height)`** — a rectangle *as data*: position + size in one object.
  It comes with handy anchors you can read *and assign*: `r.center`, `r.topleft`, `r.right`,
  `r.centerx`... so "center this 100-wide box on x=640" is one assignment, no arithmetic. Rects
  are everywhere in Pygame — buttons, tiles, tokens, hitboxes.
- **`pygame.draw.rect(surface, color, rect)`** — fill that rectangle with a color on a surface.
  Add a fourth argument, a line width like `1`, and it draws just the **outline** instead.

## 👀 See it

One filled rectangle, dropped into `main.py`'s draw beat (between `fill` and `flip`):

```python
pygame.draw.rect(screen, (90, 70, 55), pygame.Rect(0, 0, 64, 64))
```

Run it. One 64×64 square, top-left corner — one map square, exactly the size our spec promises
(64 px = one square). Now change the Rect's `y` to `656` and watch the square appear near the
*bottom*. That's y-grows-down, seen with your own eyes.

## ⌨️ Your turn

Paint the whole board: a grid of 64×64 squares in two alternating dungeon-floor colors, each
with a thin outline so the grid reads like a real battle map.

1. In `src/main.py`, write a function `draw_placeholder_map(screen)` and call it from the draw
   beat (after `fill`, before `flip`).
2. Inside, two nested `for` loops over columns and rows. Our 1280×720 window fits **20 columns
   and 11 rows** of 64-px squares (with a thin strip left over at the bottom — fine for now).
3. Each square's pixel position is its column and row times 64 — build a `Rect` from that.
4. Alternate the two fill colors checkerboard-style. *Hint:* is `col + row` even or odd? `% 2`
   is your friend.
5. After filling each square, draw the same Rect again with line-width `1` in a third color —
   that's the grid line.
6. **Your call 🎨:** all three colors are yours to choose. Aim for *dungeon floor*: two shades
   close enough to read as one floor (subtle, not a chessboard), and a grid line darker than
   both. This is a taste decision — tune the numbers until it looks like somewhere Frieren's
   party would actually walk.
7. Run it — and run `python3 -m src.main --smoke` too, now and after every lesson: it should
   still exit clean.

**Hints**
- Nothing visible? Check the call order — if `fill` runs *after* your map function, it wipes
  your work before `flip` shows it. (Whiteboard rules from 2.1.)
- Squares in a single column instead of a grid? One of your loops is using the wrong variable
  for the Rect's x or y — classic nested-loop slip.
- Redrawing 220 rectangles every frame feels extravagant. It's not — this is immediate-mode
  rendering doing its normal thing. Watch the FPS print: still 60.

This grid is a **placeholder on purpose** — Milestone 4 replaces it with real hand-drawn tiles
loaded from your map files. But the geometry you just wrote (grid position × 64 = pixels) is
the real thing, and it never goes away.

## ✅ Done when

The window shows a clean 20×11 grid of 64-px squares in your two floor colors with visible grid
lines, FPS still holds ~60, and `--smoke` still exits clean.

Tell Claude **"done with 2.2"**.

---
**Next:** Lesson 2.3 — Words on screen — fonts and text rendering.
