# Lesson 5.5 — Allies think for themselves: priority-rule AI for your party

> **Milestone 5 · Lesson 5 of 6**

## 🎯 Goal
The three computer-controlled heroes stop passing and start *playing*: real skills with
uses-per-battle, and an ally brain that heals the wounded, attacks the weak, and closes distance
— all by rules you can read.

## 🧠 New idea: game AI is an ordered list of priority rules

Here's a secret about the "AI" in shipped games — the companions in RPGs, the guards in stealth
games: most of it is an **ordered list of rules, walked top to bottom, first match wins.** No
neural networks, no learning. Ours:

1. If I have Healing Word uses left **and** an ally is below half HP → heal the most wounded.
2. Else, if an enemy is in range of one of my skills → attack the weakest enemy in range.
3. Else → move toward the nearest enemy.

The order *is* the personality: healing above attacking means Sein is a medic first. And there's
a design reason it must stay this simple — **legibility**. The player has to *trust* their
allies. "Sein always heals whoever's hurt worst" is a promise the player can plan around; an AI
you can't predict just feels broken. (Behavior trees, the industry tool, are this exact idea
grown branches.)

One architecture rule, worth being strict about: the brain **decides**, it never **does**.
`ally_ai.gd` returns an *intent* — a small Dictionary:

```gdscript
func choose_action(me, allies, enemies) -> Dictionary:
    # walk the rules; first match wins
    return {"type": "attack", "target": weakest}
```

...and `combat.gd` executes it. A brain that only reads data and returns a Dictionary is easy to
test, easy to reuse (5.6 copies this shape for enemies), and can never half-perform an action.

Supporting idea, because rule 1 needs it: **skills become real data** now. Uses-per-battle is
our spell-slot-flavored simplification (real 5e: spell slots by level, regained on rests — rule
card territory), and skills live on the Hero as an **Array of Dictionaries**.

## 👀 See it

The moment we're building toward, in the log:

> Stark is at 5/13 HP.
> Sein's turn. Sein: **Healing Word** on Stark — 1d8+3 → **7 HP restored.** Stark is at 12/13.
> Healing Word: 2 uses left.

Nobody told Sein to do that. Rule 1 fired. That's the whole lesson in three log lines.

## ⌨️ Your turn

1. **Design the skill shape with Claude first** — talk it through before typing. You need
   `@export var skills: Array[Dictionary]` on Hero, and each skill wants roughly: `name`,
   `range` (squares; 1 = melee), `dice`, `ability` (which modifier), `uses` (-1 for unlimited?
   your call), and something to track `uses_left`. Converge, then commit.
2. Fill the canonical skills into the party `.tres` files:
   - **Stark:** Axe (melee, 1d12+STR) · Power Strike (2/battle, melee, 2d12+STR)
   - **Frieren:** Zoltraan (ranged 6, 1d10+INT) · Judradjim (1/battle, ranged 6, 3d6+INT)
   - **Fern:** Zoltraan (ranged 6, 1d8+INT) · Twin Bolt (2/battle, two 1d8+INT attacks)
   - **Sein:** Mace (melee, 1d6+STR) · Healing Word (3/battle, ranged 6, heals 1d8+WIS)
3. Rewire attacking through skills: 5.3's attack code, but dice, modifier, and range now come
   from the chosen skill. (Ranged skills skip the adjacency check — compare distance to the
   skill's range instead.) Your Attack button can offer the skill list, or default sensibly —
   your call. Monster attacks: their parked `attack_bonus`/`damage` from 5.4 slot straight into
   this shape.
4. Create `scripts/ally_ai.gd` with `choose_action(me, allies, enemies) -> Dictionary` — the
   three rules above, returning `{"type": "heal"/"attack"/"move_toward", "target": ...}`. It
   reads combat entries; it touches no nodes.
5. In `combat.gd`, an ally's turn calls `choose_action`, executes the intent, narrates it with
   full numbers, and decrements `uses_left` on limited skills (skip and fall through when a
   skill is spent — rule 1 with zero Healing Words left shouldn't fire).
6. **Movement intent:** step cell-by-cell toward the target, up to `speed` — greedy: each step,
   pick the walkable neighbor that shrinks the distance; if nothing does, stop. No pathfinding —
   A* is a real algorithm, deliberately parked for iteration 2. A goblin baffled by a corridor
   corner is charming, not a bug.
7. This is a **table-tuning lesson**: numbers are a starting point. Playtest with Claude — if
   Sein burns all three Healing Words in round one, maybe "below half" should be stricter. Tune
   like a DM, not like a compiler.

**Hints**
- "Below half HP" without float traps: `hp * 2 < max_hp`.
- **The sharing trap returns:** `uses_left` must NOT live on the `.tres` — resources persist, and
  Sein would start the *next* battle pre-spent. Copy skills into the combat entry at battle
  start with `duplicate(true)` (deep — it's an array *of* dictionaries). Battle-scoped state
  belongs to the battle.
- Distance in squares: Chebyshev — `max(abs(dx), abs(dy))` — the same 8-way geometry as your
  melee reach. One geometry everywhere.
- Entries need to know *where* everyone stands — make sure each entry carries (or can reach) its
  token's cell before the brain needs it.

## ✅ Done when

Rig a fight so Stark gets hurt below half (let a goblin chew on him, or debug-set his HP), then
watch Sein — unprompted — spend a Healing Word on him, fully narrated, uses ticking 3 → 2. Next
round, with everyone healthy, Sein swings his mace instead. The rules are visibly running.

Tell Claude **"done with 5.5"**.

---
**Next:** Lesson 5.6 — The enemy fights back: enemy AI, victory & defeat.
