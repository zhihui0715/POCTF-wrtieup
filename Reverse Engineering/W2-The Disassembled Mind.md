---
event: POCTF 2026
category: Reverse Engineering
wave: 2
points: 118
status: solved
date: 2026-11-13
tags:
  - ctf/poctf
  - rev/python-bytecode
  - technique/xor
  - technique/dead-constants
---

# 🧠 The Disassembled Mind

> [!info] Challenge
> **POCTF 2026** · Reverse Engineering · Wave 2 · 118 pts
> A compiled Python module "captured mid-thought": one small function, five inline byte constants and a flag check. Two constants are never used. The other three XOR together into the flag.

*Challenge page*

![Challenge page|700](W2-the%20disassembled%20mind_1.png)

<br>

*Reader kit*

![Reader kit|700](W2-the%20disassembled%20mind_2.png)

<br>

> [!quote] Given
> `program-team-1511.pyc` (per-team, sha256 `b213ec99...1c25cfd`) and `README.txt` with a skeleton `marshal` + `dis` script.

---

## 1 · Load the bytecode

A `.pyc` is a 16-byte header followed by a marshalled code object. The first 4 bytes are the magic number, which ties the file to one Python version.

```bash
python3.13 -c "print(open('program.pyc','rb').read(4).hex())"
# f30d0d0a  -> Python 3.13
```

```python
import marshal, dis
code = marshal.loads(open('program.pyc', 'rb').read()[16:])
dis.dis(code)
```

`marshal.loads` only builds the code object. Nothing executes, so it's safe to inspect.

> [!warning] Common mistake
> Using the wrong interpreter. The README says 3.11+, but the magic is 3.13's. `dis` output from a mismatched version can be wrong or fail to load.

---

## 2 · Read `check()`

The module defines `check(user_input)` and `main()`. `main` only reads input and prints `Correct.` or `Wrong.`. The work happens in `check`:

```
6   LOAD_CONST  b'\x9f\x1f\xd5...'   STORE_FAST  enc1
7   LOAD_CONST  b'2\x98x\x85...'     STORE_FAST  _a
8   LOAD_CONST  b'\x0c\xec\xfd...'   STORE_FAST  enc2
9   LOAD_CONST  b'\xc3\xbck\x9f...'  STORE_FAST  key2
10  LOAD_CONST  b'\x8b8\x86\xd1...'  STORE_FAST  _b

14  LOAD_FAST_LOAD_FAST (enc1, i)  BINARY_SUBSCR
    LOAD_FAST_LOAD_FAST (enc2, i)  BINARY_SUBSCR
    BINARY_OP ^
    LOAD_FAST_LOAD_FAST (key2, i)  BINARY_SUBSCR
    BINARY_OP ^
    STORE_SUBSCR computed[i]
```

Rebuilt as Python:

```python
def check(user_input):
    enc1 = b'...'; _a = b'...'; enc2 = b'...'; key2 = b'...'; _b = b'...'
    computed = bytearray(len(enc1))
    for i in range(len(enc1)):
        computed[i] = enc1[i] ^ enc2[i] ^ key2[i]
    return user_input.encode('ascii', errors='replace') == bytes(computed)
```

| Constant | Stored | Loaded | Role |
|---|---|---|---|
| `enc1` | ✓ | ✓ | real |
| `_a` | ✓ | ✗ | decoy |
| `enc2` | ✓ | ✓ | real |
| `key2` | ✓ | ✓ | real |
| `_b` | ✓ | ✗ | decoy |

> [!success] Key observation
> `_a` and `_b` get a `STORE_FAST` but never a `LOAD_FAST`. That's what "belong to no memory the specimen ever accessed" means. The flag is `enc1 ^ enc2 ^ key2`.

---

## 3 · Get the flag

```python
import marshal
code = marshal.loads(open('program.pyc', 'rb').read()[16:])
f = [k for k in code.co_consts if getattr(k, 'co_name', '') == 'check'][0]
enc1, _a, enc2, key2, _b = f.co_consts[1:6]
print(bytes(x ^ y ^ z for x, y, z in zip(enc1, enc2, key2)))
```

Sanity check: XORing with the decoys instead gives random bytes, not ASCII.

```
$ python3.13 program.pyc "POCTF{117.1511.5HRGEH27ZC6N2X3Z.OSY5MTL4JJHJUHOZGF5MZ5BXQO}"
Correct.
```

---

## 🚩 Flag

> [!check] Solved
> `POCTF{117.1511.5HRGEH27ZC6N2X3Z.OSY5MTL4JJHJUHOZGF5MZ5BXQO}`
>
> Nonce: `5HRGEH27ZC6N2X3Z.OSY5MTL4JJHJUHOZGF5MZ5BXQO`

---

## 💡 Lessons

> [!tip]- Click to expand
> - A `.pyc` is header + `marshal`. Skip 16 bytes (3.7+), `marshal.loads`, then `dis.dis`. Match the interpreter to the magic number.
> - Find dead values by tracking `STORE_FAST` vs `LOAD_FAST`. A local that is stored but never loaded is a decoy.
> - `co_consts` holds every literal, including nested code objects. Walk them recursively.
> - Like [[W3-Panoptican]], the secret is computed only from constants, so you can skip the check and compute it yourself.
