---
event: POCTF 2026
category: Miscellaneous
wave: 3
points: 127
status: solved
date: 2026-11-06
tags:
  - ctf/poctf
  - misc/punchcard
  - technique/hollerith
  - technique/image-parsing
---

# 🗂️ Columns of Holes

> [!info] Challenge
> **POCTF 2026** · Miscellaneous · Wave 3 · 127 pts
> A 1967 memo and two IBM punchcards. Read the cards, then pull the 16-character nonce out of them using the format the memo describes.

*Challenge page*

![Challenge page|700](W3-columns%20of%20holes_1.png)

<br>

> [!quote] Given
> `job-ticket-1511.pdf` (per-team): page 1 is the memo, page 2 is two punchcards, `BATCH 1511-A` and `BATCH 1511-B`.

---

## 1 · Read the memo

![The memo|600](W3-columns%20of%20holes_memo.png)

The useful lines:

| Memo says | Meaning |
|---|---|
| Nonce is spread through the **payload region** | Only part of each card holds the nonce |
| At the **stride** given by the **PAT marker** | `PAT#` tells you which characters to pick |
| Combine **A, then B** | Card A's part comes first |
| Printed row at the top is **unreadable** | You can't just read the text strip. Decode the holes |

---

## 2 · Decode the punches

Each card is a standard 80-column IBM card with 12 rows (top to bottom: `12, 11, 0, 1, 2 … 9`). Each column is one character in **Hollerith code**:

| Punches | Characters |
|---|---|
| one digit row | `0` to `9` |
| `12` + `1`–`9` | `A` to `I` |
| `11` + `1`–`9` | `J` to `R` |
| `0` + `2`–`9` | `S` to `Z` |
| with an `8` punch | symbols, e.g. `3-8` = `#`, `0-1` = `/`, `2-8` = `:` |

*Card A*

![Card A|800](W3-columns%20of%20holes_card_a.png)

*Card B*

![Card B|800](W3-columns%20of%20holes_card_b.png)

160 columns by eye is slow and easy to get wrong. The cards are embedded images in the PDF, so I extracted them and found the holes by pixel colour:

```bash
pdfimages -png -f 2 -l 2 job-ticket-1511.pdf cards/c
```

Every hole is a dark blob about 12×27 px. Rows sit at fixed y values and columns are 19 px apart starting at x = 60, so each blob maps straight to a (row, column).

```python
import sys
import numpy as np
from PIL import Image
from scipy import ndimage

ROWS = ["12", "11", "0", "1", "2", "3", "4", "5", "6", "7", "8", "9"]
ROW_Y = [112, 154, 197, 240, 282, 324, 367, 410, 452, 494, 537, 580]

# IBM 029 keypunch code
CODE = {(): " "}
for d in range(10): CODE[(str(d),)] = str(d)
for i, ch in enumerate("ABCDEFGHI"): CODE[("12", str(i + 1))] = ch
for i, ch in enumerate("JKLMNOPQR"): CODE[("11", str(i + 1))] = ch
for i, ch in enumerate("STUVWXYZ"):  CODE[("0", str(i + 2))] = ch
CODE[("0", "1")] = "/"
CODE[("2", "8")] = ":"
CODE[("3", "8")] = "#"

def read_card(path):
    dark = np.asarray(Image.open(path).convert("L")) < 60
    lab, _ = ndimage.label(dark)
    cols = [set() for _ in range(80)]
    for s in ndimage.find_objects(lab):
        h, w = s[0].stop - s[0].start, s[1].stop - s[1].start
        if 8 < w < 30 and 15 < h < 50:          # hole-sized blobs only
            x = (s[1].start + s[1].stop) / 2
            y = (s[0].start + s[0].stop) / 2
            col = round((x - 60) / 19)
            row = int(np.argmin([abs(y - ry) for ry in ROW_Y]))
            cols[col].add(ROWS[row])
    return "".join(CODE.get(tuple(r for r in ROWS if r in c), "?") for c in cols)

for path in sys.argv[1:]:
    print(read_card(path))
```

Output:

```
JOB#1511A   PID7796309/10/67OP:ULJ03PAT#04  0NMF1LKM4KGL4BEVFZ6S4ZDD92AX1GO0FPPD
JOB#1511B   PID4121407/03/67OP:PAU06PAT#42  RLY6AU75B15W614RCGBAI9Y9DEF5B8H0N0FH
```

> [!success] No `?` in either card
> Every column matched a valid Hollerith code, so the hole detection is right.

Card layout:

| Columns | Field | Card A | Card B |
|:-:|---|---|---|
| 1–9 | Job | `JOB#1511A` | `JOB#1511B` |
| 13–20 | PID | `PID77963` | `PID41214` |
| 21–28 | Date | `09/10/67` | `07/03/67` |
| 29–36 | Operator | `OP:ULJ03` | `OP:PAU06` |
| 37–42 | **Pattern** | **`PAT#04`** | **`PAT#42`** |
| 45–80 | **Payload** (36 chars) | `0NMF…FPPD` | `RLY6…0NFH` |

---

## 3 · Work out the PAT marker

`PAT#04` and `PAT#42` are two digits each. Reading them as **start offset, then stride** (payload positions counted from 0):

| Card | PAT | Start | Stride | Picked |
|:-:|:-:|:-:|:-:|---|
| A | `04` | 0 | 4 | `0144F491` |
| B | `42` | 4 | 2 | `A7B564CB` |

```python
A = "0NMF1LKM4KGL4BEVFZ6S4ZDD92AX1GO0FPPD"
B = "RLY6AU75B15W614RCGBAI9Y9DEF5B8H0N0FH"
print(A[0::4][:8] + B[4::2][:8])   # 0144F491A7B564CB
```

> [!success] The picks are all hex
> All 16 picked characters are `0-9A-F`. The filler around them is full of letters like `N M K Z X`, and only about 40% of it happens to be hex. 16 hex picks in a row by chance is very unlikely, which confirms the reading.

> [!warning] Common mistake
> Reading `PAT#42` as stride 42 or "stride 4, offset 2" gives non-hex junk. The first digit is where to start, the second is how far to step.

---

## 4 · Submit

Combine A then B and submit the nonce. The server accepted it.

---

## 🚩 Flag

> [!check] Solved
> Nonce: `0144F491A7B564CB`

---

## 💡 Lessons

> [!tip]- Click to expand
> - If a PDF holds images, `pdfimages` gets them at full resolution. Much better than reading a screenshot.
> - Check your decoder against the known fields first. `JOB#1511A` matching the batch number proved the Hollerith table and row mapping were right.
> - When you're unsure how to read a parameter, look at the character set of the result. Hex picks among random filler is a strong signal.
> - Related: [[W2-Frequency and Consequence]] (same "16-char nonce, decode the medium" style)
