---
event: POCTF 2026
category: Steganography
wave: 5
points: 100
status: solved
date: 2026-11-21
tags:
  - ctf/poctf
  - steg/pdf
  - technique/pdf-content-stream
  - technique/vector-geometry
---

# 🔠 The Hidden Path

> [!info] Challenge
> **POCTF 2026** · Steganography · Wave 5 · 100 pts
> A one-page "type specimen" PDF shows 16 house-shaped glyphs. They look the same, but each one's right edge has a slightly different height. Those heights are the message.

*Challenge page*

![Challenge page|700](W5-the%20hidden%20path_1.png)

<br>

> [!quote] Given
> `specimen-1511.pdf` (per-team), 2.4 KB, made with ReportLab

---

## 1 · Look at the page

The page has a title, 16 outlined shapes in a 4×4 grid, and one footer line in small italic text:

![Rendered page|500](W5-the%20hidden%20path_2.png)

> [!tip] The footer is the hint
> *"Each glyph's rightmost vertical extends higher or lower than its neighbors by design."*

So the data sits in the shape geometry, not in any text. The brief says the same thing: "the message isn't necessarily in the letters themselves."

Metadata (`pdfinfo`) is empty (`anonymous`, `untitled`, year 2000 timestamps), and `strings` shows no hidden text. Nothing to find there.

---

## 2 · Decode the content stream

The page content is one stream with `/Filter [ /ASCII85Decode /FlateDecode ]`. Python undoes both:

```python
import re, zlib, base64
d = open("specimen-1511.pdf", "rb").read()
raw = re.search(rb"stream\r?\n(.*?~>)", d, re.S).group(1)
print(zlib.decompress(base64.a85decode(raw, adobe=True)).decode("latin1"))
```

Each glyph is a closed 5-point path (`m` = move, `l` = line, `h` = close, `S` = stroke). Glyph #01:

```
n 72 633.6 m 142.56 633.6 l 142.56 686.4 l 107.28 699.12 l 72 680.4 l h S
```

| Point | Meaning | y |
|---|---|:-:|
| 1 | bottom-left | 633.6 |
| 2 | bottom-right | 633.6 |
| 3 | **top of right edge** | **686.4** ← changes per glyph |
| 4 | roof peak | 699.12 |
| 5 | top of left edge | 680.4 |

The left edge is always **46.8 pt** tall in every glyph. Only point 3 moves.

---

## 3 · Turn heights into hex

Subtract the left-edge height from the right-edge height:

| # | Right height | − 46.8 | ÷ 2 | Hex |
|:-:|:-:|:-:|:-:|:-:|
| 01 | 52.8 | 6 | 3 | `3` |
| 02 | 56.8 | 10 | 5 | `5` |
| 03 | 58.8 | 12 | 6 | `6` |
| 04 | 70.8 | 24 | 12 | `c` |
| 05 | 50.8 | 4 | 2 | `2` |
| 06 | 72.8 | 26 | 13 | `d` |
| 07 | 60.8 | 14 | 7 | `7` |
| 08 | 56.8 | 10 | 5 | `5` |
| 09 | 68.8 | 22 | 11 | `b` |
| 10 | 74.8 | 28 | 14 | `e` |
| 11 | 46.8 | 0 | 0 | `0` |
| 12 | 76.8 | 30 | 15 | `f` |
| 13 | 52.8 | 6 | 3 | `3` |
| 14 | 62.8 | 16 | 8 | `8` |
| 15 | 66.8 | 20 | 10 | `a` |
| 16 | 52.8 | 6 | 3 | `3` |

Every difference is even, and every value lands in 0 to 15. That's one hex nibble per glyph at **2 pt per step**. 16 glyphs × 4 bits = 64 bits, which matches the 16-hex-char nonce inside full POCTF flags.

> [!success] Sanity check
> Glyph #11 has a difference of exactly 0, so its right edge matches its left edge. That confirms the left edge is the baseline, not the roof peak.

---

## 4 · Solver

```python
import re, zlib, base64, sys

data = open(sys.argv[1], "rb").read()
raw = re.search(rb"stream\r?\n(.*?~>)", data, re.S).group(1)
stream = zlib.decompress(base64.a85decode(raw, adobe=True)).decode("latin1")

nonce = ""
for path in re.findall(r"n (.*?) h\nS", stream):
    pts = [tuple(map(float, p.split()[:2])) for p in re.split(r" [ml] ?", path) if p.strip()]
    base = pts[0][1]                 # bottom-left y
    right = pts[2][1] - base         # right edge height
    left = pts[4][1] - base          # left edge height (always 46.8)
    nonce += "%x" % round((right - left) / 2)
print(nonce)
```

```
$ python3 solve.py specimen-1511.pdf
356c2d75be0f38a3
```

---

## 🚩 Flag

> [!check] Solved
> Raw nonce: `356c2d75be0f38a3`

> [!warning] Submit the raw nonce
> `POCTF{356c2d75be0f38a3}` is rejected. A full POCTF flag has more parts than the nonce (score, team ID, nonce, check code), so you can't build it by wrapping the nonce. Paste the 16 hex chars on their own.

---

## 💡 Lessons

> [!tip]- Click to expand
> - A PDF is a program that draws. Decode the content stream and read the drawing commands, don't trust what the render looks like.
> - `/ASCII85Decode /FlateDecode` filters undo in that order: `base64.a85decode(..., adobe=True)` then `zlib.decompress`.
> - Find what stays constant first (here, the 46.8 pt left edge). The value that changes against it is the data.
> - Even steps and a 0 to 15 range point straight to hex nibbles.
> - When a challenge only hides the nonce, submit it raw. Don't wrap it in `POCTF{}`.
> - Related: [[W3-Columns of Holes]] (data hidden in layout, not text)
