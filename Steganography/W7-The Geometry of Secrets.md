---
event: POCTF 2026
category: Steganography
wave: 7
points: 140
status: solved
date: 2026-11-21
tags:
  - ctf/poctf
  - steg/3d-model
  - technique/wavefront-obj
  - technique/binary-hex
---

# 🧊 The Geometry of Secrets

> [!info] Challenge
> **POCTF 2026** · Steganography · Wave 7 · 140 pts
> A small Wavefront `.obj` model. Its first 16 vertices each encode one hex digit: three bits from the signs of x, y, z and one bit from the size (0.5 or 1.0).

*Challenge page*

![Challenge page|700](W7-the%20geometry%20of%20secrets_1.png)

<br>

> [!quote] Given
> `piece-1511.obj` (per-team), 35 lines, 782 bytes

---

## 1 · Read the file

`.obj` is plain text, so just open it:

```
# Marchetti Modeling Suite — export
o Piece
v -0.5000 -0.5000 -0.5000
v -0.5000 0.5000 0.5000
v 1.0000 1.0000 1.0000
...                          (16 vertices)
# reference geometry follows
v 2.0000 2.0000 2.0000
...                          (8 vertices, a ±2 cube)
s off
f 17 18 19 20
f 21 22 23 24
f 17 18 22 21
```

`cat -A` showed no trailing whitespace, odd characters or extra precision. Every number is written as `%.4f`.

| Part | What it is |
|---|---|
| Vertices 1 to 16 | Data. No face uses them, so they don't draw anything |
| Vertices 17 to 24 | A ±2 cube labelled "reference geometry" |
| 3 faces | Only use the reference cube. It's what makes the file look like a model |

---

## 2 · Count the information per vertex

Every data vertex has `|x| = |y| = |z|`, and that value is always **0.5 or 1.0**. So each vertex is fully described by:

- sign of x (2 options)
- sign of y (2 options)
- sign of z (2 options)
- size: 0.5 or 1.0 (2 options)

2 × 2 × 2 × 2 = **16 = one hex digit**. 16 vertices = 16 hex digits = a nonce. That's the "precision in every dimension": every coordinate carries a bit.

---

## 3 · Find the bit order (the hard part)

Knowing it's 4 bits isn't enough. You also need the order of the bits and whether `+` means 1 or 0, and that gives 96 possible readings. Nothing in the file confirms which is right, so wrong guesses cost submissions.

What I tried:

| Reading | Result |
|---|:-:|
| Octant index from the reference cube's corner order, far = +8 | ❌ |
| Same, near = +8 | ❌ |
| Tesseract numbering `8w + 4z + 2y + x`, outer = 1 | ❌ |
| Same, inner = 1 | ❌ |
| **Bits read left to right as `x y z size`, + = 1, 1.0 = 1** | ✅ |

> [!warning] Overthinking it
> The "reference geometry" cube and the inner/outer cube shape (it looks like a tesseract drawing) both pulled me toward clever orderings. The answer was the plainest one: read the line left to right, x then y then z, then the size, as a 4-bit binary number. The reference cube was decoration.

Worked example, vertex 3 = `(1.0, 1.0, 1.0)`:

```
x>0  y>0  z>0  size=1.0
 1    1    1     1       → 1111 → f
```

Vertex 1 = `(-0.5, -0.5, -0.5)` → `0000` → `0`.

![Vertex plot|550](W7-the%20geometry%20of%20secrets_2.png)

---

## 4 · Solver

```python
import sys
V = [tuple(map(float, l.split()[1:])) for l in open(sys.argv[1]) if l.startswith("v ")]
nonce = ""
for x, y, z in V[:16]:                            # last 8 vertices are the reference cube
    bits = [x > 0, y > 0, z > 0, abs(x) == 1.0]   # x y z signs, then size
    nonce += "%x" % int("".join(str(int(b)) for b in bits), 2)
print(nonce)
```

```
$ python3 geo_solve.py piece-1511.obj
06f9e9d928c0cc17
```

---

## 🚩 Flag

> [!check] Solved
> Raw nonce: `06f9e9d928c0cc17`

---

## 💡 Lessons

> [!tip]- Click to expand
> - Model files (`.obj`, `.ply`, `.stl` in ASCII) are text. Read them before opening them in Blender.
> - Vertices that no face uses are invisible in a viewer, so they're a natural place to hide data.
> - Count the distinct values first: 2 sign options × 3 axes × 2 sizes = 16 told me "one hex digit per vertex".
> - When the bit order is ambiguous, try the plainest reading first: fields in the order they're written, MSB first, positive/bigger = 1.
> - Labels like "reference geometry" can be decoys. Don't build the decode around them unless the plain reading fails.
> - Related: [[W5-The Hidden Path]] (also data in shape geometry)
