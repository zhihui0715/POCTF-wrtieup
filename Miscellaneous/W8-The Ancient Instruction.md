---
event: POCTF 2026
category: Miscellaneous
wave: 8
points: 141
status: solved
date: 2026-11-20
tags:
  - ctf/poctf
  - misc/esolang
  - technique/brainfuck
  - technique/substitution
---

# ☯️ The Ancient Instruction

> [!info] Challenge
> **POCTF 2026** · Miscellaneous · Wave 8 · 141 pts
> A "program" written in 8 strange symbols, with no documentation. Work out what each symbol does and run it.

*Challenge page*

![Challenge page|700](W8-the%20ancient%20instruction_1.png)

<br>

> [!quote] Given
> `program-1511.txt` (per-team, MD5 `a7cee2e6ac9094e8c1c8d4023398c937`): a few comment lines, then 924 symbols using only the 8 I Ching trigrams `☰ ☱ ☲ ☳ ☴ ☵ ☶ ☷`.

---

## 1 · Recognise the language

"Eight instructions" plus a program with exactly 8 different symbols points straight to **Brainfuck**:

| BF | Meaning |
|:-:|---|
| `>` `<` | move the pointer right / left |
| `+` `-` | add / subtract 1 at the current cell |
| `.` | print the current cell as a character |
| `,` | read a character |
| `[` `]` | loop while the current cell isn't 0 |

So this is a **substitution**: each trigram stands for one Brainfuck command. The job is to find which is which.

---

## 2 · Work out the mapping

### Symbol counts

```
☱ 489   ☴ 247   ☳ 66   ☰ 31   ☶ 30   ☷ 30   ☵ 30   ☲ 1
```

| Clue | Mapping |
|---|---|
| By far the most common | `☱` = `+` |
| Second most common | `☴` = `-` |
| `☷` and `☵` appear exactly 30 times each | a matching pair: `[` and `]` |
| Appears once | `☲` = `,` (programs that only print rarely read input) |

### The loop pattern

Brainfuck builds letters with a multiply loop, e.g. `++++++[<+++++++>-]<+.` = 6 × 7 + 1. The program repeats this shape:

```
☷ ☰ ☱☱☱☱☱☱☱ ☶ ☴ ☵ ☰ ☱ ☳
[ <  +++++++ > - ] < + .
```

That fills in the rest: `☰` = `<`, `☶` = `>`, `☳` = `.`, and confirms `☷` = `[`, `☵` = `]`.

> [!abstract] Final mapping
> | ☶ | ☰ | ☱ | ☴ | ☳ | ☲ | ☷ | ☵ |
> |:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
> | `>` | `<` | `+` | `-` | `.` | `,` | `[` | `]` |

> [!note] Built-in legend
> The program opens with `☶☰☱☴☷☲☵` = `><+-[,]`. With cell 0 still at 0, the `[` jumps straight past `,]`, so it does nothing. It's a harmless legend showing 7 of the 8 commands (everything except `.`).

---

## 3 · Translate and run

```python
import sys

src = open(sys.argv[1], encoding="utf-8").read()
code = "".join(ch for ch in src if "☰" <= ch <= "☷")   # keep only trigrams

MAP = {"☶": ">", "☰": "<", "☱": "+", "☴": "-",
       "☳": ".", "☲": ",", "☷": "[", "☵": "]"}
bf = "".join(MAP[c] for c in code)

# Minimal Brainfuck interpreter
tape, ptr, pc, out = [0] * 30000, 0, 0, []
jump, stack = {}, []
for i, c in enumerate(bf):                   # pre-match brackets
    if c == "[": stack.append(i)
    elif c == "]": j = stack.pop(); jump[i], jump[j] = j, i
while pc < len(bf):
    c = bf[pc]
    if   c == ">": ptr += 1
    elif c == "<": ptr -= 1
    elif c == "+": tape[ptr] = (tape[ptr] + 1) % 256
    elif c == "-": tape[ptr] = (tape[ptr] - 1) % 256
    elif c == ".": out.append(chr(tape[ptr]))
    elif c == ",": tape[ptr] = 0             # no input
    elif c == "[" and tape[ptr] == 0: pc = jump[pc]
    elif c == "]" and tape[ptr] != 0: pc = jump[pc]
    pc += 1
print("".join(out))
```

Output:

```
+-><.,[]POCTF{90.1511.2bc874f3297de04d.EJEG3UTTBYIK7UHJVEASXZLU72}
```

> [!success] The output proves the mapping
> Before the flag, the program prints `+-><.,[]`, which is Brainfuck's own 8 commands. A wrong mapping couldn't produce that, and it couldn't produce a well-formed `POCTF{...}` either.

No-code option: replace each trigram with its BF command in a text editor (find & replace × 8), then paste the result into any online Brainfuck interpreter.

---

## 🚩 Flag

> [!check] Solved
> `POCTF{90.1511.2bc874f3297de04d.EJEG3UTTBYIK7UHJVEASXZLU72}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - "8 instructions" in a CTF almost always means Brainfuck. Count distinct symbols first.
> - Frequency gives `+` and `-`. Equal counts give the `[ ]` pair. The multiply-loop shape `[<+++>-]<` gives the rest.
> - Check the file's MD5 against the challenge page before spending time on it.
> - Related: [[W6-The Tower of Babel]] (another "identify the encoding by its symbols" puzzle)
