---
event: POCTF 2026
category: Game Hacking
wave: 5
points: 100
status: solved
date: 2026-11-05
tags:
  - ctf/poctf
  - gamehacking/godot
  - technique/binary-patching
---

# The House Always Misses

> [!info] Challenge
> **POCTF 2026** · Game Hacking · **Wave 5** · 100 pts
> A Godot shooting gallery where your shots barely land. The brief points at the geometry the game checks when a shot reaches a target.

*Challenge page*

![Challenge page|700](W5-the%20house%20always%20misses_1.png)

<br>

> [!quote] Given
> **Files:** `POCTF2026-GH03.exe` (shared) · `house-always-misses-credentials-team-*.zip` (per team: `game.token`, `team.key`)

---

## 1 · Unpack and rebuild the scripts

Same setup as [[W2-Leap of Faith]]: a Godot 4 game with its pack embedded in the exe.

This time the identifier tables weren't enough, so I rebuilt the source from the compiled `.gdc` token stream. The stream is a list of 8-byte pairs: a token value and its line number. The low 7 bits of the token give its type, and the bits from 8 up index the identifier or constant tables.

---

## 2 · Find what counts as a hit

`gallery.gdc` handles each click in `_click_at`:

```gdscript
query.position = pos
query.collision_mask = 1
query.collide_with_areas = True
var results := space.intersect_point(query, 8)
```

The first target in `results` that isn't already hit takes the shot. The check uses each target's collision shape and never looks at the sprite.

The win condition is `_score >= score_threshold`, which is 1200 points inside the 60 s round.

| Target | Points | Shape in the scene | Patched to |
|---|--:|---|---|
| Duck | +10 | Capsule, radius 45, height 92 | Radius 3000, height 6000 |
| Flip target | +25 | Circle, radius 39 | Radius 3000 |
| Popup | +50 | Rectangle 149 x 149 | 6000 x 6000 |
| Civilian | -50 | Rectangle 108 x 110 | 1 x 1 |

> [!warning] Don't forget the civilians
> A bigger hit shape on every target would also make penalties easy to hit. Shrinking the civilian shape removes that risk.

---

## 3 · Patch the shapes

The `.scn` files are uncompressed binary resources, so each value can be overwritten in place. Property values are tagged: `4` for a float and `10` for a Vector2. Searching for the tag plus the old value finds each one, and no sizes change.

```python
import struct, sys

SRC = sys.argv[1] if len(sys.argv) > 1 else "POCTF2026-GH03.exe"
OUT = sys.argv[2] if len(sys.argv) > 2 else "patched.exe"
BIG = 3000.0

exe = bytearray(open(SRC, "rb").read())

# Find the pack embedded at the end of the exe.
assert exe[-4:] == b"GDPC"
base = len(exe) - 12 - struct.unpack_from("<Q", exe, len(exe) - 12)[0]
file_base, dir_ofs = struct.unpack_from("<QQ", exe, base + 24)

# Read the directory into {path: (offset, size)}.
files = {}
pos = base + dir_ofs
count = struct.unpack_from("<I", exe, pos)[0]
pos += 4
for _ in range(count):
    n = struct.unpack_from("<I", exe, pos)[0]
    name = exe[pos + 4:pos + 4 + n].rstrip(b"\0").decode()
    pos += 4 + n
    ofs, size = struct.unpack_from("<QQ", exe, pos)
    pos += 36
    files[name] = (base + file_base + ofs, size)

def scene(tag):
    return next(v for k, v in files.items() if k.endswith(f"-{tag}.scn"))

def swap(tag, old, new):
    start, size = scene(tag)
    blob = bytes(exe[start:start + size])
    assert blob.count(old) == 1, (tag, old, blob.count(old))
    i = start + blob.index(old)
    exe[i:i + len(new)] = new
    print(f"{tag}: patched {len(new)} bytes at {i}")

F = lambda *v: struct.pack(f"<{len(v)}f", *v)
T = lambda v: struct.pack("<I", 4) + F(v)     # float property
V = lambda x, y: struct.pack("<I", 10) + F(x, y)  # Vector2 property

swap("duck", T(45), T(BIG))                 # capsule radius
swap("duck", T(92), T(BIG * 2))             # capsule height
swap("popup_target", V(149, 149), V(BIG * 2, BIG * 2))
swap("civilian", V(108, 110), V(1, 1))      # shrink the penalty target
swap("flip_target", struct.pack("<I", 4) + bytes.fromhex("200d1c42"), T(BIG))  # circle radius 39.01
open(OUT, "wb").write(exe)
```

```powershell
python solve.py POCTF2026-GH03.exe patched\POCTF2026-GH03.exe
```

Put `game.token` and `team.key` beside the patched exe, then run it.

---

## 4 · Get the flag

Auth, ticks and the flag request ran unchanged. With every real target covering the screen, a click anywhere lands on something, so steady fast clicking reached 1200 with 20.4 s left.

## Result

![Win screen|700](W5-the%20house%20always%20misses_result.png)

> [!success] Win screen showed the flag

---

## 🚩 Flag

> [!check] Solved
> `POCTF{49.1511.6e85fa09a22023b740df60c16caafe4e.4TDRAPLRCAJYGOFFN27UBDWXBP}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - Hit detection and visuals are separate. What you see on screen doesn't decide whether a shot lands.
> - Godot scene files can be patched in place when they are stored uncompressed, with no need to touch compiled scripts.
> - Change the penalties as well as the rewards. The civilian shape was the one to shrink.
> - Read the score and timer logic first. It shows how much you need to change.
> - Related: [[W2-Leap of Faith]]
