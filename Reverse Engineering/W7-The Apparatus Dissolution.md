---
event: POCTF 2026
category: Reverse Engineering
wave: 7
points: 140
status: solved
date: 2026-11-14
tags:
  - ctf/poctf
  - rev/c-source
  - technique/substitution
  - technique/inverse-permutation
---

# 🫧 The Apparatus, Dissolution

> [!info] Challenge
> **POCTF 2026** · Reverse Engineering · Wave 7 · 140 pts (Series 7/8)
> Everything the Apparatus emitted was "dissolved" through the operator's cipher in four passes. The dissolved output is written into the source. The input is not. Recover it.

*Challenge page*

![Challenge page|700](W7-the%20apparatus%20dissolution_1.png)

<br>

> [!quote] Given
> `dissolution-1511.zip` (per-team): `apparatus_dissolution.c` and `README.txt`.

---

## 1 · Read the source

Three things matter in `apparatus_dissolution.c`:

| Item | What it is |
|---|---|
| `TBL[256]` | a byte substitution table |
| `DATA[59]` | 59 bytes, the dissolved output |
| `dissolve()` | marked `__attribute__((unused))`, never called |

`main()` only prints `DATA` as hex. Running it gives you the ciphertext you already have.

```c
static void dissolve(uint8_t *buf, size_t n) {
    for (int p = 0; p < PASSES; p++) {          // PASSES = 4
        for (size_t i = 0; i < n; i++) buf[i] = TBL[buf[i]];   // substitute
        if (n > 1) {                                           // rotate left by 1
            uint8_t head = buf[0];
            memmove(buf, buf + 1, n - 1);
            buf[n - 1] = head;
        }
    }
}
```

> [!warning] Common mistake
> Building and running it. The output is just `DATA` in hex. The flag is the input to `dissolve()`, which you have to compute backwards.

---

## 2 · Invert one pass

Each pass is **substitute, then rotate left**. To undo it, reverse both steps in the opposite order: **rotate right, then inverse-substitute**.

Substitution only reverses if `TBL` is a permutation (every value 0 to 255 appears once). Check:

```python
assert sorted(TBL) == list(range(256))   # passes
```

So build the inverse table:

```python
inv = [0] * 256
for i, v in enumerate(TBL):
    inv[v] = i
```

> [!success] Key observation
> 4 passes forward = 4 inverse passes backward. Each inverse pass: `rotate right by 1`, then `b = inv[b]`.

---

## 3 · Get the flag

```python
import re
src  = open('apparatus_dissolution.c').read()
TBL  = [int(x) for x in re.search(r'TBL\[256\] = \{(.*?)\}', src, re.S).group(1).split(',')]
DATA = [int(x) for x in re.search(r'DATA\[\] = \{(.*?)\}',  src, re.S).group(1).split(',')]

inv = [0] * 256
for i, v in enumerate(TBL):
    inv[v] = i

b = DATA[:]
for _ in range(4):
    b = [b[-1]] + b[:-1]          # undo rotate-left
    b = [inv[x] for x in b]       # undo substitution
print(bytes(b))

# check: run it forward again
f = list(b)
for _ in range(4):
    f = [TBL[x] for x in f]
    f = f[1:] + f[:1]
print('roundtrip ok:', f == DATA)
```

```
b'POCTF{116.1511.ce7db6c7e57e8145.PNMOO2GPBE6NTZDBRMGOFTRYBP}'
roundtrip ok: True
```

---

## 🚩 Flag

> [!check] Solved
> `POCTF{116.1511.ce7db6c7e57e8145.PNMOO2GPBE6NTZDBRMGOFTRYBP}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - `__attribute__((unused))` on a function is a hint: the important code exists but never runs.
> - A substitution table that is a permutation can always be inverted. Check with `sorted(TBL) == range(256)`.
> - To undo a sequence of steps, reverse each step and apply them in the opposite order.
> - Always run the recovered input forward again to prove it matches the given output.
> - The SHA-256 on the challenge page didn't match the zip or its files, but the round trip proved the flag anyway.
