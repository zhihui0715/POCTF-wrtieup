---
event: POCTF 2026
category: Reverse Engineering
wave: 6
points: 145
status: solved
date: 2026-11-14
tags:
  - ctf/poctf
  - rev/rust
  - rev/elf
  - technique/fnv1a
  - technique/lcg
  - technique/patching
---

# 🦀 The Oxidized Archive

> [!info] Challenge
> **POCTF 2026** · Reverse Engineering · Wave 6 · 145 pts
> A Rust utility that should recover an archive and print it, but prints nothing. The archive and its key both live inside the binary, and the "crypto" isn't real crypto. The flag is the plaintext it should print.

*Challenge page*

![Challenge page|700](W6-the%20oxidized%20archive_1.png)

<br>

> [!quote] Given
> `archive-1511.zip` (per-team): `oxidized_archive` (stripped x86_64 Rust ELF) and `README.txt`. No source, even though the page says there is.

---

## 1 · Recon

```bash
$ ./oxidized_archive
usage: ./oxidized_archive <access-token>

$ strings -n 6 oxidized_archive | grep -i -E "archive|seal|miniz"
archive sealed. supplied token does not match.
/rust/deps/miniz_oxide-0.9.1/src/inflate/core.rs
```

It wants a token. The `miniz_oxide` strings are just from the Rust standard library and are a red herring.

The useful string is `archive sealed...` at `.rodata 0x6bc1`. Search the disassembly for code that references it:

```bash
objdump -d -M intel --no-show-raw-insn oxidized_archive > dis.txt
grep -n "# 6bc1" dis.txt
#  15e81:  lea rdi,[rip+...]   # 6bc1
```

---

## 2 · Read the logic

Working backwards from `0x15e81`, the main function does three things.

**Token check (FNV-1a 64):**

```
159c3  movabs r15, 0xcbf29ce484222325    ; FNV offset basis
159cd  movabs rax, 0x100000001b3         ; FNV prime
15a10  ... xor rdi, byte ; imul rdi, rax  ; per byte of argv[1]
15aa0  cmp rdi, [stored_hash]
15aa3  jne 15e81                          ; -> "archive sealed"
```

**Seed:** copy a 32-byte buffer from `.rodata 0x5500`, find its length (first `0x00`, 24 bytes), then FNV-1a hash it again starting from the same basis.

**Decrypt:** a 64-bit LCG with PCG constants makes 128 keystream bytes, which get XORed with a 128-byte blob at `.rodata 0x5480`:

```
15f84  movabs rbp, 0x5851f42d4c957f2d    ; multiplier
15f8e  movabs rbx, 0x14057b7ef767814f    ; increment
15fb0  imul r15, rbp ; add r15, rbx       ; state = state*a + c
15fba  shr  rax, 0x21                     ; byte = state >> 33
16035  xorps ...                          ; out = blob ^ keystream
```

Then it cuts at the first `0x00` and prints.

> [!success] Key observation
> The token is only checked, never used. The seed comes from a constant inside the binary. You don't need the token at all.

> [!warning] Common mistake
> Trying to crack the FNV-1a hash to find the token. It's a dead end, and you don't need it.

---

## 3 · Get the flag

**Option A: rebuild it in Python**

```python
d = open('oxidized_archive', 'rb').read()
blob = d[0x5480:0x5500]                  # 128-byte ciphertext
key  = d[0x5500:0x5520]; key = key[:key.index(0)]   # 24-byte seed string

M = (1 << 64) - 1
h = 0xcbf29ce484222325
for b in key:
    h = ((h ^ b) * 0x100000001b3) & M    # FNV-1a 64

out = bytearray()
for i in range(128):
    h = (h * 0x5851f42d4c957f2d + 0x14057b7ef767814f) & M
    out.append(((h >> 33) & 0xff) ^ blob[i])
print(bytes(out).split(b'\0')[0])
```

**Option B: patch out the check**

The `jne` at `0x15aa3` is `0f 85 d8 03 00 00`. Replace the 6 bytes with `nop`s (file offset = vaddr − `0x1000`):

```python
d = bytearray(open('oxidized_archive', 'rb').read())
off = 0x15aa3 - 0x1000
d[off:off+6] = b'\x90' * 6
open('patched', 'wb').write(d)
```

```
$ ./patched anything
POCTF{122.1511.616345a5587f6852.7EOGBHMVHVOBUT2PX2OGKS4W6H}
```

Both give the same flag.

---

## 🚩 Flag

> [!check] Solved
> `POCTF{122.1511.616345a5587f6852.7EOGBHMVHVOBUT2PX2OGKS4W6H}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - In a stripped binary, find `main` by looking up references to its error strings.
> - Learn the magic numbers. `0xcbf29ce484222325` / `0x100000001b3` = FNV-1a 64. `0x5851f42d4c957f2d` / `0x14057b7ef767814f` = PCG/LCG.
> - Check whether user input actually feeds the decryption or is only compared. If it's only compared, skip it.
> - Two ways to win: rebuild the algorithm, or patch the one conditional jump. Doing both confirms the answer.
> - An LCG seeded from a constant isn't encryption. Everything needed to decrypt ships with the binary.
