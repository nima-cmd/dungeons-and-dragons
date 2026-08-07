# Lesson 9.3 — CPU players: personality profiles make the party play itself

> **Milestone 9 · Lesson 3 of 6**

## 🎯 Goal
Give each hero a **story brain**: when the DM offers choices, a CPU hero picks one — in
character. `src/player_ai.py` is what fills the four player seats when you take the DM's
chair, and it makes Stark choose like Stark.

## 🧠 New idea: a story brain beside the combat brain

In 6.5 you built the party's **combat** brain (`src/ally_ai.py`): priority rules that pick
*actions in a fight*. Mode 3 needs a second, separate brain for *story choices* — when the DM
says "sneak past, or kick the door in?", someone has to answer. The mechanism:

- **Personality as weights.** Each hero's `personality` field (it's been sitting in the
  dataclass since 3.1) becomes a dict of trait weights, 0.0–1.0:
  ```python
  {"brave": 0.8, "cautious": 0.2, "kind": 0.7, "curious": 0.9}
  ```
- **Choices grow tags.** Campaign choices gain an optional `"tags": ["brave"]` — the author's
  label for what kind of choice it is. A choice can carry several tags, or none.
- **Score = personality · tags.** A hero scores each choice by summing their weights for its
  tags; an untagged choice gets a neutral base score (so it's pickable, never magnetic).
- **Plus a *little* jitter.** Add a small random number to each score before picking the max.
  Why: perfectly deterministic picks feel robotic (Stark takes the brave door every single
  time, forever); a little noise makes him *usually* brave — alive. Too much noise and the
  weights stop mattering — no character at all. The jitter should be small next to a typical
  weight (think a fraction of one trait), and it's a knob you'll tune by watching.

**Who answers?** Real tables have this problem too — its name is 9.1's spotlight rotation.
Keep a pointer into the party; each choice, the hero it points at decides, then it advances.
Everyone gets moments; nobody hogs the wheel. (*Your call* alternative: let the
highest-scoring hero decide each time — the choice goes to whoever cares most. More dramatic,
riskier for spotlight-hogging. Pick one, note why, you can switch later.)

**Table talk.** A pick nobody announces is invisible. Choices gain one more optional field —
`"say"`, an in-character line the chooser speaks through the NarrationLog:

> **Stark:** I say we take the fight to them.

Authored in campaign data, spoken by whoever picks it — cheap, and suddenly the party has a
voice at the table.

One more Mode-3 rule: CPU heroes **auto-roll their own checks**. It's the 5.4 flow with the
"Roll!" button skipped — resolve and narrate. The principle from 5.4 stands: only the
*human's* dice are sacred. Nobody waits for a button the computer would press itself.

## 👀 See it

The DM offers: *"The bridge is out. Wade the dark river (tags: brave), or backtrack an hour
to the ford (tags: cautious)?"* Spotlight pointer says Fern decides.

| | brave choice | cautious choice |
|---|---|---|
| Fern's weights | brave 0.4 | cautious 0.8 |
| jitter (this time) | +0.11 | +0.03 |
| **score** | **0.51** | **0.83** |

Fern backtracks — of course she does. But run it again on a lucky jitter after her `brave`
weight got a nudge, and one night she wades. That single unexpected pick is the entire reason
the jitter exists.

## ⌨️ Your turn

1. Create `src/player_ai.py` with a function that takes a hero and a list of choice dicts and
   returns the chosen index: sum weights over each choice's tags (neutral base when untagged),
   add jitter, return the best. Self-test block: score a hand-made choice pair for two heroes
   with opposite weights and print who picks what.
2. Wire it into the DM engine's choice state: if the deciding hero has
   `is_player_controlled=False`, call the picker (with a beat of delay so it reads as
   thinking, not teleporting) instead of waiting for a click. Add the spotlight pointer that
   advances per choice.
3. Speak the `"say"` line, if the chosen choice has one, through the NarrationLog in the
   chooser's name.
4. Auto-roll CPU checks: in 5.4's check state, skip the roll button for CPU heroes — roll,
   then narrate the result as usual.
5. Write the four starter personalities into `data/party/*.json` — **these are yours to argue
   with Claude about** (that argument *is* the lesson). Starting points on the table:

   | Hero | brave | cautious | kind | curious | the read |
   |---|---|---|---|---|---|
   | Stark | 0.9 | 0.3 | 0.6 | 0.2 | charges first, wonders later |
   | Frieren | 0.5 | 0.4 | 0.5 | 0.95 | unhurried; magic is *interesting* |
   | Fern | 0.4 | 0.8 | 0.6 | 0.5 | dutiful, checks twice |
   | Sein | 0.3 | 0.6 | 0.9 | 0.3 | kind, and would rather be at an inn |

   Does 0.9 brave feel like Stark, or does he need `curious` even lower? Tune, then tag a few
   Mode-1 choices (and add a `say` or two) so there's something to pick between.
6. Add an all-CPU debug toggle — a flag that marks *every* hero `is_player_controlled=False`
   for the session (a `--cpu` flag next to `--smoke` is the natural shape).

**Hints**
- `dict.get(tag, 0.0)` keeps unknown tags harmless — a campaign can invent `"greedy"` later
  without touching old heroes.
- The 6.5 trap, again, wearing a new hat: the spotlight pointer and any per-scene state are
  *session* state — they do **not** live on the shared party data or get saved into the party
  JSON. You learned this the hard way once; that's once more than you need.
- Jitter: `random.uniform(0, j)` — start with `j` around 0.2 and *watch*. If the party
  ping-pongs out of character, shrink it; if every run is identical, grow it.

## ✅ Done when

With the all-CPU toggle on, a Mode-1 stretch plays *itself*: the party argues through choices
in character (say-lines in the log, different heroes deciding), rolls its own checks, and two
runs of the same stretch don't make identical picks. You just watched your game play your
game.

Tell Claude **"done with 9.3"**.

---
**Next:** Lesson 9.4 — The DM screen: your live controls — narrate, call checks, spring encounters.
