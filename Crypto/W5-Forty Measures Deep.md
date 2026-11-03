---
event: POCTF 2026
category: Crypto
wave: 5
points: 100
status: solved
date: 2026-11-03
tags:
  - ctf/poctf
  - crypto/encoding
  - crypto/midi
  - technique/known-plaintext
---

# 🎼 Forty Measures Deep

> [!info] Challenge
> **POCTF 2026** · Crypto · **Wave 5** · 100 pts
> A handwritten score with a "private musical alphabet". Decode the MIDI into the flag. Hint: known plaintext — flags start with `POCTF`.

*Challenge page*

![Challenge page|700](W5-forty%20measures%20deep_1.png)

<br>

> [!quote] Given
> `score.mid` — a type-0 MIDI file, 58 quarter notes, one voice, all velocity 64.
> SHA-256: `ec132e114a30a577fafd9cf724b954a1df8bbd41cebd5c1a444990bd9174e857`

---

## 1 · Pull the notes out

The music carries no rhythm or dynamics info (every note is identical length and volume). The only data is the **pitch sequence**. Extract the MIDI note numbers:

```
80 79 67 84 70 64 60 57 63 54 58 54 54 63 59 80 71 89 ...  (58 notes)
```

---

## 2 · Crack the alphabet with the crib

The flag starts `POCTF`. Line that up with the first five notes:

| Note | 80 | 79 | 67 | 84 | 70 |
|---|:-:|:-:|:-:|:-:|:-:|
| Char | P | O | C | T | F |
| ASCII | 80 | 79 | 67 | 84 | 70 |

The notes are the **ASCII codes** of the letters. So A–Z sit at notes 65–90.

But `{` is ASCII 123 — higher than the top note (91) — so it can't be raw ASCII. The notes span exactly **53…91 = 39 values**, which is the size of the flag alphabet if you lay it out as one chromatic run:

> [!abstract] The musical alphabet (note → symbol)
> ```
> 0 1 2 3 4 5 6 7 8 9 . { A B C … X Y Z }
> ↑53              ↑63 ↑64 ↑65        ↑90 ↑91
> ```
> digits 0–9 = notes 53–62 · `.` = 63 · `{` = 64 · A–Z = 65–90 · `}` = 91

> [!warning] First attempt was off by one
> I first guessed digits started at note 54 and got no `.` separators. The fix: use a **second crib**. Every POCTF flag has a `.1511.` field. The notes `63 54 58 54 54 63` had to decode to `.1511.`, which pinned `.`=63, `1`=54, `5`=58 — shifting the whole digit block to start at note 53.

---

## 3 · Decode

```python
import mido
notes = [m.note for tr in mido.MidiFile('score.mid').tracks
         for m in tr if m.type == 'note_on' and m.velocity > 0]

alphabet = '0123456789.{ABCDEFGHIJKLMNOPQRSTUVWXYZ}'   # 39 symbols -> notes 53..91
print(''.join(alphabet[n - 53] for n in notes))
```

---

## 4 · Result

```
POCTF{74.1511.6PGY6NUBKCAROK52.CHDORMNEAHMKGYHFV26XKJ2NNU}
```

Four dot-separated fields matching the standard POCTF format (`N.1511.base32.base32`); the base32 chunks use only digits 2–7, a good sanity check.

---

## 🚩 Flag

> [!check] Solved
> `POCTF{74.1511.6PGY6NUBKCAROK52.CHDORMNEAHMKGYHFV26XKJ2NNU}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - When a file encodes text, check if the raw values are ASCII first. The first five notes being the exact ASCII of `POCTF` gave the whole game away.
> - A crib fixes the alphabet. When one crib (`POCTF`) left the digits ambiguous, a second known field (`.1511.`) resolved it.
> - Count your symbols. 39 notes (53–91) = 10 digits + `.` + `{` + 26 letters + `}`. The ranges lining up exactly confirmed the mapping before I even decoded.
> - Ignore the flavour. "Forty Measures Deep" and the music styling were a theme; rhythm and velocity carried no data.
> - Related: [[W1-Letters Never Sent]] (same known-plaintext crib idea)
