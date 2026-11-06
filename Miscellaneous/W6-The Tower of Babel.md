---
event: POCTF 2026
category: Miscellaneous
wave: 6
points: 141
status: solved
date: 2026-11-06
tags:
  - ctf/poctf
  - misc/encoding
  - technique/base-n
  - technique/transposition
---

# 🗼 The Tower of Babel

> [!info] Challenge
> **POCTF 2026** · Miscellaneous · Wave 6 · 141 pts
> A nonce wrapped in 5 layers: 4 base-N encodings and 1 transposition, in an unknown order. Peel them off by reading each layer's character set.

*Challenge page*

![Challenge page|700](W6-the%20tower%20of%20babel_1.png)

<br>

> [!quote] Given
> `babel-1511.txt` (per-team): a reference sheet describing 5 operations, plus a 399-character wrapped message made only of `A E I O U Y X`.

---

## 1 · Know the 5 operations

| Name on the sheet | Operation | Alphabet / rule |
|---|---|---|
| The ternary clerk | Base 3 | `0 1 2` |
| The coin's purse | Base58 (Bitcoin) | alphanumeric, **no `0 O I l`** |
| The RFC's letter | Base85, RFC 1924 | `0-9 A-Z a-z` + `!#$%&()*+-;<=>?@^_`{|}~` |
| The vowel's cadence | Base 7 | `A E I O U Y X` = 0 to 6 |
| The Zodiac's trick | Columnar transposition | rows of width 7, read down columns, last row padded with `0` |

Each base-N layer treats the whole string as **one big number**. That's why every layer changes the length.

> [!abstract] The key trick
> The transposition pads with `0`. Base58 never uses `0`. So if you see base58-looking text that contains `0`, it's the transposition wrapped around base58.

---

## 2 · Peel layer by layer

Look at the character set, pick the operation that matches, decode, repeat.

| # | What the text looks like | Operation | Length after |
|:-:|---|---|:-:|
| 1 | only `A E I O U Y X`, 399 chars | Vowel base-7 | 140 |
| 2 | has `` ` `` `<` `>` `{` `^` | RFC 1924 base85 | 112 |
| 3 | alphanumeric, but contains `0`; 112 = 7 × 16 | Zodiac transposition | 109 |
| 4 | base58 alphabet | Base58 | 80 |
| 5 | only `0 1 2` | Ternary | **16** |

> [!warning] Common mistake
> Layer 2 is 140 chars, which is also a multiple of 7, so it *could* be the transposition. Untransposing it first gives binary garbage. Decoding it as base85 gives clean text. Always try the option that produces readable output.

> [!success] Padding check
> In layer 3 the three `0`s sit at positions 79, 95 and 111. With 16 rows, those are the bottom cells of columns 5, 6 and 7, which is exactly where right-side padding of the last row lands. That confirmed the transposition was read correctly.

So the order of application was:

```
nonce → ternary → base58 → transposition → base85 → vowel base-7
```

---

## 3 · Solve script

```python
import sys

VOWEL = "AEIOUYX"
B85   = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz!#$%&()*+-;<=>?@^_`{|}~"
B58   = "123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz"
TERN  = "012"

def from_base(s, alpha):
    """Read s as one big number in this alphabet, return it as text."""
    n = 0
    for ch in s:
        n = n * len(alpha) + alpha.index(ch)
    return n.to_bytes((n.bit_length() + 7) // 8, "big").decode()

def untranspose(s, width=7):
    """Undo 'write in rows of 7, read down columns', then strip '0' padding."""
    rows = len(s) // width
    cols = [s[c * rows:(c + 1) * rows] for c in range(width)]
    return "".join(cols[c][r] for r in range(rows) for c in range(width)).rstrip("0")

msg = open(sys.argv[1]).read().split("Wrapped message:")[1].strip()

s = from_base(msg, VOWEL); print("vowel   ->", len(s), s[:50])
s = from_base(s, B85);     print("base85  ->", len(s), s[:50])
s = untranspose(s);        print("zodiac  ->", len(s), s[:50])
s = from_base(s, B58);     print("base58  ->", len(s), s[:50])
s = from_base(s, TERN);    print("ternary ->", len(s), s)
```

Output:

```
vowel   -> 140 B_GWQ8Y_Lu2CCbx>cHe;I!3E1`mp?86<oc@J6^^I#G7Nk4!Jfa
base85  -> 112 Yd7k7moLxt9hrFQZibpu6haUYmr8gTzFvuunnvUFXRmL1rgD7X
zodiac  -> 109 Yiv7cULdbuXxpU7puZNK5kunUwE276nVeLKmhvj9ovoaUx1svL
base58  -> 80 21212101211200020012121101110022201120202022101001
ternary -> 16 a2d4e97b5cd50586
```

> [!note] Why not CyberChef?
> CyberChef's From Base85 defaults to the Ascii85 alphabet, and even with its IPv6 (RFC 1924) alphabet it decodes in 5-character blocks. This challenge encodes the whole string as one big number, so block decoding gives the wrong bytes. A hand-written base conversion avoids that.

---

## 4 · Submit

`a2d4e97b5cd50586` was accepted.

---

## 🚩 Flag

> [!check] Solved
> Nonce: `a2d4e97b5cd50586`

---

## 💡 Lessons

> [!tip]- Click to expand
> - The character set tells you the encoding. Check it after every layer.
> - A padding character that one alphabet forbids is a free marker. `0` in base58-looking text = transposition.
> - When two options fit (base85 vs transposition at layer 2), try both and keep the one that gives clean output.
> - One generic `from_base()` handles every base-N layer. Only the alphabet changes.
> - Related: [[W3-Columns of Holes]] (another "pick the right reading order" puzzle)
