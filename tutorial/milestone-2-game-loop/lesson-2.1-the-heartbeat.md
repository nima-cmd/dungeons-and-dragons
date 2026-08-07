# Lesson 2.1 — The heartbeat — events, update, draw, and the clock

> **Milestone 2 · Lesson 1 of 5**

## 🎯 Goal
Turn the wait-for-close loop from lesson 0.5 into a real **game loop** — the beating heart every
game has — plus a `--smoke` flag so the game can test itself, the way our headless Godot runs did.

## 🧠 New idea: the game loop — three beats, sixty times a second, forever

In the Frieren project you wrote `_process(delta)` and things just... happened every frame. Godot
was running a loop for you, silently, and calling your function from inside it. **This milestone
is where you finally see under that floor** — because now *you* write the loop.

Every game ever made, from Pong to Baldur's Gate, spins the same three beats:

1. **Handle events** — did the player click, type, close the window?
2. **Update state** — move things, count things, change numbers.
3. **Draw everything** — paint the entire frame, then show it.

...and repeats, about **60 times per second** (that's what "60 FPS" means: frames per second).
One trip around the loop = one frame.

Three Pygame tools make it work:

- **`clock = pygame.time.Clock()`** (once, before the loop) and **`clock.tick(60)`** (once per
  trip) — the metronome. Without it the loop spins as fast as the CPU allows, thousands of times
  a second, pegging a core and spinning your fans for no benefit. `tick(60)` sleeps just enough
  to cap the pace — kind to the CPU, and *fair*: the game runs at the same speed on every machine.
- **`screen.fill((18, 14, 20))`** — wipe the whole screen to a color (that's our dark
  dungeon-night background; colors are `(red, green, blue)`, 0–255 each).
- **`pygame.display.flip()`** — reveal the frame you just painted.

The counterintuitive part, and the core of how this style of rendering works: **you redraw
EVERYTHING, every frame.** Nothing "stays" on screen. The screen is a whiteboard wiped clean 60
times a second, and each frame you redraw the whole scene from scratch. Sounds wasteful — it's
actually how nearly all games work, because "draw the current state, whatever it is" is far
simpler than tracking what changed. Godot does exactly this behind your back.

## 👀 See it

The loop from 0.5, grown up — as a shape, not a solution:

> before the loop: make the clock
> each trip: ① drain `pygame.event.get()` (quit on `QUIT`) → ② update your counters →
> ③ `fill`, then `flip` → and `clock.tick(60)` to hold the beat.

And the **smoke test**: `python3 -m src.main --smoke` should run about 60 frames — one second of
game — then quit by itself, cleanly. It's our version of the Frieren repo's headless Godot runs:
a way to prove "the game still starts and runs" without a human watching. Every later lesson
leans on it.

## ⌨️ Your turn

1. In `src/main.py`, before the `while` loop: create the `Clock`, and read the flag —
   `import sys`, then something like:
   ```python
   smoke = "--smoke" in sys.argv
   ```
2. Reshape the loop body into the three beats (comments like `# 1. events` help future-you):
   events you already have; for update, keep a `frame_count` that goes up by 1 each trip;
   for draw, `fill` then `flip`. End every trip with `clock.tick(60)`.
3. Prove the beat holds: once a second — that is, whenever `frame_count % 60 == 0` — print
   `clock.get_fps()`. You should see numbers settling right around 60.
4. Wire the smoke test: if `smoke` is true and `frame_count` passes 60, set `running = False`.
5. Run both ways:
   ```bash
   python3 -m src.main            # window, steady ~60.0 prints, close with ✕
   python3 -m src.main --smoke    # runs ~1 second, exits on its own, no traceback
   ```

**Hints**
- Order *within* a frame matters at the end: `fill` → (later: draw things) → `flip`. Anything
  drawn after `flip` lands on the next frame's whiteboard.
- `clock.get_fps()` reports `0.0` for the first few frames — it needs history to average. Ignore
  the opening zeros.
- Fans spin up / a CPU core pegged at 100%? You forgot `clock.tick(60)` — the exact disease it cures.
- The very first `frame_count % 60 == 0` fires on frame 0. Harmless, but if it bugs you, that's
  a one-condition fix — your call.

## ✅ Done when

The window holds steady near 60 FPS (the once-a-second print says so), and
`python3 -m src.main --smoke` exits by itself after about a second with no traceback.

Tell Claude **"done with 2.1"**.

---
**Next:** Lesson 2.2 — Drawing — surfaces, rects, blit, and the coordinate system.
