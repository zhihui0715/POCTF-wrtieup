---
event: POCTF 2026
category: Crypto
wave: 2
points: 300
series: The Apparatus (2 of 8)
status: solved
date: 2026-10-31
tags:
  - ctf/poctf
  - crypto/vigenere
  - technique/logic
  - technique/bruteforce
---

# 🎲 The Apparatus, Rapport

> [!info] Challenge
> **POCTF 2026** · Crypto · **Wave 2** · 300 pts · The Apparatus series, 2 of 8
> X won a game of Tic-Tac-Toe. The order in which each square was played is the key to the ciphertext.

*Challenge description*

![Challenge description|700](W2-the%20apparatus%20rapport_1.png)

<br>

*Whitmore's note*

![Whitmore's note|700](W2-the%20apparatus%20rapport_2.png)

<br>

*The board*

![The board|400](W2-the%20apparatus%20rapport_3.png)

<br>

*Ciphertexts*

![Ciphertexts|700](W2-the%20apparatus%20rapport_4.png)

<br>

> [!quote] Given
> **Board:** X on A, B, C, E, H · O on D, F, G, I
> **Primary:** `PUJ\J!7125786GX\9[5Va\;U5DIF[5JKLZ\UYIRRRFIKWBOXV;GFZS5U%`
> **Secondary:** `B '{eqv#bnj'j}%cvi,&i"$yjh!bxlixm"gsa}u(fzv#ooz'ziywuoej3({j"rqet'|lj"zby4`

---

## 1 · Read the board with logic

```
 A | B | C        X | X | X
---+---+---      ---+---+---
 D | E | F   →    O | X | O
---+---+---      ---+---+---
 G | H | I        O | X | O
```

- 5 X and 4 O, so the game lasted 9 moves. X played moves 1, 3, 5, 7, 9.
- **B, E, H is also a winning column.** If B had been played early, X would have won with that column and the game would have stopped.
- So X's last move **must be B**. It completes the top row and the middle column at the same time.

> [!success] Move 9 = B
> That leaves 4! × 4! = **576** possible orders for the other 8 moves.

> [!warning] "Solved, but also needs to be solved"
> The board is the final result. You work backwards to find the order the moves were played in.

---

## 2 · Brute force with the flag prefix

Try every legal order as the key, and keep the one that decrypts the primary message to something starting with `POCTF{`.

The cipher is **Vigenère over printable ASCII** (95 characters, space to `~`). Each key letter shifts by its board position: A = 0, B = 1, … I = 8.

> [!abstract] Formula
> ```
> plain = ((cipher - 32) - (key - 'A')) mod 95 + 32
> ```

Two orders give a `POCTF` start:

| Key | Primary output | Result |
|---|---|:-:|
| `AGHIEDCFB` | `POCTF}5,1511.CUZ4...` | ❌ broken |
| `AGHIEFCDB` | `POCTF{5.1511.CSZ6...` | ✅ clean |

---

## 3 · Confirm with the secondary message

The secondary message uses the same key, and gives a clear tiebreak:

| Key | Secondary output |
|---|---|
| `AGHIEDCFB` | By sant}and by"aqh, by vhc breatj... |
| `AGHIEFCDB` | **By salt and by ash, by the breath drawn but not returned, we open the way.** |

> [!success] Key = `AGHIEFCDB`
> X: A → H → E → C → B · O: G → I → F → D

---

## 4 · Solve script

```python
from itertools import permutations

P = r'PUJ\J!7125786GX\9[5Va\;U5DIF[5JKLZ\UYIRRRFIKWBOXV;GFZS5U%'
lines = ["ABC","DEF","GHI","ADG","BEH","CFI","AEI","CEG"]
win = lambda s: any(all(c in s for c in l) for l in lines)

def legal(seq):
    xs, os = set(), set()
    for i, c in enumerate(seq):
        (xs if i % 2 == 0 else os).add(c)
        if (win(xs) or win(os)) and i != len(seq) - 1:
            return False   # game would have ended early
    return win(xs) and not win(os)

def dec(c, k):
    return ''.join(chr((ord(a) - 32 - (ord(k[i % len(k)]) - 65)) % 95 + 32)
                   for i, a in enumerate(c))

for xp in permutations("ABCEH"):
    for op in permutations("DFGI"):
        key = ''.join(x + o for x, o in zip(xp, op)) + xp[4]
        if legal(key) and dec(P, key).startswith("POCTF{"):
            print(key, dec(P, key))
```

---

## 🚩 Flag

> [!check] Solved
> `POCTF{5.1511.CSZ6Z5PZT7P3AHFU.BGGXYTYCKJNAGHVBIQN7BDWR5O}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - Use game rules as constraints. One rule ("the game ends the moment X wins") cut the search down and fixed the last move.
> - When the search space is small (576 here), brute force it with a known prefix instead of guessing.
> - If more than one key passes the prefix check, use a second ciphertext or the flag format to pick the right one.
> - Ciphertext full of symbols like `\ [ ; %` usually means the cipher works over all printable ASCII, not just A to Z.
> - Related: [[W1-Letters Never Sent]] (same Whitmore storyline, crib technique)
