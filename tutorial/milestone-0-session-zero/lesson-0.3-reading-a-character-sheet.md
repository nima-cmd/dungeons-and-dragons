# Lesson 0.3 — Reading a character sheet: abilities, modifiers, HP, AC

> **Milestone 0 · Lesson 3 of 5**

## 🎯 Goal
Read a D&D character sheet cold: know what each number means and derive the modifiers yourself —
the same numbers that become fields of our `Hero` resource in Milestone 2.

## 🧠 New ideas: the six abilities, the modifier formula, and the defensive numbers

**The six ability scores.** Every creature in D&D — hero, goblin, dragon — is described by six
scores, usually between 3 and 18 (10–11 is average human):

- **STR** (Strength) — raw muscle: shoving doors, swinging axes.
- **DEX** (Dexterity) — agility & reflexes: sneaking, dodging, aiming.
- **CON** (Constitution) — toughness & stamina: it feeds into your HP.
- **INT** (Intelligence) — reasoning & lore: puzzles, and our wizards' magic.
- **WIS** (Wisdom) — perception & intuition: noticing things, and Sein's healing.
- **CHA** (Charisma) — force of personality: persuading, intimidating, performing.

**The modifier formula.** The score itself is almost never rolled with. What you *add to rolls*
is the **modifier**:

> modifier = (score − 10) ÷ 2, **rounded down**

So 16 → +3, 12 → +1, 10 → +0, 8 → −1. The rounding matters for odd scores: 15 gives 2.5, which
rounds **down** to +2 (and 8 gives −1: −2 ÷ 2 = −1 exactly). Yesterday's "d20 + modifier vs DC"
— *this* is where that modifier comes from. (Rounding-toward-negative-infinity will come back
when we code this: GDScript's integer division and `floor()` behave differently for negatives.)

**The defensive numbers.**

- **HP** (Hit Points) — how much punishment you can take. At 0, our heroes are **down** (out of
  the fight; a rule card will note the full tabletop rule — death saving throws — that we're
  simplifying away in v1).
- **AC** (Armor Class) — here's the elegant part: **AC is just the DC an attack roll must
  meet or beat to hit you.** One universal rule, again. Armor and DEX raise it.
- **Speed** — how far you move in one turn. Tabletop says feet; our grid says **squares**.
- **Class** — your hero's toolkit and role: fighter (weapons up front), wizard (offensive
  magic), cleric (divine magic, healing). Class decides which skills you get in Milestone 5.

## 👀 See it

Our whole party, as their level-1 character sheets (a starting point — final balancing happens
with Claude at the table):

| Hero | Class | STR | DEX | CON | INT | WIS | CHA | HP | AC | Speed |
|---|---|---|---|---|---|---|---|---|---|---|
| Stark | Fighter | 16 | 12 | 15 | 8 | 10 | 11 | 13 | 15 | 6 |
| Frieren | Wizard | 8 | 12 | 12 | 17 | 14 | 10 | 8 | 12 | 6 |
| Fern | Wizard (apprentice) | 8 | 14 | 10 | 15 | 12 | 10 | 7 | 12 | 6 |
| Sein | Cleric | 12 | 10 | 14 | 10 | 16 | 12 | 10 | 14 | 6 |

Derive a few together: Stark's STR 16 → (16−10)÷2 = **+3**. Frieren's INT 17 → 7÷2 = 3.5 →
**+3** (round down!). Fern's STR 8 → −2÷2 = **−1**. Notice the sheet tells a story: Stark's
big STR/CON and low INT *is* his personality in numbers, and Frieren's tiny HP 8 says "keep
her out of arm's reach."

## ⌨️ Your turn

1. Take the hero you chose in 0.1 and compute **all six modifiers by hand** — write them as a
   little list (`STR +3, DEX +1, …`). Then paste it in chat and have Claude check your math.
2. Spot-check one *odd* score from a **different** hero (15 or 17) to prove to yourself the
   round-down rule.
3. Answer for Claude: **which hero is toughest to hit, and why?** (Which number decides that,
   and what would an attacker need to roll?)
4. Optional stretch: whose HP would worry you most in a melee, and how does that connect to CON?

**Hints**
- Rounding down means *toward negative infinity*: 3.5 → 3, but −1.5 → **−2**. (No party score
  produces a negative half — but a score of 9 or 7 would, and monsters will.)
- "Toughest to hit" is about exactly one column — don't overthink it.
- Save your modifier list somewhere; lesson 0.4's scene and Milestone 2's `.tres` files both
  use these exact numbers.

## ✅ Done when

Your hero's six modifiers are computed and confirmed, and you've told Claude which hero is
hardest to hit and which number makes it so.

Tell Claude **"done with 0.3"**.

---
**Next:** Lesson 0.4 — Play a scene on paper: Claude DMs, you play.
