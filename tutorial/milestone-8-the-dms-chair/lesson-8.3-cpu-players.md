# Lesson 8.3 — CPU players: personality profiles make the party play itself

> **Milestone 8 · Lesson 3 of 6**

## 🎯 Goal
The party learns to play *without you*: a story brain (`scripts/player_ai.gd`) that picks
choices by personality, heroes who roll their own checks, and table talk in the log — so in
Mode 3, all four seats across from the DM screen are genuinely occupied.

## 🧠 New idea: a story brain — the ally AI grows a personality

Your heroes already have a **combat brain**: 5.5's priority rules decide what to do in a fight.
But when the DM offers a *story* choice — force the door or search for another way? — a CPU hero
just stares. Combat has an optimal move; stories don't. At a real table, players don't ask
"what's optimal?" — they ask **"what would my character do?"** Stark takes the fight to them
*because he's Stark*. That's the thing we encode today.

**Personality as data.** Each hero gets weights — how strongly they lean toward kinds of action:

```gdscript
@export var personality: Dictionary = {}    # e.g. {"brave": 0.9, "cautious": 0.1, ...}
```

**Choices get tags** — an optional field, exactly like `choices` itself was optional in 4.3:

```json
{ "text": "Take the fight to them", "next": "ambush", "tags": ["brave"],
  "say": "I say we take the fight to them." }
```

**The picker scores and chooses.** For each choice: start from a neutral base, add the hero's
weight for every tag it carries, then add a *little* randomness:

```gdscript
var score := 1.0                              # untagged choices score this — neutral, pickable
for tag in choice.get("tags", []):
    score += me.personality.get(tag, 0.0)
score += randf_range(0.0, 0.4)                # the noise — tune this number at the table
```

Highest score wins. **The noise is a design decision, not sloppiness.** Zero noise means Stark
picks the brave option every single time — a lever, not a character, and every all-CPU
playthrough is identical. A *little* noise means he usually charges but occasionally hesitates —
which reads as a person. Too much noise and the weights drown; personality vanishes. This
weighted-choice-plus-jitter trick is all over shipped games, and 0.4 alluded to why: a *little*
unpredictability is what "alive" feels like.

**And checks?** 4.4's design rule was that the app never rolls the *player's* check. Look at the
rule's real spine: never take the human's dice away. CPU heroes aren't humans — they roll their
own, no tray, no button — but 5.5's legibility rule still governs: narrate the full math, every
time. The table always sees the dice; it just doesn't wait for a hand that isn't there.

## 👀 See it

The moment we're building toward, in the log — nobody at the keyboard:

> The DM offers: *Take the fight to them* / *Wait and watch from the treeline*.
> **Stark:** "I say we take the fight to them."
> Something about this hallway feels wrong... **Fern** rolls Wisdom: 11 + 2 = **13** vs DC 12 —
> she spots the tripwire.

Stark scored `1.0 + 0.9 (brave) + noise` against `1.0 + 0.1 (cautious) + noise`. He'll charge
nine times in ten — and the tenth time, he'll surprise you. Both feel like Stark.

## ⌨️ Your turn

1. Add `@export var personality: Dictionary` to `scripts/hero.gd`, then fill all four party
   `.tres` files in the inspector. Starting points — **tune them with Claude until each one
   feels right to you; this is your table**:

   | Hero | brave | cautious | kind | curious |
   |---|---|---|---|---|
   | **Stark** | 0.9 | 0.1 | 0.6 | 0.2 |
   | **Frieren** | 0.5 | 0.4 | 0.5 | 0.9 |
   | **Fern** | 0.4 | 0.8 | 0.6 | 0.4 |
   | **Sein** | 0.3 | 0.6 | 0.9 | 0.3 |

2. Create `scripts/player_ai.gd` with `choose(hero: Hero, choices: Array) -> Dictionary` — the
   scoring loop from 🧠, returning the winning choice. Like 5.5's brain: it reads data and
   returns a decision; it touches no nodes and *does* nothing.
3. Wire it in on the UI side, where `offer_choices` arrives (4.3): if the deciding hero is
   CPU-controlled, skip building buttons — after a short beat, call **the same function the
   button handler calls** with the AI's pick. One path through the engine, two sources of
   decisions. (Remember that theme; 8.4 is built on it.)
4. **Who decides?** Four CPU heroes, one choice. Simplest with real DM craft behind it:
   **rotate the spotlight** — 8.1's pacing rule, encoded. Keep an index, advance it per choice,
   every hero gets moments. *(Your call — alternative: let the hero with the strongest opinion
   — the highest top score — speak up. Chattier, less fair. Pick one, note why.)*
5. **Table talk:** when a CPU hero picks a choice that has a `"say"` line, put it in the log in
   their voice — `Stark: "I say we take the fight to them."` — before the story moves. No `say`?
   Narrate the pick plainly ("Stark chooses: take the fight to them."). Then go back through the
   tutorial campaign and give its choices `tags` and `say` lines — one line per choice. You're
   writing dialogue for your own party; small beats, 6.1 style.
6. **Checks:** when `check_requested` fires for a CPU hero, resolve it through 4.4's exact flow
   minus the tray — wait a suspense beat, then call the resolve step directly. Full math in the
   narration, always.
7. Add a debug **all-CPU toggle** (a simple `var` or a menu checkbox): every hero is treated as
   CPU for choices and checks. Don't write it into the `.tres` files — that's the 6.4 resource
   trap; treat it at runtime.
8. Verify: toggle all-CPU, start the tutorial campaign, hands off. Watch the party talk and roll
   its way through a stretch of Act I. Run it twice — the noise should occasionally send the
   story somewhere else.

**Hints**
- The suspense beat is one line: `await get_tree().create_timer(0.8).timeout`. Instant CPU
  decisions read as glitches; a beat reads as thought. (Pacing, again.)
- `choice.get("tags", [])` and `personality.get(tag, 0.0)` — defaults everywhere mean untagged
  choices and unlisted traits just work. Same defensive habit as `scene.get("map_visible", true)`
  in 6.1.
- Stick to the four canonical tags for now (brave / cautious / kind / curious). New tags are
  cheap later — the picker never needs to change, only data. You know why that matters by now.
- If the party feels samey, widen the *spread* of their weights before touching the noise —
  0.5-across-the-board heroes are indistinguishable at any noise level.

## ✅ Done when

With the all-CPU toggle on, a stretch of the tutorial campaign plays itself: heroes take turns
speaking up on choices (with their `say` lines in the log), roll their own checks with the math
narrated, and a second run doesn't perfectly repeat the first. The party plays without you —
which is exactly what the DM's chair requires.

Tell Claude **"done with 8.3"**.

---
**Next:** Lesson 8.4 — The DM screen: your live controls — narrate, call checks, spring
encounters.
