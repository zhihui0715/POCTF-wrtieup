---
event: POCTF 2026
category: Miscellaneous
wave: 2
points: 121
status: solved
date: 2026-11-06
tags:
  - ctf/poctf
  - misc/audio
  - technique/mfsk
  - technique/fft
---

# 📻 Frequency and Consequence

> [!info] Challenge
> **POCTF 2026** · Miscellaneous · Wave 2 · 121 pts
> A noisy WAV hides 16 tones. Each tone's frequency is one base32 character. Read them to get the nonce.

*Challenge page with the encoding rules*

![Challenge page with the encoding rules|700](W2-frequency%20and%20consequence_1.png)

<br>

*Intercept and submit box*

![Intercept and submit box|700](W2-frequency%20and%20consequence_2.png)

<br>

> [!quote] Given
> `signal.wav` (mono, 44.1 kHz, per-team file)
> `freq(ch) = 500 + 50 × index(ch)` Hz, alphabet `A-Z2-7`, 16 characters, 500 ms each, no gaps

---

## 1 · Understand the encoding

This is **MFSK** (multiple frequency-shift keying): one tone per symbol, 32 possible tones.

| Char | Index | Frequency |
|:-:|:-:|:-:|
| A | 0 | 500 Hz |
| B | 1 | 550 Hz |
| Z | 25 | 1750 Hz |
| 2 | 26 | 1800 Hz |
| 7 | 31 | 2050 Hz |

To decode a slot, find which of the 32 frequencies is strongest, then:

> [!abstract] Formula
> ```
> index = (freq - 500) / 50
> char  = "ABCDEFGHIJKLMNOPQRSTUVWXYZ234567"[index]
> ```

Playing the file is useless. It sounds like static. The briefing hints at this: *the signal is louder than the noise where it matters*. Broadband noise spreads its energy everywhere, but each tone puts all its energy in one narrow frequency. So look at frequency, not loudness.

---

## 2 · Find where the tones start

The file is **9 s** long, but 16 × 0.5 s = **8 s**. So there's padding somewhere.

I measured the 32 frequencies in 50 ms windows. Before 0.5 s and after 8.5 s the strongest frequency jumps around randomly at about 2x the noise level. From 0.5 s to 8.5 s one frequency holds steady at 15x to 25x.

> [!success] Tones run from 0.5 s to 8.5 s
> 0.5 s of noise at each end. Exactly 16 slots fit in between.

> [!warning] Common mistake
> Don't count tone changes. Two characters in a row with the same letter (`RR`, `WW` here) look like one long 1 s tone. Cut fixed 500 ms slots from the start time instead, or you get 14 characters instead of 16.

---

## 3 · Decode the 16 slots

```python
import sys
import numpy as np
from scipy.io import wavfile

ALPHA = "ABCDEFGHIJKLMNOPQRSTUVWXYZ234567"
FREQS = 500 + 50 * np.arange(32)

sr, x = wavfile.read(sys.argv[1])
x = x.astype(float)

def strongest(seg):
    t = np.arange(len(seg)) / sr
    power = [abs(np.dot(seg, np.exp(-2j * np.pi * f * t))) for f in FREQS]
    k = int(np.argmax(power))
    return k, power[k] / np.median(power)

# 1. find where the tones start: first 50 ms window that clearly stands out
win = int(0.05 * sr)
start = next(i for i in range(0, len(x) - win, win) if strongest(x[i:i + win])[1] > 8)
print(f"tones start at {start / sr:.2f} s")

# 2. read 16 slots of 500 ms each
slot = int(0.5 * sr)
nonce = ""
for n in range(16):
    k, snr = strongest(x[start + n * slot : start + (n + 1) * slot])
    nonce += ALPHA[k]
    print(f"slot {n:2d}: {FREQS[k]:4d} Hz -> {ALPHA[k]}  (peak/median {snr:.0f}x)")
print("nonce:", nonce)
```

`strongest()` checks only the 32 allowed frequencies (a mini DFT), so it ignores noise everywhere else.

Output:

```
tones start at 0.50 s
slot  0: 1550 Hz -> V  (peak/median 59x)
slot  1:  850 Hz -> H  (peak/median 57x)
slot  2: 1350 Hz -> R  (peak/median 59x)
slot  3: 1350 Hz -> R  (peak/median 56x)
slot  4: 1250 Hz -> P  (peak/median 65x)
slot  5: 1500 Hz -> U  (peak/median 67x)
slot  6: 1400 Hz -> S  (peak/median 62x)
slot  7: 1700 Hz -> Y  (peak/median 47x)
slot  8: 1850 Hz -> 3  (peak/median 59x)
slot  9: 1000 Hz -> K  (peak/median 73x)
slot 10:  900 Hz -> I  (peak/median 65x)
slot 11: 1350 Hz -> R  (peak/median 60x)
slot 12: 1600 Hz -> W  (peak/median 72x)
slot 13: 1600 Hz -> W  (peak/median 72x)
slot 14: 2050 Hz -> 7  (peak/median 66x)
slot 15:  950 Hz -> J  (peak/median 53x)
nonce: VHRRPUSY3KIRWW7J
```

> [!success] Every slot is clear
> The weakest peak is still 47x the median, so no character is a guess.

No-code option: open the WAV in **Audacity** or **Sonic Visualiser**, switch to spectrogram view, and read each bar's frequency by hand.

The spectrogram shows the same thing. Each bright bar is one character:

![Spectrogram with decoded characters|700](W2-frequency%20and%20consequence_spectrogram.png)

---

## 4 · Submit

The server takes the nonce on its own:

![Server accepts the nonce|700](W2-frequency%20and%20consequence_result.png)

The reply `Correct. 73.` is a ham radio sign-off. 73 means "best regards".

---

## 🚩 Flag

> [!check] Solved
> Nonce: `VHRRPUSY3KIRWW7J`

---

## 💡 Lessons

> [!tip]- Click to expand
> - If audio "sounds like noise", look at the spectrogram before anything else.
> - When you know the exact tone list, test only those frequencies. It's faster and cleaner than a full FFT.
> - Check total duration against expected length. The extra 1 s told me there was padding to skip.
> - Use fixed time slots, not tone changes, when repeated characters are possible.
> - Related: [[W1-The Apparatus Invocation]] (same category)
