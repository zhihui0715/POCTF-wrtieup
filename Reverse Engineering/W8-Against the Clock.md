---
event: POCTF 2026
category: Reverse Engineering
wave: 8
points: 145
status: solved
date: 2026-11-20
tags:
  - ctf/poctf
  - rev/elf
  - technique/sha256-ctr
  - technique/time-lock
  - technique/ld-preload
  - technique/anti-debug
---

# ⏰ Against the Clock

> [!info] Challenge
> **POCTF 2026** · Reverse Engineering · Wave 8 · 145 pts
> A stripped, time-locked ELF. The current time is part of the decryption key, so there's no `if` to patch. Run it at the right moment and it prints the flag. At any other moment it prints noise.

*Challenge page*

![Challenge page|700](W8-against%20the%20clock_1.png)

<br>

> [!quote] Given
> `clock-1511.zip` (per-team): `clock` (stripped x86-64 ELF, 14 KB) and `README.txt`.

---

## 1 · Recon

```bash
$ ./clock
����3h�����oQ���B?�QVϵ�6 ���`*...        # noise, no error

$ objdump -T clock | grep UND
time   putc   __memcpy_chk   __libc_start_main
```

Only `time`, `putc` and `memcpy`. No crypto library, so any crypto is implemented inside the binary.

`.rodata` gives it away:

| Address | Contents | Meaning |
|---|---|---|
| `0x2020` | 59 random bytes | ciphertext |
| `0x2060` | `98 2f 8a 42 91 44 37 71 ...` | SHA-256 round constants (`0x428a2f98`...) |
| `0x2160` | `67 e6 09 6a 85 ae 67 bb ...` | SHA-256 initial hash (`0x6a09e667`...) |

---

## 2 · Read `main`

```
10d7  call time        -> rbx = t0
10e1  call time        -> rbp = t1
10ef  busy loop: add 0x5851f42d4c957f2d until == 0x7ad64edc31f3dd80
113c  call time        -> t2
1141  movabs rsi, 0x5a17eddecade5a17
114b  sub rax, rbp     ; t2 - t1
114e  xor rsi, rbx     ; rsi = t0 ^ 0x5a17...
1151  cmp rax, 2
115a  cmovl rsi, rbx   ; if t2 - t1 < 2: rsi = t0
```

> [!warning] Anti-debug trap
> If the busy loop takes 2 seconds or more (you're single-stepping in a debugger), `t0` is XORed with `0x5a17eddecade5a17` and the output is silently wrong. Set breakpoints after this point, or don't debug at all.

Then it builds a 20-byte message on the stack and hashes it with the SHA-256 at `0x1590`, once per 32-byte block:

```
rsp+0x30   t0          (8 bytes, little-endian)
rsp+0x38   0x49bb3c45  (8 bytes)
rsp+0x40   counter     (4 bytes)
```

```
keystream = SHA256(t0 ‖ 0x49bb3c45 ‖ 0) ‖ SHA256(t0 ‖ 0x49bb3c45 ‖ 1)   -> first 59 bytes
output    = ciphertext[0x2020] XOR keystream
```

---

## 3 · Find the epoch

You can't reverse SHA-256, so you have to know `t0`. The only other 64-bit value in the hash input is `0x49bb3c45`:

```bash
$ date -u -d @$((0x49bb3c45))
Sat Mar 14 05:10:29 UTC 2009
```

**Pi Day 2009.** That's the target epoch: `1237007429`.

> [!success] Check
> Plugging `t0 = 1237007429` into the KDF gives `POCTF{...` straight away. A brute force over every epoch from 2023 to 2027 against the `POCTF{` prefix found nothing else.

---

## 4 · Get the flag

**Option A: replay the KDF in Python**

```python
import hashlib, struct
ct = open('clock', 'rb').read()[0x2020:0x2020 + 59]
ks = b''.join(hashlib.sha256(struct.pack('<qQI', 1237007429, 0x49bb3c45, c)).digest()
              for c in range(2))
print(bytes(a ^ b for a, b in zip(ct, ks)))
```

**Option B: fake the clock**

`faketime "@1237007429" ./clock` works. Without `faketime`, a 1-line `LD_PRELOAD` library does the same thing:

```bash
printf '#include <time.h>\ntime_t time(time_t *t){ if(t)*t=1237007429; return 1237007429; }\n' > ft.c
gcc -shared -fPIC -o ft.so ft.c
LD_PRELOAD=./ft.so ./clock
```

```
POCTF{118.1511.WPGEZEYE4GGLSJ5W.3XP2FP6OKFSSKFMK6SJRX765MD}
```

---

## 🚩 Flag

> [!check] Solved
> `POCTF{118.1511.WPGEZEYE4GGLSJ5W.3XP2FP6OKFSSKFMK6SJRX765MD}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - Spot SHA-256 by its constants: `0x428a2f98...` (round constants) and `0x6a09e667...` (initial hash).
> - When a value goes into a hash, you can't recover it from the output. Look for it elsewhere in the binary.
> - Hex constants are often dates in disguise. Convert them with `date -u -d @$((0x...))`.
> - Timing checks (`t2 - t1 < 2`) are anti-debug. They fail silently, which makes them easy to miss.
> - `LD_PRELOAD` can replace any libc function, like `time()`, without touching the binary.
