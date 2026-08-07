# Lesson 8.1 — What a DM actually does: rulings, pacing, and DMing a scene for Claude

> **Milestone 8 · Lesson 1 of 6**

**No code in this lesson — on purpose.** Milestone 8 puts you in the DM's chair, and the chair
comes with a craft. You learn the craft first, the same way Milestone 0 made you *play* before
you coded: because everything you build in 8.2–8.6 is a tool for the skill you practice today.

## 🎯 Goal
Learn the five moves that make someone good behind the DM screen — then actually DM: a 10–15
minute scene right here in chat, with Claude as your player. The exact mirror of 0.4, chairs
swapped.

## 🧠 New idea: the DM is a craft, not a personality type

Here's the thesis of this whole milestone. You spent seven milestones automating the DM — and
`dm.gd` can *only* do what its data says. It cannot decide that a clever plan deserves to work.
The rules could be hard-coded precisely because rules are mechanical; what's left over is
**judgment**, and judgment is the actual job. Five moves cover most of it:

- **Rulings over rules.** A player tries something no rule covers. A good DM makes a fair, fast
  call and plays on; a bad one stops the table to search a rulebook. The game's momentum is worth
  more than a perfect answer — decide in seconds, note it, look it up after the session. (This is
  the one thing your app can never do, and exactly why human DMs stay special.)
- **Call for a check only when failure is interesting.** Never for opening an unlocked door.
  The 0.2 rule was *"dice when the outcome is uncertain"* — the DM's half of that rule is that
  uncertainty alone isn't enough: a failed roll must *change* something, or you shouldn't have
  asked for the roll.
- **Fail forward.** You wrote this into data in 6.1 — every `on_fail` led somewhere. Live, it's
  harder: the player fails and you must invent the *"and now…"* on the spot. Failure changes the
  situation; it never stops the story.
- **Pacing: rotate the spotlight, and answer with "yes, and" or "no, but."** Every player gets a
  moment — if one voice has had three, hand the next beat to someone else. And when a player asks
  for something, the two great answers are *"yes, and here's what it stirs up"* or *"no, but
  here's what you could do instead."* A flat "no" is a wall; walls stall tables.
- **Describe outcomes, not numbers.** The dice say *16 vs DC 12*; the DM says what the character
  *sees*. Your app narrates the math on purpose (it's teaching); a human DM narrates the world.
  Say the numbers when they're dramatic — the reveal of a DC, a natural 20 — and paint everything
  else.

## 👀 See it

A DM handling a player who goes off-script — annotations name the moves:

> **DM:** The rope bridge is out. On the far bank, a goblin sentry watches you, spear in hand.
> **Player:** I want to throw my rations across to it. A peace offering.
>
> *[Unscripted — no prep survives contact with players. Don't fight the surprise; build on it.]*
>
> **DM:** (thinking: does a thrown satchel even reach? …call it yes, the gap is short. And no
> check — an easy throw failing isn't interesting.) "The satchel arcs over and lands at its feet.
> It sniffs, torn between suspicion and hunger."
>
> *[Two rulings in five seconds. The game never stopped moving.]*
>
> **DM:** "Waving it over to *let you cross*, though — that's uncertain, and it matters. Give me
> a Charisma check, DC 12."
>
> *[A check called only because failure would change the situation.]*
>
> **Player:** …7. Ugh.
> **DM:** "It snatches the food and shrieks an alarm — but its mouth is full. You've got maybe
> ten seconds before anyone else understands the noise. What do you do?"
>
> *[Fail forward: worse situation, story still moving. And an outcome described — not "you got
> a 7, nothing happens."]*

## ⌨️ Your turn

1. Write a **one-line premise**. That's your entire prep — no outline, no stat blocks, no map.
   ("The party's cart breaks down outside a village where nobody will open their doors.")
2. Tell Claude: **"run my 8.1 scene — I'm the DM."** Claude plays one hero, honestly: declaring
   intent like 0.4 taught, asking rules questions mid-scene, and sometimes doing the genuinely
   unexpected. That's not sabotage — that's what players are *for*.
3. Run the loop from the other chair: describe the situation → listen to the intent → **decide**
   (ruling: does this need a check at all? if so, which ability, what DC — 0.2's ladder: 10 easy,
   12–13 medium, 15 hard) → describe the outcome vividly.
4. Make at least **two rulings** on things no rule covers. Keep them fast.
5. If a check fails — and with honest dice, one will — fail forward, out loud, in the moment.
6. Play until the scene reaches an ending: resolution, retreat, or glorious mess all count.

**Hints**
- Silence from your player is a cue, not a problem: *"What do you do?"* is the DM's oldest tool.
- Stuck on a ruling? Reach for "yes, and" or "no, but" — either one generates the next beat
  almost automatically.
- Don't pre-decide outcomes. Decide *stakes and DCs*, then let the dice tell you what happened —
  the same division of labor you coded into `Dice.check` and the campaign data.
- Keep a scrap of paper. Every time something feels hard mid-scene, one word on the paper. You'll
  want that list in a few minutes.

## ✅ Done when

The scene reached an ending, you made at least two rulings along the way — and you've debriefed
with Claude: what felt hard? Keeping pace? Inventing failure consequences? Describing instead of
adjudicating? **That list is the skill list for this milestone.** The next five lessons build the
machine — and the practice reps — that hand those skills to you.

Tell Claude **"done with 8.1"**.

---
**Next:** Lesson 8.2 — The crew arrives: guest heroes from your Work-Hub repo, over HTTP.
