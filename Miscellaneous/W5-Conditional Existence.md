---
event: POCTF 2026
category: Miscellaneous
wave: 5
points: 162
status: solved
date: 2026-11-06
tags:
  - ctf/poctf
  - misc/osint
  - technique/env-var
  - technique/xor
---

# 🕯️ Conditional Existence

> [!info] Challenge
> **POCTF 2026** · Miscellaneous · Wave 5 · 162 pts
> A small C program prints `.` unless an environment variable holds the right 12-hex "incantation". The source has a 4-part riddle that produces it.

*Challenge page*

![Challenge page|700](W5-conditional%20existence_1.png)

<br>

> [!quote] Given
> `conditional-1511.zip` (per-team) → `conditional_existence.c` + `README.txt`

---

## 1 · Read the source before running it

The zip came from "somewhere it shouldn't have been", so I read the C file first. It's safe: no file, network or shell calls. It only reads one environment variable, XORs a ciphertext, and checks a SHA-256.

What `main()` does:

1. Read `POCTF_INCANTATION` from the environment.
2. If it isn't exactly **12 uppercase hex chars**, print `.` and exit.
3. XOR the ciphertext with the incantation, repeated.
4. SHA-256 the result. If it matches `EXPECTED_HASH`, print it. Otherwise print `.`.

> [!success] The condition
> `POCTF_INCANTATION` must equal the right 12-hex string. The source doesn't contain it, but it contains the riddle that produces it.

---

## 2 · Solve the riddle

The comment block gives four lookups and a recipe:

> [!abstract] Recipe
> ```
> phrase      = "A B C D"   (lowercase, single spaces)
> incantation = SHA-256(phrase) → uppercase hex → first 12 chars
> ```

| Slot | Clue | Answer |
|:-:|---|---|
| A | Year Crowley received *The Book of the Law* in Cairo | `1904` |
| B | Artist who drew the Rider-Waite tarot for A.E. Waite | Pamela Colman **Smith** → `smith` |
| C | Town of Dion Fortune's Chalice Orchard | `glastonbury` |
| D | Leonora Piper's (the Boston medium) control spirit, "Dr. ___" | Dr. **Phinuit** → `phinuit` |

> [!warning] Common mistake
> Slot C says "Glastonbury area", which might make you hunt for a nearby village. Chalice Orchard is at the foot of Glastonbury Tor, so the answer is just `glastonbury`. Small spelling or spacing differences change the whole hash, so there's no partial credit.

---

## 3 · Build the incantation and run

```bash
phrase="1904 smith glastonbury phinuit"
inc=$(printf %s "$phrase" | sha256sum | cut -c1-12 | tr a-f A-F)
echo "$inc"                       # B6D0AF9149ED

gcc -O2 -o cx conditional_existence.c
./cx                              # .
POCTF_INCANTATION=$inc ./cx       # flag
```

> [!note] Use `printf %s`, not `echo`
> `echo` adds a newline, which changes the SHA-256.

Output:

```
phrase: 1904 smith glastonbury phinuit
incantation: B6D0AF9149ED
--- no env:
.
--- with env:
POCTF{87.1511.7f5ab165ea986897.J3ZT5Z5AFBIQV6IYTITWLOBUGH}
```

> [!success] Self-verifying
> The program only prints when the decryption hashes to `EXPECTED_HASH`, so getting any output at all proves all four answers are right.

---

## 4 · Side note: the "known-plaintext" claim

The source says hashing the result stops a known-plaintext attack. That's only partly true. Flags start with `POCTF{`, so XORing the first 6 ciphertext bytes with it gives the first 6 key bytes:

```python
ct = bytes([0x12, 0x79, 0x07, 0x64, 0x07, 0x3d])
print(bytes(c ^ p for c, p in zip(ct, b"POCTF{")))   # b'B6D0AF'
```

`B6D0AF` matches the first half of the real incantation. The other 6 chars are hex, so only 16⁶ ≈ 16.7 million options are left, and `EXPECTED_HASH` tells you which one is right. That's a few seconds in C. So the riddle wasn't strictly needed, but it's the intended route.

---

## 🚩 Flag

> [!check] Solved
> `POCTF{87.1511.7f5ab165ea986897.J3ZT5Z5AFBIQV6IYTITWLOBUGH}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - Read untrusted source before you compile and run it. Here it was harmless, but check anyway.
> - "Prints almost nothing" usually means a hidden branch. Find the `if` in `main()`.
> - When an answer is hashed, exact formatting matters: lowercase, single spaces, no trailing newline.
> - Repeating-key XOR with a known flag prefix leaks the key, even when the check is a hash.
> - Related: [[W6-The Tower of Babel]] (same wave range, also "follow the recipe exactly")
