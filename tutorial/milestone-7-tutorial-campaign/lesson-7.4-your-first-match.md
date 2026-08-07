# Lesson 7.4 — Your first match — main menu, then play it start to finish 🎉

> **Milestone 7 · Lesson 4 of 4**

## 🎯 Goal
Give the game a front door — a title screen with a real main menu — by teaching `src/main.py`
to switch between screens. Then the graduation: sit down and play your entire campaign, start
to finish, hands off the code.

## 🧠 New idea: the screen-switcher — one loop, many screens

Since Milestone 2, every visual module has carried its own standalone `run()` — its own little
loop — so you could try each piece solo, like running a single scene. That was a promise with
a due date, and the date is today: a finished game has **one** loop and many **screens**
(menu, adventure, someday the generator), and something has to decide which screen is alive.

The pattern is small and it's in every engine you'll ever meet:

- A **screen** is an object with three methods — `handle_event(event)`, `update(dt)`,
  `draw(screen)`. Sound familiar? That's the heartbeat from 2.1, split into an interface.
- `src/main.py` keeps `current_screen` and, each frame, just delegates:
  ```python
  current_screen.handle_event(event)   # in the event loop
  current_screen.update(dt)
  current_screen.draw(screen)
  ```
  The main loop no longer knows what a menu or a dungeon *is* — it runs whoever's in the chair.
- **Transitions**: a screen signals it's finished and names a successor — the simplest honest
  version is a `next_screen` attribute that's usually `None`; main checks it each frame and
  swaps when it's set. When the adventure ends (victory *or* defeat), it points back at the
  menu. No stack, no framework — one variable.

This is a **refactor** — new shape, same behavior — and it's deliberately gentle: your
adventure code already *has* event/update/draw logic; it's mostly moving under a class's roof.

## 👀 See it

Run any big game you've ever liked, in your head: title screen → click → play → game over →
title screen again. That loop-of-screens is invisible until you've built one. Also worth a
look: your `Button` class from 2.4 is about to have its best day — three of them on one
screen, only one of them enabled.

## ⌨️ Your turn

1. **`src/menu.py` — the title screen.** The game's face gets *your* art sensibility: title
   text (2.3's fonts — go bigger than you think), maybe a parchment tone, maybe a hand-drawn
   touch from your assets. Your call, and worth ten extra minutes. Three Buttons:
   - **Tutorial Campaign** — starts a fresh adventure;
   - **New Campaign** — disabled, tooltip *"coming in M8"*;
   - **DM Mode** — disabled, tooltip *"coming in M9"*.
2. **The refactor.** Reshape `menu.py` and `adventure.py` into screen classes with
   `handle_event` / `update` / `draw`. Do it with Claude at a walking pace — one screen at a
   time, running between steps. The standalone `run()`s can stay as thin wrappers (still handy
   for solo testing).
3. **`src/main.py` — the switcher.** `current_screen` starts as the menu; delegate the three
   calls; watch `next_screen` and swap. "Tutorial Campaign" hands over a **fresh** adventure
   screen — new object, new state, so a second playthrough doesn't inherit a dead party.
4. **Close the loop.** Victory (after 7.3's epilogue) and defeat (M6's party-down ending) both
   return to the menu cleanly. Check `--smoke` still passes now that main boots into a menu.
5. **🎓 The graduation.** Set the code aside. Launch the game from the menu and play your
   entire campaign in one sitting — Act I to epilogue — *as a player*. Claude spectates and
   cheers from the log. Something's buggy or unbalanced? **Note it, keep playing, fix it
   after** — a DM never stops the table mid-session, and tonight you're both chairs at once.
6. **The retrospective.** Afterward, open the Grimoire and walk it with Claude — out loud:
   the d20 core, initiative, the attack roll, advantage and disadvantage, AC vs DC. Can you
   explain each like you'd teach a friend? That's the real exam, and here's what it means:
   **you now know how to play D&D.** One game played when this project started; one full
   campaign — that you wrote — finished today.

**Hints**
- Disabled buttons: a flag on the Button (grayed color, click ignored) plus a tooltip on
  hover — 2.4's hover detection already knows when to show it.
- The classic refactor bug is leftover module-level state (a surface or log created at import
  time) — state belongs in `__init__` so a fresh screen really is fresh.
- If the adventure screen is a monster to convert in one go, wrap first (a class whose three
  methods call the existing functions), tidy later. Working ugly beats broken pretty.
- During the graduation run, keep a paper list. Post-game fixes in one batch — you'll find
  half of them are balance notes, not bugs, and that's a designer's list, not a programmer's.

## ✅ Done when

The game opens on your title screen; Tutorial Campaign launches a fresh run; victory and
defeat both land back at the menu; the two locked buttons name what's coming — and you have
played your first full match of D&D, start to finish, in a game you built and an adventure
you wrote. 🎉

Tell Claude **"done with 7.4"**.

---
**Next:** Lesson 8.1 — Rooms from nothing: procedural dungeon layout (in glorious ASCII). You've
run a written module; now build the DM who invents them.
