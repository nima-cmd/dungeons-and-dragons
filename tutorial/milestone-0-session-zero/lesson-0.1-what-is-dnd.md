# Lesson 0.1 — What D&D actually is: the DM, the players, the loop of play

> **Milestone 0 · Lesson 1 of 5**

## 🎯 Goal
Understand the one loop that *is* Dungeons & Dragons — because that loop is exactly what our
app's DM engine will be, in code.

## 🧠 New idea: D&D is a conversation with rules

There's no board with a fixed path, no deck of cards, and no way to "win D&D." A game of D&D is
a conversation between two roles:

- **The Dungeon Master (DM)** — one person who describes the world, plays every monster and
  villager, and decides what happens next. Not an opponent — more like a referee-narrator.
- **The players** — everyone else, each playing one hero. They don't pick from a menu; they say
  what their hero *tries* to do, in plain words.

The conversation runs in a loop:

1. **The DM describes** the situation. ("The door is locked. You hear growling behind it.")
2. **A player declares an attempt.** ("I want to pick the lock.")
3. **If the outcome is uncertain, dice decide.** The DM calls for a roll; the player rolls.
4. **The DM narrates the result** — success or failure, both push the story forward.
5. Back to step 1, with the world changed.

That loop is the entire game. Everything else — character sheets, monsters, combat — plugs into
one of those four steps. And here's why it matters for *this* project: our `scripts/dm.gd`
engine will literally be this loop as a state machine — narrate → offer choices → resolve
checks → narrate the outcome → next scene. Learn the loop now, code it in Milestone 4.

Three words you'll hear constantly, from big to small:

- **Campaign** — the whole ongoing story, played across many sessions (our tutorial campaign is
  a mini one: three acts).
- **Adventure** — one complete quest inside a campaign, with a beginning and an end.
- **Encounter** — one scene inside an adventure: a fight, a trap, a tense negotiation.

## 👀 See it

One full trip around the loop, at an imaginary table (DM plus two players):

> **DM:** The cellar stairs end at a heavy oak door, swollen shut with damp. Something skitters
> on the other side.
> **Ana (playing a fighter):** I put my shoulder into it and shove.
> **DM:** It's wedged tight — that's a Strength check. Roll a d20 and add your Strength modifier.
> **Ana:** *(rolls)* 14, plus 3… 17!
> **DM:** The door bursts open in a spray of splinters. Inside: three rats the size of dogs,
> eyes glinting. They freeze, staring at you.
> **Ben (playing a wizard):** Before they move — I raise my staff and light the tip, bright as I
> can, to scare them back.
> **DM:** Ooh, nice. That's uncertain too — let's see how intimidating a glowing stick really is…

Notice: nobody chose from a list. Ana invented "shove the door," Ben invented "scary light." The
DM turned uncertainty into a dice roll (step 3), then narrated the world changing (step 4).
Numbers like "DC" and "modifier" get their full lesson next — for now, just feel the rhythm.

## ⌨️ Your turn

No code, no files — this lesson is a conversation.

1. Read the table dialogue above again, and find each of the four loop steps in it.
2. In chat, explain the loop back to Claude **in your own words** — as if teaching a friend who's
   never heard of D&D. Claude will gently correct anything that drifted.
3. Tell Claude which of the four heroes **you** want to play as for this whole project:
   **Stark** (fighter — up front, big axe), **Frieren** (wizard — powerful offensive magic),
   **Fern** (wizard apprentice — quick, precise magic), or **Sein** (cleric — keeps everyone
   standing). The other three become your AI-controlled party later. **Your call — no wrong
   answer**, and you'll play this hero in lesson 0.4's paper scene.

**Hints**
- If "campaign vs adventure vs encounter" feels slippery: TV series → episode → single scene.
- Stuck explaining the loop? Start from "the DM describes…" and just walk the four steps.

## ✅ Done when

You've explained the loop to Claude in your own words and named your hero.

Tell Claude **"done with 0.1"**.

---
**Next:** Lesson 0.2 — The d20 core: checks, DCs, advantage & disadvantage.
