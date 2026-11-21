---
event: POCTF 2026
category: Steganography
wave: 1
points: 113
status: solved
date: 2026-11-21
tags:
  - ctf/poctf
  - steg/whitespace
  - technique/trailing-whitespace
  - technique/binary-ascii
---

# 👻 The Invisible Text

> [!info] Challenge
> **POCTF 2026** · Steganography · Wave 1 · 113 pts
> A Python "diary reader" claims to decode a base64 + zlib payload. That payload is a decoy. The flag is in the spaces and tabs at the end of each line.

*Challenge page*

![Challenge page|700](W1-the%20invisible%20text_1.png)

<br>

> [!quote] Given
> `invisible_text.py` (per-team). Hint on the page: *"Run it, read it, listen for what it says silently."*

---

## 1 · Run it: the decoy

The script joins 44 base64 chunks, then base64-decodes and zlib-inflates them. Running the same logic fails right away:

```
binascii.Error: Incorrect padding
```

So the "diary entry" never decodes. It exists to pull you into fixing base64 padding and zlib errors. The real message is in the part of the file you can't see.

---

## 2 · Read it: show the invisible characters

In VS Code, turn on **View → Render Whitespace**. Or print what follows the last visible character on each line:

```python
import re
for n, line in enumerate(open("invisible_text.py", encoding="utf-8"), 1):
    print(n, repr(re.search(r"[ \t]*$", line.rstrip("\n")).group(0)))
```

```
1  '   \t \t    '
2  '\t'
3  '     \t  \t\t\t\t'
4  '\t'
5  '     \t    \t\t'
...
45 '     \t\t\t\t\t \t'
46 '\t'
```

The pattern:

- **Odd lines (1 to 45)** end in a block of spaces and tabs. These carry the data.
- **Even lines (2 to 46)** end in a single tab. That's a separator.
- The odd-line blocks start with filler spaces, but the **last 7 characters** always begin with a tab, which fits 7-bit ASCII where every printable character's top bit is set (64 to 126).

---

## 3 · Space = 0, tab = 1

| Line | Last 7 chars | Bits | Char |
|:-:|---|:-:|:-:|
| 1 | `TAB SP TAB SP SP SP SP` | `1010000` | `P` |
| 3 | `TAB SP SP TAB TAB TAB TAB` | `1001111` | `O` |
| 5 | `TAB SP SP SP SP TAB TAB` | `1000011` | `C` |
| 7 | `TAB SP TAB SP TAB SP SP` | `1010100` | `T` |
| 9 | `TAB SP SP SP TAB TAB SP` | `1000110` | `F` |
| 11 | `TAB TAB TAB TAB SP TAB TAB` | `1111011` | `{` |
| ... | | | |
| 45 | `TAB TAB TAB TAB TAB SP TAB` | `1111101` | `}` |

The first five characters spell `POCTF`, so the encoding is confirmed.

> [!tip] Why 7 bits and not 8?
> Each block has a different amount of leading filler, so the length of the whole block tells you nothing. Taking a fixed 7 from the end works for every line. 8 bits would also work here, since the extra bit would be a leading space (0). I picked 7 because every data block's last 7 starts with a tab.

---

## 4 · Solver

```python
import re

out = ""
for line in open("invisible_text.py", encoding="utf-8").read().split("\n"):
    tail = re.search(r"[ \t]*$", line).group(0)
    if "\t" in tail and len(tail) >= 7:          # skip the single-tab separators
        bits = tail[-7:].replace(" ", "0").replace("\t", "1")
        out += chr(int(bits, 2))
print(out)
```

```
$ python3 solve.py
POCTF{JRDZYOWVEHYRGUTL}
```

> [!note] Don't open it in an editor that strips whitespace
> Many editors and formatters (Prettier, Black, "trim trailing whitespace on save") delete exactly the data you need. Copy the original download and work on the copy.

---

## 🚩 Flag

> [!check] Solved
> `POCTF{JRDZYOWVEHYRGUTL}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - When the visible content fails or looks too easy, check the invisible content: trailing spaces, tabs, zero-width characters.
> - "Silently" in a hint is a strong pointer to whitespace.
> - Space/tab binary is the basic form of whitespace steg. Tools like `stegsnow` (SNOW) use a more compact version of the same idea.
> - Find the separator first (the lone tab lines). Then the data blocks are easy to isolate.
> - Related: [[W5-The Hidden Path]] (also hides data in something you can't read as text)
