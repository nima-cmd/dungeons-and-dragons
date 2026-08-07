# Lesson 10.2 — A real app: your own icon, a desktop entry, and something to show people

> **Milestone 10 · Lesson 2 of 2**

## 🎯 Goal
Give the game a face and a front door: your own hand-drawn icon, and an entry in the system
launcher — so "The Adventurer's Table" sits next to Firefox like it belongs there. Then the
real finale: put it in front of another human being.

## 🧠 New idea: the desktop entry — how Linux knows an app exists

Your file manager can double-click `dist/adventurers-table`, but the *launcher* — the app grid,
the search bar — has never heard of it. Apps announce themselves with a **`.desktop` file**: a
small text file of `Key=Value` lines that says "here is my name, my icon, and the command that
starts me." Drop one into `~/.local/share/applications/` and the launcher indexes it. That's
the entire mechanism — every icon in your app grid is one of these files.

You've actually written one before: tablet-tool's autostart lesson used the same species of
file in `~/.config/autostart/` to launch your button daemon at login. Same format, different
folder, different job — that one said "run me at login," this one says "list me in the menu."

The keys that matter today:

```ini
[Desktop Entry]
Type=Application
Name=The Adventurer's Table
Comment=Learn D&D at a table run by the computer
Exec=/absolute/path/to/dist/adventurers-table
Icon=/absolute/path/to/your/icon.png
Categories=Game;
```

`Exec` and `Icon` want **absolute paths** — the launcher runs from nowhere in particular, so
relative paths and `~` are unreliable here.

And the icon itself is the lesson's other half: **you draw it.** What image *is* this game?
A d20? The party's four silhouettes? The ruin's door, slightly ajar? Entirely your call — the
one rule is the standing one: original, hand-drawn, yours. Icon craft is its own small
discipline: an icon lives at postage-stamp size, so **a bold, readable silhouette beats
detail** — squint-test it, and export it at several sizes (512, 256, 128, 48 px) so every
context gets a crisp one instead of a blurry rescale.

## 👀 See it

Before drawing, look at the icons already in your launcher. Notice how little detail
survives at grid size: strong shape, few colors, high contrast, almost no text. Now find a
*bad* one — usually a detailed picture shrunk until it's mud. Draw for the 48 px version;
the 512 is the easy one.

## ⌨️ Your turn

1. Draw the icon on the tablet — square canvas, transparent background, exported as PNG at
   512, 256, 128, and 48 px. Check the 48: still readable at arm's length? Save them in the
   repo under `assets/icon/` (e.g. `icon-256.png`) — they're project art like any other.
2. Create `~/.local/share/applications/adventurers-table.desktop` with the keys above —
   your absolute paths, your `Comment`. (`ls` the `applications/` folder first: you're adding
   to a directory full of these.)
3. Nudge the index: `update-desktop-database ~/.local/share/applications` — usually optional,
   sometimes it's a log-out-log-in before the launcher notices. Set your expectations
   accordingly; this is desktop plumbing, not your bug.
4. Open the launcher, type "adven…" — there it is, wearing *your* icon. Launch it. Play a
   scene.
5. **The real final step:** show it to another human being. Sit them down, hand them the
   keyboard, and let them play the tutorial campaign's opening scene while you watch. Resist
   narrating — the DM in the machine speaks for itself now. That's the whole test of the
   whole project: does the app teach someone who isn't you?

**Hints**
- If the entry doesn't appear: `desktop-file-validate` on your `.desktop` file catches most
  typos (a missing `[Desktop Entry]` header is the classic).
- Icon looks fuzzy in the launcher? Point `Icon=` at a larger size (256 is a safe default)
  and let the desktop scale *down*.
- If you later move the repo, `Exec=` and `Icon=` go stale — absolute paths are a contract
  with your filesystem. Future-you is warned.

## ✅ Done when

"The Adventurer's Table" appears in your system launcher with your hand-drawn icon, starts
with a click, and **someone who isn't you** has played its opening scene.

Tell Claude **"done with 10.2"**.

---

## 🎓 The last page

Fifty-one lessons ago you had played D&D once and never written a game. Look at what's on the
table now: you *know the rules* — checks and DCs, initiative, the attack roll, the turn — well
enough that you taught a computer to teach them. You built a game **with no engine**: the loop,
the renderer, the buttons, the camera, the fog — every gear an engine hides, you cut by hand,
and now you know what an engine *is* by having been one. You sat in the DM's chair and ran a
table. And today you shipped a real app with your name on the art.

And the engine you built is hungry for more. DESIGN.md's iteration-2 menu is waiting, and its
headline is the one you asked for on day one: **character bonds, interactions, and romance** —
which, look closely, are just dialogue scenes and an affinity number. Campaign data and one new
stat. Your engine already speaks that language; you made sure of it.

**Next:** there is no next lesson. The table is set, the dice are yours, and the story
continues whenever you sit down to play.
