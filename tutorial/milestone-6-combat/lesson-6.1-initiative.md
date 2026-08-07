# Lesson 6.1 — Initiative — everyone rolls, an order forms

> **Milestone 6 · Lesson 1 of 6**

## 🎯 Goal
Start combat the way a real table does: the moment a fight breaks out, *everyone* rolls
initiative, an order forms, and the party splits from one exploration token into four heroes
standing on the map. `src/combat.py` is born.

## 🧠 New idea: `sorted(..., key=lambda ...)` — and the tabletop rule it implements

**The tabletop rule first.** When combat begins, the DM says "roll initiative!" and every
combatant — heroes *and* monsters — rolls **d20 + DEX modifier**, once. Highest total acts
first, then down the list, and that order **holds for the whole battle**: no re-rolling each
round. It answers the question every fight scene needs answered: *who moves first?* Quick
characters (high DEX) tend to go early; that's the whole design. Ties? Real tables usually break
them by comparing DEX scores, or the DM just rules it. We'll let ties stand in the order they
were rolled — a fine v1 ruling.

**Now the code idea.** You'll have a list of entries like `{"combatant": stark, "initiative": 14}`
and you need it ordered highest-first. Python's `sorted()` can sort *anything* — but for a list
of dicts it has to ask you: *sort by what?* You answer with a **key function**, and this is the
perfect moment for a **lambda**: a one-line unnamed function for exactly this job.

```python
order = sorted(entries, key=lambda e: e["initiative"], reverse=True)
```

Read it aloud: "sort the entries — the key for each entry `e` is its `initiative` — biggest
first." `lambda e: e["initiative"]` is nothing mystical: it's `def key(e): return e["initiative"]`
squeezed onto one line, unnamed because it's used once, right here. When a function is one
expression and one job, a lambda says it cleaner than a `def` three lines away. (Bonus fact for
the ties above: Python's sort is **stable** — equal keys keep their original order — so our
tie ruling costs zero code.)

## 👀 See it

Roll initiative for the canonical party by hand (real dice or `python3 -m src.dice`):
DEX modifiers are Stark **+1**, Frieren **+1**, Fern **+2**, Sein **+0**, and a goblin's DEX 14
gives it **+2**. Roll a d20 for each, add, and write the order highest-first. Notice Fern and
the goblin drift toward the top across repeated tries — small modifiers, real gravity. That
ordered list on your scratch paper is exactly the data structure this lesson builds.

## ⌨️ Your turn

1. Give the tutorial campaign a fight to start. In the encounter scene of
   `data/campaign/tutorial_campaign.json`, add an `"encounter"` key: a list of monster entries,
   each a dict with a `"cell"` `[x, y]` plus **placeholder stats written with the field names a
   real stat block will use** — `name`, `hp`, `max_hp`, `ac`, `speed`, and a `scores` dict with
   at least `DEX` (14 for a goblin). Two goblins is plenty. In 6.4 these inline dicts move out
   to `data/monsters.json` — same shape, new home — so the outer list-with-cells survives as is.
2. Create `src/combat.py` with a `Combat` class. Its constructor takes the heroes and the
   monster entries; its first job is `roll_initiative()`: for every combatant, build
   `{"combatant": ..., "initiative": dice.roll(20) + dex modifier}` (your `Hero.modifier()`
   from M3 already knows the score→modifier math), then `sorted(...)` with your first lambda.
3. Start combat when the DM reaches that scene: when the scene has an `"encounter"`, signal it
   the same way the DM already signals everything else to the screen (the M5 plumbing), and have
   the adventure code build a `Combat`.
4. The party un-stacks: exploration used one token for all four — on combat start, place each
   hero on their own cell, the party's cell plus adjacent **walkable** ones. Place monster
   tokens on their entry cells.
5. Narrate the rolls through the log, every number visible: each combatant's roll, then
   "Frieren rolls 17 — she acts first."
6. UI: an **initiative strip** — a row along the top edge, one small rect per combatant with the
   name `draw_text`-ed inside (you built both tools in M2), in initiative order, the current
   combatant's rect in a highlight color. For now, "current" is just the first.
7. Add an `"initiative"` card to `data/rule_cards.json` and pop it the first time combat starts.
8. Give `src/combat.py` a self-test block (`python3 -m src.combat`): fake combatants with known
   DEX scores, roll initiative, print the order. Run it several times.

**Hints**
- One `dex_mod(combatant)` helper keeps heroes and placeholder-dict monsters from needing two
  code paths — it'll pay off again in 6.4 when monsters become `Hero`s too.
- `reverse=True` is the difference between "highest acts first" and a very polite battle where
  the slowest goes first. The self-test catches it instantly.
- Two goblins both named "Goblin" make the log ambiguous — "Goblin A" / "Goblin B" in the
  placeholder names now saves confusion for the whole milestone.
- Adjacent cells can be walls. Check walkability (your M4 function) when un-stacking the party,
  and have a fallback (try the next adjacent cell).

## ✅ Done when

`python3 -m src.combat` prints a descending initiative order every run (different rolls, always
sorted, DEX modifiers visibly added), and in the game — `python3 -m src.main` — reaching the
encounter scene splits the party into four tokens, narrates every roll, and shows the strip
with the first combatant highlighted. Nobody acts yet. That's next lesson.

Tell Claude **"done with 6.1"**.

---
**Next:** Lesson 6.2 — The turn — move up to your speed, take one action.
