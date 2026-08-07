# Lesson 5.3 — Choices: the DM offers options, the player picks

> **Milestone 5 · Lesson 3 of 5**

## 🎯 Goal
Scenes can now offer **choices**, and the story branches on what the player picks — step 2 of
lesson 0.1's loop ("a player declares an attempt") enters the machine.

## 🧠 New idea: building UI from data, at runtime

The data side is a small step. A scene may carry a list of choices, each with the words on
the button and where it leads:

```json
"choices": [
  { "text": "Force the door", "next": "splinters" },
  { "text": "Listen first",   "next": "growling"  }
]
```

When a scene has `choices`, there is no Continue — the choices *are* the continue.

The code side is the real new idea. Until now, every Button you've made was born by hand,
once, at startup — the dice tray knew its buttons before the program ran. But choices are
different **per scene**, and your code can't know what a campaign file will say. So the
buttons must be built **at runtime, from data**: every time the DM enters a scene, throw away
the old choice buttons and construct a fresh list from that scene's `choices` — a loop that
makes a Button per entry and appends it to a list. The UI becomes a *projection of the data*,
rebuilt on every transition. (Godot calls this `instantiate()` and dresses it up; here it's
honestly just "construct objects in a loop.")

Laying them out is layout arithmetic again, this time **bottom-up by index**: choice `i`
sits at `y = panel_bottom - (i + 1) * (BUTTON_H + GAP)`, so the list grows upward from the
bottom of the narration panel no matter how many choices a scene has.

## 👀 See it

Walk the lifetime of one button in your head: the DM enters a scene with two choices → the
old button list is replaced by a new list of two Buttons, positioned by the formula → the
player clicks the second one → `advance` goes to *that choice's* `next` → entering the new
scene replaces the list again — the button that was just clicked no longer exists. Buttons
are now as temporary as the scenes that spawn them.

## ⌨️ Your turn

1. In `data/campaign/tutorial_campaign.json`, give one scene two `choices` leading to two
   **different** scenes with clearly different narration (add the target scenes too).
2. In `src/adventure.py`, keep a list like `choice_buttons`. On every scene entry, assign it
   a **whole new list** built from the current scene's choices (empty list if none).
3. Position each button with the bottom-up formula. **Your call:** button size, gap, and
   whether choices sit in the panel's right half or stack full-width.
4. Keep each Button paired with its choice — however your 2.4 Button reports clicks, a list
   of `(button, choice)` pairs is the no-frills way to know which `next` a click means.
5. Clicking a choice enters that choice's `next`. Scenes with a plain `next` keep the
   Continue button from 5.2; scenes with `choices` must not show it.

**Hints**
- The classic trap this pattern dodges: **removing items from a list while looping over it**
  skips elements. If you ever must do that, loop over a copy (`for b in buttons[:]`) — but
  the simpler, better move here is to never remove at all: assign a whole new list on entry.
- Ghost buttons — invisible but still clickable? Something still consults the *old* list;
  make sure everything (drawing *and* click-handling) reads the one you reassign.
- `scene.get("choices", [])` gives you an empty list instead of a crash on plain scenes —
  the same `.get` kindness as the missing `next` in 5.2.

## ✅ Done when

The two-choice scene shows two buttons; each click leads to its own narration; and the
buttons are rebuilt cleanly on every scene change — no leftovers, no ghosts.

Tell Claude **"done with 5.3"**.

---
**Next:** Lesson 5.4 — "Give me a Perception check": checks wired into scenes, results branch the story.
