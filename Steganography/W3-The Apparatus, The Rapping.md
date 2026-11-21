---
event: POCTF 2026
category: Steganography
wave: 3
points: 120
status: solved
date: 2026-11-21
tags:
  - ctf/poctf
  - steg/audio
  - technique/morse
  - series/apparatus
---

# 🚪 The Apparatus, The Rapping

> [!info] Challenge
> **POCTF 2026** · Steganography · Wave 3 · 120 pts · Apparatus series 3 of 8
> A 20-second "séance recording" of knocks on a wall. The knocks are Morse code that spells a 16-char hex nonce.

*Challenge page*

![Challenge page|700](W3-the%20apparatus%20the%20rapping_1.png)

<br>

> [!quote] Given
> `seance-recording-1511.wav` (per-team): 22050 Hz, mono, 16-bit, 20.6 s

---

## 1 · Look at the waveform

The page says to load it in a waveform viewer. In Audacity (or a quick matplotlib plot) the "knocks" are tone bursts in exactly **two lengths**:

![Waveform|700](W3-the%20apparatus%20the%20rapping_2.png)

Two lengths of sound plus two lengths of silence means Morse:

| Element | Length | Meaning |
|---|:-:|---|
| Short tone | 0.08 s | dot `.` |
| Long tone | 0.23 s | dash `-` |
| Short gap | 0.08 s | between dots/dashes of one character |
| Long gap | 0.24 s | between characters |

That's standard Morse timing: dash = 3 dots, letter gap = 3 dots.

---

## 2 · Decode

Measuring tones by hand works, but a script is faster and avoids miscounting:

```python
import wave, sys, numpy as np
w = wave.open(sys.argv[1]); sr = w.getframerate()
a = np.abs(np.frombuffer(w.readframes(w.getnframes()), dtype=np.int16).astype(float))
env = np.convolve(a, np.ones(int(sr*0.01))/(sr*0.01), 'same') > 3000
d = np.diff(np.r_[0, env.astype(int), 0])
tones = [(s/sr, e/sr) for s, e in zip(np.flatnonzero(d == 1), np.flatnonzero(d == -1))
         if (e-s)/sr > 0.03]                       # drop noise spikes
M = dict(zip(".- -... -.-. -.. . ..-. --. .... .. .--- -.- .-.. -- -. --- .--. --.- .-. ... - "
             "..- ...- .-- -..- -.-- --.. ----- .---- ..--- ...-- ....- ..... -.... --... ---.. ----.".split(),
             "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789"))
out, sym = "", ""
for i, (s, e) in enumerate(tones):
    sym += "." if e - s < 0.15 else "-"
    nxt = tones[i+1][0] if i+1 < len(tones) else 99
    if nxt - e > 0.15:
        out += M.get(sym, "?"); sym = ""
print(out)
```

```
....- ----. ----. ..... .- --... ..-. .---- --... .---- .- ..... -.... ....- ...-- -.-.
  4     9     9     5   A   7    F     1     7     1   A    5     6     4     3    C
```

```
$ python3 rap_solve.py seance-recording-1511.wav
4995A7F171A5643C
```

> [!warning] Noise spike
> My first run gave `49?5A...`. A zero-length blip of noise at 4.59 s sat inside the third character and split it into `---.-.`, which isn't Morse. Ignoring anything shorter than 0.03 s fixed it to `----.` = `9`. If one character decodes as garbage, check for a spike before doubting the method.

16 hex characters, which is exactly the nonce format the submit box asks for.

---

## 🚩 Flag

> [!check] Solved
> Raw nonce: `4995A7F171A5643C`

---

## 💡 Lessons

> [!tip]- Click to expand
> - Two tone lengths and two gap lengths in audio almost always means Morse. Look at the waveform before reaching for a spectrogram.
> - Morse timing is relative: dash ≈ 3 × dot, letter gap ≈ 3 × dot gap. Pick a threshold halfway between the two lengths.
> - Filter tiny blips before classifying. One bad element breaks a whole character.
> - "Knocking" + "listen" in a story hint = audio signalling (Morse here, tap code is the other common one).
> - Related: [[W5-The Hidden Path]] (16-hex nonce, submit raw)
