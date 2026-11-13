---
event: POCTF 2026
category: Reverse Engineering
wave: 1
points: 122
status: solved
date: 2026-11-14
tags:
  - ctf/poctf
  - rev/file-format
  - technique/xor
  - technique/frequency-analysis
  - technique/acrostic
---

# ⛏️ Excavation

> [!info] Challenge
> **POCTF 2026** · Reverse Engineering · Wave 1 · 122 pts
> Four save files from a cancelled RPG, "Sepulchure of the Undying". Three are reference playthroughs, the fourth was made for your team. Reverse the save format and recover a 16-character token.

*Challenge page*

![Challenge page|700](W1-excavation_1.png)

<br>

*Files*

![Reference saves and team save|700](W1-excavation_2.png)

<br>

> [!quote] Given
> `sample1.sav`, `sample2.sav`, `sample3.sav` (reference saves) and `team_1511.sav` (per-team). Hint: "If you can read what these three have in common, you can read the fourth."

---

## 1 · The header

All four files start with the same 12 bytes, except the last four:

```
9e e1 c7 21 | 02 00 02 00 | d2 01 00 00
  magic       version       file size (u32 LE) = 466
```

Everything after byte 12 looks random, and it's different in every file.

---

## 2 · Find the encryption

A hex dump of `sample1.sav` shows the same 8 bytes repeating in places:

```
9f d3 46 80 39 03 28 87
```

That's what you see when a repeating XOR key hits runs of `0x00`. So the body is XORed with an **8-byte repeating key**, and each file has its own key.

The body is mostly English text, so the key can be recovered column by column. For each of the 8 positions, try all 256 bytes and keep the one that turns that column into the most letters and spaces:

```python
def score(ch):
    if ch == 32: return 3                 # space
    if 97 <= ch <= 122: return 2          # lowercase
    if 65 <= ch <= 90 or 48 <= ch <= 57 or ch in b".,;'-": return 1
    return 0

def key_for(body):
    return bytes(max(range(256), key=lambda k: sum(score(c ^ k) for c in body[j::8]))
                 for j in range(8))
```

> [!warning] Common mistake
> Assuming the most common byte in each column is a space. That works for 7 columns, but in one column `e` is more common than space, which gives text like `d,al-plate` and `eOnly`. Scoring whole columns for readable text fixes it.

---

## 3 · Read the saves

Decrypted, each save holds a character name, an inventory, journal entries and a location. Each inventory item is a record:

```
10 [index] [?] [flags] [name_len] name [desc_len] 00 description
```

The team save's journal has the hint:

> *"Something in the reliquary is speaking to me. I notice its voice most in the items I've collected in a particular order. First things first, I think."*

**First things first** = take the first character of each item name, in inventory order.

| Save | Character | Item initials |
|---|---|---|
| sample1 | Iri Vess | `TORCH` |
| sample2 | Mercer Thale | `SILVERMOON` |
| sample3 | Ollary Wren | `NIGHTENDSSOON` |
| team | K. Ansen | `II64MYSVL2VXX6SB` |

> [!success] Confirmed
> All three reference saves spell real words, so the method is right. The team save gives exactly 16 characters.

---

## 4 · Get the flag

| # | Item | |
|---|---|---|
| 0 | **I**vory dial-plate | I |
| 1 | **I**vory dial-plate | I |
| 2 | **6**-ward amulet | 6 |
| 3 | **4**-quadrant ephemeris | 4 |
| 4 | **M**arrow-quill pen | M |
| 5 | **Y**ew-stem staff | Y |
| 6 | **S**ilver-thread bandage | S |
| 7 | **V**essel-key | V |
| 8 | **L**ead-bound envelope | L |
| 9 | **2**-star runic band | 2 |
| 10 | **V**essel-key | V |
| 11 | **X**ylophone plate | X |
| 12 | **X**ylophone plate | X |
| 13 | **6**-ward amulet | 6 |
| 14 | **S**ilver-thread bandage | S |
| 15 | **B**lackbone flute | B |

The duplicate items aren't random loot. They're there because the token needs repeated characters.

Full solve:

```python
import re
d = open('team_1511.sav', 'rb').read()
body = d[12:]
k = key_for(body)
p = bytes(c ^ k[i % 8] for i, c in enumerate(body))

names = re.findall(rb'\x10[\x00-\x0f]..([\x05-\x1f])', p)   # rough record finder
# simpler: print p, read the item names, take first letters
```

---

## 🚩 Flag

> [!check] Solved
> `II64MYSVL2VXX6SB`
>
> `POCTF{II64MYSVL2VXX6SB}` also accepted.

---

## 💡 Lessons

> [!tip]- Click to expand
> - A repeated 8-byte pattern in random-looking data is usually a repeating XOR key over zero bytes.
> - Break repeating-key XOR one column at a time, scoring for readable text. Don't assume the top byte is a space.
> - Reference samples are there to confirm your method. TORCH, SILVERMOON and NIGHTENDSSOON proved "first letters" before trusting the team save.
> - Read the in-game text. The journal entry told me exactly how to extract the token.
