# Lesson 2.4 — The mouse — clicks, hover, and a Button of your own making

> **Milestone 2 · Lesson 4 of 5**

## 🎯 Goal
Read the mouse — and use it to build a `Button` in `src/ui.py`: your **first hand-written Python
class**, and the biggest new muscle of this milestone.

## 🧠 New ideas: mouse events, and writing a class of your own

**First, the mouse.** It arrives through the same `pygame.event.get()` stream as `QUIT`:

- A click is an event with `event.type == pygame.MOUSEBUTTONDOWN`; `event.pos` says where
  (an `(x, y)` — top-left origin, y down, as always) and `event.button` says which button
  (`1` = left).
- **`rect.collidepoint(pos)`** answers "is this point inside this Rect?" — a click plus a
  collidepoint is *the* entire secret of clickable things.
- Hover doesn't need an event: **`pygame.mouse.get_pos()`** tells you where the pointer is
  right now, any time you ask — perfect for the draw beat.

**Second — the big one — the `class`.** You've *used* objects for two projects: `event.type`,
`pad.read_loop()` in tablet-tool, every node in Godot. Time to see the other side and **make**
one. A class is a blueprint: it bundles some data with the functions that work on that data.

```python
class Button:
    def __init__(self, rect, label):
        self.rect = rect
        self.label = label
```

Reading that:

- `class Button:` — "here's a blueprint called Button."
- `__init__` runs automatically each time you build one — `Button(some_rect, "Roll")` — and its
  job is to store the ingredients on the new object.
- **`self` is "this particular button."** Build three buttons and each carries its own `rect`
  and `label`; inside the class, `self` is how the code says *mine*. Python fills `self` in for
  you on every call — you write it in the `def`, never pass it yourself. (It's GDScript's
  implicit `self`, made visible.)
- Functions defined inside the class are **methods** — called *on* an object, dot syntax:
  `my_button.draw(screen)`.

Here's the demystifying part, and it's the whole point of this project: every engine's Button —
Godot's, Unity's, your browser's — **is this exact thing with more paint**: a rectangle that
draws itself and answers "was that click mine?". You're about to write the real species.

## 👀 See it

Before building, just watch the raw material. Temporarily, in `main.py`'s event beat:

```python
if event.type == pygame.MOUSEBUTTONDOWN:
    print("click at", event.pos, "button", event.button)
```

Run, click around the map, watch coordinates stream out — tablet-tool's event loop déjà vu, but
now the events are yours to catch. Delete it when the novelty wears off.

## ⌨️ Your turn

1. In `src/ui.py`, write `class Button:` with three methods:
   - `__init__(self, rect, label)` — store both. (Accepting a `pygame.Rect` means callers can
     use all its anchors to place buttons.)
   - `draw(self, surface)` — fill `self.rect` in a base color, **but** if
     `pygame.mouse.get_pos()` is inside the rect, use a brighter hover color. Then the label,
     via your own `draw_text`, roughly centered.
   - `handle_event(self, event) -> bool` — return `True` only when this event is a left-button
     `MOUSEBUTTONDOWN` inside `self.rect`. Everything else: `False`.
2. Test-drive it in `main.py`: build one Button *before* the loop (a Rect somewhere comfy, label
   your choice), call `handle_event` on every event in the event beat (print something victorious
   when it returns `True`), and `draw` it in the draw beat.
3. Run it. Hover — it brightens. Click — the terminal cheers. Click *just outside* — silence.

**Hints**
- Build the Button **once, before the loop** — constructing it every frame works but fights the
  whole point of objects (it would forget everything each frame, and later buttons will *have*
  state worth keeping).
- `TypeError: draw() takes 1 positional argument but 2 were given` — you forgot `self` in the
  `def`. The classic first-class stumble; everyone gets it exactly once.
- Centering the label: `self.rect.center` gives the middle, but `draw_text` places the text's
  *top-left* there. Nudging by hand is fine for now — pixel-perfect centering can wait.
- Hover color: keep the two colors related (same hue, brighter) so it reads as *light falling on
  the same button*, not a different button.

## ✅ Done when

The button brightens under the mouse, a left-click inside it prints your victory line (and
clicks outside it don't), and `--smoke` still exits clean.

Tell Claude **"done with 2.4"**.

---
**Next:** Lesson 2.5 — The dice tray — your first real UI: a button, a d20, a result.
