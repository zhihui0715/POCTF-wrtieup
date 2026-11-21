---
event: POCTF 2026
category: Steganography
wave: 4
points: 137
status: solved
date: 2026-11-21
tags:
  - ctf/poctf
  - steg/midi
  - technique/midi-velocity
  - technique/binary-hex
---

# 🎹 Velocity

> [!info] Challenge
> **POCTF 2026** · Steganography · Wave 4 · 137 pts
> A 64-note MIDI étude in C major. Each note's velocity (how hard it's struck) is one bit. 64 bits = 16 hex digits = the nonce.

*Challenge page*

![Challenge page|700](W4-velocity_1.png)

<br>

> [!quote] Given
> `etude-in-c-1511.mid` (per-team): format 0, one track, 480 ticks per beat, 64 notes, ~33 s

---

## 1 · Read the brief

The brief gives most of the method away:

- 64 notes, "each note provides a little **bit**" → one bit per note
- "64 bits in order, each group of four bits = one hex digit" → 16 hex chars
- "Look at the **velocities**" → velocity carries the bit

So the only job is to read the velocity of every note-on, in order.

---

## 2 · Parse the MIDI

Hand-parsing MIDI bytes is easy to get wrong (variable-length delta times, running status, meta events). My first hand-written parser returned 0 notes. `mido` does it properly:

```bash
pip install mido
```

```python
import sys, mido
notes = [m for t in mido.MidiFile(sys.argv[1]).tracks for m in t
         if m.type == "note_on" and m.velocity > 0]       # velocity 0 = note-off
print(len(notes), "notes, velocities:", sorted({m.velocity for m in notes}))
bits = "".join("1" if m.velocity > 64 else "0" for m in notes)
print(bits)
print("".join("%x" % int(bits[k:k+4], 2) for k in range(0, len(bits), 4)))
```

```
64 notes, velocities: [48, 96]
0100111001101100000000110100011011001010010101111110011111110111
4e6c0346ca57e7f7
```

Only two velocity values exist across all 64 notes. That's a clean binary channel:

| Velocity | Bit |
|:-:|:-:|
| 96 (loud) | `1` |
| 48 (soft) | `0` |

![Velocity chart|700](W4-velocity_2.png)

> [!tip] Which way round?
> Loud = 1 is the natural choice, and it was accepted. If it hadn't been, the inverted reading (`b193fcb935a81808`) was the backup.

The pitches (a C-major scale and arpeggios) carry nothing. They just make the file sound like music.

---

## 🚩 Flag

> [!check] Solved
> Raw nonce: `4e6c0346ca57e7f7`

---

## 💡 Lessons

> [!tip]- Click to expand
> - MIDI has many hidden channels besides pitch: velocity, duration, timing, channel, controller values.
> - Count distinct values first. Two values = binary, more = maybe a nibble or byte per note.
> - Use a real parser (`mido`) instead of reading raw bytes. MIDI's variable-length encoding trips up quick parsers.
> - In MIDI, `note_on` with velocity 0 means note-off. Filter it out or your bit count is wrong.
> - Related: [[W3-The Apparatus, The Rapping]] (audio-side steg, also bits from two values)
