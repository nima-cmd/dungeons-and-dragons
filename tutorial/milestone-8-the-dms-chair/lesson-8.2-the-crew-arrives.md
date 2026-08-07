# Lesson 8.2 — The crew arrives: guest heroes from your Work-Hub repo, over HTTP

> **Milestone 8 · Lesson 2 of 6**

## 🎯 Goal
The 19-character crew roster from your **Work-Hub** repo joins this game as **guest heroes** —
published as data on Work-Hub's side, fetched over HTTP and cached on this side, and cast into
D&D classes by a casting file that is entirely your creative call.

## 🧠 New ideas: a shared data surface, and the HTTPRequest node

**The protocol idea first — it's the important one.** You own two apps now, and the wrong way to
connect them is obvious the moment you say it out loud: this game importing Work-Hub's
JavaScript, or reading files out of its folder on disk. Coupled like that, either app breaks the
other with any refactor. Work-Hub already wrote down the right way, in its own
`docs/SHARED_DATA_PROTOCOL.md`: **apps never call each other's code; they publish documented,
read-only data surfaces.** Today Work-Hub grows one more surface — `docs/crew.json`, a plain
export of the roster — and this game becomes its first outside consumer. Each side can change
anything it likes internally, as long as the published file keeps its documented shape. That's
what a protocol *is*.

**The Godot side is one new node: HTTPRequest.** *(7.5 veterans: same node, much simpler job —
no auth, no POST body, just a GET.)* Add it to a scene, connect its `request_completed` signal,
call `request(url)` — and the response arrives *later*, by signal, exactly the asynchronous
pattern signals have taught you all along:

```gdscript
func _on_request_completed(result, response_code, headers, body):
    if response_code == 200:
        var data = JSON.parse_string(body.get_string_from_utf8())
```

**Why we cache — and where.** The network is a guest in your game, never a landlord: GitHub can
be down, wifi can be off, raw.githubusercontent.com rate-limits heavy callers. So the fetch's
only job is to **refresh a cache file**; the game itself always reads the cache. One code path,
works offline. Two Godot path prefixes matter here: `res://` is the project folder (this repo),
`user://` is a per-user writable folder Godot gives every game. An *exported* game can't write to
`res://` — for shipping, `user://` is the answer. But we always run from the editor, so we cache
to `res://data/crew.json`, where you can open it, read it, and let git track it. Know the
distinction; choose the simple thing.

**Then the casting call.** Work-Hub knows names and universes, not hit points. Two files in
*this* repo bridge the gap: `data/class_templates.json` — baseline level-1 stat lines for four
classic classes (rules data; provided below) — and `data/crew_casting.json`, mapping the crew
ids you want to a class. Casting is **your** creative call. Who's the Rogue — Din Djarin or
Bugs? Is Grogu a tiny Wizard or a tiny Cleric? Only ids you put in the casting file become
guests; cast a few favorites, not all 19.

## 👀 See it

The four class templates — SRD-flavored level-1 baselines. Encode them using **your own** skill
shape from 5.5 (`name`, `range`, `dice`, `ability`, `uses` — whatever you converged on):

| Template | STR | DEX | CON | INT | WIS | CHA | HP | AC | Speed | Skills |
|---|---|---|---|---|---|---|---|---|---|---|
| **Fighter** | 16 | 12 | 14 | 8 | 10 | 12 | 12 | 16 | 6 | Longsword (melee, 1d8+STR) · Second Wind (1/battle, heals self 1d10) |
| **Wizard** | 8 | 12 | 12 | 16 | 13 | 10 | 8 | 12 | 6 | Fire Bolt (ranged 6, 1d10+INT) · Magic Missile (1/battle, ranged 6, 3d4+3, never misses) |
| **Rogue** | 10 | 16 | 12 | 12 | 13 | 14 | 10 | 14 | 6 | Dagger (melee, 1d4+DEX) · Sneak Attack (2/battle, melee, 1d4+2d6+DEX) |
| **Cleric** | 14 | 10 | 14 | 8 | 16 | 12 | 11 | 15 | 6 | Mace (melee, 1d6+STR) · Healing Word (3/battle, ranged 6, heals 1d8+WIS) |

