---
event: POCTF 2026
category: Crypto
wave: 8
points: 141
status: solved
series: Capstone
date: 2026-11-18
tags:
  - ctf/poctf
  - crypto/qkd
  - crypto/sarg04
  - crypto/ldpc
  - technique/belief-propagation
---

# ⭐ The Cipher in the Stars

> [!info] Challenge
> **POCTF 2026** · Crypto · **Wave 8 (Capstone)** · 141 pts
> A quantum key exchange (SARG04) over a noisy line. From the intercepted classical channel, recover the reconciled shared key.

*Challenge page*

![Challenge page|700](W8-the%20cipher%20in%20the%20stars_1.png)

<br>

*Submission*

![Submission|700](W8-the%20cipher%20in%20the%20stars_2.png)

<br>

> [!quote] Given (`transcript.json`)
> `photon_records` (1400): each has `receiver_basis` (+ / ×), `receiver_outcome` (0/1), `announcement_id` (0–3)
> `pair_definitions` (4): each announcement = a pair {one + state, one × state}
> `parity_check_rows` (128): LDPC rows, each XORs 6 key-bit indices (0–255)
> `syndrome_hex`: 128-bit syndrome of the true key

---

## 1 · The states

Bits are photon polarizations in two bases:

| State | basis, bit |
|---|---|
| H (0°) | +, 0 |
| V (90°) | +, 1 |
| D (45°) | ×, 0 |
| A (135°) | ×, 1 |

Each `pair_definition` is `{(+, p), (×, q)}` — one state from each basis, non-orthogonal.

---

## 2 · SARG04 sifting

The twist vs BB84: the sender announces a **pair of states**, not the basis. The receiver keeps a bit only when their measurement **rules out one pair member** — i.e. their outcome is orthogonal to it (same basis, opposite result):

> [!abstract] Sift rule
> - Measured `+`, outcome ≠ p → rules out the `+` state → sender sent `(×, q)` → keep bit **q**
> - Measured `×`, outcome ≠ q → rules out the `×` state → sender sent `(+, p)` → keep bit **p**
> - outcome = that member's bit → inconclusive → **discard**

1400 photons → **360 usable bits**; the first **256** are the key block.

---

## 3 · Confirm with the syndrome

The line is noisy, so the receiver's 256 bits differ from the sender's by a few errors. Check the receiver's key against the LDPC syndrome:

> [!success] Only 14 of 128 parity checks unsatisfied
> A handful of bit errors — the sift and alignment are right. (128 ≈ random, so 14 is close.)

> [!warning] Every parity row has 6 bits (even)
> So flipping **all** key bits leaves the syndrome unchanged. The decoder must stay **close** to the receiver's measured bits — that's the real key; the all-flipped version is 250 bits away.

---

## 4 · Decode the errors (belief propagation)

Greedy bit-flipping stalls in local minima. Sum-product **belief propagation** on the syndrome converges immediately.

```python
import json, math
d = json.load(open("transcript.json"))
pairs, recs, rows = d["pair_definitions"], d["photon_records"], d["parity_check_rows"]
P = {i: pr[0][1] for i, pr in enumerate(pairs)}   # + member bit
Q = {i: pr[1][1] for i, pr in enumerate(pairs)}   # x member bit
sb = bytes.fromhex(d["syndrome_hex"])
s = [(sb[i//8] >> (7-i%8)) & 1 for i in range(128)]

bits = []                                         # SARG04 sift
for r in recs:
    b, o, a = r["receiver_basis"], r["receiver_outcome"], r["announcement_id"]
    if b == "+" and o != P[a]: bits.append(Q[a])
    elif b == "x" and o != Q[a]: bits.append(P[a])
kb = bits[:256]

col_rows = [[] for _ in range(256)]
for i, row in enumerate(rows):
    for j in row: col_rows[j].append(i)
ok = lambda k: all((sum(k[j] for j in row) & 1) == s[i] for i, row in enumerate(rows))

def bp(p, iters=200):                             # sum-product syndrome decoding
    lam = [(1-2*kb[j]) * math.log((1-p)/p) for j in range(256)]
    mvc = {(i, j): lam[j] for i, row in enumerate(rows) for j in row}
    for _ in range(iters):
        mcv = {}
        for i, row in enumerate(rows):
            sign = 1 - 2*s[i]
            ts = [math.tanh(max(min(mvc[(i, j)]/2, 30), -30)) for j in row]
            for idx, j in enumerate(row):
                prod = 1.0
                for k2 in range(len(row)):
                    if k2 != idx: prod *= ts[k2]
                prod = max(min(prod, 1-1e-12), -1+1e-12)
                mcv[(i, j)] = sign * 2 * math.atanh(prod)
        k = [0 if lam[j] + sum(mcv[(i, j)] for i in col_rows[j]) > 0 else 1 for j in range(256)]
        if ok(k): return k
        for i, row in enumerate(rows):
            for j in row:
                mvc[(i, j)] = lam[j] + sum(mcv[(i2, j)] for i2 in col_rows[j] if i2 != i)

k = bp(0.05)
print(int("".join(map(str, k)), 2).to_bytes(32, "big").hex())
```

---

## 5 · Result

BP converged in **2 iterations**, correcting **6 bit errors**. The reconciled 256-bit shared key:

```
8df05c7396529f838367ced0c35fe7da37f6885446e3985269230966468f2a3d
```

---

## 🚩 Flag

> [!check] Solved
> Submitted the recovered shared key as hex:
> `8df05c7396529f838367ced0c35fe7da37f6885446e3985269230966468f2a3d`

---

## 💡 Lessons

> [!tip]- Click to expand
> - SARG04 ≠ BB84 in the sifting step: you keep a bit only when your measurement **rules out** one of the two announced states.
> - Before decoding, sanity-check the sift by counting unsatisfied parity checks. 14/128 said "almost right, a few errors"; ~64 would have meant wrong convention.
> - Hard-decision bit-flipping gets stuck; **belief propagation** (sum-product) is the reliable LDPC decoder.
> - Even-weight parity rows mean global bit-flip is invisible to the syndrome — pin the key by staying near the measured bits.
> - A "shared key" is random bytes; submit it as hex, don't expect readable ASCII.
> - Related: [[W6-Noise Below the Signal]] (the other lattice/code-heavy crypto), [[W7-The Notary's Seal]]
