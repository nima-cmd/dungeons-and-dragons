# Lesson 1.1 — Roll a die: `src/dice.py` and the self-test block

> **Milestone 1 · Lesson 1 of 4**

## 🎯 Goal
Create the first real game module — `src/dice.py` with a `roll(sides)` function — and give it
the standard self-test block, so the file can prove itself in the terminal with one command.

## 🧠 New idea: the `if __name__ == "__main__":` self-test block

A module like `dice.py` is a **toolbox**: other files will `import` it and borrow its functions
(the combat code in M6 will roll attack dice; the DM in M5 will roll checks). But a good toolbox
can also *demonstrate itself* — run it directly and it shows you its tools working.

Python makes that distinction with a special variable. Every file that runs gets a `__name__`:

- when a file is **imported**, its `__name__` is its module name (`"src.dice"`),
- when a file is **run directly**, its `__name__` is the string `"__main__"`.

So this block at the bottom of a module:

```python
if __name__ == "__main__":
    # demo/test code here
```

runs **only** when you execute the file itself — and is completely skipped on import. That means
every pure-logic module we write can carry its own tiny test rig at the bottom, without that test
code ever bothering the game. This is our standard verification pattern for all logic modules
(the way `--smoke` will be for the visual ones, coming in 2.1).

The double underscores are pronounced "dunder" — you'll hear "dunder main" at any Python table.

The actual rolling is one line of standard library: `random.randint(1, sides)` returns a whole
number from 1 to `sides`, **inclusive on both ends** — exactly what a die does. (Randomness can
also be *seeded* to replay the same sequence — that trick matters for the campaign generator and
returns in M8. Today, it just works.)

## 👀 See it

What the finished file does, run two ways:

```bash
python3 -m src.dice     # runs the self-test → prints ~10 d20 rolls
```

versus a future file that does `from src import dice` — imports the toolbox, prints nothing.
Same file, two behaviors, and the dunder-main check is the switch.

## ⌨️ Your turn

1. Create `src/dice.py`. At the top, import the standard library's `random` module.
2. Write `roll(sides)`: a one-line function that returns `random.randint(...)` for a die with
   that many sides.
3. At the bottom, add the self-test block: inside `if __name__ == "__main__":`, loop ten times
   and print a d20 roll each time (a label like `d20 -> 17` reads nicer than a bare number).
4. Run it from the repo root — module form, same as `src.main`:
   ```bash
   python3 -m src.dice
   ```
5. Eyeball the ten numbers: all between 1 and 20? Run it two or three more times — different
   numbers each run, and (given enough runs) you should eventually spot low ones *and* high ones.

**Hints**
- `randint` is inclusive on both ends — `randint(1, 20)` **can** return 20. (Its cousin
  `randrange` excludes the top; a classic off-by-one trap. We use `randint`.)
- The `if` line ends with a colon and the test code is indented under it — it's a normal `if`,
  nothing magical beyond the name it checks.
- Ten 20s in a row? Suspicious. Ten numbers between 1 and 20 in no pattern? That's a die.

## ✅ Done when

`python3 -m src.dice` prints about ten d20 rolls, all within 1–20, different on every run.
The dice bag exists.

Tell Claude **"done with 1.1"**.

---
**Next:** Lesson 1.2 — Roll notation: parse `"2d6+3"` like the books write it.
