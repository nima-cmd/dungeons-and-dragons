# Lesson 9.4 — The DM screen: your live controls — narrate, call checks, spring encounters

> **Milestone 9 · Lesson 4 of 6**

## 🎯 Goal
Build Mode 3's cockpit: `src/dm_screen.py`, a side panel that lets a live human do what
campaign files do — type narration into the log, call for checks, spring encounters, and pause
the table. Everything 9.1 taught you to do with your voice gets a control.

## 🧠 New idea: hand-rolled text input (and one design thesis)

**The text box you've been given for free your whole life.** Every engine gifts you a LineEdit;
every browser a `<input>`. Today — say it with a grin — you build one, and it's a rite of
passage: after this you'll never look at a text field the same way. It's three moves on top of
the `KEYDOWN` events you've handled since 2.1:

```python
if event.type == pygame.KEYDOWN:
    if event.key == pygame.K_RETURN:
        submit(buffer)              # hand the line to whoever wants it
        buffer = ""
    elif event.key == pygame.K_BACKSPACE:
        buffer = buffer[:-1]        # pop one character (empty-safe slice!)
    elif event.unicode:             # the actual typed character, shift and all
        buffer += event.unicode
```

The magic is **`event.unicode`**: Pygame hands you the *character* the keypress means (`"a"`,
`"A"`, `"?"` — already shifted), not just the key code. A string buffer, a backspace pop, an
Enter submit, and `draw_text(buffer + "|")` to show it — that's a text input. That's *all* a
text input ever was.

**The design thesis, stated plainly:** the DM screen issues **the same calls campaign data
does**. When you type an ad-lib, it goes through the same door as a scene's `narration`. When
you call for a check, it's the same check the `check` field triggers. Spring an encounter:
same entry point as an `encounter` field. **The engine cannot tell a human DM from a file.**
In 8.4 the generator proved the engine doesn't care who *wrote* the data; today a human
completes that independence by feeding it live. If you're tempted to add a special
`dm_screen_narrate()` path into the engine — don't. Same doors.

## 👀 See it

The cockpit layout, in words — a panel down the right edge, active only in DM mode:

```
┌────────────────────────────┬──────────────┐
│                            │ DM SCREEN    │
│                            │ ┌──────────┐ │
│        the map,            │ │ ad-lib…| │ │  ← your hand-rolled text input
│      the party,            │ └──────────┘ │
│    the narration log       │ CHECK        │
│     (unchanged — the       │ [< Fern  >]  │  ← hero cycler
│      players' view)        │ [< WIS   >]  │  ← ability cycler
│                            │ [DC 12 - +]  │  ← DC stepper
│                            │ [ CALL IT ]  │
│                            │ ENCOUNTER    │
│                            │ [< goblin >] │
│                            │ [count 2 -+] │
│                            │ [ PLACE... ] │  ← then click cells on the map
│                            │ [ ⏸ PAUSE ]  │
└────────────────────────────┴──────────────┘
```

Every widget is Buttons and draw_text — parts you built in M2. A "cycler" is just a value, a
label, and two arrow Buttons: your hand-rolled OptionButton, same spirit as today's LineEdit.

## ⌨️ Your turn

1. Create `src/dm_screen.py`: a panel class with a rect on the right, its own
   `handle_event` / `draw`, active only in DM mode. Start with the **ad-lib box**: the buffer
   pattern from 🧠; Enter sends the line into the narration log through the same path scene
   narration uses.
2. **Call-for-a-check controls:** a hero cycler (party list), an ability cycler
   (STR…CHA), a DC stepper (− / +, clamp to something sane like 5–25), and a CALL IT button
   that asks the engine for that check. The CPU hero auto-rolls it (9.3) and the result
   narrates.
3. **Spring-an-encounter:** a monster cycler (from `monsters.json`) and a count stepper, then
   a PLACE mode — the next N map clicks drop monsters on those cells and combat starts through
   the engine's usual encounter door. The click→cell math is exactly 6.3's, reused.
4. **Pause-the-table toggle:** while paused, CPU players don't advance choices or take turns —
   the DM thinks, the table waits. (One boolean the CPU-driving code checks. Resist anything
   fancier.)
5. Give yourself a test harness: a **freeplay hook** — let the still-disabled DM Mode button
   launch a bare map with the CPU party and the panel, marked clearly as temporary (full
   wiring is 9.6's job).

**Hints**
- **The key hint, worth reading twice:** in 5.4, checks lived inside scenes, so success/failure
  branched to scene ids. A screen-called check has *no scene* — so the engine's check handling
  must treat branches as **optional**: with branches, branch; without, just narrate the result
  ("Fern's Wisdom check: 14 vs DC 12 — success.") and carry on. If your engine crashes looking
  up a `None` scene id, this is why.
- While the ad-lib box is focused, letters must not trigger game keys (a `"p"` in "the party"
  isn't Pause) — a `typing` flag that eats KEYDOWNs before the rest of the game sees them.
- Backspace held down only deletes once? Fine for v1 — key-repeat is a rabbit hole; note it
  and move on.
- Draw the panel *after* the map so it sits on top; and remember clicks in the panel's rect
  belong to the panel, not the map (M2's hover/hit-test instincts).

## ✅ Done when

From the freeplay map: you type an ad-lib and it scrolls into the log in DM voice; you call a
WIS check on a CPU hero and watch them auto-roll and narrate it (no scene, no crash); you
spring two goblins onto cells you click and the fight runs and resolves through the normal
combat loop; pause holds the table mid-thought and releases it. You just DMed with tools you
built.

Tell Claude **"done with 9.4"**.

---
**Next:** Lesson 9.5 — Write your own campaign: a fresh adventure, entirely yours.
