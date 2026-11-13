---
event: POCTF 2026
category: Open Source Intelligence
wave: 1
points: 123
status: solved
date: 2026-11-13
tags:
  - ctf/poctf
  - osint/geolocation
  - technique/sun-position
---

# 🐦 Where the Light Fails to Fall

> [!info] Challenge
> **POCTF 2026** · Open Source Intelligence · Wave 1 · 123 pts
> A photo of a pigeon on cobblestones, a north arrow and a team-specific timestamp. Name the city.

*Challenge page*

![Challenge page|700](W1-where%20the%20light%20fails%20to%20fall_1.png)

<br>

*The full photo*

![Full photo|500](W1-where%20the%20light%20fails%20to%20fall_2.png)

<br>

> [!quote] Given
> - Photo of Sir Marcus Skuttlebanks (the pigeon), with a hand-drawn **N** arrow
> - Time of observation (your team): **2026-08-31 · 16:25 · UTC-03:00**

---

## 1 · Read the title

"Where the light fails to fall" = a **shadow**. The photo has no EXIF or GPS data, and the cobblestones are generic. The only clues are:

1. Which way the shadow points (sun direction, or **azimuth**)
2. How long the shadow is (sun height, or **elevation**)
3. The exact time and UTC offset

Sun azimuth + elevation + time gives you a point on the globe.

> [!warning] The time is per team
> The box says "your team". Every team gets a different timestamp, so the city is different for each team. Don't copy another team's answer.

---

## 2 · Measure the shadow

![Shadow measurement|500](W1-where%20the%20light%20fails%20to%20fall_3.png)

<br>

**Direction.** I fitted a line to the red arrow's pixels (pointing **156.7°** from the image's +x axis) and drew the shadow line from the standing foot `(1306, 2662)` to the tip of the head's shadow `(2300, 1682)` (**44.7°**).

```
shadow azimuth (photo plane) = 156.7 - 44.7 = 112°
```

The photo is taken at an angle, so I also checked against the cobblestone rows (the N arrow runs roughly along them). That gives about **110°**: the shadow points east-southeast, so the sun is in the **west-northwest (~290°)**.

**Length.** The shadow covers about 9 cobblestones, roughly 0.9 to 1 m. A pigeon stands about 25 to 30 cm tall, so the shadow is about 3 to 3.5 times its height:

```
elevation = atan(height / shadow) ≈ 16° to 19°
```

---

## 3 · Which hemisphere?

On 31 August at 16:25, a sun in the **north-west** only happens in the **southern hemisphere**. In the north the late-afternoon sun sits in the south-west.

UTC-3 in August means: Brazil (east and south), Argentina, Uruguay, Paraguay, Suriname, French Guiana. Halifax is also UTC-3 in summer, but its shadow would point north-east (63°), which is wrong.

---

## 4 · Compute the sun for every candidate city

```python
# pip install pysolar
from pysolar.solar import get_altitude, get_azimuth
import datetime as dt

t = dt.datetime(2026, 8, 31, 19, 25, tzinfo=dt.timezone.utc)   # 16:25 UTC-3
cities = {
    "Rio de Janeiro": (-22.91, -43.17), "Sao Paulo": (-23.55, -46.63),
    "Curitiba": (-25.43, -49.27), "Porto Alegre": (-30.03, -51.23),
    "Buenos Aires": (-34.60, -58.38), "Asuncion": (-25.26, -57.58),
    "Halifax": (44.65, -63.57),
}
for name, (lat, lon) in cities.items():
    el = get_altitude(lat, lon, t)
    shadow = (get_azimuth(lat, lon, t) + 180) % 360
    print(f"{name:15s} sun {el:5.1f} deg   shadow {shadow:6.1f} deg")
```

| City | Shadow direction | Sun height | Verdict |
|---|---|---|---|
| **Rio de Janeiro** | **106.9°** | **16.5°** | ✅ accepted |
| São Paulo | 108.8° | 19.4° | ❌ rejected |
| Curitiba | 110.8° | 21.0° | not tried |
| Porto Alegre | 113.6° | 20.9° | not tried |
| Buenos Aires | 120.3° | 24.2° | direction too far south |
| Asunción | 115.7° | 27.9° | sun too high |
| Halifax | 63.5° | 35.3° | wrong hemisphere |

> [!warning] Common mistake
> Direction alone isn't enough. Brazil's cities all sit within a few degrees of each other on azimuth. **Shadow length** is what tells them apart. I first picked São Paulo (19.4°) because my height estimate was a bit high. The shadow is long (over 3× the pigeon's height), which points to a lower sun, and Rio fits that at 16.5°.

---

## Result

![Rio de Janeiro accepted|500](W1-where%20the%20light%20fails%20to%20fall_result.png)

<br>

> [!success] "The sun agrees."
> Answer: **Rio de Janeiro**

---

## 🚩 Flag

> [!check] Solved
> `POCTF{99.1511.AC7FNSFHNLEDABJT.XNR2BRETYCBJQGOENXCG3UYDQV}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - A shadow gives you two numbers: **direction** (sun azimuth) and **length** (sun elevation). Use both.
> - Hemisphere check first: afternoon sun in the north-west means southern hemisphere.
> - Work from the full-resolution image. The page screenshot cut off the bottom of the photo and the end of the N arrow.
> - Measure the arrow from its pixels (fit a line to the red pixels) instead of eyeballing it. My eyeballed estimate was off by more than 10°.
> - Photos are taken at an angle, so lengths away from the camera look shorter. Use a known-size object (cobblestones here) as a ground scale.
> - Tools: `pysolar` in Python, or suncalc.org for a visual check.
> - Related: [[W5-The Preserved Moment]], [[W2-A Borrowed Name]], [[W3-Strings Attached]]
