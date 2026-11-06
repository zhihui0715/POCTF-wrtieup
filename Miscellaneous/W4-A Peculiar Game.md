---
event: POCTF 2026
category: Miscellaneous
wave: 4
points: 137
status: solved
date: 2026-11-06
tags:
  - ctf/poctf
  - misc/chess
  - technique/steganography
---

# ♟️ A Peculiar Game

> [!info] Challenge
> **POCTF 2026** · Miscellaneous · Wave 4 · 137 pts
> An 1887 chess column prints a correspondence game. The moves make no sense as chess. They spell a 16-hex nonce.

*Challenge page*

![Challenge page|700](W4-a%20peculiar%20game_1.png)

<br>

*The article (per-team PDF)*

![The article|600](W4-a%20peculiar%20game_article.png)

<br>

> [!quote] Given
> ```
> 1. Nxc3 d4  2. b4 f4  3. b4 Nxa3  4. b4 a4
> 5. Nxh3 f4  6. d4 c4  7. d4 b4    8. h4 b4
> ```

---

## 1 · Check the PDF for anything hidden

Before decoding, I dumped the raw content stream with `qpdf --qdf`. No white text, no off-page text, no extra objects. Everything is in the printed game, so the moves are the message.

---

## 2 · Spot what's wrong with the moves

The game is impossible as chess:

- `1. Nxc3` captures on move 1. There's nothing on c3 to capture.
- Black moves to **rank 4** with pawns (`d4`, `f4`, `a4`). Black's pawns start on rank 7 and can't get there.
- White plays `b4` three times in a row.

So ignore the chess rules and look at the pattern:

| Move type | Always lands on |
|---|---|
| Knight capture `Nx…` | rank **3** |
| Pawn push | rank **4** |

> [!success] Each move = 4 bits
> 16 moves → 16 hex digits, which matches the 16-hex nonce.
> Each move holds **3 bits** (file a to h = 0 to 7) + **1 bit** (knight capture or pawn push).

---

## 3 · Find the right bit order

Knowing it's 4 bits per move isn't enough. The two parts can be combined several ways. I tried three:

| Ordering | Rule | Result |
|---|---|---|
| Rank first, rank 3 low | a3–h3 = 0–7, a4–h4 = 8–F | `2B9D90987DBAB9F9` ❌ |
| Rank first, rank 4 low | a4–h4 = 0–7, a3–h3 = 8–F | `A3151810F5323171` |
| **File first** | **a3=0, a4=1, b3=2, b4=3 … h4=F** | **`473B3031EB7573F3`** ✅ |

The working order puts the **file in the top 3 bits** and the **move type in the bottom bit**:

> [!abstract] Formula
> ```
> nibble = file_index × 2 + (1 if pawn push to rank 4 else 0)
> ```
> `file_index`: a = 0, b = 1, … h = 7

| Move | Nxc3 | d4 | b4 | f4 | b4 | Nxa3 | b4 | a4 | Nxh3 | f4 | d4 | c4 | d4 | b4 | h4 | b4 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| File | 2 | 3 | 1 | 5 | 1 | 0 | 1 | 0 | 7 | 5 | 3 | 2 | 3 | 1 | 7 | 1 |
| Bit | 0 | 1 | 1 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| Hex | 4 | 7 | 3 | B | 3 | 0 | 3 | 1 | E | B | 7 | 5 | 7 | 3 | F | 3 |

```python
import re

moves = "Nxc3 d4 b4 f4 b4 Nxa3 b4 a4 Nxh3 f4 d4 c4 d4 b4 h4 b4".split()

nonce = ""
for m in moves:
    file, rank = re.search(r"([a-h])([34])$", m).groups()
    nonce += "%X" % ("abcdefgh".index(file) * 2 + (rank == "4"))
print(nonce)   # 473B3031EB7573F3
```

> [!warning] Common mistake
> Reading the squares row by row (a3, b3, c3 … then a4, b4 …) feels natural but gives the wrong nonce. When a scheme has 2 parts, try every order before deciding the idea is wrong.

---

## 4 · Submit

`473B3031EB7573F3` was accepted.

---

## 🚩 Flag

> [!check] Solved
> Nonce: `473B3031EB7573F3`

---

## 💡 Lessons

> [!tip]- Click to expand
> - Illegal moves are the clue. Look for what's constant (only ranks 3 and 4) and what changes (the file).
> - Count the symbols: 16 moves for a 16-hex nonce means 1 move = 1 hex digit.
> - The piece and capture (`Nx`) weren't decoration. They duplicate the rank bit, which made the 1-bit split easy to spot.
> - The annotations ("Vienna Club", "Anderssen–Kolisch", "peculiar diagonal") are flavour text. Don't chase them.
> - Related: [[W3-Columns of Holes]] (same "pick out the hex from a 19th/20th-century document" style)
