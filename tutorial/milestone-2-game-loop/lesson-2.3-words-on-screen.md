# Lesson 2.3 — Words on screen — fonts and text rendering

> **Milestone 2 · Lesson 3 of 5**

## 🎯 Goal
Put text on the screen — and start `src/ui.py`, the module that will grow into this game's
entire UI toolkit, with its first tool: `draw_text()`.

## 🧠 New idea: text is not free — render it, then blit it

In Godot you dropped in a Label node and typed. Without an engine, **text is something you
build**: every character has to become pixels, and *you* arrange that. Three steps, always:

1. **Get a font** — `pygame.font.SysFont("georgia", 28)` asks the operating system for one of
   its installed fonts at a pixel size. (`SysFont(None, 28)` takes Pygame's built-in default —
   always safe.)
2. **Render** — `font.render("Roll for initiative!", True, (230, 220, 200))` draws the string
   into a brand-new **Surface**. (The `True` turns on anti-aliasing — smooth edges. Always yes.)
   Text isn't special: once rendered, it's just another rectangle of pixels, same species as
   last lesson's screen.
3. **Blit** — here's `blit`, formally: **`destination.blit(source, (x, y))`** copies one Surface
   onto another with `source`'s top-left corner landing at `(x, y)`. It's *the* fundamental
   drawing move — text now, hand-drawn tokens and tiles in M3/M4, all blits.

One trap, worth teaching before you ever fall into it: **creating a Font object is slow**
(the OS hunts down the font file); **rendering with one is fast**. So `SysFont` inside the game
loop — remaking the font 60 times a second — is the classic Pygame performance sin. The cure is
a **cache**: a module-level dict mapping size → Font, so each size is created once, ever, and
reused forever after. You know dicts well from tablet-tool; this is dicts as a *speed* tool.

## 👀 See it

The three steps, once, in the draw beat — try it directly in `main.py` before building the real
thing:

```python
font = pygame.font.SysFont(None, 32)          # (the sin! in-loop — we'll fix it in ui.py)
text_surface = font.render("Hello, dungeon", True, (230, 220, 200))
screen.blit(text_surface, (20, 20))
```

Words. On your map. Now delete those lines — you're about to build the proper version.

## ⌨️ Your turn

1. Create `src/ui.py`. At the top, a module-level cache: an empty dict named `_fonts`.
2. Write `draw_text(surface, text, pos, size=24, color=(230, 220, 200))`:
   - If `size` isn't in `_fonts` yet, create the Font (your call: `None` or a named font like
     `"georgia"` for parchment flavor) and store it.
   - Render with the cached font, blit onto `surface` at `pos`.
3. In `src/main.py`: `from src import ui`, then in the draw beat:
   - A **title** on the map — the game's name, biggish, near the top.
   - The **FPS, live, in a corner** — the 2.1 terminal print, promoted to the screen. Something
     like `f"{clock.get_fps():.0f} fps"`, small, tucked at an edge. (This little readout is a
     developer's best friend — it stays with us for the whole project.)
4. Run it. Words on the map, FPS ticking in the corner. `--smoke` still clean.

**Hints**
- `pygame.font` needs Pygame initialized before any `SysFont` call — your `pygame.init()` in
  `main.py` already covers that (it initializes the font system too).
- Text hiding *behind* the map? Draw order is paint order: map first, text after.
- The FPS text changes every frame — and that's fine. Render-per-frame is cheap; it was only
  font *creation* per frame that hurt. Cache the fonts, render freely.
- The leading underscore in `_fonts` is a Python convention: "internal to this module — outsiders,
  use `draw_text` instead."

## ✅ Done when

The title and a live FPS readout draw over the placeholder map, FPS still ~60, and `ui.py`
creates each font size exactly once.

Tell Claude **"done with 2.3"**.

---
**Next:** Lesson 2.4 — The mouse — clicks, hover, and a Button of your own making.
