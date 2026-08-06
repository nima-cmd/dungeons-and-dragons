# Lesson 5.6 — The enemy fights back: enemy AI, victory & defeat

> **Milestone 5 · Lesson 6 of 6**

## 🎯 Goal
Monsters act with personalities of their own, and battles *end*: victory hands the story back to
the DM engine, defeat is narrated kindly and offers a retry. Milestone 5 closes with complete,
playable combat.

## 🧠 New ideas: AI personality as data, memory across turns, and how a battle ends

At a real table, the DM plays the monsters **in character**: goblins are cowardly mobbers who
pile onto whoever's closest; a boss is proud and *holds grudges*. Two monsters, two play styles —
same rules underneath.

In code that's the 5.5 pattern wearing different rule lists — same `choose_action` signature,
same intent Dictionaries, and `combat.gd` executes both without caring which side is thinking:

- **Goblin ("mob"):** attack the nearest hero in range (tie → the weakest); else move toward the
  nearest hero.
- **Boss ("grudge"):** attack whoever hurt it last; nobody has yet (or they've gone down) → fall
  back to goblin thinking.

The grudge needs something new: **memory that outlives a turn.** So far every decision reads the
present. `last_attacker` is state you *stamp onto the combatant* when damage lands, and read
turns later — one extra key on the entry, and suddenly the boss has a personality trait.

And battles must **end**. Tabletop framing: enemies all down → the DM narrates the win and the
story rolls on. The party all down → a kind DM doesn't say "you died, game over"; they narrate a
setback and find a way to continue. Ours does exactly that, via a **snapshot**: record everyone's
HP and position at battle start, and "retry" = restore and go again. One rule-card matter:
heroes at 0 HP in our game are **"down," not dead** — real 5e rolls **death saving throws** (three
successes stabilize, three failures kill). Parked for iteration 2, taught honestly now.

## 👀 See it

The boss's grudge, visible in the log:

> Fern: Zoltraan hits the Ruin's Master for **6 damage.**
> The Ruin's Master turns. Its eyes fix on **Fern.**
> The Ruin's Master attacks Fern: 11 + 5 = **16** vs AC 12 — **hit!** 1d10+3 → **8 damage.**

The player who was watching knows *exactly* why Fern got clobbered. Legible AI, enemy edition.

## ⌨️ Your turn

1. Create `scripts/enemy_ai.gd`: `choose_action(me, allies, enemies) -> Dictionary`, same intent
   shape as 5.5 — but note the perspective flip: `allies` and `enemies` are from **me's** point
   of view, so for a goblin, `enemies` is your party. The caller (`combat.gd`) sorts that out.
2. Add an `"ai"` field to the stat blocks in `data/monsters.json` — `"mob"` for goblin and wolf,
   `"grudge"` for the boss — and route on it inside `choose_action`. Personality lives in
   *data*, next to the stats it belongs to.
3. The grudge memory: where 5.3's damage code applies a hit, also stamp the target's entry —
   `entry["last_attacker"] = attacker_entry`. The boss reads it on its turn (and checks the
   grudge target isn't down before honoring it).
4. Monsters attack with the same skill-shaped attack from 5.5, using their `attack_bonus` and
   `damage` — heroes now genuinely lose HP. Brace yourself; it changes the mood.
5. **One end-check function**, called after *any* HP change — never sprinkled around:
   - **All enemies down → victory.** Narrate the triumph, discard the battle-scoped skill
     copies (uses restored for free — the 5.5 duplicate paying off), merge tokens back to
     exploration mode, and resume the DM engine at the encounter scene's `next`. Fog and map
     state persist untouched — same map all along; nothing to restore.
   - **All heroes down → defeat.** Narrate kindly (*"You wake at the dungeon mouth, bruised but
     breathing..."*) and offer **Retry**.
6. **The snapshot.** At the top of `start_battle`, before any dice: record each combatant's HP
   and cell (a Dictionary of `{hp, cell}` per combatant). Retry = restore those values and run
   `start_battle` again. Numbers and `Vector2i` copy by value, so this snapshot is easy — know
   that arrays and dictionaries would need `duplicate()`, a trap for future snapshots.
7. **Your call — a real table rule:** after victory, survivors keep their current HP, and downed
   heroes stand back up at 1 HP. That's our recommendation — but real tables argue about exactly
   this (too generous? should downed heroes stay down until healed?). Decide, and tell Claude
   your ruling like a DM would.
8. Rule card **"death saves"**: down-not-dead is our simplification; describe the real rule.

**Hints**
- Ties for "nearest" → break toward the weakest (lowest HP). Sort by distance, then HP — or walk
  the list keeping the best candidate.
- Fresh initiative on retry is correct — a real table would re-roll.
- Test defeat by *trying* to lose: stand in the open, End Turn repeatedly. Deliberately losing is
  a legitimate QA technique — you're testing the sad path.
- If victory triggers mid-turn (the last goblin falls to an ally), make sure the turn loop
  actually stops — an end-check that narrates victory while turns keep cycling is a classic bug.

## ✅ Done when

Two full encounters: one **won** — the DM resumes the story at the scene's `next`, fog intact,
skill uses fresh, your downed-hero ruling applied — and one deliberately **lost** — kind
narration, Retry restores everyone's HP and positions, and the rematch begins. Combat is
complete: initiative, turns, attacks, monsters, two kinds of minds, and both endings.

Tell Claude **"done with 5.6"**.

---
**Next:** Lesson 6.1 — Act I: arrival, roleplay, and the hook.
