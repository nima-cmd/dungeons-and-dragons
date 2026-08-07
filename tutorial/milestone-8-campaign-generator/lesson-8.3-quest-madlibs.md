# Lesson 8.3 — Quest madlibs: generated adventure hooks

> **Milestone 8 · Lesson 3 of 5**

## 🎯 Goal
Generate the *story reason* for the dungeon: a quest hook built from templates and word lists in
`data/tables/quests.json` — and make the hook's random picks decide who the boss is and what the
final treasure contains, so the dungeon and its story agree.

## 🧠 New idea: template + word-list generation (honest name: madlibs)

The second great procedural-generation technique, after rooms-and-corridors, is embarrassingly
simple — it's **madlibs**. Write sentence templates with blanks, write lists of words that can
fill each blank, pick randomly:

> "The **{villain}** has taken **{treasure}** into **{place}**."
>
> villain: *a renegade mage, the bandit-king of the ford, something old and hungry…*
> treasure: *the village's harvest bell, a letter that was never sent…*
> place: *the flooded crypts, an abandoned watchtower…*

Cheap trick? Absolutely — and it's the actual technique behind quest generators in shipped
games, because with good lists it works. The quality lives entirely in the word lists, and
**you're writing those** — this lesson is half writing exercise, on purpose.

The Python you need is one small new piece of syntax. You know f-strings; their cousin
`str.format()` fills `{named}` blanks from arguments — and `**` unpacks a dict *into* those
arguments:

```python
template = "The {villain} has taken {treasure} into {place}."
words = {"villain": "a renegade mage", "treasure": "the harvest bell", "place": "the flooded crypts"}
template.format(**words)   # ← ** turns dict keys into keyword arguments
```

`**words` means "pass each key of this dict as a named argument" — so every `{blank}` in the
template gets filled by the matching dict key. Templates live in data, words live in data, and
one line of code marries them: config-vs-code, the tablet-tool lesson, still paying off.

Now the small-but-profound part: **consistency.** Roll the madlib and *throw the picks away*,
and you've generated a random sentence. Roll it and **keep the picks**, and you've generated
*facts about this campaign* — because now the generator can make the boss BE that villain and
put THAT treasure in the final room's chest. The hook says a renegade mage took the harvest bell
into the crypts; the player fights a renegade mage and opens a chest holding the harvest bell.
That agreement — the same random choice echoed everywhere it should echo — is the entire
difference between "random" and "coherent." One dict, passed around, is what makes a story.

## 👀 See it

Ten hooks, hot off a generator with decent lists:

```
The bandit-king of the ford has taken the village's harvest bell into the flooded crypts.
Something old and hungry has taken a letter that was never sent into an abandoned watchtower.
A renegade mage has taken the innkeeper's wedding ring into the mines below the old road.
...
```

Some will land. Some will be nonsense ("Something old and hungry has taken the harvest bell
into the harvest bell"— oops, duplicate lists). Reading ten in a row instantly shows you which
list entries are weak, which templates are stiff. That read-and-tune loop is the work.

## ⌨️ Your turn

1. Create `data/tables/quests.json`: a `templates` list (a few sentence templates using
   `{villain}`, `{treasure}`, `{place}`) and one word list per slot. **Write 10+ entries per
   list**, in your world's voice — quiet and lived-in works beautifully; Frieren-shaped
   melancholy is very much allowed.
2. In `src/generator.py`, write `generate_quest(rng)`: pick one template and one entry per slot
   (all through `rng`), build the sentence with `.format(**picks)`, and return a dict carrying
   **both** the finished `text` and each individual pick — the picks are the campaign facts
   that 8.4 will need.
3. Wire the facts into the dungeon: the boss's *name* in the final room becomes the quest's
   villain (the stat block stays your boss stats — flavor changes, math doesn't), and the final
   room's chest contains the quest's treasure. The dungeon now matches its hook.
4. In the self-test, print **10 quest hooks** from 10 different seeds, plus one full dungeon
   printout showing the boss name and final chest agreeing with its hook.
5. Read the ten. Laugh at some. Then tune — reword weak entries, cut clunkers, add better ones —
   until *most* of them land. Editorial taste is legitimate development work: your lists are as
   much a part of this game as your code.

**Hints**
- Every template must use exactly the slot names your lists provide — one typo'd `{villian}`
  and `.format(**picks)` raises `KeyError`. Consider a self-test loop that formats every
  template against dummy picks: table validation again, third lesson running.
- `rng.choice(some_list)` picks one random element — tidier than rolling an index yourself.
- Grammar friction ("The **a renegade mage** has taken…") is fixed in the *data*, not the code:
  write list entries so they read naturally after your templates' phrasing, or write templates
  that don't need an article. This is exactly the kind of editing pass step 5 is for.
- Keep the quest dict flowing through `generate_dungeon()` (or a new top-level function that
  calls both) — 8.4 assembles everything, so returning `{"quest": ..., "map": ..., "rooms": ...,
  ...}` from one place now will save you rework next lesson.

## ✅ Done when

`python3 -m src.generator` prints ten hooks that mostly read like adventures you'd want to play,
and a generated dungeon whose boss and final treasure visibly match its hook. Random has become
coherent.

Tell Claude **"done with 8.3"**.

---
**Next:** Lesson 8.4 — The generated DM: templated narration ties it all together.
