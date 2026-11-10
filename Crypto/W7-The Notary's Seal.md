---
event: POCTF 2026
category: Crypto
wave: 7
points: 135
status: solved
date: 2026-11-10
tags:
  - ctf/poctf
  - crypto/rsa
  - technique/low-exponent
---

# 🖋️ The Notary's Seal

> [!info] Challenge
> **POCTF 2026** · Crypto · **Wave 7** · 135 pts
> A document sealed with RSA: `seal = document^e mod n`, with `e = 3`. "The notary is not careful." Recover the document.

*Challenge page*

![Challenge page|700](W7-the%20notarys%20seal_1.png)

<br>

> [!quote] Given
> `e = 3` · `n` and `seal` are ~2048-bit hex values (on the challenge page).

---

## 1 · Spot the weakness

RSA is `seal = document^3 mod n`. Normally the `mod n` scrambles it and you need the private key.

But two things break it here:

- **e = 3** (tiny exponent).
- The document is **short** — a ~57-char flag ≈ 456 bits, while `n` is ~2048 bits.

Cubing a 456-bit number gives ~1368 bits, still **less than n**. So `document^3` never wraps past the modulus, and `mod n` does nothing.

> [!success] The seal is just the plain cube of the document
> No private key needed — take the integer cube root.

---

## 2 · Cube-root the seal

```python
seal = int("7e74fc33...9a65", 16)   # full hex from the challenge page

def icbrt(x):                       # exact integer cube root via binary search
    lo, hi = 0, 1 << (x.bit_length() // 3 + 2)
    while lo < hi:
        m = (lo + hi) // 2
        if m**3 < x: lo = m + 1
        else: hi = m
    return lo

r = icbrt(seal)
assert r**3 == seal                 # exact cube => no modular wrap happened
print(r.to_bytes((r.bit_length() + 7) // 8, "big").decode())
```

> [!note] Why the assert matters
> `r**3 == seal` exactly confirms the message was small enough that `mod n` never kicked in. If it weren't exact, you'd need a real low-exponent attack (e.g. Håstad with multiple ciphertexts).

---

## 3 · Result

```
exact cube? True
POCTF{75.1511.YM34VHMWYJHJEW3S.PZVEU7SB6IEKMEXPZEDSFH4FS7}
```

---

## 🚩 Flag

> [!check] Solved
> `POCTF{75.1511.YM34VHMWYJHJEW3S.PZVEU7SB6IEKMEXPZEDSFH4FS7}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - Small `e` (like 3) is only safe if the message is padded near the full modulus size (that's what OAEP does). A short raw message with e=3 is just a cube root away.
> - Always check `root^e == ciphertext` exactly. If true, no modular reduction happened and plain `e`-th root wins.
> - If it's *not* exact but you have several ciphertexts of the same message, that's the Håstad broadcast attack (CRT then cube root).
> - Related: [[W4-A Map of Small Things]] (another homemade public-key scheme broken by bad parameters)
