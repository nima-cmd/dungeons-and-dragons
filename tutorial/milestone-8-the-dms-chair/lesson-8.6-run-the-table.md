# Lesson 8.6 — Run the table: a full session with you in the DM's chair 🎓

> **Milestone 8 · Lesson 6 of 6**

## 🎯 Goal
Make DM Mode a real front door — pick a campaign, pick a party, DM screen live — then the second
graduation: run your 8.5 campaign start to finish as the Dungeon Master, live controls and all,
for a party of four CPU players.

## 🧠 New ideas: one directory listing — and the fudging question

**The last glue is small.** DM Mode currently hard-codes freeplay (8.4). A real DM chooses what
to run, so the menu needs to *discover* campaign files rather than know their names — one new
tool, **DirAccess**:

```gdscript
for file in DirAccess.get_files_at("res://data/campaign/"):
    if file.ends_with(".json"):
        # a campaign the menu can offer
```

Files as content, discovered not hard-coded: drop a new campaign in the folder and it simply
appears on the menu. The same code-vs-content line you've drawn all project, finished properly.

**And one honest piece of tabletop culture: fudging.** Behind a real DM screen, dice sometimes
roll where players can't see — and some DMs quietly bend a result to save a story ("the boss's
third crit in a row would kill Fern *and* the evening; tonight it's a miss"). Tables genuinely
disagree about this. One camp: the DM's job is the story, and an invisible nudge in service of
the table is the job working. The other: the dice are the game's honesty, fudge once and no
victory is ever quite real again. There is no settled answer — **a table picks its own rule,
ideally out loud, in Session Zero.** Your app's Modes 1 and 2 never fudge; `Dice` has no thumb
to put on the scale, and being inspectable was the design promise. But in Mode 3, *you* have
judgment — adjusting an encounter you haven't sprung yet (soften it, reinforce it) is
uncontroversial DM craft; changing a die that's already rolled is the contested part. Decide
where you stand before it comes up mid-session. And since our teaching layer exists for exactly
this: it gets a rule card that explains both camps fairly.

## 👀 See it

The night, end to end: you pick `my_campaign.json` and a party — maybe Stark, Frieren, Fern, and
one Work-Hub guest in the fourth seat. The engine narrates your written scenes; the CPU party
argues over your tagged choices in their own voices; and you hover behind the DM screen —
ad-libbing a smell the file never mentioned, calling a check your data didn't script, springing
reinforcements when the climax runs too easy. A written module *performed*, not just executed.
That's what "running the table" means, and no lesson after this one exists: this is the thing
the whole project was for.

## ⌨️ Your turn

**First half — the glue:**

1. **Campaign picker:** DM Mode's menu path lists `data/campaign/*.json` via DirAccess — buttons
   or an OptionButton (8.4 taught you both). Keep freeplay as an option alongside; passing the
   choice through your mode autoload is the established move.
2. **Party picker:** choose the four seats — canonical heroes and 8.2's guests
   (`load_guest_heroes()` already returns them; the picker just offers both lists). In DM mode
   every seat is CPU: `is_player_controlled` false at runtime — the 8.3 all-CPU treatment,
   which also retires that debug toggle into a real feature.
3. **Wire it:** chosen campaign loads into `dm.gd`, chosen party takes the field, DM screen
   visible and live. Freeplay keeps meaning "no campaign, bare map."
4. Add the **fudging rule card** to `data/rule_cards.json` — both camps, fairly stated, plus
   where the full tabletop practice differs from our app. Pop it when a DM session starts.
5. Smoke-test: DM Mode → pick `my_campaign.json` → four seats filled (one guest at least — they
   earned it) → first scene narrates → the party makes its first choice without you.

**Second half — the graduation:**

6. **Run your campaign, start to finish, one sitting, as the DM.** Claude spectates and cheers.
   Hands off the code — the 6.4 discipline; bugs and balance notes go on paper, fixed after.
   During the session, use the DM screen **at least three times, for real**:
   - one **ad-lib** — narration the file doesn't contain, when a moment wants more;
   - one **called check** — the CPU party does something your data didn't script; you pick the
     hero, ability, and DC on the spot (8.1's ladder: only if failure is interesting);
   - one **live adjustment** — spring reinforcements into a too-easy fight, or soften what's
     coming if it would flatten the party. Whatever you decided about fudging in 🧠, honor it.
7. **The debrief, against 8.1's list**, with Claude: How many rulings did you make, and were
   they fast? Did every check you called have an interesting failure? Did you fail forward when
   the dice went cold? Did the spotlight rotate — did all four seats get a moment, guest
   included? Did you describe outcomes, or read numbers? And the 8.1 scrap-of-paper list of what
   felt hard: which of those got easier tonight?

**Hints**
- Mid-session, your campaign file open in a second window is your module notes — readable
  `snake_case` ids (8.5) earning their keep.
- Pacing on the DM screen is the pause toggle. A DM who pauses to think reads as deliberate; use
  it instead of rushing rulings.
- If a CPU choice goes somewhere you never imagined, that's not a bug to fix — it's 8.1's whole
  skill: ad-lib the bridge back, or follow where it leads.
- Resist over-triggering the DM screen just to hit the quota — three *earned* uses beat ten
  fidgety ones. You'll feel the difference; that feel is the craft.

## ✅ Done when

Your campaign has been run start to finish with you in the DM's chair — CPU party in every seat,
at least one guest hero at the table, the DM screen used at least three times where it mattered —
and the debrief against 8.1's craft list happened out loud.

Then sit back for a second, because this is the end of the curriculum, and look at what's true
now. You can **play D&D** — you proved it in 6.4. You can **build a game** — it's this repo,
every line typed by you. And you can **run a table** — you just did, and the skills transfer
whole: rulings, pacing, checks, fail forward, spotlight. The only difference at a real table
with real friends is that the players bring the personality weights themselves. The app you
built is both the proof and the invitation: anyone you hand it to learns to play the way you
did — with you, now, able to take the chair at the head of their table.

When the itch for more comes, DESIGN.md's "parked for iteration 2" list was written as a menu,
not a graveyard: full spellcasting, character creation, saving throws, the campaign of
campaigns. Pick whatever excites you. You know how to build it now.

Tell Claude **"done with 8.6"**. 🎓🐉

---
**Next:** there isn't one. The table is yours, Dungeon Master.
