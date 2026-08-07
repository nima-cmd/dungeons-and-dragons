# Lesson 6.3 — The attack roll — d20 + modifier vs AC, then damage dice

> **Milestone 6 · Lesson 3 of 6**

## 🎯 Goal
Give the player a real **Attack** action: click an enemy, roll to hit, roll damage, watch HP
fall — with every number narrated, because seeing the math *is* how this app teaches D&D.

## 🧠 New idea: the attack roll — the single most-used rule in the game

**The tabletop rule, carefully — this one is the heart of combat.** An attack is *two* rolls:

1. **To hit:** roll a d20, add your attack modifier (for us: the ability behind the attack —
   STR for an axe, INT for Zoltraan), and compare to the target's **AC** (Armor Class). **Meet
   or beat** the AC and you hit — `>=`, the same line-in-the-sand as checks. AC isn't a
   "dodge chance" that shaves damage; it's a wall. Clear it or nothing happens.
2. **Damage (only on a hit):** roll the attack's damage dice and add the modifier once —
   Stark's axe is `1d12+3`. Subtract from the target's HP.

And the special d20 faces you were told to *resist* back in 1.3 — because they belong **here**,
to attacks only:

- **Natural 20** (the die itself shows 20): a **critical hit**. It hits no matter the AC, and
  you roll **double the damage *dice*** — the modifier is added **once**. Stark's crit is
  `2d12+3`, not `(1d12+3)×2`. Doubling the dice keeps crits swingy; doubling the modifier
  would just make them flatly huge.
- **Natural 1**: an automatic miss, even if your total would have cleared the AC. Everyone
  fumbles sometimes.

One more table-realism note: on a grid, "melee" means **adjacent — including diagonals**
(8 directions). Some tables make diagonals cost extra; standard 5e grid play says a diagonal
is just a square. We take the standard rule, and now you know it's a choice tables argue about.

**The code idea riding along: your 4.3 camera math, run backwards.** In 4.3 you turned a map
cell into screen pixels: `screen_x = cell_x * 64 - camera_x`. Targeting by mouse is the same
equation solved the other way:

```python
cell_x = (mouse_x + camera_x) // 64
```

Add the camera back, integer-divide by the tile size, and a pixel becomes a cell. Any time you
write a transform in a game, its inverse is usually waiting nearby — world→screen to draw,
screen→world to click. Same math, two directions.

## 👀 See it

Play one attack on paper: Stark (STR +3, axe `1d12`) swings at a goblin (AC 13). Roll a d20 —
say it lands 13. `13 + 3 = 16 vs AC 13 — hit!` Roll `1d12` — say 6 — `+3 → 9 damage`. Goblin
HP `7 − 9 → 0`: **down**. Now roll until you see a natural 20 and pay out `2d12+3`. That line
you just spoke — every roll, every add, the verdict — is exactly the string your log must print.

## ⌨️ Your turn

1. Each hero needs a basic attack to swing. For now, a small hardcoded dict is honest —
   e.g. `{"damage": "1d12", "ability": "STR", "range": 1}` for Stark, `range: 6` for the
   wizards' Zoltraan — real skill data replaces this in 6.5.
2. Add an **Attack** button beside Defend, and a new enum state: `TurnState.TARGETING`. Grow
   the machine, don't bolt on booleans.
3. While targeting, a click becomes a cell (the inverse math above — mind the camera offset!),
   and a cell becomes a token: look through the combatants for one standing there. No enemy
   there? Say so in the log and stay in targeting.
4. **Range check**: melee reaches the 8 surrounding cells — `max(abs(dx), abs(dy)) <= 1` is
   the whole test (that `max` trick is called Chebyshev distance — chessboard-king distance).
   Ranged attacks: same expression, `<= range`. Out of range? Narrate it, let them re-click.
5. **Resolve**, with your own dice bag: `dice.roll(20)` for the die — check nat 1 and nat 20
   *on the die itself*, not the total — add the ability modifier, compare `>=` AC. On a hit,
   `dice.roll_notation(...)` for damage; on a crit, the damage *dice* land twice, the modifier
   once. Subtract HP (floor at 0), repaint the character-sheet panel if the target's on it.
6. **Narrate every number.** The design goal of this whole app is that the math is legible:
   `Stark: 13 + 3 = 16 vs AC 13 — hit! 1d12+3 → 9 damage.` A miss shows its math too. A crit
   announces itself.
7. **0 HP = down** (not dead — the real death-saves rule gets its card in 6.6). Fade the fallen
   token: `token_surface.set_alpha(90)` makes a blit translucent — a ghost on the floor — and
   remove them from the initiative list.
8. Rule cards: `attack_roll` and `critical_hits` in `data/rule_cards.json`, popped on first
   attack and first crit.

**Hints**
- Your 1.2 `roll_notation` dict already separates the dice from the modifier — for a crit,
  roll the notation a second time and add only its dice (its rolls, not its modifier). No new
  parser needed.
- `set_alpha` sticks to the *surface*. If two goblins share one loaded token image, fading one
  fades both — give each combatant its own `.copy()` of the token at combat start.
- Removing a downed combatant from the initiative list can silently skip someone: delete an
  entry *before* the current index and every later entry shifts left one. Compare positions and
  nudge `turn_index` down when needed — this is a classic off-by-one lair.
- Waiting for a real nat 20 tests your patience, not your code: temporarily make the attack use
  a die that always shows 20, watch the crit fire, then put `dice.roll(20)` back.

## ✅ Done when

You can click a goblin, watch the full math print, and batter it to 0 HP — it fades and drops
off the strip. A nat 1 misses no matter the total, and a (patiently awaited or temporarily
forced) nat 20 doubles the dice and says so. Both new rule cards have appeared.

Tell Claude **"done with 6.3"**.

---
**Next:** Lesson 6.4 — Monsters — stat blocks for goblins & friends.
