# Lesson 3.1 — A hero as data: dataclasses and hero JSON files

> **Milestone 3 · Lesson 1 of 4**

## 🎯 Goal
Create `src/hero.py`: a `Hero` class shaped exactly like the character sheet you learned to read
in 0.3, plus the `modifier()` function that turns scores into the numbers you actually roll with.

## 🧠 New idea: the `@dataclass` — a class that's mostly fields

You wrote a class in 2.4: `Button` bundles some data (rect, label) with *behavior* (hover,
click detection). A character sheet is a different animal — it's almost **all data**: a name,
six scores, HP, AC. Remember config-vs-code from tablet-tool? The sheet is **config**; the game
is **code**. A hero should be a thing you can read like a form, not a program.

Python has a tool built for exactly this: put `@dataclass` above a class, list the fields with
their types, and Python writes `__init__` (and a readable print form) **for you**:

```python
from dataclasses import dataclass

@dataclass
class Potion:
    name: str
    heals: str          # dice notation — "2d4+2"

p = Potion("Healing Potion", "2d4+2")
print(p)                # Potion(name='Healing Potion', heals='2d4+2')
```

No `__init__`, no `self.name = name` boilerplate — the field list *is* the class.

**One genuine gotcha.** Some fields should default to empty — `skills` (a list, filled in M6)
and `personality` (a dict, filled in M9). You might reach for `skills: list = []` — and Python
evaluates that default **once**, so every hero would share the *same* list: give Stark a skill,
Frieren has it too. Dataclasses refuse to even let you write it (you'll get an error naming the
problem). The fix is a factory — "call this to make a fresh one per hero":

```python
from dataclasses import dataclass, field

    skills: list = field(default_factory=list)
```

**And the formula from 0.3 becomes one line.** `modifier(score)` is a plain module function
(monsters have scores too, and they're not `Hero`s): `(score - 10) // 2`. Here's the payoff of
0.3's rounding warning: rounding down means *toward negative infinity*, and Python's `//` does
exactly that. Score 7 → `-3 // 2` → **−2**, correct. Many languages truncate toward zero
instead and would say −1 — a real bug in real character builders. We get it free. We still test it.

## 👀 See it

Run the `Potion` snippet above in a throwaway file or the Python REPL. Two lines of class, and
you get construction and pretty-printing without writing either. Then delete it — the real
version is yours to type.

## ⌨️ Your turn

1. Create `src/hero.py`. Import `dataclass` and `field` from `dataclasses`.
2. Write `@dataclass class Hero` with these fields (canonical names — the whole project agrees
   on them): `name`, `character_class`, `scores` (a dict keyed `"STR"`…`"CHA"`), `max_hp`,
   `hp`, `ac`, `speed`, `token` (path to map art — arrives in 3.4), then the defaulted ones:
   `portrait` (default `None` — filled when your portrait art exists), `skills` and
   `personality` (empty via `field(default_factory=...)`), `is_player_controlled` (default
   `False`).
3. Below the class, write `modifier(score)` — one line.
4. Self-test block (dunder main, same as `dice.py`): build **Stark** by hand from the 0.3
   table, print him, then print `modifier()` for scores **7, 8, 10, 16** with expected values
   alongside.
5. Run it:
   ```bash
   python3 -m src.hero
   ```

**Hints**
- Field order matters: fields **with** defaults must come after fields without. If Python
  complains about a "non-default argument", reorder.
- Try `skills: list = []` once on purpose and read the error — dataclasses catch the shared-
  mutable-default trap at class-definition time. Then fix it properly.
- Expected modifiers: 7 → **−2**, 8 → **−1**, 10 → **0**, 16 → **+3**. If your 7 gives −1,
  you've reinvented truncation — check the operator is `//`.

## ✅ Done when

`python3 -m src.hero` prints a readable Stark with all his fields, and the four test scores
print −2, −1, 0, +3 — negatives included, no special-casing.

Tell Claude **"done with 3.1"**.

---
**Next:** Lesson 3.2 — The party of four: Stark, Frieren, Fern, Sein.
