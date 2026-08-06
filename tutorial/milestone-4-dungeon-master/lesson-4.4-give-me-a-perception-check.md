# Lesson 4.4 — "Give me a Perception check": checks branch the story

> **Milestone 4 · Lesson 4 of 5**

## 🎯 Goal
Scenes can now demand a dice check — the DM asks, *you* physically roll, and the story branches
on the result. This is the describe → attempt → **roll** → narrate loop from 0.1, complete for
the first time.

## 🧠 New ideas: the check flow, and `match`

**The tabletop side first.** A DM never gives away *"you notice the tripwire"* for free. They
say: **"Give me a Perception check."** Perception runs on Wisdom, so you roll a d20, add your
WIS modifier, and the DM compares the total against a DC they chose (and often keep secret until
the roll lands). Beat it: you spot the wire. Miss it: the story goes the other way — a failed
check isn't a dead end, it's a *different scene*. In our data:

```json
{
    "id": "dark_hall",
    "narration": "Something about this hallway feels wrong...",
    "check": { "ability": "WIS", "dc": 12, "on_success": "spot_wire", "on_fail": "sprung_trap" }
}
```

**One design rule worth spelling out:** the app never rolls the player's check for them. The DM
engine *asks*, then waits for the player to click Roll — the app just does the math afterwards.
That tactile beat — *my* dice, *my* result — is the feeling of the real table, and we protect it.

**The code needs one lookup you don't have yet:** the JSON says `"WIS"` (a String), but your
`Hero` resource stores six separate score properties. Bridging strings to values is what
GDScript's **`match`** statement is for — new syntax, like a `switch` in other languages or a
tidier if/elif chain:

```gdscript
func ability_score(ability: String) -> int:
    match ability:
        "STR": return strength
        "WIS": return wisdom
        _:     return 10          # "_" is the catch-all — anything unmatched lands here
```

(Property names are whatever *you* named them in 2.1 — one arm per ability, six in all.)

From score to check you already own every piece: your modifier math from M2
(`(score - 10) / 2`, rounded down), and `Dice.check(modifier, dc)` from 1.3 — which returns the
whole story of the roll, exactly so a moment like this one can narrate it.

## 👀 See it

The full flow, by hand: `enter_scene("dark_hall")` narrates the setup, sees `check`, and emits a
new signal — `check_requested` — instead of choices or Continue. The UI shows the **dice tray**
(your M1 scene, placed *inside* `adventure.tscn` — instancing a scene within a scene, just like
tokens in Frieren). You click Roll. The engine finds your hero's WIS score → modifier `+2` →
`Dice.check(2, 12)` → say the roll came up 14: total 16, success. The DM narrates
*"You rolled 14 + 2 = 16 vs DC 12 — success!"* and enters `spot_wire`. On another run the d20
says 7, and you're off to `sprung_trap` instead.

## ⌨️ Your turn

1. In `scripts/hero.gd`, add `func ability_score(ability: String) -> int` using `match`, all six
   abilities. Verify it headless before wiring anything: a temporary script printing a few
   lookups on a loaded party member (`load("res://data/party/...")`), e.g. Frieren's `"INT"`
   should print 17.
2. Give the DM the player's hero: load the party in `dm.gd` (or hand it over from the adventure
   script) and keep the one whose `is_player_controlled` is `true`.
3. Add a check scene to the campaign JSON (the `check` shape from 🧠, plus scenes for both
   outcomes). DC 12 against a +2 modifier fails often enough to test both branches quickly.
4. In `dm.gd`: declare `signal check_requested(check: Dictionary)`; in `enter_scene`, emit it
   when the scene `has("check")`.
5. Instance your M1 dice-tray scene into `adventure.tscn`'s UI, hidden by default. On
   `check_requested`: show it. When its Roll button fires during a check: hide it and ask the DM
   to resolve.
6. Write the resolve step in `dm.gd`: ability → score → modifier → `Dice.check(...)` → emit
   `narrate` with a result line built from the check Dictionary (roll, modifier, total, DC,
   success — it's all in there) → `enter_scene` the matching branch.
7. Run it several times until you've *seen* both branches.

**Hints**
- Integer division trap (you dodged it in M2 — same trap here): `(score - 10) / 2` on ints
  truncates toward zero, which is wrong for score 9 and below. If your M2 modifier helper
  already handles it (`floor()` over floats), call that — don't write the math twice.
- The tray's Roll button now serves two masters (free-rolling from M1, answering checks). A
  small `var pending_check` on the UI side — set when a check arrives, cleared after — keeps
  them straight.
- Building the result line: `String.format()` or `%` formatting both work; even plain
  concatenation is fine. Say the DC out loud in it — the reveal after the roll is part of the
  drama.
- Keep the temporary `print("→ scene: ", id)` from 4.2 alive; watching branch ids flip between
  runs is the fastest proof both paths work.

## ✅ Done when

Hitting the check scene shows the dice tray and waits; clicking Roll narrates something like
*"You rolled 14 + 2 = 16 vs DC 12 — success!"*; and across several runs you've reached **both**
outcome scenes.

Tell Claude **"done with 4.4"**.

---
**Next:** Lesson 4.5 — Rule cards: the teaching layer that pops up when a new rule appears.