And the two data shapes, small on purpose — `docs/crew.json` on Work-Hub's side, one entry per
crew member; `data/crew_casting.json` on this side, one entry per *cast* member:

```json
[ { "id": "din-djarin", "name": "Din Djarin", "universe": "Star Wars" } ]
```
```json
{ "din-djarin": { "class": "fighter", "token": "guest" } }
```

## ⌨️ Your turn

**Work-Hub side (you own that repo too):**

1. Open Work-Hub's `src/model/characters.js` and hand-derive `docs/crew.json` — the 19 entries,
   `id`/`name`/`universe` each, in the Array shape above. Hand-deriving once is the simplest
   honest approach; add a line to Work-Hub's docs (the Shared Data Protocol doc is the natural
   home) saying `crew.json` is a published surface and must be updated when the roster changes.
   *(Stretch, your call: a tiny `scripts/export-crew.js` that regenerates it with `node` — then
   the doc says "run this" instead of "remember this.")*
2. Commit and push, then prove the surface is live:
   ```bash
   git add docs/crew.json && git commit -m "Publish crew.json shared data surface" && git push
   curl https://raw.githubusercontent.com/nima-cmd/Work-Hub/main/docs/crew.json
   ```

**Godot side (this repo):**

3. Add an **HTTPRequest** node to the main menu scene. On startup, `request(...)` that raw URL;
   in the `request_completed` handler: code 200 and parseable JSON → write the raw body to
   `data/crew.json` with `FileAccess.open("res://data/crew.json", FileAccess.WRITE)` +
   `store_string(...)`. Anything else → do nothing, silently; the old cache stands. (Commit a
   hand-made `data/crew.json` first so the game never starts cache-less.)
4. Create `data/class_templates.json` from the 👀 table and `data/crew_casting.json` with your
   casting choices — three or four guests is plenty to start.
5. Write `load_guest_heroes() -> Array[Hero]` (a small `scripts/guest_heroes.gd` is a fine home):
   read the cache + casting + templates; for each cast id, `Hero.new()`, fill its properties from
   the template, name from the crew entry, `is_player_controlled = false`. Same build-from-data
   move as 5.4's monsters — aimed at a Resource this time.
6. Surface guests wherever the player picks their hero, marked as guests (name + universe makes
   a nice subtitle).
7. **The art rule, firmly:** Work-Hub's character images are copyrighted photos and **never**
   enter this game — not as tokens, not as placeholders, not "just for testing." Draw one generic
   **guest token** (a hooded adventurer reads well top-down); every guest wears it until you draw
   them a proper original token of your own.
8. Verify: temporarily print each loaded guest's name, class, and HP, headless. Then start the
   game, pick a guest hero, and play a fight — Mando swings a longsword tonight.

**Hints**
- `request()` returning `OK` only means the request *left* — outcomes arrive in
  `request_completed`, and its `response_code` is the truth. Check for 200.
- Headless runs with `--quit-after` count frames, and an HTTP round-trip takes real seconds — the
  run may quit before the response lands. Verify the *fetch* with a normal run (watch for the
  cache file's timestamp changing), then verify `load_guest_heroes()` headless: it only reads the
  cache, no network needed. That split is your caching design paying off immediately.
- Fun collision: the crew includes Frieren and Fern. Your canonical party members are *not*
  guests — simplest is to leave their crew ids out of the casting file. (Or cast "guest Frieren"
  anyway and let two Frierens share a table. Your game.)
- Wrong or missing `class` in a casting entry? Guard it: `templates.has(...)` or skip with a
  loud `push_error`. Data from another repo deserves the same suspicion as data from a file.

## ✅ Done when

`curl` shows crew.json live on GitHub; a game run refreshes `data/crew.json`; a headless run
prints your cast guests with real stats; and you've played one fight with a guest hero wearing
the hand-drawn guest token. Two of your apps are talking — without touching each other's code.

Tell Claude **"done with 8.2"**.

---
**Next:** Lesson 8.3 — CPU players: personality profiles make the party play itself.
