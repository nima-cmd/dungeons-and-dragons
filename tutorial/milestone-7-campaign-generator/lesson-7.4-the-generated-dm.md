# Lesson 7.4 — The generated DM: templated narration ties it all together

> **Milestone 7 · Lesson 4 of 5**

## 🎯 Goal
The generator emits a complete, playable campaign — same shape as `tutorial_campaign.json` — and
the main menu's "New Campaign" button plays it. Mode 2, live.

## 🧠 New idea: the engine doesn't care who wrote the data

This is the payoff lesson, and the idea is the milestone's thesis coming true. Look at what
`dm.gd` actually needs to run a table: an array of scenes — `{id, narration, choices, check,
encounter, next}`. In M6 *you* wrote that array, by hand, into
`data/campaign/tutorial_campaign.json`. But dm.gd never knew that. It walks scenes; it has no
opinion about their author. So if the generator assembles a Dictionary **in that exact shape**,
the DM engine will run an adventure no human ever wrote — with zero changes to the engine's
logic. A generator that writes campaign data *is* a DM that invents adventures.

The generated campaign is a chain you already know how to build:

- a **hook scene** — the 7.3 quest, narrated at the entrance;
- a **room-entry scene per room** — triggered the same way your Act II scenes fired on entering
  a room, narration from templates;
- **encounter scenes** — the 7.2 monster lists, using the same encounter key M6 used;
- a **boss scene** and an **epilogue** that `format()` the quest's slots back in — the villain
  falls, the treasure comes home, the npc gets an ending. Consistency, cashed in.

Room narration comes from one more user-authored table, `data/tables/narration.json` — flavor
sentence templates for rooms ("Dust hangs in the {size} chamber…", "Something scratched marks
into the wall here."), picked and formatted per room like 7.3 hooks. Same madlib muscle,
different job.

dm.gd needs exactly **one** new ability: accept a campaign **Dictionary directly** instead of
only loading one from disk. That's a small refactor — the load-from-file function parses JSON
and then… does everything else. Split the "everything else" into a function that takes the
parsed data, and both modes share it. A few lines, and the engine is officially author-agnostic.

## 👀 See it

Open `data/campaign/tutorial_campaign.json` next to your generator code and read one M6 scene
closely — every key, every type. That file is now a **format specification**, not just content:
whatever shape you hand-wrote there is the shape the generator must emit. Print one generated
scene and one hand-written scene side by side; when you can't tell which is which by structure
alone, the generator is speaking the engine's language.

## ⌨️ Your turn

1. Create `data/tables/narration.json` — **your words again**: 8+ room-flavor templates, plus a
   few slot lists if you want variety inside them (smells, sounds, debris). Quiet and lived-in
   beats epic; the room descriptions carry the mood of the whole mode.
2. In `dm.gd`, do the split: extract the post-parse half of campaign loading into something like
   `start_campaign(data: Dictionary)`, and make the file loader parse-then-call-it. Re-run the
   **tutorial** campaign afterwards — Mode 1 must be completely unbothered by the refactor.
3. In `dungeon_generator.gd`, add the final assembly step: build the scenes array — hook scene
   → room-entry scenes (templated narration; wire each to its room's entry trigger exactly as
   the M6 campaign did) → encounter scenes for stocked rooms → boss scene → epilogue. Reuse the
   quest's picks in boss and epilogue text via `format()`.
4. Wire the menu: the "New Campaign" button in `scenes/main_menu.tscn` generates with a **random
   seed** (`randi()`), paints the dungeon, hands the campaign Dictionary to
   `start_campaign()`, and plays.
5. **Your call — one small self-directed design decision:** show the seed on the menu or the
   epilogue ("Dungeon #48291") and let the player replay a seed by typing it in. It's a lovely
   touch — a whole adventure with a name that fits in a tweet — but it's optional polish.
6. Verify for real, controller in hand: **generate and play two different campaigns end to
   end.** Hook narrated → rooms reveal and narrate → fights fire → boss bears the quest
   villain's name → the final chest holds the quest treasure → epilogue calls back the npc.
7. Then say it out loud, because it's true: **the app now teaches D&D (Mode 1) and plays endless
   D&D (Mode 2).** That's the whole DESIGN.md loop, closed.

**Hints**
- Scene `id`s must be unique and the `next` links must actually chain — generate them from room
  indices (`"room_3_enter"`, `"room_3_fight"`) rather than inventing names ad hoc. A dangling
  `next` is the likely first bug; a temporary validation loop (every `next` exists in the scene
  list?) is cheap insurance — generate-then-validate, again.
- Match M6's keys *exactly* — the engine looks up the keys your hand-written campaign taught it.
  When something silently fails to trigger, diff a generated scene against a working M6 scene
  first.
- Headless still helps before the full playthrough: generate a campaign and print the whole
  scenes array — you can proofread an adventure faster than you can walk it.

## ✅ Done when

Two freshly generated campaigns each play start to finish from the menu button — and in both,
the boss and the treasure match the hook that opened them.

Tell Claude **"done with 7.4"**.

---
**Next:** Lesson 7.5 — *(Stretch)* A DM that truly improvises: plugging in the Claude API.
