# Lesson 6.5 — Allies think for themselves — priority-rule AI for your party

> **Milestone 6 · Lesson 5 of 6**

## 🎯 Goal
Replace the allies' auto-pass with a brain: `src/ally_ai.py` picks each computer-controlled
hero's move using an ordered list of priority rules. Along the way, **skills become real** —
the party's full kit, with uses-per-battle.

## 🧠 New ideas: game AI as an ordered list of priority rules — and the intent dict

Here is how the AI in most shipped games actually works — not neural networks, not magic:
**an ordered list of rules, checked top to bottom; the first rule that applies, wins.** Our
allies' brain, in plain speech:

1. Is an ally below half HP, and do I have Healing Word uses left? → **heal** the most wounded.
2. Otherwise, is an enemy in range of my attack? → **attack** the weakest one.
3. Otherwise → **step toward** the nearest enemy.

That's the entire brain, and you can recite it — which is precisely the point. **Legibility is
a design value here:** the player has to *trust* their allies, and trust comes from behavior
you can predict. "Sein heals whoever's hurt worst, else swings at the weakest goblin" is a
promise the game keeps every turn. A cleverer, murkier AI would be a worse teammate. (This
rule-list pattern is real industry practice — behavior trees and utility AI are its grown-up
cousins.)

The second idea is *how the brain talks*: it returns an **intent dict** —

```python
{"type": "heal", "target": stark}          # or "attack", or "move_toward"
```

— and **the brain only decides; combat executes.** `ally_ai.py` never rolls a die or moves a
token; it reads the battle and answers "what would I do?" Then `combat.py` carries the intent
out through the *same* attack and movement code the player uses. That separation is why 6.6's
enemy brain will drop in beside this one with zero new execution code — two brains, one body.

**Riding along, because rule 1 needs it: the mutation trap.** Skills get uses-per-battle
("3/battle"), and the counter must reset next fight. The trap: your party's skill dicts were
loaded *once* — decrement `uses` on them and Healing Word stays spent **forever**, across every
future battle, because assignment in Python shares objects, it never copies them. The cure is a
**battle-scoped copy**: at combat start, `import copy` and give each combatant
`copy.deepcopy(hero.skills)` to spend from. `deepcopy` matters — a plain `.copy()` of the list
still shares the dicts *inside* it (that's "shallow"); `deepcopy` clones all the way down.
End of battle, throw the copies away — the originals were never touched.

## 👀 See it

The party's full canonical kit — this is D&D content and code data at once:

| Hero | At-will | Limited |
|---|---|---|
| Stark | Axe — melee, `1d12`+STR | Power Strike — **2/battle**, melee, `2d12`+STR |
| Frieren | Zoltraan — ranged 6, `1d10`+INT | Judradjim — **1/battle**, ranged 6, `3d6`+INT |
| Fern | Zoltraan — ranged 6, `1d8`+INT | Twin Bolt — **2/battle**, ranged 6, two `1d8`+INT hits |
| Sein | Mace — melee, `1d6`+STR | Healing Word — **3/battle**, ranged 6, heals `1d8`+WIS |

"Uses per battle" is our spell-slot-flavored simplification of real 5e spellcasting (slots,
spell levels, preparation) — it deserves a rule card saying so.

## ⌨️ Your turn

1. Skills into data: give each hero in `data/party/*.json` a `skills` list of dicts — `name`,
   `range` (1 = melee), `damage` notation, `ability`, `uses` (`null` = at-will), and for
   Healing Word a `heals` notation instead of `damage`. Twin Bolt's two hits can be a
   `"hits": 2` field. 6.3's hardcoded basic-attack dict retires: the player's Attack now reads
   `skills[0]` (offering a *choice* of skill is a small UI job — park it or build it, your call).
2. Battle copies at combat start: each combatant gets its `deepcopy` of `skills` to fight with;
   every use-check and decrement touches only the copy.
3. Create `src/ally_ai.py` with `choose_action(me, allies, enemies)` returning an intent dict.
   Write the three rules *in order* and return at the first match — the function's shape should
   read like the numbered list above.
4. Execute intents in `combat.py`: on an ally's turn, gather living allies and enemies, ask the
   brain, then run the answer through your existing machinery — heal rolls its notation + WIS
   modifier and caps at `max_hp`; attack is 6.3's resolve, untouched; `move_toward` spends the
   step budget walking closer.
5. AI movement is **greedy**: each step, look at the adjacent walkable, unoccupied cells and
   take the one that most shrinks the distance to the target; stop when no neighbor improves
   things or the budget's gone. (The real answer to "walk around this wall" is the A*
   pathfinding algorithm — a genuine classic, deliberately parked. An ally briefly baffled by
   a corridor is v1 charm; if it grates, A* is a lovely rainy-day upgrade.)
6. Narrate intents like a player at the table announcing their turn: "Sein casts Healing Word
   on Stark — 1d8+3 → 7 HP restored." "Fern: Zoltraan at Goblin B — 11 + 2 = 13 vs AC 13 — hit!"
7. After it runs: the numbers above are a *starting point* — balance tuning is a
   play-and-adjust conversation at the table with Claude, not homework.

**Hints**
- "Below half" is `hero.hp < hero.max_hp / 2` — and "most wounded" sorts by *missing* HP or
  lowest HP; either defensible, pick one and keep it (legibility again).
- Rule 2's "in range" must check the ally's *own* skill range — Sein's mace needs adjacency,
  Frieren judges from 6 squares. You wrote this check in 6.3; reuse, don't rewrite.
- After `move_toward` spends the movement, the ally still has its action — asking the brain a
  second time ("now what?") lets a wolf-bitten Frieren close *and* cast in one turn. One extra
  call, much livelier allies.
- If Healing Word never fires, check the order of your rules — and that you're reading `uses`
  from the battle copy, not the pristine original.
- Quick mutation-trap test: run two battles in a row (or restart combat) and confirm Healing
  Word is back to 3 uses. If it isn't, something is decrementing the loaded party data.

## ✅ Done when

Allies take real turns: let a goblin chew Stark below half HP, and on Sein's turn — unprompted —
the log reads "Sein casts Healing Word on Stark..." with the math shown; wizards zap the
weakest goblin in range; out-of-range allies visibly walk closer. Next battle, every
uses-per-battle counter is full again.

Tell Claude **"done with 6.5"**.

---
**Next:** Lesson 6.6 — The enemy fights back — enemy AI, victory & defeat.
