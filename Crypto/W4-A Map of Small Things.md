---
event: POCTF 2026
category: Crypto
wave: 4
points: 300
status: solved
date: 2026-10-31
tags:
  - ctf/poctf
  - crypto/ecc
  - crypto/ecdlp
  - technique/pohlig-hellman
---

# 🗺️ A Map of Small Things

> [!info] Challenge
> **POCTF 2026** · Crypto · **Wave 4** · 300 pts
> A homemade elliptic-curve scheme ("MapCrypt"). Given the curve, base point G, and public key Q = k·G, recover the private key k.

*Challenge page*

![Challenge page|700](W4-a%20map%20of%20small%20things_1.png)

<br>

> [!quote] Given
> Curve `y² = x³ + ax + b` over 𝔽p
> p = 17759930830448937043 · a = 1 · b = 0
> G = (2, 2130375071143573863)
> Q = (16266189682332394929, 9607397882041288619)

---

## 1 · Spot the weak curve

The title ("Small Things") and "parameters selected by a junior engineer" hint the curve order is **smooth** — it factors into small primes.

The curve is `y² = x³ + x` (a=1, b=0) and **p ≡ 3 (mod 4)**. That exact combination is a **supersingular curve**, whose order is exactly:

> [!abstract] Order for free
> ```
> #E = p + 1
> ```
> No point counting needed — the curve shape gives the order directly.

Factor it:

```
p + 1 = 2² · 38603 · 121123 · 949584469
```

Largest factor ≈ 9.5 × 10⁸. Small enough to attack.

---

## 2 · Pohlig-Hellman + BSGS

ECC is only safe when the point order has a large prime factor. Here it doesn't, so **Pohlig-Hellman** applies:

1. Solve the discrete log k in each small prime-power subgroup separately.
2. Each small solve uses **baby-step giant-step** (≈ √n steps instead of n).
3. Combine the residues with the **Chinese Remainder Theorem**.

> [!success] Residues recovered
> ```
> k ≡ 0          (mod 4)
> k ≡ 33907      (mod 38603)
> k ≡ 23168      (mod 121123)
> k ≡ 183757592  (mod 949584469)
> ```
> CRT → **k = 8427920068541799444**

---

## 3 · Solve script

```python
from sympy import factorint
from sympy.ntheory.modular import crt
from math import isqrt

p = 17759930830448937043
a, b = 1, 0
G = (2, 2130375071143573863)
Q = (16266189682332394929, 9607397882041288619)

inv = lambda x: pow(x, p-2, p)
def add(P, R):
    if P is None: return R
    if R is None: return P
    x1,y1 = P; x2,y2 = R
    if x1==x2 and (y1+y2)%p==0: return None
    l = (3*x1*x1+a)*inv(2*y1)%p if P==R else (y2-y1)*inv(x2-x1)%p
    x3 = (l*l-x1-x2)%p
    return (x3, (l*(x1-x3)-y1)%p)
def mul(k, P):
    R=None
    while k>0:
        if k&1: R=add(R,P)
        P=add(P,P); k>>=1
    return R

def bsgs(P, T, order):             # solve x*P = T
    m = isqrt(order)+1
    table, R = {}, None
    for j in range(m):
        table.setdefault(R, j); R = add(R, P)
    mP = mul(m, P); step = (mP[0], (-mP[1])%p)
    g = T
    for i in range(m+1):
        if g in table: return i*m + table[g]
        g = add(g, step)

N = p + 1                          # supersingular: order = p+1
res, mods = [], []
for pr, e in factorint(N).items():
    pe = pr**e; co = N//pe
    xi = bsgs(mul(co, G), mul(co, Q), pe)
    res.append(xi); mods.append(pe)

k = int(crt(mods, res)[0])
print("k =", k, "| verified:", mul(k, G) == Q)
```

---

## 4 · Result

```
k = 8427920068541799444 | verified: True
```

Submission accepts the raw decimal integer.

---

## 🚩 Flag

> [!check] Solved
> `k = 8427920068541799444`
> (also accepted as `POCTF{8427920068541799444}`)

---

## 💡 Lessons

> [!tip]- Click to expand
> - `y² = x³ + x` with `p ≡ 3 (mod 4)` is supersingular → order is exactly `p + 1`. Recognise this instantly.
> - ECC security depends on the point order having a large prime factor. A smooth order falls to Pohlig-Hellman.
> - Baby-step giant-step solves a discrete log in √n steps, so a ~9.5×10⁸ subgroup needs only ~31k steps.
> - Real systems use vetted curves (secp256k1, P-256) with prime order. Never roll your own curve parameters.
> - Related: [[W3-The Consulting Room]] (also a "homemade crypto" flaw)
