---
event: POCTF 2026
category: Crypto
wave: 6
points: 141
status: solved
date: 2026-11-03
tags:
  - ctf/poctf
  - crypto/lwe
  - crypto/lattice
  - technique/lll
---

# 📡 Noise Below the Signal

> [!info] Challenge
> **POCTF 2026** · Crypto · **Wave 6** · 141 pts
> A Learning With Errors (LWE) key exchange with two fatal defects: the noise is tiny and the secret is drawn from that same tiny range. Recover the secret vector `s`.

*Challenge page*

![Challenge page|700](W6-noise%20below%20the%20signal_1.png)

<br>

*Parameters and sample vector*

![Parameters and sample vector|700](W6-noise%20below%20the%20signal_2.png)

<br>

> [!quote] Given
> `b = A·s + e (mod q)` with `s ∈ {-B..B}ⁿ`, `e ∈ {-B..B}`
> n = 15 · q = 1601 · m = 30 samples · B = 3
> A is 30×15, b is 30 values (both on the challenge page).

---

## 1 · Why it's breakable

Plain LWE is hard, but the audit named two mistakes that kill it:

- **Noise too small** — errors are in {-3,…,3}.
- **Secret from the same tiny range** — `s` is also in {-3,…,3}.

When both `s` and `e` are small, finding `s` becomes a **short-vector lattice problem**, solvable with LLL.

---

## 2 · Primal (Kannan) embedding

Build a lattice whose shortest vector hides the answer. Basis (rows):

> [!abstract] Lattice
> ```
> [ qI_m    0     0 ]   ← error coords wrap mod q
> [ A^T    I_n    0 ]   ← ties each secret coord to its A column
> [ b       0     1 ]   ← the target, tagged 1
> ```

Any lattice point equals `[A·s' + b + q·k | s' | 1]`. Choosing `s' = -s` makes the first block collapse to `b - A·s = e`, which is tiny. So the vector `[e | -s | 1]` is far shorter than anything else in the lattice.

---

## 3 · LLL and read off the secret

Run LLL. The shortest reduced vector:

> [!success] Shortest vector
> norm² = 206, tag = 1, middle 15 coords all within [-3, 3] → that's `-s`. Negate to get `s`.

```python
import numpy as np
# A (30x15), b (30), q=1601, m=30, n=15, B=3  -- from the challenge page

rows = []
for i in range(m):                      # qI_m
    r=[0]*(m+n+1); r[i]=q; rows.append(r)
for j in range(n):                      # A columns + I_n
    r=[0]*(m+n+1)
    for i in range(m): r[i]=A[i][j]
    r[m+j]=1; rows.append(r)
r=[0]*(m+n+1)                           # b + tag
for i in range(m): r[i]=b[i]
r[m+n]=1; rows.append(r)

red = LLL(rows)                         # any LLL: fpylll, or a plain incremental-GSO one
for row in red:
    if abs(row[m+n])==1:
        s=[-row[m+n]*row[m+j] for j in range(n)]   # negate using the tag sign
        errs=[((b[i]-sum(A[i][j]*s[j] for j in range(n)))%q) for i in range(m)]
        errs=[e-q if e>q//2 else e for e in errs]
        if all(abs(x)<=B for x in s) and all(abs(e)<=B for e in errs):
            print(s); break
```

> [!warning] Two gotchas
> - **Sign:** the lattice gives `-s`. Verify `b - A·s` has errors ≤ 3; if not, negate.
> - **No fpylll here:** it wouldn't install, so I wrote a plain LLL. My first version recomputed the full Gram-Schmidt every step and timed out — fixing it to update GSO only on swaps made it instant.

---

## 4 · Result

```
s = [-2, 0, 1, -2, 0, 2, -3, -2, -3, -3, 0, -2, 2, 3, -1]
```

All 30 residuals `b - A·s (mod q)` fall within ±3, matching the error bound exactly.

---

## 🚩 Flag

> [!check] Solved
> `POCTF{76.1511.GMW4VJYOWEXM3OWO.J6WNROZYRNDP3QO7NAY5ORPUYB}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - LWE is only hard when the noise and secret are large enough. Shrink either and it's a quick LLL.
> - The primal/Kannan embedding turns "find small s and e" into "find the shortest lattice vector".
> - Always verify with the error bound. The sign of the recovered vector is ambiguous; the bound tells you which way.
> - Real PQC (Kyber, etc.) picks noise/secret sizes precisely to stop this. Parameter choice is the security.
> - Related: [[W4-A Map of Small Things]] (also homemade crypto broken by lattice/number-theory, Pohlig-Hellman there)
