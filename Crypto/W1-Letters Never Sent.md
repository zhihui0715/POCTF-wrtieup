---
event: POCTF 2026
category: Crypto
wave: 1
points: 95
status: solved
date: 2026-10-31
tags:
  - ctf/poctf
  - crypto/beaufort
  - technique/crib
---

# ✉️ Letters Never Sent

> [!info] Challenge
> **POCTF 2026** · Crypto · Wave 1 · 95 pts
> Find the key the letter hides, and read what Whitmore could not bring himself to send.

*Challenge page*

![Challenge page|700](W1-letters%20never%20sent_1.png)

<br>

*The letter and ciphertext*

![The letter and ciphertext|700](W1-letters%20never%20sent_2.png)

<br>

> [!quote] Ciphertext
> `EDYUX{2.1511.NGQVQWEQWD6PT4O3.FRMMDSURRPTHEHYN4BSTG73MDD}`

---

## 1 · Identify the cipher

The letter is addressed to **Admiral Beaufort** and mentions his *"reciprocal tableau"* → **Beaufort cipher**.

> [!abstract] Formulas (A = 0 … Z = 25)
> ```
> plain = (key - cipher) mod 26
> key   = (cipher + plain) mod 26
> ```

> [!warning] Not Vigenère
> Vigenère decrypts with `plain = cipher - key`. Beaufort is `key - cipher`. The wrong one gives garbage.

---

## 2 · Use the flag prefix as a crib

`EDYUX` must decrypt to `POCTF`:

| Cipher | Plain | (C + P) mod 26 | Key |
|:-:|:-:|:-:|:-:|
| E (4) | P (15) | 19 | **T** |
| D (3) | O (14) | 17 | **R** |
| Y (24) | C (2) | 0 | **A** |
| U (20) | T (19) | 13 | **N** |
| X (23) | F (5) | 2 | **C** |

> [!success] Key starts with `TRANC`

---

## 3 · Find the full key

Read the ★ words on the letter's border clockwise from the top left, and take the first letters:

| Edge | Starred word | Letter |
|---|---|:-:|
| Top | Tulip | **T** |
| Top | Rose | **R** |
| Right | Anchor | **A** |
| Bottom | ? | **N** |
| Bottom | ? | **C** |
| Left | Ember | **E** |

> [!success] Key = `TRANCE`
> Matches the `TRANC` from the crib, which confirms the reading order.

---

## 4 · Decrypt

> [!note] Rule
> Decrypt letters only. Digits and symbols stay the same and **don't advance the key**.

```python
c = 'EDYUX{2.1511.NGQVQWEQWD6PT4O3.FRMMDSURRPTHEHYN4BSTG73MDD}'
k = 'TRANCE'
out, i = '', 0
for ch in c:
    if ch.isalpha():
        out += chr((ord(k[i % len(k)]) - ord(ch)) % 26 + 65)
        i += 1
    else:
        out += ch
print(out)
```

No-code option: [dcode.fr Beaufort cipher](https://www.dcode.fr/beaufort-cipher)

---

## 5 · Result

Running the script with `k = 'TRANCE'` prints the flag:

![Terminal output|700](W1-letters%20never%20sent_result.png)

```
POCTF{2.1511.RNBFXGADVX6YJ4Q3.OAOBZMZAJYJXPKCA4BMAL73OKZ}
```

---

## 🚩 Flag

> [!check] Solved
> `POCTF{2.1511.RNBFXGADVX6YJ4Q3.OAOBZMZAJYJXPKCA4BMAL73OKZ}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - The flag body is random, so you can't check a guessed key by reading the output. Find the real key.
> - Scroll the whole page. I missed the bottom stars at first.
> - Related: [[C18-Suspect Broadcast]] (same crib trick, Vigenère)
