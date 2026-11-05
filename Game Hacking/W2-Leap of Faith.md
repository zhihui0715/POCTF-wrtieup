---
event: POCTF 2026
category: Game Hacking
wave: 2
points: 87
status: solved
date: 2026-11-05
tags:
  - ctf/poctf
  - gamehacking/godot
  - technique/binary-patching
---

# Leap of Faith

> [!info] Challenge
> **POCTF 2026** · Game Hacking · **Wave 2** · 87 pts
> A Godot game where the last platform sits just out of reach of your jump. Reach the goal hoop and your team's credentials mint the flag.

*Challenge page*

![Challenge page|700](W2-leap%20of%20faith_1.png)

<br>

> [!quote] Given
> **Files:** `POCTF2026-GH001.exe` (shared) · `leap-of-faith-credentials-team-*.zip` (per team: `game.token`, `team.key`)

---

## 1 · Identify the engine

`strings` on the 115 MB exe shows Godot paths such as `.godot/exported/...` and `project.godot`. The file ends in `GDPC`, the magic for a Godot pack, so the game data sits inside the exe.

The last 12 bytes give the pack size and magic. That points to the pack's start, and its directory lists 79 files, including `player.gdc`, `FlagToken.gdc` and `Ticker.gdc`.

---

## 2 · Read the scripts

The `.gdc` files are compiled GDScript: a `GDSC` header, then a zstd-compressed token stream. Decompressing them and reading the identifier and constant tables is enough to see what each script does.

| Script | What it does |
|---|---|
| `player.gdc` | `jump_velocity = 17.5`, `gravity = 18.0`, `move_speed = 6.0` |
| `auth_check.gdc` | Reads `game.token` and `team.key`, gets a nonce from `/api/challenges/47/instance` |
| `Ticker.gdc` | Sends HMAC-SHA256 signed ticks to `/tick` every 2.5 s |
| `FlagToken.gdc` | Requests the flag from `/complete` after the goal |

Peak jump height is `v^2 / 2g`, so `17.5^2 / 36` is about 8.5 units.

> [!warning] The flag is not in the binary
> The server mints it, and the session is signed with your team's key. Forging the requests would need more work than changing the game, so the cleanest route is to leave auth and ticks alone and change the jump.

> [!warning] Test key in the pack
> The build contains a `team.key` that isn't yours. The game reads the files next to the exe, so use your own credentials.

---

## 3 · Patch the jump

`17.5` appears exactly once in the decompressed `player.gdc`, as a 32-bit float. Changing it to `32.0` gives a jump of about 28 units.

Godot doesn't verify the pack at load, so a patched script runs as is. The recompressed script is smaller than the original (1568 to 1324 bytes), so it fits in the old slot. Only the size in the pack directory needs updating.

```python
import struct, sys
import zstandard as zstd

SRC = sys.argv[1] if len(sys.argv) > 1 else "POCTF2026-GH001.exe"
OUT = sys.argv[2] if len(sys.argv) > 2 else "patched.exe"
NEW_JUMP = 32.0

exe = bytearray(open(SRC, "rb").read())

# The pack is embedded in the exe. The last 12 bytes are its size + "GDPC".
assert exe[-4:] == b"GDPC"
pck_size = struct.unpack_from("<Q", exe, len(exe) - 12)[0]
base = len(exe) - 12 - pck_size
assert exe[base:base + 4] == b"GDPC"
file_base, dir_ofs = struct.unpack_from("<QQ", exe, base + 24)

# Walk the file directory until we hit the player script.
pos = base + dir_ofs
count = struct.unpack_from("<I", exe, pos)[0]
pos += 4
for _ in range(count):
    n = struct.unpack_from("<I", exe, pos)[0]
    name = exe[pos + 4:pos + 4 + n].rstrip(b"\0").decode()
    pos += 4 + n
    ofs, size = struct.unpack_from("<QQ", exe, pos)
    if name == "player.gdc":
        break
    pos += 16 + 16 + 4
else:
    sys.exit("player.gdc not found")

start = base + file_base + ofs
gdc = bytes(exe[start:start + size])
raw_size = struct.unpack_from("<I", gdc, 8)[0]
body = bytearray(zstd.ZstdDecompressor().decompress(gdc[12:], max_output_size=raw_size))

# jump_velocity is stored once, as a 32-bit float constant.
old = struct.pack("<f", 17.5)
assert body.count(old) == 1
body = bytes(body).replace(old, struct.pack("<f", NEW_JUMP))

packed = min((zstd.ZstdCompressor(level=l, write_checksum=False).compress(body)
              for l in range(1, 23)), key=len)
new = gdc[:12] + packed
assert len(new) <= size      # must fit in the old slot

exe[start:start + len(new)] = new
struct.pack_into("<Q", exe, pos + 8, len(new))   # update size in the directory
open(OUT, "wb").write(exe)
print(f"player.gdc: {size} -> {len(new)} bytes, jump_velocity 17.5 -> {NEW_JUMP}")
```

```powershell
pip install zstandard
python solve.py POCTF2026-GH001.exe patched\POCTF2026-GH001.exe
```

Put `game.token` and `team.key` beside the patched exe, then run it.

---

## 4 · Get the flag

Auth, ticks and the flag request all ran unchanged in the patched game. Play to the last platform, jump, go through the hoop, and the end screen shows the flag.

> [!note] Binary used
> This solve used the uploaded test binary. The organiser says that build trivializes the challenge and published the intended build separately. I haven't tried the intended build.

---

## 🚩 Flag

> [!check] Solved
> `POCTF{47.1511.4cbbbc1b2482eaa5bf80cf28ed1026e1.56RKHKSTOY6DDNUQ5K2YG4YTHI}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - A `GDPC` trailer means a Godot game with an embedded pack. Its scripts can be read without running the game.
> - Compiled GDScript keeps its identifier names and constants, so one value like `jump_velocity` is easy to find.
> - Check where the flag comes from first. A server-minted flag means you change the game's behaviour and keep the session valid.
> - Patch a copy and compare hashes, so a failed write can't damage the original.
> - Keep the solve script free of team credentials if the repo will go public.
