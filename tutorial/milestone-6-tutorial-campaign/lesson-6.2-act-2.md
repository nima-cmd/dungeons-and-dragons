# Lesson 6.2 — Act II — into the dungeon (exploration meets combat)

> **Milestone 6 · Lesson 2 of 4**

## 🎯 Goal
Marry the campaign script to your painted map: rooms narrate when entered, the first fight
springs, a locked door has two solutions, and a chest holds a healing potion the party can
actually drink.

## 🧠 New ideas: map-triggered scenes, and two solutions to every obstacle

In Act I the DM drove: each scene named its `next` and the story marched. In Act II **the player
drives** — they walk the map wherever they like, and the script *responds*. At a real table this
is the DM's boxed text: the module says *"When the characters enter the crypt, read the
following…"* and the DM waits until they actually do. In data, that's a **trigger** — a scene
with no place in the `next` chain, waiting for a map event instead:

```json
{ "id": "entrance_hall", "trigger": { "room": "Entrance Hall" }, "narration": "..." }
{ "id": "the_old_chest", "trigger": { "interact": "chest_1" }, "narration": "...", "next": "..." }
```

**Engine glue, in two small pieces:** your fog-of-war from 3.4 already knows the moment a room is
revealed — make it announce that with a signal carrying the room's name (if rooms don't have
names yet, give them names — they're about to matter). Your doors and chests from 3.5 already
emit `interacted`. In `scripts/dm.gd`: when the campaign loads, index every scene that has a
`trigger`; connect to both signals; when an event matches an unplayed trigger scene, play it.
Keep a set of already-played ids — walking back into the entrance hall must not replay its
narration (the DM reads boxed text *once*).

And the act's craft rule, one of the oldest in dungeon design: **every obstacle needs at least
two solutions.** A locked door with exactly one key is a dead end wearing a disguise — the
player who misses the key room is stuck, and stuck isn't fun. Ours will open two ways: a key
found in a side room, *or* brute force (a STR check). Notice this is 6.1's "fail forward"
generalized from checks to *space*.

That door needs the game to *remember* whether the key was found. In 6.1 choices mattered by
**branching**; here's the second tool — **flags**. Tiny glue in `dm.gd`: a `flags: Dictionary`,
scenes may carry `"sets_flag": "has_key"`, and a choice may carry `"requires_flag": "has_key"` —
when building choice buttons, skip any whose flag isn't set. About six lines, and suddenly your
data can remember.

## 👀 See it

Open your painted dungeon from 3.2 and look at it as an *author*: which room is the threshold?
Which is the mid-point where the first fight belongs? Which side room earns its detour (that's
the key room)? Sketch over your map on paper — every room gets a name and one sentence of
purpose. Rooms with a purpose write their own narration.

## ⌨️ Your turn

1. **Glue: triggers.** Room-reveal signal (name it something honest like `room_revealed(room_name)`)
   and the `trigger` handling in `dm.gd`, including the played-once set. Wire `interacted` the
   same way. Test with one throwaway scene before writing real content.
2. **Glue: flags.** The `flags` dictionary, `sets_flag`, and `requires_flag` on choices.
3. **Write the room-entry scenes** — one per room, **two sentences each**. Shorter than Act I on
   purpose: the player is mid-exploration and wants to keep moving. Boxed text earns its brevity.
4. **The first encounter:** 2 goblins in a mid-dungeon room — a room-triggered scene whose
   `encounter` field starts combat (the 4.2 scene shape), then an after-combat scene. The fight
   itself is drama; the narration after it is *breath* — one beat of what the goblins' presence
   here means.
5. **The locked door:** interacting with it offers "force it" (STR check — Stark's moment?) and,
   only if the key was found, "use the key" (`requires_flag`). The key lives in a side room;
   finding it `sets_flag`. Fail forward on the STR check: a failed shove can cost something
   (noise? a scraped shoulder — narration only) but a retry stays possible, or route them toward
   the key.
6. **The chest and the potion** — the milestone's biggest glue, ~20 lines, guided. The tabletop
   rule first: a **Potion of Healing** restores **2d4 + 2** HP, and drinking one costs your
   **action** — that's real 5e, no simplification at all for once. Then the code, in three parts:
   a party potion count (an `int` where your combat/party state lives), the chest's scene adding
   one, and a **Use Potion** action in the combat UI — visible when the count is above zero,
   heals `Dice.roll_notation("2d4+2")`, spends the action, decrements the count. Work through it
   with Claude piece by piece.
7. **One WIS (Perception) check** somewhere quiet, revealing something optional-but-sweet — a
   secret nook, a lore note, a scratched name that means something later. **Your call** what it
   reveals — this is pure author's privilege.

**Hints**
- Trigger scenes usually have no `next` for room flavor (narrate and return control), but *can*
  have one when they should chain into choices or a fight. Let each scene decide.
- If a trigger fires twice, your played-once set isn't being checked — or the fog signal fires
  on every step inside the room instead of on reveal.
- Room names must match **exactly** between map data and JSON — case-sensitive, like node paths.
- Balance note for the potion: 2d4+2 averages 7 — a downed-adjacent hero back in the fight.
  One potion in Act II is plenty; you'll tune in 6.3.

## ✅ Done when

You can walk Act II end to end: rooms narrate on first entry only, the goblin fight triggers and
resolves into after-combat narration, the chest yields a potion that works in combat, and across
two runs you've opened the locked door **both** ways.

Tell Claude **"done with 6.2"**.

---
**Next:** Lesson 6.3 — Act III — the boss, the treasure, level 2.
