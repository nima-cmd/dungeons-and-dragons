# Lesson 5.3 — The attack roll: d20 + modifier vs AC, then damage dice

> **Milestone 5 · Lesson 3 of 6**

## 🎯 Goal
Your hero can *attack*: click an adjacent enemy, roll to hit against its AC, roll damage on a
hit, and watch every number of the exchange narrated in the DM's log — down to a goblin hitting
0 HP and dropping out of the fight.

## 🧠 New idea: the attack roll — the single most-used rule in D&D

Learn this one carefully; you'll use it thousands of times at real tables.

- **To hit:** roll **d20 + ability modifier** (STR for melee weapons) against the target's
  **AC** — Armor Class, one number wrapping up armor and dodginess. **Meet or beat** the AC and
  you hit. 16 vs AC 16 is a hit; D&D always rounds in favor of the roller.
- **On a hit:** roll the weapon's **damage dice + the same modifier**. Stark's axe: 1d12 + STR.
- **Natural 20** — the die itself shows 20, *before* adding anything — is a **critical hit**: it
  always hits, and you roll the damage **dice twice** (the modifier is still added only once).
  1d12+3 crit → roll 1d12, roll 1d12 again, add 3.
- **Natural 1** always misses, even if your modifier would have carried you over the AC. The
  dice giveth.

Now look at what you already own. "d20 + modifier, meet-or-beat a number" — that's exactly
`Dice.check(modifier, dc)` from M1, with AC standing in as the DC. And your `check` returns *the
rolls it made*, so you can peek at the natural die for 20s and 1s. Damage is `roll_notation`
territory. The dice bag was built for this day.

Picking a target: the click → cell → token lookup. Convert the mouse click to a map cell, then
ask "which combatant stands there?" (Godot also offers per-token click detection via `Area2D`
and `_input_event` — real, but a second input system to maintain. Everything since 3.3 thinks in
cells; stay consistent.) Melee reach = the **8 surrounding squares** — diagonals count, which
matches how most real tables play the grid.

## 👀 See it

One exchange, fully narrated — this legibility is the whole design goal (same philosophy as your
M1 dice tray: never hide the math):

> Stark attacks the goblin: **13** + 3 = **16** vs AC 13 — **hit!** 1d12+3 → **9 damage.**
> The goblin has 7 HP. It crumples.

And the jackpot: *"Stark rolls a natural 20 — critical hit! 1d12 twice: 7 + 2, +3 → 12 damage."*

## ⌨️ Your turn

1. Add an **Attack** button beside Defend, live only on the player's turn.
2. Pressing it arms targeting: the next click converts to a cell — mouse position →
   `Map.to_local(...)` → `Map.local_to_map(...)` — then search your combatant entries for one
   whose token occupies that cell. No enemy there? Narrate a gentle miss-click and stay armed.
3. **Range check:** adjacent 8-way — `abs(dx) <= 1 and abs(dy) <= 1` (and not your own square).
   Out of reach? Say so in the log; the turn isn't spent.
4. **Roll to hit** with `Dice.check(mod, target_ac)` and inspect the returned natural die
   *first*: a 1 misses no matter the total, a 20 hits no matter the AC — then the normal
   meet-or-beat for everything between.
5. **Damage.** Give your hero a plain damage line for now (Stark: dice `"1d12"` + STR mod) —
   it becomes real skill data in 5.5. Normal hit: `roll_notation` the dice + mod. Crit: roll the
   dice string **twice**, add the mod **once**.
6. Apply it: subtract from the target entry's HP, update its HP display (the character-sheet
   panel, a mini bar on the token — your call, one small self-directed design decision).
7. **Down at 0 HP:** grey the token (`modulate` to a dim color, or fade it), narrate the fall,
   and take it out of the initiative rotation.
8. Narrate *every* step with the actual numbers, exactly in the 👀 shape.
9. Two new cards in `data/rule_cards.json`: **"the attack roll"** and **"critical hits"** —
   popped the first time each happens.

**Hints**
- Don't `erase()` a downed combatant from the array mid-battle — removing an entry before
  `turn_index` shifts every index after it. Simpler and sturdier: a `down` flag on the entry;
  `begin_turn()` skips the downed, targeting refuses them. Sweep the array later if you like.
- Which modifier? Melee uses STR. Frieren swinging a stick is a sad sight — ranged and magic
  attacks (DEX/INT) arrive with skills in 5.5; if you're playing a wizard, adjacency + INT is
  fine as a stopgap.
- Nat-20 check comes *before* the hit check — a crit against high AC still lands.
- The goblin's AC is 13 and HP is 7 even as a placeholder Dictionary — put them in now, the real
  stat block in 5.4 matches.

## ✅ Done when

You can attack a placeholder goblin over a few turns and drop it to 0 — greyed out, skipped in
initiative — with the full math in the log for every swing. Keep swinging across battles until
you've *seen* a natural 20 double the dice and a natural 1 whiff a sure thing.

Tell Claude **"done with 5.3"**.

---
**Next:** Lesson 5.4 — Monsters: stat blocks for goblins & friends.
