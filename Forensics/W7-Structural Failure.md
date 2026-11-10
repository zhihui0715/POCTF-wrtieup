---
event: POCTF 2026
category: Forensics
wave: 7
points: 140
status: solved
date: 2026-11-10
tags:
  - ctf/poctf
  - forensics/file-format
  - technique/zip-repair
---

# 🧩 Structural Failure

> [!info] Challenge
> **POCTF 2026** · Forensics · **Wave 7** · 140 pts
> A Meridian Circle correspondence ZIP from Elena's laptop, deliberately broken: the tail structures are garbage, standard tools refuse it. The local file headers and compressed streams survived. Recover all three files; Elena's docket reference is the token.

*Challenge page*

![Challenge page|700](W7-structural%20failure_1.png)

<br>

*Submit box: the docket reference in her annotations file*

![Submit box|700](W7-structural%20failure_2.png)

<br>

> [!quote] Given
> **File:** `marchetti-2026-14-meridian.zip` (per team) → `meridian-correspondence.zip` (2,568 B, corrupted)
> `unzip`: *End-of-central-directory signature not found.*

---

## 1 · Know the ZIP layout

> [!abstract] ZIP structure
> ```
> [Local File Header PK\x03\x04][name][data]   ← one per file, at the TOP
> [Local File Header PK\x03\x04][name][data]
> ...
> [Central Directory  PK\x01\x02]              ← index, at the TAIL
> [End of Central Dir PK\x05\x06]              ← tools read this FIRST
> ```
> `unzip` starts from the end record, so destroying the tail makes the whole file look dead. But each local header repeats what you need to extract its file: method, CRC, sizes and filename.

---

## 2 · Find the damage

No `PK` signature appears anywhere in the file. A hex dump shows why: only the **first byte** of each signature was overwritten.

```
00000  76 4b 03 04 14 00 00 00 08 00 ...   vK.......  ← should be 50 4b 03 04
002a9  78 4b 03 04 ...                     xK.......
00451  aa 4b 03 04 ...                     .K.......
```

The central directory and end record are garbled the same way. Everything after each signature is intact. The central entries even still point at the three local headers: `0x0`, `0x2a9`, `0x451`.

> [!warning] Common mistake
> Searching only for the full `PK\x03\x04`. With the first byte gone you get zero hits. Search for the surviving `K\x03\x04` + version `\x14\x00` and step back one byte.

---

## 3 · Carve and inflate

For each local header, read the 30-byte fixed part:

| Offset | Field |
|---|---|
| +8 | compression method (8 = deflate) |
| +14 | CRC-32 |
| +18 | compressed size |
| +22 | uncompressed size |
| +26 / +28 | filename length / extra length |

The data starts at `30 + name_len + extra_len`. Inflate `compressed_size` bytes as **raw deflate** (`zlib.decompress(data, -15)`, no zlib header) and check the CRC.

All three CRCs match, so the recovery is byte-exact:

| File | Content |
|---|---|
| `01_halberd_correspondence.txt` | Halberd asks the Meridian Circle to bless her "seven sessions" with the Frame IV apparatus |
| `02_steward_response.txt` | C. Whitmore, Steward, refuses and says the refusal won't be archived |
| `03_marchetti_annotations.md` | Elena's notes; line 1: `# MARCHETTI 2026-14 docket ref: KPN44DTTCDCB47W7` |

---

## 4 · Solve script

```python
import re, struct, sys, zlib

ZIP = sys.argv[1] if len(sys.argv) > 1 else "meridian-correspondence.zip"
d = open(ZIP, "rb").read()
print("PK\\x03\\x04 found:", d.count(b"PK\x03\x04"), "| PK\\x05\\x06 found:", d.count(b"PK\x05\x06"))

# Only the first signature byte was overwritten: search the surviving 3 bytes + "version 20"
for m in re.finditer(rb"K\x03\x04\x14\x00", d):
    o = m.start() - 1
    _, flag, meth, _, _, crc, csz, usz, nlen, elen = struct.unpack("<HHHHHIIIHH", d[o + 4 : o + 30])
    name = d[o + 30 : o + 30 + nlen].decode()
    start = o + 30 + nlen + elen
    data = zlib.decompress(d[start : start + csz], -15) if meth == 8 else d[start : start + csz]
    ok = zlib.crc32(data) == crc
    print(f"{o:#06x}  sig={d[o:o+4]!r:16} {name:32} {csz:>4} -> {usz:>4} B  crc {'OK' if ok else 'BAD'}")
    if name.endswith("annotations.md"):
        ref = re.search(r"docket ref: ([A-Z2-7]{16})", data.decode()).group(1)

print("\nTOKEN:", ref)
```

---

## Result

![Terminal output|700](W7-structural%20failure_result.png)

```
$ unzip -l meridian-correspondence.zip
  End-of-central-directory signature not found.

$ python3 solve_structural.py meridian-correspondence.zip
PK\x03\x04 found: 0 | PK\x05\x06 found: 0
0x0000  sig=b'vK\x03\x04'    01_halberd_correspondence.txt     622 -> 1128 B  crc OK
0x02a9  sig=b'xK\x03\x04'    02_steward_response.txt           371 ->  663 B  crc OK
0x0451  sig=b'\xaaK\x03\x04' 03_marchetti_annotations.md      1119 -> 2121 B  crc OK

TOKEN: KPN44DTTCDCB47W7
```

> [!success] Token accepted

---

## 🚩 Flag

> [!check] Solved
> `KPN44DTTCDCB47W7` (or `POCTF{KPN44DTTCDCB47W7}`)

---

## 💡 Lessons

> [!tip]- Click to expand
> - ZIP stores enough in each **local** header to extract a file without the central directory. Breaking the tail only fools tools that read from the end.
> - When a magic number is missing, check for partial damage: here 3 of 4 signature bytes survived.
> - Raw deflate in ZIP has no zlib header, so use `wbits=-15`. The stored CRC-32 proves the recovery is exact.
> - Off-the-shelf alternatives: `zip -FF broken.zip --out fixed.zip`, or 7-Zip, which scan for local headers (after fixing the `PK` bytes).
> - Story leads: Halberd's "seven sessions" off the ledger, Whitmore's unarchived refusal, a backup copy with Renata, and Cade on the 1974 decommissioning.
> - Related: [[W5-Archaeology of Mistakes]] · [[W2-A Cabin Worth]] · [[W6-The Apparatus Ectograph]]
