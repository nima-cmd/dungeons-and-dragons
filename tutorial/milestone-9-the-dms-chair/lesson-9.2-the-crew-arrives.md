# Lesson 9.2 — The crew arrives: guest heroes from your Work-Hub repo, over HTTP

> **Milestone 9 · Lesson 2 of 6**

## 🎯 Goal
Your Work-Hub warehouse crew — Din Djarin, Frieren-the-coworker, Bugs, and friends — walk into
the tavern as **guest heroes**. Work-Hub publishes a small `crew.json`; this game fetches it
over HTTP with `requests`, caches it, and casts each guest into a D&D class. Two repos, one
handshake, zero shared code.

## 🧠 New ideas: a published data surface, and HTTP from code

**The protocol idea first.** Work-Hub has a philosophy written down in its
`docs/SHARED_DATA_PROTOCOL.md`: apps never call each other's *code* — they read each other's
**documented, read-only data surfaces**. That's what you'll build on both sides today: Work-Hub
publishes a plain JSON file saying "here is the crew"; this game reads that file and nothing
else. Work-Hub can rewrite its internals freely; as long as `crew.json` keeps its shape, the
tavern door stays open. (This is the same config-vs-code instinct from tablet-tool, stretched
across two repos.)

**Then the transport: `requests.get`.** Every file on GitHub is also a URL, and Python can
fetch URLs with the `requests` library (installed back in 0.5; if you did the optional 8.5
stretch you've met it — today it runs a much simpler errand, so we treat it as new):

```python
import requests

resp = requests.get(url, timeout=5)   # timeout: never hang the game on slow internet
print(resp.status_code)               # 200 = OK; 404 = no such file; 5xx = server trouble
data = resp.json()                    # parse the JSON body straight into Python dicts/lists
```

Three things to hold onto: **status codes** (only trust the body when it's 200),
**`.json()`** (the JSON→dict step you've done with files, now from the network), and
**timeouts** (the network is the first thing you've used that can just… not answer — and
`requests.get` can also *raise* on that, so it wants a `try/except` around it).

**And the cache rule.** The game never reads the network directly. `src/crew.py` fetches →
on success overwrites the cache file `data/crew.json` → the game **always reads the cache**.
Why: the game must work offline, when GitHub is down, and without hammering anyone's server
on every launch. Fetch to refresh; read from disk to play.

## 👀 See it

Work-Hub's roster lives in `src/model/characters.js` — 19 entries shaped like:

```js
{ id: 'din-djarin', name: 'Din Djarin', universe: 'Star Wars' },
```

That's code (JavaScript, even). The published surface is the same facts as plain JSON — and
once it's pushed, this URL serves it to anyone, no auth, no API key:

```
https://raw.githubusercontent.com/nima-cmd/Work-Hub/main/docs/crew.json
```

`raw.githubusercontent.com` is GitHub's "just the file, please" door. Paste that URL in a
browser after Part A and you're looking at your data surface, live on the internet.

## ⌨️ Your turn

### Part A — the Work-Hub side (you own that repo; this half happens there)

1. In your Work-Hub checkout, create `docs/crew.json`: a JSON array, one object per crew
   member with `id`, `name`, `universe` — hand-derived from `src/model/characters.js` (all 19,
   or just the ones you'd ever want at the table; your roster, your call).
2. Add a line to that repo's docs (the Shared Data Protocol doc is the natural home) noting
   that `docs/crew.json` is a published surface and gets updated whenever the roster changes.
   A surface nobody documents is a surface somebody breaks.
3. Commit and push:
   ```bash
   git add docs/crew.json docs/SHARED_DATA_PROTOCOL.md
   git commit -m "Publish crew.json — read-only crew data surface"
   git push
   ```
4. Prove it's live from this machine:
   ```bash
   curl https://raw.githubusercontent.com/nima-cmd/Work-Hub/main/docs/crew.json
   ```
   *(Stretch, your call: hand-maintaining crew.json is fine at 19 entries — but a tiny
   `scripts/export-crew.js` in Work-Hub could regenerate it from characters.js whenever you
   like. That's a Work-Hub decision for a Work-Hub session.)*

### Part B — this game's side

5. Create `src/crew.py` with two halves: a `refresh_crew()` that does the `requests.get`
   (inside `try/except`, checking the status code) and on success writes the body to the cache
   `data/crew.json` — and a loader that reads the cache and returns the list. On any fetch
   failure: print a friendly one-liner and fall back to whatever cache exists.
6. **Casting call.** Create `data/class_templates.json` — baseline level-1 stat lines, keyed
   by class (this is rules data, so the numbers come from Claude — type them in):

   | Template | STR | DEX | CON | INT | WIS | CHA | HP | AC | Speed | Skills |
   |---|---|---|---|---|---|---|---|---|---|---|
   | fighter | 16 | 12 | 14 | 10 | 10 | 10 | 12 | 15 | 6 | Blade (melee, 1d10+STR) · Power Strike (2/battle, 2d10+STR) |
   | wizard | 8 | 12 | 12 | 16 | 12 | 10 | 8 | 12 | 6 | Arcane Bolt (ranged 6, 1d10+INT) · Arcane Burst (1/battle, 3d6+INT) |
   | rogue | 10 | 16 | 12 | 12 | 12 | 12 | 9 | 14 | 7 | Dagger (melee, 1d6+DEX) · Sneak Attack (2/battle, 2d6+DEX) |
   | cleric | 12 | 10 | 14 | 10 | 16 | 12 | 10 | 14 | 6 | Mace (melee, 1d6+STR) · Healing Word (3/battle, ranged 6, heals 1d8+WIS) |

   (Tabletop note: the rogue attacking with DEX instead of STR is real 5e — *finesse* weapons.
   Worth a rule card.)
7. Create `data/crew_casting.json`: crew `id` → `{class template, token}`. **This is your
   creative call, not a data chore** — who's the Rogue, Din Djarin or Bugs? Is Grogu a tiny
   Wizard or a tiny Cleric? Yor is *somebody's* Fighter. Cast 4–6 guests to start; uncast crew
   simply stay off-stage.
8. In `src/crew.py`, write `load_guest_heroes()`: for each cast id, merge the crew entry
   (name) with its class template (stats/skills) into one dict, then build a `Hero(**...)`
   exactly like 6.4 built monsters. Guests get `is_player_controlled=False` and the guest
   token (see the art rule below). Add the usual `__main__` self-test: refresh, load, print
   each guest as "Name — Class (HP x, AC y)".

**The art rule, firmly:** Work-Hub's character images are **copyrighted photos and they never
enter this repo** — not copied, not hot-linked, not "just temporarily." Crew *names* travel;
crew *images* don't (DESIGN.md's likeness section). Every guest uses one generic hand-drawn
guest token (`assets/tokens/guest.png` — draw a simple hooded "mystery adventurer") until you
draw proper original likeness art for them; original portraits are welcome in
`assets/portraits/` whenever your tablet is warm.

**Hints**
- `resp.json()` on a 404 body is a classic trap — GitHub's "Not Found" page isn't JSON.
  Status check *first*, then parse.
- Writing the cache: you already know this move — it's tablet-tool's JSON-to-file, or 4.2's
  map files. `json.dump` with `indent=2` keeps it human-readable, in the spirit of the design.
- `Hero(**merged)` fails with an unexpected-keyword error? Your merged dict has crew keys the
  dataclass doesn't know (like `universe`). Build the kwargs deliberately instead of dumping
  everything in.

## ✅ Done when

`python3 -m src.crew` refreshes the cache and prints your cast guests — then unplug the
ethernet (or just trust the try/except) and it *still* loads from cache. Finally, the fun one:
temporarily swap a guest into the party list where 6.6's battle gets its heroes, run a fight,
and watch Din Djarin (or Bugs) take a turn on your grid. (Undo the swap after — proper party
picking arrives with the menu wiring in 9.6.)

Tell Claude **"done with 9.2"**.

---
**Next:** Lesson 9.3 — CPU players: personality profiles make the party play itself.
