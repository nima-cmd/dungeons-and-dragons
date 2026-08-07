# Lesson 8.4 — The generated DM: templated narration ties it all together

> **Milestone 8 · Lesson 4 of 5**

## 🎯 Goal
Assemble everything — dungeon, tables, quest — into a **complete campaign** in the exact shape
of `tutorial_campaign.json`, hand it to the DM engine you already built, and switch on the main
menu's "New Campaign" button. Mode 2 goes live.

## 🧠 New idea: emit another system's data shape, and that system can't tell

This is the payoff lesson, so let's say the thesis one last time: **the DM engine doesn't care
who wrote the campaign data.** In Milestone 7 *you* wrote a campaign file and the engine ran it.
Today the *generator* writes one — same shape, scene for scene — and the engine runs it without
knowing the difference. When program A emits data in program B's exact format, B gains A's powers
for free. That's not a hack; it's one of the oldest and best ideas in software, and you're about
to do it end to end.

The generated campaign is scenes, just like the hand-written one:

- **The hook scene** — the quest sentence from 8.3, narrated at the table before the dungeon.
- **Room-entry scenes** — triggered when the party enters a room, narrated with **templated
  narration**: one more madlibs table, `data/tables/narration.json`, full of room-flavor
  sentences *you* write ("Dust hangs in the air here — nothing has breathed it for years.",
  "Scratches on the floor lead toward the far door."). Formatted with the quest's picks where
  a slot fits, so even room flavor can whisper the villain's name.
- **Encounter scenes** — the fights 8.2 rolled, using the same encounter mechanism as Mode 1.
- **The boss scene** — the final room, the villain from the hook.
- **The epilogue** — echo the quest's slots back: the party recovers *{treasure}* and leaves
  *{place}* behind. The story closes the loop it opened.

And the engine change needed to run all this? **Tiny — and that's the point.** Your `DM` already
walks a dict of scenes; the only thing it insists on today is loading that dict *from a file
path*. Give it one more way in — accept an already-built dict directly (a `start_campaign(data)`
entry point, or an optional constructor argument) — and the file-loading path simply becomes
"read the file, then call the same code." A few guided lines, and the engine serves two masters.

Last piece: the **seed** becomes a feature. `generate_campaign(seed)` is deterministic, so a
single number *is* a whole adventure. Games ship this: show the player their dungeon's number,
let them type one in to replay or share it.

## 👀 See it

Before wiring the menu, prove the shape in the terminal. Extend the generator self-test to build
one full campaign and print its skeleton — every scene id and the first few words of its
narration:

```
campaign (seed 48291): 14 scenes
  hook        : "The bandit-king of the ford has taken..."
  room_1_enter: "Dust hangs in the air here — nothing..."
  room_1_fight: encounter enc_1 (goblin, goblin)
  room_2_enter: "Scratches on the floor lead toward..."
  ...
  boss        : "The bandit-king of the ford turns..."
  epilogue    : "The village's harvest bell is heavy in..."
```

Open `data/campaign/tutorial_campaign.json` next to this output. Same shape, different author.
If you can't tell the schemas apart, the engine won't either.

## ⌨️ Your turn

1. Create `data/tables/narration.json`: room-flavor sentence templates, authored by you — aim
   for enough variety that a 6-room dungeon doesn't repeat itself. Slots for the quest's picks
   are optional per sentence (only some lines should name-drop the villain).
2. In `src/generator.py`, write the top-level `generate_campaign(seed=None)`: quest → dungeon →
   room contents (8.1–8.3), then build the scenes list/dict in **exactly** the shape your
   tutorial campaign file uses — same keys, same structure for narration, encounter triggers,
   and scene transitions. Work with `tutorial_campaign.json` open in the editor; it's your
   specification. Return the campaign plus the map + sidecar data the adventure screen needs.
3. Self-test: print the campaign skeleton (👀 above) for a couple of seeds, and eyeball it
   against the real file's shape.
4. The tiny engine change: give `src/dm.py` a way to accept a campaign dict directly instead of
   only a file path, and refactor the file path route to reuse it. No other engine code changes —
   if you find yourself editing the scene-walking logic, stop and re-check your generated shape
   instead.
5. Wire the menu: in `scenes`-switching code from 7.4, make **"New Campaign"** enabled — on
   click, pick a random seed, `generate_campaign(seed)`, hand the result to the adventure screen
   + DM, play.
6. **Your call:** surface the seed. Show it in-game ("Dungeon #48291" in a corner, or in the
   hook narration), and add a way to enter a seed on the menu — a text field, or even a
   keyboard-typed number on the New Campaign screen. Decide how much of this feature you want;
   the minimum is *showing* the seed so a great dungeon is never lost.
7. Play **two different generated campaigns start to finish** — hook, rooms, fights, boss,
   epilogue.

**Hints**
- Build scenes by *reading the real file first*, not from memory of it. The most common failure
  in this lesson is a key that's `"narration"` in one place and `"text"` in another — the engine
  will tell you with a `KeyError`, and the fix is always "match the file."
- Scene ids need to be unique and the `next`/trigger links need to form a path the player can
  actually walk — generate ids from room indices (`room_3_enter`) so links are mechanical.
- Room-entry triggering: you built rooms-reveal-on-entry for fog in 4.4 — the same "party
  entered rect" moment is your scene trigger. The pieces you built keep fitting together; that's
  the architecture working, not luck.
- A random seed for "New Campaign": `random.randint(0, 99999)` is fine *here* — this is the one
  place unseeded randomness belongs, choosing the seed itself.
- If the game crashes mid-dungeon, don't debug in-game: print that seed, regenerate in the
  self-test, and inspect the campaign dict in the terminal. Determinism is your debugger.

## ✅ Done when

"New Campaign" on the main menu generates and plays a full adventure — and does it again,
differently, next time; the boss and final treasure match the hook in both runs; and the DM
engine running it is byte-for-byte the engine that ran Milestone 7. Say it out loud, because you
built it: **the app now teaches D&D (Mode 1) and invents D&D (Mode 2).**

Tell Claude **"done with 8.4"**.

---
**Next:** Lesson 8.5 — (Stretch) A DM that truly improvises: plugging in the Claude API.
