# Lesson 5.2 — The adventure as data: scenes in a campaign JSON file

> **Milestone 5 · Lesson 2 of 5**

## 🎯 Goal
Move the adventure out of code and into data: a campaign JSON file of scenes, and `src/dm.py`
— a `DM` class that walks them. This is the single most important idea in the whole app, so
we're taking it slow.

## 🧠 New idea: a state machine driven by data (and the callback that keeps it honest)

**Tabletop first.** Published D&D adventures are books a DM buys and runs. Open one and it's
strangely code-like: numbered scenes, each with boxed text to read aloud, and instructions —
*"If the party opens the door, go to scene 12. If they take the tunnel, go to 15."* A big
part of what a human DM does at the table is being the machinery that walks that book:
read the current scene, wait for the players, follow the arrow to the next one.

That machinery has a name in programming: a **state machine**. A state machine is a thing
that is always in exactly *one* state (for us: the current scene) and moves between states
along defined transitions (for us: `next`). You brushed against the idea in the Frieren
battle loop — "whose turn is it" is a state. Now it becomes the formal, load-bearing shape.

Here's why this is the project's biggest idea: **the machine is tiny and never changes; the
adventure is data and changes freely.** The `DM` class you write today — maybe twenty lines —
will run the placeholder scenes you write today, the full three-act campaign of M7, and the
campaigns you write yourself in M9. And file this away for M8: *decisions that live in data
are decisions you can generate.* The campaign generator won't need a new engine — it will
simply *emit dicts of this exact shape*, and today's DM will run adventures no human wrote.

The book, as JSON — an array of scenes:

```json
{ "id": "cellar-door", "narration": "The stairs end at a swollen oak door.", "next": "the-hall" }
```

(The published books use numbers; we'll use readable names — the machine doesn't care, and
`"cellar-door"` debugs better than `12`.) The file is an array because an array reads top to
bottom like a story. But the machine needs to *jump* — "go to `the-hall`" should be one
instant lookup, not a search. So on load, the DM reshapes the array into a **dict keyed by
id**: a plain loop over the scenes, filing each under its `id` — the exact move you did with
config data in tablet-tool, now holding up an adventure.

**And one rule that keeps the whole design clean:** the DM never touches the screen. It
doesn't know the log exists — it must be able to run in a smoke test, under M8's generator,
anywhere. So how does its narration reach the typewriter? You hand the DM a function to call.
In Python, **functions are values**:

```python
def shout(text):
    print(text.upper())

announce = shout      # no parentheses — the function itself, not a call
announce("the goblins wake")
```

A function passed around like that is a **callback**. The DM's constructor takes an
`on_narrate` parameter; whenever a scene needs narrating it calls `self.on_narrate(text)` —
and *whoever is listening is not the DM's business*. At wiring time you pass `log.say`.
Godot spelled this same idea "signal" and hid the wiring in the editor; hand-rolled, it's
two lines, and now you know what a signal is made of.

## 👀 See it

Trace the machine by hand before you build it. Three scenes: `"intro"` → `"the-hall"` →
`"the-end"` (which has no `next` — it's the end of the book). The DM loads the file, enters
`"intro"`, and calls `on_narrate` with that scene's text. Player clicks Continue → the DM
looks at its current scene's `next`, enters `"the-hall"`, narrates again. Continue →
`"the-end"`. Continue → …nothing to go to. Every adventure this app will ever run is that
trace with more scenes.

## ⌨️ Your turn

1. Create `data/campaign/tutorial_campaign.json`: an array of **three** scenes with `id`,
   `narration`, and `next` (the last scene gets no `next`). Placeholder text is fine —
   M7 writes the real adventure; today we build the reader.
2. Create `src/dm.py` with `class DM`. The constructor takes the campaign path and
   `on_narrate`; it loads the JSON and reshapes the array into `self.scenes`, a dict keyed
   by id (plain loop). Start `self.current = None`.
3. Add `enter_scene(id)`: look the scene up, make it `self.current`, narrate its text via
   the callback. Add a temporary `print("→ scene:", id)` at the top — your smoke-test eyes.
4. Add `advance()`: enter the scene named by the current scene's `next`.
5. Wire it up in `src/adventure.py`: build the DM with `on_narrate=log.say`, enter the first
   scene, and add a **Continue** button that calls `advance()`.
6. Verify cheaply first: give `adventure.py`'s `run()` the same `--smoke` treatment as 2.1,
   run it, and confirm `→ scene: intro` prints. Then run it for real and click Continue
   through all three scenes, watching each narration type itself out.

**Hints**
- `json.decoder.JSONDecodeError` pointing at a baffling spot? The trailing-comma classic —
  JSON allows no comma after the last item. Look at the line *before* the arrow.
- A missing `next` fails *quietly*: the last scene has none on purpose, so `advance()` there
  is a bug waiting. Decide what "the end" means — hiding Continue when the current scene has
  no `next` is the tidy answer (and `.get("next")` returning `None` is your test).
- The log prints the moment the DM is built, before any clicking? You passed `log.say()` —
  *called* it — instead of `log.say`. No parentheses: the function itself.

## ✅ Done when

The smoke run prints `→ scene:` for the first scene; a real run walks all three scenes on
Continue, each narration typing into the log — and `src/dm.py` contains not one line of
drawing code.

Tell Claude **"done with 5.2"**.

---
**Next:** Lesson 5.3 — Choices: the DM offers options, the player picks.
