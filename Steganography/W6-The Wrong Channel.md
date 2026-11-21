---
event: POCTF 2026
category: Steganography
wave: 6
points: 141
status: solved
date: 2026-11-21
tags:
  - ctf/poctf
  - steg/image
  - technique/alpha-channel
  - technique/decoy-lsb
---

# 🎭 The Wrong Channel

> [!info] Challenge
> **POCTF 2026** · Steganography · Wave 6 · 141 pts
> An RGBA PNG full of noise. The RGB low bits are a random decoy. The nonce is 8 full bytes stored in the alpha (transparency) channel of the first 8 pixels in column 0.

*Challenge page*

![Challenge page|700](W6-the%20wrong%20channel_1.png)

<br>

> [!quote] Given
> `channel-1511.png` (per-team), 128×96, 8-bit **RGBA**

![Image|256](W6-the%20wrong%20channel_2.png)

---

## 1 · Check the file

```
$ file channel-1511.png
PNG image data, 128 x 96, 8-bit/color RGBA, non-interlaced
```

Chunks: only `IHDR`, `IDAT`, `IEND`. No text chunks, nothing after `IEND`.

The important detail is **RGBA**. A picture of pure noise has no reason to carry transparency, so the 4th channel is suspicious straight away. "The wrong channel" points the same way.

---

## 2 · Confirm the LSB decoy

The brief says LSB tools will find "something". Checking how often the lowest bit is 1 in each channel:

```
R LSB ones ratio: 0.505
G LSB ones ratio: 0.509
B LSB ones ratio: 0.505
A LSB ones ratio: 1.0
```

R, G and B sit at ~50%, which is what random noise looks like. `zsteg` and similar tools will print garbage from them. Alpha's LSB is almost all 1s, because nearly every pixel is fully opaque (255).

---

## 3 · Find the pixels that aren't opaque

```python
A = img[..., 3]
ys, xs = np.where(A != 255)
```

Only **8 pixels** out of 12,288, all in column 0, rows 0 to 7:

![Channels compared|800](W6-the%20wrong%20channel_3.png)

| Row | Alpha | Hex |
|:-:|:-:|:-:|
| 0 | 254 | `fe` |
| 1 | 140 | `8c` |
| 2 | 199 | `c7` |
| 3 | 190 | `be` |
| 4 | 154 | `9a` |
| 5 | 18 | `12` |
| 6 | 239 | `ef` |
| 7 | 225 | `e1` |

8 bytes = 16 hex digits = the nonce length. The data uses all 8 bits of each alpha value, so LSB tools never see it.

> [!tip] Why it's invisible
> Most of these pixels are still mostly opaque, and they sit on the edge of a noise image. Even row 5 (alpha 18, nearly transparent) is a single pixel you'd never notice.

---

## 4 · Solver

```python
import sys, numpy as np
from PIL import Image
a = np.array(Image.open(sys.argv[1]).convert("RGBA")).astype(int)
for k, name in enumerate("RGBA"):
    print(name, "LSB ones ratio:", round((a[..., k] & 1).mean(), 3))
A = a[..., 3]
ys, xs = np.where(A != 255)                   # the only pixels that aren't fully opaque
print(list(zip(ys.tolist(), xs.tolist())))
print("nonce", "".join("%02x" % A[y, x] for y, x in zip(ys, xs)))
```

```
$ python3 wc_solve.py channel-1511.png
R LSB ones ratio: 0.505
...
[(0, 0), (1, 0), (2, 0), (3, 0), (4, 0), (5, 0), (6, 0), (7, 0)]
nonce fe8cc7be9a12efe1
```

---

## 🚩 Flag

> [!check] Solved
> Raw nonce: `fe8cc7be9a12efe1`

---

## 💡 Lessons

> [!tip]- Click to expand
> - Run `file` first. "RGBA" on an image that has no reason for transparency is a lead.
> - An LSB ones-ratio of ~0.5 means random noise, not a message. Real text in LSBs is usually biased.
> - Don't only check bit 0. Look at the full value range of each channel (`np.unique`).
> - Look for outliers: 8 non-255 alpha values among 12,288 pixels stand out immediately.
> - Related: [[W8-The Pattern Language]] (also data in plain pixel values)
