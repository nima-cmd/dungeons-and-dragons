# Lesson 4.1 — The map as text: `#` walls, `.` floors, loaded to a grid, drawn as tiles

> **Milestone 4 · Lesson 1 of 5**

## 🎯 Goal
Begin the battle map. Create `src/dungeon.py`: it loads a dungeon written as plain text —
`#` for walls, `.` for floors — into a grid, knows which cells you can stand on, and draws
each cell as a 64×64 tile.

## 🧠 New idea: the ASCII map — a dungeon you can read in a text editor

At a real table, the battle map is a gridded mat the DM draws the dungeon onto, square by
square, and your minis stand on it. This milestone builds that mat in software — and the
whole map will live in a **plain text file**, one character per square. This is the classic
roguelike trick (games like *Rogue* and *NetHack* drew their dungeons this way *on screen*),
and it's perfect data: a human can read it, hand-edit it, even *draw* a dungeon in a text
editor. When the campaign generator arrives in M8, its whole job will be to print files in
this exact format. Everything-is-data strikes again.

The legend (canonical — every map in this project speaks it):

| Char | Meaning |
|---|---|
| `#` | wall |
| `.` | floor |
| `+` | closed door |
| `/` | open door |
| `@` | where the party starts (floor underneath) |
| *(space)* | void — nothing there, draw nothing |

**Loading it: a grid as a list of lists.** Read the file, and turn its lines into
`grid[row][col]` — a list of rows, each row a **list of characters**, not a string. Why not
just keep the lines as strings? Because strings are **immutable** — you can't do
`line[5] = "/"`. And in lesson 4.5, opening a door will be exactly that: flipping one cell's
`+` to `/`. A list of lists says yes to that today so 4.5 costs one line. Design for your
future self.

Two more jobs for the loader:

- **`walkable(cell)`** — a cell is a `(col, row)` tuple; look up its char in the grid and
  answer whether a hero may stand there. Floors and *open* doors: yes. Walls, closed doors,
  void: no. Notice the design: walkability is *read from the char*, not stored anywhere else.
  That choice pays off spectacularly in 4.5.
- **`@` is a marker, not terrain** — when the loader meets it, remember that cell as the
  party's start position, and store a plain `.` in the grid.

## 👀 See it

A five-line dungeon and what the loader makes of it:

```
#####          grid[0] = ["#","#","#","#","#"]
#@..#          grid[1] = ["#",".",".",".","#"]   start = (1, 1)
#.#.#          grid[2] = ["#",".","#",".","#"]
#...#          walkable((1, 1)) → True   walkable((2, 2)) → False
#####          width = 5, height = 5
```

Drawing is the same loop in reverse: for every cell, blit the right 64×64 tile image at
`(col * 64, row * 64)`. The grid *is* the picture.

## ⌨️ Your turn

1. Hand-type a small test map — `data/maps/test_map.txt`, about 10×6, walls around the edge,
   an `@` inside, a wall or two in the middle to test against.
2. Create `src/dungeon.py` with a `TILE = 64` constant and a `Dungeon` class. Its
   `__init__` (or a `load(path)` function — your structure) reads the file and builds:
   `self.grid` (list of lists of chars), `self.width` / `self.height` (in cells),
   `self.start` (the `@` cell as a `(col, row)` tuple).
3. Add `walkable(self, cell)` — unpack the tuple, bounds-check it, then answer from the char.
4. Tiles — **your call**, two roads to the same place:
   - *Placeholder first:* two flat-color `pygame.Surface((TILE, TILE))`s (stone-grey wall,
     dirt-brown floor), art later. Gets you moving today.
   - *Art first:* draw two 64×64 tiles (floor, wall) on the tablet now. Craft guidance: tiles
     are the *background* — keep them low-detail and low-contrast on purpose, so the tokens
     you drew in 3.4 pop on top of them. A floor is texture, not a painting.
   Either way, keep a dict mapping char → tile surface. That dict grows in 4.2 and 4.5.
5. Add `draw(self, surface)`: two nested loops (rows, then cols), blit the tile for each
   char. Space (void) draws nothing — `dict.get` returning `None` is your friend.
6. Bottom of the file: a standalone `run()` (small loop, like your dice tray has) that opens
   the window and draws the test map, plus an `if __name__ == "__main__":` block that first
   asserts a couple of `walkable` answers on known cells, then calls `run()`. Try it:
   ```bash
   python3 -m src.dungeon
   ```

**Hints**
- Lines read from a file end with `"\n"` — strip it, or your rightmost column is newlines.
  `list("#...#")` turns a string into a list of its characters in one step.
- Rows in a hand-typed file may have *different lengths* (trailing spaces get eaten by
  editors). Either pad rows to the longest, or make `walkable` treat "past the end of this
  row" as void. Decide once, write it down in a comment.
- Careful with tuple order: the file is read row by row, but we agreed cells are
  `(col, row)`. `grid[row][col]` — row first in the lookup, col first in the tuple. This
  will bite exactly once; make it today, on a 10×6 map, not in 4.3.
- The image cache you built for tokens in M3 doesn't care whether it's loading a token or a
  tile — reuse it if you went the art road.

## ✅ Done when

`python3 -m src.dungeon` opens a window showing your little test map as tiles — walls where
you typed `#`, floors where you typed `.` — and the self-test asserts pass. You drew a
dungeon by typing.

Tell Claude **"done with 4.1"**.

---
**Next:** Lesson 4.2 — Design the tutorial dungeon: rooms, corridors, a boss chamber.
