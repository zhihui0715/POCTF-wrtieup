---
event: POCTF 2026
category: Reverse Engineering
wave: 3
points: 112
status: solved
date: 2026-11-13
tags:
  - ctf/poctf
  - rev/elf
  - technique/xor
  - technique/embedded-image
---

# 👁️ Panoptican

> [!info] Challenge
> **POCTF 2026** · Reverse Engineering · Wave 3 · 112 pts
> A "sealed" biometric verification binary from a bankrupt company. If a submitted photo matches the enrolled face, it prints an authorization code. Find whose face is enrolled and what the code is.

*Challenge page*

![Challenge page|700](W3-panoptican_1.png)

<br>

> [!quote] Given
> `panoptican-team-1511.zip` (per-team): one stripped Linux x86_64 ELF named `panoptican`. No README, no source.

---

## 1 · Recon

```bash
file panoptican
strings -n 6 panoptican
```

| String / clue | Meaning |
|---|---|
| `usage: %s <image.pgm>` | Input is a PGM image |
| `P5`, ` %d %d %d` | Binary PGM header: magic, width, height, maxval |
| `MATCH`, `AUTH: %s`, `REJECTED` | Pass/fail output |
| Long runs of `<<<<` (0x3c) and `0xaa` in `.data` | Raw image data sitting in the binary |

Imports are only `fopen`, `fscanf`, `fgetc`, `fread`, `strcmp`, `printf`, `puts`. No crypto library, so the check has to be simple.

---

## 2 · Read the disassembly

```bash
objdump -d -M intel panoptican
objdump -s -j .data panoptican
```

`main` sits at `0x11a0`. The flow:

1. **Header check.** Reads the magic with `%2s` and compares it to `P5`. Width, height and maxval must be `32`, `32`, `255`. Each failure gives a different error (`rc=-1` to `rc=-6`).
2. **Pixel read.** `fread(buf, 1, 0x400, fp)` reads exactly 1024 bytes (32x32).
3. **Match score.** The loop at `0x1358` sums squared differences against a template at `0x4090`:

```c
int ssd = 0;
for (i = 0; i < 1024; i++) {
    int d = img[i] - template[i];
    ssd += d * d;
}
if (ssd > 2000) { puts("REJECTED"); return 3; }
```

4. **Code derivation.** The loop at `0x1388` XORs a 128-byte key at `0x4010` with the template:

```c
for (i = 0; i < 0x80; i++)
    out[i] = key[i] ^ template[i];
out[0x80] = 0;
puts("MATCH");
printf("AUTH: %s\n", out);
```

> [!success] Key observation
> The auth code is built only from two static blobs in `.data`. Your input image only decides whether it gets printed, so you can skip the image check and compute the code directly.

---

## 3 · Whose face?

Rendering the 1024 template bytes as a 32x32 grayscale image:

![Enrolled face|320](W3-panoptican_face.png)

A synthetic placeholder face: oval head, two square eyes, nose, straight mouth, plus a few stray noise pixels. It is not a real person. The "biometric secret" is stored in plaintext inside the binary that's supposed to protect it.

> [!warning] Common mistake
> Looking for a real person (face search, OSINT). The answer is the template in `.data`. Nothing outside the binary is needed.

---

## 4 · Get the flag

```python
d = open('panoptican', 'rb').read()
off = 0x3000 - 0x4000            # .data vaddr 0x4000 -> file offset 0x3000
key = d[0x4010+off : 0x4090+off]
tpl = d[0x4090+off : 0x4490+off]
print(bytes(a ^ b for a, b in zip(key, tpl)).split(b'\0')[0])

# optional: dump the template as a PGM and let the binary confirm
open('face.pgm', 'wb').write(b'P5 32 32 255\n' + tpl)
```

```
$ ./panoptican face.pgm
MATCH
AUTH: POCTF{120.1511.ff1518d611d9c33d.L6FEZMA7D3X2APDNXALO3ORJXP}
```

---

## 🚩 Flag

> [!check] Solved
> `POCTF{120.1511.ff1518d611d9c33d.L6FEZMA7D3X2APDNXALO3ORJXP}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - Long repeated byte runs in `.data` are often embedded images or lookup tables. Render them.
> - If the output depends only on static data, skip the input check and compute the output yourself.
> - Matching against a stored template leaks that template to anyone holding the binary. Real biometric systems keep matching server-side or store non-invertible templates.
> - The flag contains the team ID (`1511`), so each team's binary gives a different flag.
