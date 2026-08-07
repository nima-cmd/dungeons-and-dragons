# Lesson 0.4 — Play a scene on paper: Claude DMs, you play

> **Milestone 0 · Lesson 4 of 5**

## 🎯 Goal
Actually *play* D&D — a 10–15 minute mini-scene right here in chat, with Claude as DM and you
as your chosen hero. Everything from 0.1–0.3, live.

## 🧠 New idea: there is no script

This is the payoff of Session Zero — and the last lesson before code. One thing makes it
different from every game you've played on a screen: **there is no menu of options.** When
Claude describes the situation, you answer with intent, in plain words:

> "I want to listen at the door." · "I try to talk the goblin down." · "I look for another way
> around." · "I swing my axe."

Anything you can describe, you can attempt. Claude (as DM) will run the loop from 0.1: describe
→ you declare → dice if uncertain → narrate the outcome. Expect a couple of **checks** ("give
me a Wisdom check, DC 12" — that's 0.2's universal rule), and maybe one simple **attack roll**
(d20 + modifier vs a monster's AC — 0.3's elegant part, in action). No map, no initiative, no
speed — those wait for their own milestones. Your character sheet is the 0.3 table plus the
modifiers you computed.

Two table habits to start now:

- **Ask rules questions freely, mid-scene.** "Wait, why disadvantage?" is a great question *at
  the moment it happens* — the DM pauses, explains, play resumes. Every question you ask goes
  into the **Grimoire**, so your curiosity literally builds your reference book.
- **You can't play it wrong.** Failed rolls aren't punishment — they're plot. Some of the best
  moments at any table come from a natural 1.

Why this matters for the build: this scene is the exact experience `src/dm.py` has to
recreate. Playing it first means that when you code the DM engine in Milestone 5, you'll be
imitating something you've *felt*, not read about.

## 👀 See it

What the opening will feel like (yours will differ — that's the point):

> **Claude (DM):** Rain hammers the shutters of the Wayside Inn. The innkeeper slides a bowl of
> stew to you and nods at a hooded figure in the corner. "Been asking for someone capable," she
> mutters. What do you do?

From there it's yours. The scene has a shape (a hook, a complication, an ending) but no rails —
Claude improvises around whatever you try, and the whole thing wraps in a handful of loops.

## ⌨️ Your turn

1. Have your hero's numbers from 0.3 where you can see them (the table plus your modifier list).
2. Tell Claude: **"run my 0.4 scene"** — and play.
3. Declare actions as attempts ("I want to…"), roll when the DM calls for it (tell Claude to
   roll for you, or roll a real d20 if you own one — DM's table, your choice), and ask about
   any rule the moment it confuses you.
4. Play until the scene reaches an ending — resolution, retreat, or glorious mess all count.

**Hints**
- Stuck on what to do? Ask the DM, in character or out: "What do I see?" / "Can I get more
  detail on the corner figure?" Free information, no roll needed.
- Say *intent*, not mechanics: "I want to scare it off" beats "I roll Intimidation" — the DM
  picks the check. (You'll encode that same division of labor into the campaign JSON later.)
- If a roll fails, lean in. Narrate the fumble. That's the game.

## ✅ Done when

Your scene reached an ending and you made **at least two dice rolls** along the way.

Tell Claude **"done with 0.4"**.

---
**Next:** Lesson 0.5 — Set the table: a virtualenv, Pygame, and your first window.
