# Lesson 5.2 — The turn: move up to your speed, take one action

> **Milestone 5 · Lesson 2 of 6**

## 🎯 Goal
Turns actually *pass*: combat walks the initiative order, your hero moves a limited number of
squares and takes one (placeholder) action, everyone else politely passes, and rounds tick over.

## 🧠 New idea: a turn is a budget — and a state machine tracks whose it is

Tabletop first. On your turn you get two things: **movement up to your speed** (in squares, on
our map) and **one action** — attack, cast, help, hide, whatever. Then the next creature in
initiative goes. When the last one has gone, the **round** ends and the order starts over. That's
the whole heartbeat of D&D combat. (Real 5e lets you *split* movement around your action — walk
three squares, attack, walk three more. We simplify to move-then-act for v1; worth knowing the
table version is looser.)

In code, "whose turn is it and what are they allowed to do right now?" is a job for a
**state machine**: one variable that names the current *mode*, and code that only reacts when
it's in the right mode. You met this shape in the Frieren battle logic — now you'll build one
deliberately:

```gdscript
enum TurnState { WAITING_FOR_MOVE, WAITING_FOR_ACTION }
var state := TurnState.WAITING_FOR_MOVE
```

An enum is a named set of allowed values — self-documenting, typo-proof (compare stringly-typed
`state = "waiting_fro_move"`, which fails silently). Alongside it: an index walking the
initiative array. Index past the end? Wrap to 0 — that *is* a new round. This little machine is
the skeleton every remaining lesson in M5 hangs flesh on.

## 👀 See it

One round, as the log should read when you're done:

> **Round 1.** Frieren's turn — move up to 6.
> *(you walk 4 squares, press Defend)* Frieren braces, watching the shadows.
> The goblin shifts its weight and waits. The goblin snarls but holds back.
> Stark eyes the enemy and waits. Sein murmurs a prayer and waits. Fern waits, wand raised.
> **Round 2.** Frieren's turn — move up to 6.

Only the player acts. Everyone else auto-passes with a narrated line — they get brains in 5.5
and 5.6.

## ⌨️ Your turn

1. In `combat.gd`: the `TurnState` enum, a `state` variable, `turn_index := 0`, and
   `round_number := 1`.
2. A `begin_turn()` function: look up `combatants[turn_index]`. If it's the player's hero
   (`is_player_controlled` — it's on your Hero resource for exactly this moment), enter
   `WAITING_FOR_MOVE` and reset a `steps_left` budget from the hero's `speed`. Anyone else:
   narrate a one-line pass and advance.
3. An `advance_turn()` function: `turn_index += 1`; if it walked off the end, wrap to 0, bump
   `round_number`, and narrate *"Round 2 begins."* Then `begin_turn()` again.
4. **Budget the movement.** Reuse your M3 grid-step code, but during combat it moves the
   *current hero's* token and each step costs one from `steps_left`; at 0, steps stop landing.
   Movement is optional — the player can act without spending any of it (that's the real rule).
5. Show the budget in the UI: a small label — `Move: 4/6` — updated every step.
6. Two buttons near the dice tray (an `HBoxContainer` — exact spot is your call): **Defend** and
   **End Turn**. Defend just narrates for now (*"Stark raises his shield"*) and ends the turn —
   it's a placeholder action so the turn shape is complete before attacks exist. End Turn
   advances without acting.
7. Once movement is spent (or an action is taken), you're in `WAITING_FOR_ACTION` /
   done — make sure a finished hero can't keep walking.

**Hints**
- Your exploration movement code must *not* fire during combat (and combat movement must not
  fire outside it). The state machine is the tool: check the mode before reacting to input.
  An `in_combat` flag on the adventure scene is a fine switch.
- Highlight the tracker's current row inside `begin_turn()` — one place, always correct.
- Auto-passing everyone instantly makes the log blur past. A short
  `await get_tree().create_timer(0.6).timeout` between NPC turns keeps it readable — and feels
  like the table taking a breath.
- Watch the wrap: `turn_index` must reset *before* you read `combatants[turn_index]` again.

## ✅ Done when

Running the encounter: the log shows turns in exactly the initiative order from 5.1, your hero
cannot walk further than their speed, Defend and End Turn both pass the turn along, and after the
last combatant the log announces the next round. (Headless check: prints show NPC turns cycling
and rounds incrementing; the player's turn waits for input — that pause is the state machine
doing its job.)

Tell Claude **"done with 5.2"**.

---
**Next:** Lesson 5.3 — The attack roll: d20 + modifier vs AC, then damage dice.
