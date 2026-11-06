---
event: POCTF 2026
category: Miscellaneous
wave: 1
points: 101
status: solved
date: 2026-11-06
tags:
  - ctf/poctf
  - misc/lights-out
  - technique/gf2-linear-algebra
---

# 🕯️ The Apparatus, Invocation

> [!info] Challenge
> **POCTF 2026** · Miscellaneous · Wave 1 · 101 pts
> A séance apparatus with 49 candles in a 7×7 grid. To invoke it, snuff them all.

*Challenge page with the starting board*

![Challenge page with the starting board|700](W1-the%20apparatus%20invocation_1.png)

<br>

> [!quote] Given
> A 7×7 grid of candles, 23 lit. Clicking a candle toggles it and its 4 cardinal neighbours. Every candle must end up dark.

---

## 1 · Identify the puzzle

The inscription says each press stirs the four cardinal neighbours. That is the classic **Lights Out** puzzle.

The notes give away the key property: *order does not matter, only the set.*

> [!abstract] Why order doesn't matter
> Each press is a toggle (XOR). XOR is commutative, so any order gives the same board.
> Pressing a candle twice cancels out, so each candle is either pressed **once** or **not at all**.

So the question becomes: **which set of candles do I press?** Clicking around by hand wastes time. Solve it as math.

> [!warning] Common mistake
> The notes say *your team's pattern is your own*. Each team gets a different starting board, so you can't copy someone else's press list. Solve your own board.

---

## 2 · Turn the board into an equation

Number the cells 0 to 48 (row by row). Write the board as a vector `b` (1 = lit).

For each cell `i`, `x[i] = 1` means "press it". Pressing cell `j` flips cell `i` when `i` is `j` itself or a cardinal neighbour. Call that 49×49 matrix `A`.

We need every candle dark:

> [!abstract] Equation (mod 2)
> ```
> A · x = b   (mod 2)
> ```

My starting board (from the screenshot):

```
. O . . . . .
. . . O . O .
O . . O O . O
O O O O O . O
O . . . O O .
O . O . . O .
O O . O . O .
```

---

## 3 · Solve with Gaussian elimination over GF(2)

Same as normal Gaussian elimination, but addition is XOR and there's no division.

```python
N = 7
board = [
    "0100000",
    "0001010",
    "1001101",
    "1111101",
    "1000110",
    "1010010",
    "1101010",
]
b = [int(c) for row in board for c in row]

def idx(r, c): return r * N + c

# Press matrix: each press toggles itself + 4 cardinal neighbours
A = []
for r in range(N):
    for c in range(N):
        row = [0] * (N * N)
        for dr, dc in [(0,0),(1,0),(-1,0),(0,1),(0,-1)]:
            rr, cc = r + dr, c + dc
            if 0 <= rr < N and 0 <= cc < N:
                row[idx(rr, cc)] = 1
        A.append(row)

# Gaussian elimination over GF(2)
M = [A[i][:] + [b[i]] for i in range(N * N)]
rank, where = 0, [-1] * (N * N)
for col in range(N * N):
    piv = next((r for r in range(rank, N * N) if M[r][col]), None)
    if piv is None:
        continue
    M[rank], M[piv] = M[piv], M[rank]
    for r in range(N * N):
        if r != rank and M[r][col]:
            M[r] = [x ^ y for x, y in zip(M[r], M[rank])]
    where[col] = rank
    rank += 1
x = [M[where[c]][-1] if where[c] != -1 else 0 for c in range(N * N)]

print("rank:", rank, "presses:", sum(x))
for r in range(N):
    print(" ".join("X" if x[idx(r, c)] else "." for c in range(N)))
```

Output:

```
rank: 49 presses: 15
. X . . . . .
X . X . . . .
X X X . . X .
. X X . . X .
X . . . . . .
. . X . X . .
. X . . X . .
```

> [!success] Rank 49 = unique solution
> The 7×7 matrix is full rank, so every board has exactly one press set. Mine needs **15 presses**.

No-code option: any online "Lights Out solver" that supports 7×7 does the same thing.

---

## 4 · Press the pattern

Click every `X` cell once, in any order. After 15 presses all candles go dark and the apparatus speaks.

![Solved board with the flag|700](W1-the%20apparatus%20invocation_result.png)

---

## 🚩 Flag

> [!check] Solved
> `POCTF{3.1511.IZNLPORI4CUWPDWA.QKFPOXCILYVHWPW3K7T4TEE4AR}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - When a puzzle says "order doesn't matter, only the set", think XOR and linear algebra over GF(2).
> - Pressing a cell twice does nothing, so the answer is a yes/no per cell. That turns a click puzzle into `A·x = b`.
> - Check the press counter. 15 presses on screen matched the script, which confirmed the board was read right.
> - Related: [[W2-The Apparatus Rapport]] (same Apparatus series)
