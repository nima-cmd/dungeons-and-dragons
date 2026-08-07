# Lesson 5.4 — "Give me a Perception check": checks wired into scenes, results branch the story

> **Milestone 5 · Lesson 4 of 5**

## 🎯 Goal
Scenes can now call for an ability check; the player rolls, the log narrates the honest
numbers, and the story branches on the result. Steps 3 and 4 of the loop land — the whole
table breathes.

## 🧠 New idea: one roll, two exits — the check as a scene transition

**Tabletop first.** When a DM says *"give me a Perception check,"* here's the full decode: in
real 5e, **Perception is a skill that rides on Wisdom** — the player rolls d20, adds their
WIS modifier, and adds a *proficiency bonus* if their hero is trained in Perception. The DM
compares the total to a DC they chose. We simplify: our checks are **raw ability checks**
(just d20 + the ability's modifier, no proficiency) — a real 5e thing too, just the plainer
cousin. Next lesson's rule cards are exactly where that simplification gets confessed.

In data, a check is a scene that carries this:

```json
"check": { "ability": "WIS", "dc": 12, "on_success": "spot-the-lever", "on_fail": "walk-past" }
```

Look at what it is to the state machine: **a scene whose `next` is decided by a die.** One
state, two exits, and the transition is rolled instead of clicked. No new machinery — the
same `enter_scene` you already have, fed by `dice.check`'s verdict.

**A design point worth spotlighting:** the app could roll silently and just print the
outcome. We won't — **the human always rolls their own check.** A Roll button the player
must click *is* the tabletop feel of picking up your own d20; the app only does the math.
(The computer will roll for allies and monsters later — but *your* check gets *your* click.)

And a happy Python day: your Hero stores scores as a dict, so the check's data reaches
straight into the hero's data — `hero.scores[check["ability"]]`. No `match` statement
mapping `"WIS"` to a field, the string from JSON *is* the key. (The retired Godot draft
needed a `match` here. Savor this.)

## 👀 See it

The full flow, at your table: the DM enters the check scene and narrates the setup
("Something about the left wall seems off…"). A **Roll** button appears — the 2.5 dice tray,
reborn inline. You click. `dice.check(modifier(hero.scores["WIS"]), 12)` returns its dict
from 1.3 — and every key earns its keep in the narration:

> You rolled 14 + 2 = 16 vs DC 12 — success!

`roll`, the modifier, `total`, `dc`, `success` — the story of the roll, told with real
numbers, exactly why 1.3 returned a dict and not a bare `True`. Then the DM enters
`on_success`. Next run the die comes up 6, and the story goes the other way.

## ⌨️ Your turn

1. Add a check scene to the campaign JSON (with its own setup `narration`), plus its two
   outcome scenes. `"WIS"` and `dc: 12` make a nice coin-flip-ish test.
2. When the current scene has a `"check"`, `src/adventure.py` shows a **Roll** button
   instead of Continue or choices (reuse your 2.5 pieces — this is the dice tray moving
   into the story).
3. The roller is *your* hero — the one with `is_player_controlled`. On click, call
   `dice.check` with `modifier(hero.scores[ability])` and the DC from the scene data.
4. Split the work cleanly: the screen owns the button and the dice; the DM owns the
   consequences. A `dm.resolve_check(result)` that narrates the numbers line and enters
   `on_success` or `on_fail` keeps `src/dm.py` free of UI, same as 5.2 promised.
5. Build the numbers line from the result dict — kept die, modifier, total, DC, verdict.
6. Run the check scene **several times** (restart or loop the campaign back to it) until
   you've seen both branches with your own eyes.

**Hints**
- `modifier()` already lives in `src/hero.py` — resist recomputing `(score - 10) // 2`
  inline. One home per rule.
- Always succeeding, with totals like 26? You passed the *score* (14) instead of the
  *modifier* (+2). The narration line makes this bug leap out — another reason to print
  honest numbers.
- Narrate the setup first, roll after — a check scene has *two* narrations (setup, then the
  numbers), and the typewriter makes the pause between them feel like a real table.
- Remember 1.3's line in the sand: no nat-20 auto-success on checks. Your `dice.check`
  already does it right — don't "fix" it here.

## ✅ Done when

Running the check scene repeatedly shows honest numbers in the log ("You rolled 14 + 2 = 16
vs DC 12 — success!") and both `on_success` and `on_fail` narrations are reachable across
runs.

Tell Claude **"done with 5.4"**.

---
**Next:** Lesson 5.5 — Rule cards: the teaching layer that pops up when a new rule appears.
