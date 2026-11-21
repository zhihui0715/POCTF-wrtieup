---
event: POCTF 2026
category: Steganography
wave: 8
points: 141
status: solved
date: 2026-11-21
tags:
  - ctf/poctf
  - steg/image
  - technique/tartan-weave
  - technique/xor
---

# 🧵 The Pattern Language

> [!info] Challenge
> **POCTF 2026** · Steganography · Wave 8 · 141 pts
> A grayscale plaid PNG. Each thread direction is 16 bands of gray, and each gray is one hex digit. The nonce is the vertical sequence XOR the horizontal sequence.

*Challenge page*

![Challenge page|700](W8-the%20pattern%20language_1.png)

<br>

> [!quote] Given
> `pattern-1511.png` (per-team), 440×440 RGB, MD5 `33522e00a3cca6ec34cbf295c15185ad`
> The Gaelic line *"Deagh fhortan leis an t-sealg agad"* means "good luck with your hunt". Flavor only.

![Swatch|350](W8-the%20pattern%20language_2.png)

---

## 1 · Rule out the usual places

"Inspect it like you'd inspect anything else", so the standard checks first:

| Check | Result |
|---|---|
| MD5 vs page | matches |
| PNG chunks | only `IHDR`, `IDAT`, `IEND`. No text chunks |
| Data after `IEND` | none |
| `strings` | nothing readable |
| Colors | 13 total: one cream border `(240,235,220)` + 12 pure grays |

No metadata and no appended data, so the message is in the pixels.

---

## 2 · Every gray is a hex digit

All 12 grays are multiples of 17:

```
0  17  34  68  85  119  136  153  170  204  221  238
0   1   2   4   5    7    8    9    a    c    d    e
```

255 / 15 = 17, so `gray // 17` maps each shade to 0 to 15, one hex digit. That's the first strong signal.

---

## 3 · Separate the two thread directions

Zooming in (12×12 px from the top-left corner):

![Weave close-up|240](W8-the%20pattern%20language_3.png)

It's a strict checkerboard, which is how a plain weave looks: every thread alternates over and under. So:

- pixels where `(row + col)` is **even** show the **vertical** thread (warp)
- pixels where `(row + col)` is **odd** show the **horizontal** thread (weft)

I checked every column and every row: the even pixels never change down a column, and the odd pixels never change along a row. That's the "honest weave": no pixel breaks the rule.

Inside the 20 px border, the 400×400 swatch has **16 bands of 25 px** in each direction:

```
warp (left → right)  cc1487542004e2ea
weft (top → bottom)  095204e15cd4e718
```

> [!note] Fake wide stripes
> On the warp, two stripes look 50 px wide. They're two neighbouring 25 px bands with the same gray (`cc` and `00`). Read by 25 px band, not by visible stripe.

---

## 4 · Combine them

Neither sequence alone is the nonce. Both were rejected.

A real tartan uses the **same** sequence for warp and weft. Here they differ, so the message is in how they relate. XOR digit by digit:

```
warp   c c 1 4 8 7 5 4 2 0 0 4 e 2 e a
weft   0 9 5 2 0 4 e 1 5 c d 4 e 7 1 8
XOR    c 5 4 6 8 3 b 5 7 c d 0 0 5 f 2
```

---

## 5 · Solver

```python
import sys, numpy as np
from PIL import Image
g = np.array(Image.open(sys.argv[1]).convert("L")).astype(int)[20:420, 20:420]  # drop cream border
# plain weave: (row+col) even shows the vertical thread, odd shows the horizontal thread
warp = [g[0 if c % 2 == 0 else 1, c] // 17 for c in range(12, 400, 25)]   # centre of each 25 px band
weft = [g[r, 0 if r % 2 == 1 else 1] // 17 for r in range(12, 400, 25)]
print("warp ", "".join("%x" % v for v in warp))
print("weft ", "".join("%x" % v for v in weft))
print("nonce", "".join("%x" % (a ^ b) for a, b in zip(warp, weft)))
```

```
$ python3 plaid_solve.py pattern-1511.png
warp  cc1487542004e2ea
weft  095204e15cd4e718
nonce c54683b57cd005f2
```

---

## 🚩 Flag

> [!check] Solved
> Raw nonce: `c54683b57cd005f2`

---

## 💡 Lessons

> [!tip]- Click to expand
> - Gray values that are all multiples of 17 = 16 levels = one hex digit each.
> - A checkerboard texture means plain weave: split the pixels by `(row + col) % 2` to get the two thread sets.
> - Read by fixed band width, not by visible stripe. Equal neighbours merge into one wide stripe.
> - When you get two same-length sequences and neither works alone, try combining them. XOR is the first thing to try.
> - Knowing the domain helps: real tartans use the same thread count both ways, so a mismatch is the clue.
> - Related: [[W4-Velocity]] (also 16 hex digits from one visual property)
