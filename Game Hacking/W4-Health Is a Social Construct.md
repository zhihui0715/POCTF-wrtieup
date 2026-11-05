---
event: POCTF 2026
category: Game Hacking
wave: 4
points: 138
status: solved
date: 2026-11-05
tags:
  - ctf/poctf
  - gamehacking/godot
  - technique/binary-patching
---

# Health Is a Social Construct

> [!info] Challenge
> **POCTF 2026** · Game Hacking · **Wave 4** · 138 pts
> A 2D top-down shooter with three rooms. The final boss has more HP than you can chip through and hits harder than you can absorb, so the fix is to change the maths.

*Challenge page*

![Challenge page|700](W4-health%20is%20a%20social%20construct_1.png)

<br>

> [!quote] Given
> **Files:** `POCTF2026-GH002.exe` / `POCTF2026-GH002.x86_64` (shared) · `health-social-credentials-team-*.zip` (per team: `game.token`, `team.key`)

---

## 1 · Rebuild the scripts

Same setup as [[W2-Leap of Faith]] and [[W5-The House Always Misses]]: a Godot 4 game with its pack embedded in the binary. Rebuilding `.gdc` token streams gives readable source.

---

## 2 · Follow the damage

All the combat maths runs on the client as plain integers.

| Where | Code | Value |
|---|---|---|
| `bullet.gdc` | `@export var damage : int` | 10 |
| `player.gdc` | `@export var max_hp : int` | 100 |
| `enemy_basic.gdc` | `hp -= amount`, dies at 0 or below | Set per enemy |
| `room03.gdc` | `boss_max_hp`, `boss_attack_damage` | 3000, 999 (script defaults) |

`apply_damage` applies the amount with no cap or server check. Only the win triggers a server call, through `request_marker`.

> [!warning] Check for scene overrides
> `bigboss.scn`, `enemy_two.scn` and `enemy_three.scn` override `max_hp` and `attack_damage`, so the script values aren't the whole story. `bullet.scn` and `player.scn` don't override damage or `max_hp`, which makes those two scripts safe to patch.

---

## 3 · Patch two constants

Change the two numbers on your side, and the enemy values stop mattering.

| Value | Original | Patched |
|---|--:|--:|
| Bullet damage | 10 | 1,000,000 |
| Player max HP | 100 | 10,000,000 |

Both are ints in the script constant table, stored as type tag `2` followed by a 32-bit value. Both scripts got smaller after recompressing, so they fit in their old slots.

```python
import struct, sys
import zstandard as zstd

SRC = sys.argv[1] if len(sys.argv) > 1 else "POCTF2026-GH002.x86_64"
OUT = sys.argv[2] if len(sys.argv) > 2 else "patched.exe"

exe = bytearray(open(SRC, "rb").read())

# Find the pack embedded at the end of the exe.
assert exe[-4:] == b"GDPC"
base = len(exe) - 12 - struct.unpack_from("<Q", exe, len(exe) - 12)[0]
file_base, dir_ofs = struct.unpack_from("<QQ", exe, base + 24)

# Read the directory: {path: (data offset, size, offset of the size field)}.
files = {}
pos = base + dir_ofs
count = struct.unpack_from("<I", exe, pos)[0]
pos += 4
for _ in range(count):
    n = struct.unpack_from("<I", exe, pos)[0]
    name = exe[pos + 4:pos + 4 + n].rstrip(b"\0").decode()
    pos += 4 + n
    ofs, size = struct.unpack_from("<QQ", exe, pos)
    files[name] = (base + file_base + ofs, size, pos + 8)
    pos += 36

def patch_int(path, old, new):
    start, size, size_field = files[path]
    gdc = bytes(exe[start:start + size])
    raw_size = struct.unpack_from("<I", gdc, 8)[0]
    body = zstd.ZstdDecompressor().decompress(gdc[12:], max_output_size=raw_size)

    # Ints sit in the constant table as: type tag 2, then the 32-bit value.
    a, b = struct.pack("<Ii", 2, old), struct.pack("<Ii", 2, new)
    assert body.count(a) == 1, (path, old, body.count(a))
    body = body.replace(a, b)

    packed = min((zstd.ZstdCompressor(level=l, write_checksum=False).compress(body)
                  for l in range(1, 23)), key=len)
    new_gdc = gdc[:12] + packed
    assert len(new_gdc) <= size, (path, len(new_gdc), size)
    exe[start:start + len(new_gdc)] = new_gdc
    struct.pack_into("<Q", exe, size_field, len(new_gdc))
    print(f"{path}: {old} -> {new} ({size} -> {len(new_gdc)} bytes)")

patch_int("scenes/actors/bullet.gdc", 10, 1000000)     # bullet damage
patch_int("scenes/actors/player.gdc", 100, 10000000)   # player max_hp
open(OUT, "wb").write(exe)
```

```bash
sudo apt install -y python3-zstandard
mkdir -p patched
python3 solve.py POCTF2026-GH002.x86_64 patched/POCTF2026-GH002.x86_64
unzip -o health-social-credentials-team-*.zip -d patched
chmod +x patched/POCTF2026-GH002.x86_64
```

> [!warning] Windows blocked the patched exe
> Smart App Control refused to run the modified Windows build, so I ran the Linux build in a Kali VM. The same script worked on it, with identical byte counts.

> [!warning] VM clock
> A wrong clock in the VM breaks HTTPS, which shows up as certificate warnings on every site. Check it before blaming the network, because the game needs HTTPS for auth and the flag.

---

## 4 · Get the flag

Auth, ticks and the flag request ran unchanged. Enemies died in one bullet, and the run ended with 7,998,520 of 10,000,000 HP left, so about 2 million damage landed along the way. The original 100 HP had no chance.

## Result

![Win screen|700](W4-health%20is%20a%20social%20construct_result.png)

> [!success] Win screen showed the flag

---

## 🚩 Flag

> [!check] Solved
> `POCTF{48.1511.24b0e0bce004b4068c02ddf7443e03e0.FGQUDTVTWJMYTKZXPGHZWU63QP}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - If the client owns HP and damage, the client decides who wins.
> - Patch the values you control instead of chasing each enemy's stats. Two constants beat every boss override.
> - Check scene files as well as scripts, because exported values can be overridden there.
> - When one platform blocks a patched binary, the same patch may work on the other platform's build.
> - Related: [[W2-Leap of Faith]] · [[W5-The House Always Misses]]
