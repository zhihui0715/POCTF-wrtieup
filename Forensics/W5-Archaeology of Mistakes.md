---
event: POCTF 2026
category: Forensics
wave: 5
points: 100
status: solved
date: 2026-11-04
tags:
  - ctf/poctf
  - forensics/carving
  - technique/jpeg-carving
  - technique/exif
---

# 📷 Archaeology of Mistakes

> [!info] Challenge
> **POCTF 2026** · Forensics · **Wave 5** · 100 pts
> A raw SSD partition image. Elena photographed something in Halberd's private archive on 06/05, deleted it, then a large attachment overwrote the middle of the JPEG. The EXIF header survived. The token is in the EXIF of the file that renders wrong.

*Challenge page*

![Challenge page|700](W5-archaeology%20of%20mistakes_1.png)

<br>

*Submit box: 16 base32 chars, raw or wrapped*

![Submit box|700](W5-archaeology%20of%20mistakes_2.png)

<br>

> [!quote] Given
> **File:** `marchetti-2026-14-disk.zip` (per team) → `disk.raw`, 40 MB raw partition image
> **README:** many photos from the weeks before she vanished. *"We care about ONE picture: the one from 06/05, taken somewhere she should not have been."*

---

## 1 · Carve the JPEGs

Filesystem metadata is useless, so ignore it and scan the raw bytes. A JPEG always starts with `FF D8 FF` (SOI) and ends with `FF D9` (EOI). This is what foremost and photorec do under the hood.

None of those tools were installed, so I used a few lines of Python. Cut from each `FF D8 FF` to the next `FF D9`, then read the EXIF with Pillow.

That gave **9 JPEGs**, all labelled "Pixel 8 / Google Photos 6.71". **Every one** has a 16-char `token=` in its EXIF `UserComment`, so eight of them are decoys.

> [!warning] Common mistake
> Submitting the first token you find. Each photo has one, plus a second 16-char string in `ImageDescription` (`IMG XXXX...`). You need the right **file** first.

---

## 2 · Pick the 06/05 photo

Sort by `DateTimeOriginal` (EXIF tag `0x9003`). Only one matches the visit date:

| Offset | Size | Taken | Caption |
|---|--:|---|---|
| `0x17f2400` | 27 KB | 2026-04-15 10:40 | Private library annex — east wing shelving |
| … 7 more decoys, 640×480, 7–28 KB | | | |
| **`0x243de00`** | **241 KB** | **2026-06-05 19:14** | **Private library annex — east wing shelving** |

It's also the odd one out: 900×1200, ten times the size of the others.

---

## 3 · Confirm it renders wrong

The middle of this JPEG holds plain text from the file that overwrote it:

```
last_write=2026-06-05T18:44:12Z
attachment_ref=elena-thesis-ch4-draft-05.docx
session_flags=0x0007
```

When rendered, the top half is a gilded sculpture: winged figures and a snarling carved face. Then the clobbered block turns everything below into green garbage.

*Carved 06/05 photo: top half intact, bottom destroyed by the overwrite*

![Carved photo|500](W5-archaeology%20of%20mistakes_3.png)

<br>

> [!abstract] "The important thing about it is not what it shows"
> Its caption, *"Private library annex — east wing shelving"*, was copied word for word from the 04/15 decoy, yet the picture is a gilded sculpture, not shelving. The cover story is a reused caption. The EXIF **timestamp** (06/05, 19:14, the visit to Halberd's chapel) is what exposes it.

---

## 4 · Solve script

```python
import io, re, sys
from PIL import Image

IMAGE  = sys.argv[1] if len(sys.argv) > 1 else "disk.raw"
TARGET = "2026:06:05"                      # the visit date from the brief

disk = open(IMAGE, "rb").read()
for m in re.finditer(rb"\xff\xd8\xff", disk):              # JPEG start-of-image
    start = m.start()
    end = disk.find(b"\xff\xd9", start) + 2                 # next end-of-image
    jpg = disk[start:end]
    exif = Image.open(io.BytesIO(jpg)).getexif()
    sub = exif.get_ifd(0x8769)                              # Exif sub-IFD
    date = sub.get(0x9003, "")                              # DateTimeOriginal
    note = sub.get(0x9286, b"")[8:].decode(errors="replace").strip()  # UserComment, skip 8-byte charset
    token = re.search(r"token=([A-Z2-7]{16})", note).group(1)
    hit = date.startswith(TARGET)
    print(f"{'>>' if hit else '  '} {start:#09x} {len(jpg):>7} B  {date}  {token}")
    if hit:
        leak = re.findall(rb"[ -~]{20,}", jpg[2000:])[:2]     # text from the overwriting file
        target = (start, note, token, leak)

start, note, token, leak = target
print(f"\n06/05 photo at {start:#x}")
print("caption :", note.split(" token=")[0])
print("clobber :", *(l.decode() for l in leak))
print("\nTOKEN   :", token, f"-> POCTF{{{token}}}")
```

---

## Result

![Terminal output|700](W5-archaeology%20of%20mistakes_result.png)

```
   0x035ea00   25076 B  2026:06:08 09:21:40  Z4CFQANE5TVXC4YG
   ...
   0x17f2400   27513 B  2026:04:15 10:40:15  CVWHA4IZDVZCQZB4
   ...
>> 0x243de00  240972 B  2026:06:05 19:14:03  H55MLYYB7O7MJOBY

06/05 photo at 0x243de00
caption : Private library annex — east wing shelving.
clobber : last_write=2026-06-05T18:44:12Z attachment_ref=elena-thesis-ch4-draft-05.docx

TOKEN   : H55MLYYB7O7MJOBY -> POCTF{H55MLYYB7O7MJOBY}
```

> [!success] Token accepted

---

## 🚩 Flag

> [!check] Solved
> `H55MLYYB7O7MJOBY` (or `POCTF{H55MLYYB7O7MJOBY}`)

---

## 💡 Lessons

> [!tip]- Click to expand
> - File carving needs no filesystem: scan raw bytes for magic numbers (`FF D8 FF` … `FF D9` for JPEG). foremost, photorec and binwalk do exactly this.
> - Deleted data stays on disk until something overwrites it. A partial overwrite breaks the image data but leaves the EXIF header (at the start of the file) readable.
> - Text strings inside a JPEG's image data are a quick sign of an overwrite, and they can name the file that did it.
> - With many look-alike files, filter on metadata (date, size, resolution) before trusting any one token.
> - Captions can lie; timestamps are harder to fake casually. Here the reused caption was the cover-up.
> - Related: [[W2-A Cabin Worth]] · [[W1-Everything Left Open]]
