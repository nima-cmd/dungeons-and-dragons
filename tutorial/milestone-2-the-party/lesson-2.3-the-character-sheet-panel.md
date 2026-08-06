# Lesson 2.3 — The character sheet panel: a hero rendered as UI

> **Milestone 2 · Lesson 3 of 4**

## 🎯 Goal
Build `scenes/character_sheet.tscn` — a panel that displays any `Hero` on screen — driven by one
function: `show_hero(hero)`.

## 🧠 New idea: UI is a projection of data (+ GridContainer)

You've built Control-node UI before (the Frieren battle screen, the dice tray). The new idea is
the *pattern* that keeps UI honest:

> **The resource is the truth. The panel is a picture of it. One function repaints the picture.**

`show_hero(hero: Hero)` reads every field off the resource and pushes it into a label or bar.
Nothing on the panel is typed in by hand — swap which hero you pass in, and the whole sheet
changes. This isn't just tidy: in M5, *every time HP changes in combat, the game calls
`show_hero` again* and the panel redraws itself. UI you can repaint from data in one call never
drifts out of sync with the game.

One new container: **GridContainer**. Like the V/HBox containers you know, but it lays children
out in a grid — you set `columns`, and it fills left-to-right, wrapping to a new row. Six
abilities in a 3-column grid gives you the classic two-row character-sheet block. Drop in 12
labels (name, value, name, value…) or 6 (one per ability) — layout's your call.

And a refresher, not a new idea: **ProgressBar** (you used one for HP in the Frieren battle UI).
`max_value` = the hero's `max_hp`, `value` = current `hp`. Full bar today; combat will drain it.

## 👀 See it

Sketch of the tree before you build it — names matter, since the script will reach for them:

```
CharacterSheet (PanelContainer)
└── VBoxContainer
    ├── NameLabel        (Label)
    ├── ClassLabel       (Label)
    ├── AbilityGrid      (GridContainer, columns = 3)
    │   └── ... one Label per ability, e.g. "STR 16 (+3)"
    ├── HPBar            (ProgressBar)
    └── DefenseLabel     (Label)   e.g. "AC 15 · Speed 6"
```

A sheet-reading detail worth showing: modifiers are written **with their sign** — `+3`, `-1`,
even `+0`. GDScript can format that for you:

```gdscript
print("STR %d (%+d)" % [16, 3])   # STR 16 (+3)
```

The `%+d` placeholder forces the sign on. Tabletop sheets always show it; so will yours.

## ⌨️ Your turn

1. Create `scenes/character_sheet.tscn` roughly like the sketch (exact layout and styling —
   your call; it should just *read* like a character sheet).
2. Attach `scripts/character_sheet.gd`. Grab node references with `@onready`.
3. Write `func show_hero(hero: Hero) -> void` that fills everything: name, class, the six
   abilities *with modifiers* (call `hero.modifier(...)` — never re-do the math in the UI),
   HP bar (`max_value` before `value`), AC and speed.
4. To test, add a temporary `_ready()`: `load()` one party `.tres` and pass it to `show_hero`.
5. Run just this scene (**F6**) and compare every number to the party table.
6. The data-driven proof: change the loaded path to a different hero, F6 again — the whole
   sheet should change without touching the scene or the rest of the script.

**Hints**
- The six ability labels: an array of the six scores (and their names) plus a `for` loop beats
  six near-identical lines. If you gave each label its own node name instead, that works too —
  just more `@onready` lines.
- Set `max_value` *before* `value` on the ProgressBar — bars clamp `value` to the current max,
  so the old max (default 100) can silently distort the new value.
- If a node reference comes back null, check the path in `@onready` against the scene tree —
  node paths are case-sensitive.
- Also move (or copy) the four-hero loop from 2.2 out of the dice tray when you're satisfied —
  its job is done.

## ✅ Done when

F6 shows a filled character sheet matching one hero's table row — signs on the modifiers and all —
and pointing the temporary `_ready()` at a different `.tres` repaints the entire panel with the
other hero's numbers.

Tell Claude **"done with 2.3"**.

---
**Next:** Lesson 2.4 — Tokens — hand-drawn top-down art for each hero.
