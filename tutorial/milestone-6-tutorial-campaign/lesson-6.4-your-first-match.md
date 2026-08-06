# Lesson 6.4 — Your first match — main menu, then play it start to finish 🎉

> **Milestone 6 · Lesson 4 of 4**

## 🎯 Goal
Give the game a real front door — a main menu that starts the campaign and a clean way back when
it ends — then sit down and *play your first full match of D&D*, start to finish, hands off the
code.

## 🧠 New ideas: the game loop closes — and then you graduate

A game isn't finished when the last feature works; it's finished when a person can sit down cold,
start it, play it, and reach an ending that hands them back gracefully. That full circle —
menu → play → ending → menu — is **the game loop** (the big one, not the frame-by-frame one),
and today you close it.

The Godot piece is one call you haven't needed until now:

```gdscript
get_tree().change_scene_to_file("res://scenes/adventure.tscn")
```

It tears down the current scene and loads another fresh — that's how the menu starts the
campaign, and how the campaign's endings (victory *or* defeat) return to the menu. Both
directions matter: a defeat that dumps the player at a frozen screen is a bug in hospitality.

Then the second half of the lesson, which has no code at all: **the graduation exam**. You built
a machine that teaches D&D. Time to prove it worked — on you.

## 👀 See it

Think about the last game that greeted you well: title, a couple of clear buttons, one glimpse
of tone before anything happened. That's the whole job. Your menu needs a title (the game has a
name — is it *The Adventurer's Table*? **your call**, and your hand-drawn art if you want it),
one live button, and one honest promise of what's coming next.

## ⌨️ Your turn

**First half — the glue:**

1. Make `scenes/main_menu.tscn` real: a Control-node scene (M1's dice tray and M2's character
   sheet taught you everything it needs) with the title and two buttons — **Tutorial Campaign**
   and **New Campaign**.
2. Tutorial Campaign's `pressed` → `change_scene_to_file` to `scenes/adventure.tscn`.
3. New Campaign: set its `disabled` property, and set `tooltip_text` to something like
   "Coming in Milestone 7" — a visible promise, honestly kept.
4. Project Settings → Application → Run → **Main Scene** → `main_menu.tscn`. Pressing F5 now
   starts the *game*, not a scene.
5. Endings: from the victory epilogue's final scene, and from defeat (the whole party down —
   your M5.6 defeat handling), give the player a beat to read the outcome, then a button or
   short delay back to the menu.
6. Test the full circle **twice in one session**: menu → play a bit → defeat → menu → play
   again. The second run must start clean — see the hint below, it bites almost everyone.

**Second half — the graduation:**

7. Play the **entire campaign**, start to finish, one sitting, **hands off the code**. Claude
   spectates and cheers. Keep a scrap of paper: anything that felt wrong goes on it — bugs get
   fixed *after*, balance gets tuned *after*. Tonight you are a player at the table, nothing else.
8. Then the retrospective, with Claude: open the Grimoire and walk it chapter by chapter. Out
   loud, no peeking: what's the **d20 core**? How does **initiative** work? Walk through an
   **attack roll** — what's rolled, what's added, what's compared? What do **advantage** and
   **disadvantage** do to the dice? What's the difference between **AC** and **DC**? If you can
   explain those to Claude, you can explain them to a friend across a real table — and *that*
   was the actual quest all along. You now know how to **play D&D**, not just code it.

**Hints**
- **Second-run gotcha:** your heroes are `.tres` Resources, and Godot *caches* resources — if
  combat wrote HP straight onto them, run two starts with the party still wounded (or still
  level 2!). Fix at the loading edge: `duplicate()` each hero when the adventure starts, or
  reset `hp`/uses/level there. Long-term, duplicating is the cleaner habit — the files on disk
  stay pristine masters.
- Autoloads survive scene changes by design — `Dice` is stateless so it's fine, but if any
  campaign state crept into an autoload, the menu round-trip is where it shows.
- A disabled Godot button still shows its tooltip on hover — the promise stays readable.
- During the playthrough, resist the urge to alt-tab into the editor "just to fix one thing."
  Write it on the paper. DMs take notes mid-session too; they fix the module *after* the players
  go home.

## ✅ Done when

The campaign has been played start to finish in one sitting from the main menu — village, dungeon,
boss, level-up, epilogue, and back to the menu — and the Grimoire retrospective happened out loud.

That's your first full match of D&D. 🎉🐉

Tell Claude **"done with 6.4"**.

---
**Next:** Lesson 7.1 — Rooms from nothing: procedural dungeon layout. You've run a written
module; now you build the DM who improvises.
