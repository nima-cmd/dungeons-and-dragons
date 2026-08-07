# Lesson 9.1 — What a DM actually does: rulings, pacing, and DMing a scene for Claude

> **Milestone 9 · Lesson 1 of 6**

## 🎯 Goal
Learn the DM's actual job — not the rules (you know those now; you *coded* them) but the five
craft moves that make a table come alive — then DM your first real scene, with Claude in the
player's chair. **No code in this lesson.** This is the tabletop skill the rest of Milestone 9
builds tools for.

## 🧠 New idea: the DM is a craft, not a rulebook

Way back in 0.4 you sat in the player's chair while Claude ran the table. Milestone 9 is the
mirror. And here's the surprise: after eight milestones, you already know the *rules* side of
DMing cold — you built initiative, checks, DCs, attack rolls with your own hands. What's left
is the part that was never in the data files. Five moves:

1. **Rulings over rules.** A player tries something the rules don't cover ("Can I swing from
   the chandelier onto the ogre?"). A real DM doesn't stop the table to search a book — they
   make a fair, fast call ("Sure — Dexterity check, DC 13, land it and your attack has
   advantage") and play continues. A fair fast call beats a perfect slow one, *every time*.
   Notice: our app can't do this. Every rule in it is hard-coded — that's exactly why human
   DMs stay special, and why Mode 3 puts one back at the table.

2. **Call for a check only when failure is interesting.** An unlocked door needs no roll — they
   open it. A locked door with a patrol coming? *Now* the dice matter. If you can't imagine an
   interesting failure, don't ask for the roll; just say yes and keep moving.

3. **Fail forward, live.** You wired this into campaign data in 5.4 — every failed check
   branched *somewhere*, never into a wall. As DM you do it in real time: a failed Perception
   check doesn't mean "nothing happens," it means the ambush gets the drop on them. Failure
   changes the situation; it never stops the story.

4. **Pacing: rotate the spotlight.** Watch who hasn't done anything lately and hand them a
   moment ("Fern, you're closest to the whisper — what do you do?"). And when a player pitches
   something wild, reach for **"yes, and"** (it works, plus a twist) or **"no, but"** (that
   won't work, but here's a door). Flat "no" kills the momentum that makes the game.

5. **Describe outcomes, not numbers.** The dice are your engine, not your narration. Not
   "you got a 17, that beats AC 13, 6 damage" but "your axe bites through the shield rim —
   the goblin staggers back, bleeding." Players should *feel* the mechanics working without
   staring at them. (Your NarrationLog has been modeling this since Milestone 5.)

## 👀 See it

A DM (bold) handles a player going fully off-script. Bracketed notes name each craft move:

> **DM:** The warehouse door hangs open. Inside, crates — and snoring.
> **Player:** I want to stack crates quietly and climb to the rafters above the snorer.
> *[Nothing in any prep says "rafters." No panic — this is a ruling.]*
> **DM:** You can. The stacking is easy — *[unlocked door: no roll for the boring part]* —
> but climbing quietly over a sleeping guard is worth a Dexterity check, DC 12.
> *[Ruling made in one breath: ability, DC, done. Failure would be interesting — so roll.]*
> **Player:** …a 9. Ugh.
> **DM:** Your boot scrapes; the snoring stops. He hasn't seen you — you're in the shadows,
> he's upright and listening. What do you do? *[Fail forward: the situation changed, the
> story didn't stop. And the spotlight bounces straight back to the player.]*
> **Player:** Can I throw my last apple across the room?
> **DM:** Yes — and it bursts against a crate; he lurches off toward the sound, grumbling.
> The rafters are yours. *[Yes, and. Outcome described — no numbers said aloud at all.]*

One premise line, zero prep for rafters or apples, five craft moves. That's the job.

## ⌨️ Your turn

This is the mirror of 0.4: **you DM, Claude plays.** Claude will play one hero honestly — real
decisions, sometimes the unexpected thing, no going easy on you.

1. Prep exactly **one line** — a premise, nothing more. ("A shrine's lantern has gone out and
   something in the crypt below is humming.") Resist prepping outcomes; that's the whole
   exercise.
2. Tell Claude: **"run my 9.1 scene — I'm the DM, you play."** Claude picks a hero and opens
   with "what do I see?" — from there, you run the loop from 0.1, from the other chair:
   describe → Claude declares → you decide if dice are needed → narrate the outcome.
3. Aim for a 10–15 minute scene with a shape: a hook, a complication, an ending.
4. When Claude tries something you didn't imagine (it will happen), make a ruling out loud:
   which ability, what DC, what failure would mean. Fast and fair beats perfect.

**Hints**
- Stuck on a DC? Steal your own ladder from 0.2: easy 10, medium 13, hard 16. Say it and move.
- Claude asks "can I…?" — your first instinct should be "yes, and" or "no, but." Count your
  flat "no"s afterward; a good scene has almost none.
- Silence after your narration? End descriptions the way Claude did in 0.4: "What do you do?"
  It's the DM's spotlight-passing machine.

## ✅ Done when

Your scene reached an ending, you made **at least two rulings** for things no rulebook covers —
and then you debrief with Claude: what felt hard? (Ad-libbing narration? Calling checks on the
fly? Springing complications?) Keep that list. It is, almost item for item, the list of tools
the rest of this milestone builds into the DM screen.

Tell Claude **"done with 9.1"**.

---
**Next:** Lesson 9.2 — The crew arrives: guest heroes from your Work-Hub repo, over HTTP.
