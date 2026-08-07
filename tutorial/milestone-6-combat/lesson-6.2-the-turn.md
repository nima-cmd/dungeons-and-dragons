# Lesson 6.2 — The turn — move up to your speed, take one action

> **Milestone 6 · Lesson 2 of 6**

## 🎯 Goal
Make the initiative order *mean* something: combatants take turns, one at a time, around and
around. This lesson builds the turn skeleton — states, a turn index, rounds — that every
remaining M6 lesson hangs flesh on. Only your hero really acts yet; everyone else politely
passes.

## 🧠 New idea: a state machine with *named* states — `from enum import Enum`

**The tabletop rule first.** On your turn you get two things: **movement** — up to your speed
in squares — and **one action** (attack, cast, dodge, help...). When you're done, the next name
on the initiative list goes. When *everyone* has gone, that's a **round** over (a round is about
six seconds of story time), and the top of the list starts round two. One wrinkle we're
simplifying: real 5e lets you split movement around your action — move three squares, attack,
move three more. Our lite rule is **move first, then act**. Simpler to build, and honestly how
most turns go anyway.

**Now the code idea.** Combat is a thing that is always in exactly one *mode*: waiting for the
current combatant to move, or waiting for them to pick an action. You met this shape in the
Frieren project as "game state"; the DM engine in M5 walks scene states too. Here we make it
explicit and give the states **names**, with Python's `Enum`:

```python
from enum import Enum

class TurnState(Enum):
    MOVING = 1
    CHOOSING_ACTION = 2
```

Why not just `state = "moving"`? Because a typo'd string (`"movign"`) is a silent bug that
fails weirdly later, while a typo'd `TurnState.MOVIGN` crashes instantly with a `NameError` —
loud and early. An Enum is a *closed list* of valid states: the program can only ever be in one
of the modes you named. Every `if self.state == TurnState.MOVING:` reads like the rulebook. This
is a **state machine**: named states + the rules for hopping between them — one of the most
load-bearing patterns in all of game programming, and the enum makes the machine visible.

The other half of the skeleton is embarrassingly small: a `turn_index` into the initiative list.
End of turn → `turn_index += 1`. Walked off the end → back to `0` and `round += 1`. That's the
whole wheel.

## 👀 See it

Say a round out loud with the strip from 6.1 in front of you: "Fern's turn — she moves up to 6
squares, takes one action, done. Goblin A's turn... Stark's... Frieren's... Sein's — round over,
round 2, top of the list." The loop you just spoke is `turn_index`, the wrap is the round
counter, and the two things Fern did are the two states. You've already run this machine in
your head; now type it.

## ⌨️ Your turn

1. In `src/combat.py`: the `TurnState` enum, plus `turn_index = 0`, `round = 1`, and
   `state = TurnState.MOVING` when a turn begins. A small `current()` helper that returns
   the combatant whose turn it is keeps the code readable everywhere.
2. **Movement, budgeted.** When the current combatant is the player's hero and the state is
   `MOVING`, reuse your M4 grid-movement code — but count: start the turn with
   `steps_left = hero.speed`, spend 1 per square, refuse to move at 0. Draw the remaining steps
   near the initiative strip ("Moves: 4").
3. **Actions.** Two `Button`s (M2's own): **Defend** — narrate it ("Stark raises his guard.")
   and end the turn; **End Turn** — just end the turn. Moving is optional — the player can act
   straight away — so show the buttons throughout their turn.
4. **Ending a turn**: advance `turn_index`, wrap → `round += 1` (narrate "— Round 2 —"), reset
   the new combatant's state and step budget, update the strip highlight.
5. **Everyone else auto-passes** for now: when the current combatant isn't the player's hero,
   narrate a line — "Frieren watches for an opening." / "The goblin snarls, waiting." — and move
   on. Allies wake up in 6.5, monsters in 6.6.
6. Watch several rounds go by. That's the skeleton — 6.3 gives the player a real action, 6.5
   and 6.6 replace the auto-passes.

**Hints**
- Exploration movement (M4) must be OFF during combat — one global "combat is running?" check
  where you handle movement keys, or the party walks mid-battle.
- Auto-passes resolving instantly makes rounds blur past. A small delay before an auto-pass
  turn ends — `pygame.time.get_ticks()`, the same trick as the M5 typewriter, *not*
  `time.sleep()` which freezes the whole loop — keeps the wheel legible.
- If the turn wheel spins twice on one click, you're advancing the turn in more than one place.
  Give yourself exactly one `end_turn()` method and make everything call it.
- `round` is also a Python built-in function name. Shadowing it as an attribute
  (`self.round`) is fine; just don't be surprised the name is taken elsewhere.

## ✅ Done when

The highlight walks the strip in initiative order, auto-passers narrate and pass, your hero
can move at most `speed` squares (the counter proves it) and Defend/End Turn hands play on,
and after the last combatant the round counter ticks up and the wheel starts again — for as
many rounds as you care to watch.

Tell Claude **"done with 6.2"**.

---
**Next:** Lesson 6.3 — The attack roll — d20 + modifier vs AC, then damage dice.
