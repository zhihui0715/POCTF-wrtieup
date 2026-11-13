---
event: POCTF 2026
category: Reverse Engineering
wave: 4
points: 132
status: solved
date: 2026-11-14
tags:
  - ctf/poctf
  - rev/vm
  - technique/xor
  - technique/emulation
---

# 🗣️ An Invented Language

> [!info] Challenge
> **POCTF 2026** · Reverse Engineering · Wave 4 · 132 pts
> A small program for an unfamiliar stack-based virtual machine, plus the interpreter source. Recover the program's hidden output.

*Challenge page*

![Challenge page|700](W4-an%20invented%20language_1.png)

<br>

> [!quote] Given
> `invented-language-team-1511.zip` (per-team): `prog.bin` (bytecode, 1004 bytes), `vm.c` (interpreter), `README.txt`.
> The page calls them `program.iv` and `ivmi.c`, but the zip has `prog.bin` and `vm.c`. Same thing.

---

## 1 · Read the interpreter

`vm.c` is about 60 lines: a 1024-slot `int32` stack, 256 bytes of memory `m[]`, and one big `switch` over the opcode byte.

| Op | Name | Effect |
|---|---|---|
| `01 imm32` | PUSH | push little-endian int32 |
| `02` | POP | discard top |
| `03` | DUP | duplicate top |
| `04` | SWAP | swap top two |
| `05` | ADD | `a + b` |
| `06` | SUB | `a - b` |
| `07` | XOR | `a ^ b` |
| `08` | AND | `a & b` |
| `09` | ROL8 | rotate low byte left by `r & 7` |
| `0A` | LOAD | push `m[addr]` |
| `0B` | STORE | pop addr, pop value, `m[addr] = value` |
| `0C` | PUTCHAR | print low byte |
| `0D` | HALT | stop |

> [!warning] Common mistake
> Compiling and running it, then wondering why nothing prints. The README warns: "Running it as-is may be unenlightening."

---

## 2 · Read the bytecode

```
01 0b 00 00 00    PUSH 0x0b
01 5b 00 00 00    PUSH 0x5b
07                XOR            -> 0x50 'P'
01 00 00 00 00    PUSH 0
0b                STORE          -> m[0] = 'P'
01 cf 00 00 00    PUSH 0xcf
01 80 00 00 00    PUSH 0x80
07                XOR            -> 0x4f 'O'
01 01 00 00 00    PUSH 1
0b                STORE          -> m[1] = 'O'
...
0b 0d             STORE, HALT
```

The whole program is the same 17-byte block repeated 59 times (`m[0]` to `m[0x3a]`), then `HALT`:

```
PUSH a ; PUSH b ; XOR ; PUSH i ; STORE      ->  m[i] = a ^ b
```

> [!success] Key observation
> Only opcodes `01`, `07`, `0B`, `0D` are used. The flag is decrypted into memory, but `0C` PUTCHAR never runs, so nothing is printed. Dump `m[]` after `HALT`.

---

## 3 · Get the flag

Emulate the four opcodes and print memory at the end:

```python
import struct
c = open('prog.bin', 'rb').read()
s, m, k = [], bytearray(256), 0
while k < len(c):
    o = c[k]; k += 1
    if o == 0x01: s.append(struct.unpack('<i', c[k:k+4])[0]); k += 4
    elif o == 0x07: b = s.pop(); a = s.pop(); s.append(a ^ b)
    elif o == 0x0B: a = s.pop() & 0xff; m[a] = s.pop() & 0xff
    elif o == 0x0D: break
print(bytes(m).rstrip(b'\0'))
```

```
$ gcc -O2 -o vm vm.c && ./vm prog.bin     # prints nothing
$ python3 solve.py
b'POCTF{123.1511.fbe54f72fa3e93cf.KP6P4GVI4LVGDDCC525I4K6BAB}'
```

Other ways to do it: patch `vm.c` to print `m[]` on `HALT`, or append `PUSH i; LOAD; PUTCHAR` to the bytecode for each index.

---

## 🚩 Flag

> [!check] Solved
> `POCTF{123.1511.fbe54f72fa3e93cf.KP6P4GVI4LVGDDCC525I4K6BAB}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - For a custom VM, list which opcodes the program actually uses. Here it was only 4 of 13, which made the program easy to read.
> - "Hidden output" can mean output that's computed but never printed. Check VM state (memory, stack) at halt.
> - Writing a 10-line emulator for just the opcodes you need is faster than patching and rebuilding the interpreter.
> - Same pattern as [[W2-The Disassembled Mind]]: the flag is a byte-wise XOR of constants stored in the program.
