# Lesson 5.1 — The DM's voice: a narration log with a typewriter effect

> **Milestone 5 · Lesson 1 of 5**

## 🎯 Goal
Give the game its voice: a new screen, `src/adventure.py`, with the Milestone 4 dungeon on top
and a narration panel below — where the DM's words type themselves out, letter by letter.

## 🧠 New idea: time-based animation — `pygame.time.get_ticks()`

First, where we are. Everything so far is a *stage*: dice that roll, heroes with sheets, a map
with fog and doors. This milestone builds the app's soul — lesson 0.1's loop of play
(**describe → attempt → roll → narrate**), as code. By 5.5, the computer runs the table. And
step one of that loop is *describe* — the DM needs a voice.

The feel we want (it's in DESIGN.md): a warm typewriter scrawl, like a DM speaking, not a
wall of text appearing. So: reveal the newest line a few characters at a time.

The tempting way is frame-based: show one more character every frame. Don't — that ties the
DM's speaking speed to the frame rate. On a fast machine the text races; during a laggy frame
it hiccups. Animation should be tied to **real time**, and Pygame hands you a clock:

```python
now = pygame.time.get_ticks()   # milliseconds since pygame.init()
```

Pick a speed in **characters per second** (a human unit — ~40 reads nicely). When a line
arrives, stamp the moment it started. Then *every* draw computes how much should be visible
right now:

```python
visible = int((now - line_start_ms) / 1000 * CPS)
```

Notice there's no counter to increment, nothing to update per frame: drawing stays stateless,
and time itself is the state. Recompute from the clock, slice the string, done.

All of this lives in a new `src/ui.py` citizen: **`NarrationLog`** — `say(text)` appends a
line (and stamps the clock), `draw(screen)` shows the last few lines with your `draw_text`,
and only the newest line animates.

## 👀 See it

The math, worked once: `CPS = 40`, and a line was said 500 ms ago. `visible = int(0.5 × 40)`
= **20** characters — so `line[:20]` gets drawn. Two frames later it's maybe `line[:21]`.
And once the line is finished? Python slicing is forgiving — `"hello"[:999]` is just
`"hello"` — so old, fully-revealed lines need no special case at all. The same slice
expression serves every line.

## ⌨️ Your turn

1. In `src/ui.py`, add `class NarrationLog`. It needs: a list of lines, the start-time stamp
   for the newest line, a speed (`cps=40` as a default parameter — lesson 1.3's trick), and
   whatever position/font info your `draw_text` wants.
2. `say(text)`: append the line, stamp `pygame.time.get_ticks()`.
3. `draw(screen)`: render the last 4-or-so lines, oldest at the top; slice the newest by the
   `visible` formula above.
4. Create `src/adventure.py` with its own `run()` loop — this is THE app screen, and it's a
   **light refactor**: the movement, camera, and fog *wiring* you wrote in the 4.x sandbox
   moves here, mostly as imports and calls into `src/dungeon.py`. The logic itself stays in
   `src/dungeon.py` — if you're copy-pasting more than calls and a handful of lines, pause
   and ask.
5. Reserve a strip along the bottom of the 1280×720 window for the narration panel (a filled
   rect — parchment-ish color?); the map view gets the rest. **Your call:** panel height
   (~180–220 px is comfortable) and colors.
6. On entering the dungeon, `say()` two test lines, and run it: `python3 -m src.adventure`.
7. **Your call, part two (craft):** click-to-skip — a click while the newest line is still
   typing snaps it fully visible (players *will* want this). Add it now or note it for later.

**Hints**
- Whole line appears instantly? You forgot to slice the newest line in `draw`. The opposite
  bug — nothing ever appears — usually means you're re-stamping the time inside `draw`, so
  the line is forever 0 ms old. The stamp belongs in `say`, the slice in `draw`.
- Text crawls absurdly slowly or never finishes: check the `/ 1000` — `get_ticks()` is
  milliseconds, CPS is per *second*. Mixing them is the classic here.
- The map view is shorter than the window now — the 4.3 camera math that used the window
  height needs the view height instead, or the party can walk behind the panel.

## ✅ Done when

`python3 -m src.adventure` shows the dungeon with a panel below it, your two test lines type
themselves out at a readable speed, and movement + fog still work exactly as they did in M4.

Tell Claude **"done with 5.1"**.

---
**Next:** Lesson 5.2 — The adventure as data: scenes in a campaign JSON file.
