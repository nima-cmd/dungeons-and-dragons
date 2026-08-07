# Lesson 7.2 — Act II — into the dungeon (exploration meets combat)

> **Milestone 7 · Lesson 2 of 4**

## 🎯 Goal
Marry the script to the map: Act II plays out inside the dungeon you painted in 4.2, with scenes
that fire when rooms reveal, the campaign's first fight, a locked door with two answers, and a
potion the party can actually drink in combat.

## 🧠 New idea: the map talks to the script — triggers and flags

Act I was a scene chain: each scene named the `next`. In a dungeon that breaks down — the
*party* decides where to walk, so the script can't know what comes next. The map has to talk to
the DM. Two small tools, one theme — **the world remembers**:

- **Trigger scenes.** Your M4 exploration already announces events — a room revealed from fog,
  a door opened, a chest looted. In 4.4/4.5 those went into an event queue. Now the DM
  *listens*: a scene can carry a trigger instead of sitting in a chain —
  ```json
  { "id": "act2_entrance", "trigger": {"room": "Entrance Hall"}, "narration": "..." }
  ```
  — and it fires the first time that room reveals. Chest and door events work the same way.
  This is exactly how published adventures are written, by the way: a map, and a book of
  numbered entries keyed to it — *"When the characters enter area 3, read the following."*
  You're building the machine that reads the book.
- **Flags.** Your 7.1 choice that "echoes later" needs somewhere to live. A flag is a named
  fact the DM remembers: a choice or scene with `"sets_flag": "took_the_key"` drops it into a
  set; a choice with `"requires_flag": "took_the_key"` only appears if it's there. About six
  lines in `src/dm.py`, and suddenly the past can reach the present. This is the second
  choices-matter tool — the first was branching (5.3); flags let a branch *rejoin* and still
  be remembered.

And the act's centerpiece is a rule of DM craft worth tattooing somewhere: **every obstacle
gets two answers.** A locked door with one key is a place the game can strand itself (the
tabletop version of a crash). A locked door with a key *somewhere* **or** a STR check to force
it is a place the party makes a decision. Two answers, minimum, always.

## 👀 See it

Open your `data/maps/` sidecar JSON from 4.2 and look at your room names — those strings are
about to become scene triggers, so the names must match *exactly*. Then sketch Act II on paper
as published modules do: your map, with a number scrawled in each room and one line of what
happens there. Two goblins go **mid-dungeon** — not the first room (let exploration breathe
first), not the last (that's Act III's).

## ⌨️ Your turn

1. **Glue — trigger scenes.** In `src/dm.py`, teach the DM to listen: each frame, drain the M4
   event queue; for a first-reveal room event, find an unplayed scene whose
   `trigger.room` matches and play it. Chest/door events likewise (e.g. `{"chest": ...}`).
   Keep a "already fired" set so a trigger scene plays exactly once.
2. **Glue — flags.** `self.flags = set()` in the DM; on scene/choice `sets_flag`, add; when
   listing choices, skip any whose `requires_flag` isn't in the set. ~6 lines.
3. **Write the rooms.** A short entry narration per room — **two sentences**. In Act I you had
   the stage to yourself; here the player is mid-exploration and wants to *move*. Save one
   room's description for something quietly telling about what this ruin used to be — if that's
   the story you're telling.
4. **The first encounter.** Two goblins, mid-dungeon, via the scene `encounter` field wired to
   your map's encounter data — plus an after-combat narration scene (the fight ended; the
   *story* should notice).
5. **The locked door, two answers.** One door locked (4.5's door machinery): opened by a key
   found in a side room (a flag!) *or* forced with a STR check. Failing the STR check? Fail
   forward — noise, attention, a cost — never a full stop.
6. **The chest & the potion — the act's big glue** (~20 lines, and Claude will pace you
   through it): a chest holds a Healing Potion. Give the party a shared inventory count; add a
   **Use Potion** action to the combat menu when the count is above zero — heals `2d4+2`
   (there's a function in `src/dice.py` that speaks that dialect), uses the turn's action,
   decrements the count.
7. **One WIS (Perception) check** somewhere — success reveals something optional-but-sweet:
   a hidden nook, a mural, a second potion, a scrap of the ruin's past. Your call what;
   "optional" means failing costs nothing but the sweetness.
8. **Play Act II fully.** Then play it *again* and open the locked door the other way.

**Hints**
- Triggers not firing? Print the room events as they're drained and compare strings — a
  trailing space or case mismatch between the map sidecar and the campaign JSON is the classic.
- A trigger scene interrupting mid-typewriter: decide the simple rule (queue it until the
  current scene finishes) rather than the clever one.
- Where does inventory live? Somewhere both the DM (chest loot) and combat (Use Potion) can
  reach — you have a couple of reasonable choices; talk it through with Claude before typing.
- Healing has a ceiling: don't let `hp` climb past `max_hp` — `min()` is the tool.
- The tabletop version: a Healing Potion is 2d4+2 in real 5e too, and drinking one costs an
  action. You're implementing the actual rule — rule-card material.

## ✅ Done when

Walking Act II fires each room's scene once, the goblin fight breaks out mid-dungeon and the
story resumes after it, the Perception check pays its optional sweetness, Use Potion heals for
2d4+2 in combat and the count goes down — and across two runs you've opened the locked door
**both** ways.

Tell Claude **"done with 7.2"**.

---
**Next:** Lesson 7.3 — Act III — the boss, the treasure, level 2.
