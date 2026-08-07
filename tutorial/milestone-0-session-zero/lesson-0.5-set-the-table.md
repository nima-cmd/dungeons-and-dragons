# Lesson 0.5 — Set the table: a virtualenv, Pygame, and your first window

> **Milestone 0 · Lesson 5 of 5**

## 🎯 Goal
Get Python ready for game-building — a project virtualenv with Pygame installed — and prove it
by opening an (empty, black, glorious) game window. The table is set; the campaign can begin.

## 🧠 New idea: the virtualenv — a clean toolbox per project

In tablet-tool you installed tools system-wide with `apt`. That works until two projects want
different tools or versions. A **virtual environment** ("venv") is a private toolbox inside one
project's folder: its own `pip install`s, touching nothing else on the machine.

There's also a Pop!_OS 24.04 reason: the system Python is **externally managed** — a bare
`pip install pygame` refuses to run, on purpose, to protect the OS's own Python packages. The
venv is the front door.

Two commands to know:

```bash
python3 -m venv .venv          # create the toolbox (once)
source .venv/bin/activate      # open it (each terminal session)
```

While activated, your prompt grows a `(.venv)` prefix, and `pip install` / `python3` use the
project's toolbox. `deactivate` closes it.

And the star of the show: **Pygame** — a drawing-and-input *library*, not an engine. It gives
us a window, image drawing, fonts, mouse/keyboard events, and a clock. Everything else — the
game loop, the DM, the dice, the map — we build. That's the point.

## 👀 See it

What "the smallest possible Pygame program" does, in words: initialize Pygame → open a window
with a title → wait in a loop until you close the window → quit cleanly. Perhaps ten lines —
and half of them are the loop that Milestone 2 will grow into the game's heartbeat.

## ⌨️ Your turn

1. In the repo root (`~/Projects/dungeons-and-dragons`), create and activate the venv, then:
   ```bash
   pip install pygame
   ```
2. Create a `.gitignore` with two lines: `.venv/` and `__pycache__/` (toolboxes and Python's
   cache files don't belong in git).
3. Create the folder skeleton: `src/`, `data/`, `assets/tokens/`, `assets/tiles/`,
   `assets/portraits/`.
4. Create `src/main.py` and type the smallest Pygame program:
   - `import pygame`, then `pygame.init()`
   - a window: `screen = pygame.display.set_mode((1280, 720))` and
     `pygame.display.set_caption("The Adventurer's Table")`
   - a loop that keeps the window alive: `running = True`, then `while running:` check
     `pygame.event.get()` for an event of type `pygame.QUIT` and set `running = False` when it
     arrives
   - after the loop: `pygame.quit()`
5. Run it — from the repo root, as a module (this form keeps imports clean as `src/` grows,
   and it's our standard from here on):
   ```bash
   python3 -m src.main
   ```
   A black 1280×720 window titled "The Adventurer's Table" appears. Close it with the ✕.

**Hints**
- `source .venv/bin/activate` is per-terminal — a fresh terminal needs it again. Forgot? The
  telltale is `ModuleNotFoundError: No module named 'pygame'`.
- `python3 -m src.main` needs an empty `src/__init__.py`? No — not for running as a module this
  way. If Python complains about `src` not being a package, you're probably not in the repo
  root. `pwd` first.
- Window opens and instantly closes? Then the `while` loop isn't looping — check indentation
  (your old friend from tablet-tool: indentation IS the structure).

## ✅ Done when

`python3 -m src.main` opens the titled window, it stays open until you close it, and the
program exits without a traceback. Session Zero complete — you know the game, and the table
is set.

Tell Claude **"done with 0.5"**.

---
**Next:** Lesson 1.1 — Roll a die: `src/dice.py` and the self-test block.
