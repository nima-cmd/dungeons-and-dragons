# Lesson 2.5 — The dice tray — your first real UI: a button, a d20, a result

> **Milestone 2 · Lesson 5 of 5**

## 🎯 Goal
Bring the whole milestone together in `src/dice_tray.py`: a "Roll d20" button you click, a big
result on screen, real rolls from your own dice bag. The first moment this project *feels like
a game*.

## 🧠 New idea: the standalone-`run()` pattern — every visual module runs solo

Everything else today you already own: the loop (2.1), drawing (2.2), `draw_text` (2.3),
`Button` (2.4), and `src/dice.py` from Milestone 1. The one new idea is **how a visual module
should be shaped**:

Give it a **`run()` function that owns its own small game loop** — its own three beats, start
to finish — plus the dunder-main block you learned in 1.1:

```python
def run():
    ...  # a complete little game loop lives here

if __name__ == "__main__":
    run()
```

Now `python3 -m src.dice_tray` runs the dice tray *by itself* — no menus, no rest of the game.
This is our version of pressing "run current scene" on a single Godot scene: you build and test
each visual piece in isolation. It's the house pattern for every visual module from here on
(the character sheet, the battle map...). Later, lesson 7.4 mounts them all behind the main
menu — until then, each piece is its own tiny app.

One design note: `run()` should create its *own* window (`set_mode`, caption) if you run it
directly. Yes, `main.py` also makes one — that's fine; only one of them runs at a time, and 7.4
untangles it properly. Isolation first, integration later.

## 👀 See it

The dice tray, as a sketch — every piece already in your hands:

> before its loop: a window, a `Clock`, a `Button("Roll d20")`, and a `result` variable
> (start it at `None` — nothing rolled yet)
> events: `QUIT` ends `run()`; the button's `handle_event` returning `True` means **roll** —
> put `dice.roll(20)` into `result`
> draw: background, the button, and — if `result` isn't `None` — the number, BIG

Notice what the loop's three beats bought you: the click *changes state* (`result`), and the
draw beat *shows current state, whatever it is*. That separation is the whiteboard idea from
2.1 paying rent.

## ⌨️ Your turn

1. Create `src/dice_tray.py`. Imports: `pygame`, plus your own modules —
   ```python
   from src import dice, ui
   ```
   (Your dice bag and your UI kit, meeting for the first time.)
2. Write `run()` per the sketch: setup, then the three-beat loop, then `pygame.quit()` after.
   A comfortable layout: button lower-center, result large and centered above it.
3. Add the dunder-main block and run it:
   ```bash
   python3 -m src.dice_tray
   ```
4. Click. Roll. Click again. Confirm the numbers stay within 1–20 and change between clicks —
   your Milestone 1 self-tests promised this; now you *see* it.
5. **Your call 🎉 — the nat-20 celebration.** In D&D, rolling a natural 20 — the d20 showing 20
   itself, before any modifiers — is the best moment at the table; real groups cheer. Your tray
   should too. Gold text? Bigger text? Both? A "CRITICAL!" label? When `result == 20`, do
   *something* special — the style is entirely yours. (Nat 20s crit in combat — rule card coming
   in M6. And if you like, give nat 1 a sad little something too.)

**Hints**
- `result = None` then `if result is not None:` in the draw beat — the standard "nothing yet"
  pattern, and why the tray starts blank instead of showing a fake 0.
- Roll happens in the *event* beat (state changes), number appears in the *draw* beat (state
  shown). If you're tempted to draw inside the `if` that handles the click — resist; the
  whiteboard wipes it next frame anyway.
- Bigger text is just `draw_text(..., size=96)` — your cache happily makes a second font.
- Optional flourish, in the smoke-test spirit: teach the tray a `--smoke` of its own — auto-roll
  once, `print` the result, quit after ~60 frames. Not required; deeply in character.

## ✅ Done when

`python3 -m src.dice_tray` opens the tray, every click rolls a fresh d20 drawn large, and a
natural 20 visibly celebrates. Milestone 2 complete — the heartbeat, the whiteboard, the words,
the mouse, and now a working dice tray: you've hand-built what an engine would have hidden.

Tell Claude **"done with 2.5"**.

---
**Next:** Lesson 3.1 — A hero as data — dataclasses and hero JSON files.
