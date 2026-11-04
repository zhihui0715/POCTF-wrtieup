---
event: POCTF 2026
category: Forensics
wave: 3
points: 120
status: solved
date: 2026-11-04
tags:
  - ctf/poctf
  - forensics/memory
  - technique/minidump
---

# 🧠 What Goes Unwritten

> [!info] Challenge
> **POCTF 2026** · Forensics · **Wave 3** · 120 pts
> A Windows minidump of Firefox 119 from a public library workstation, captured when the end-of-session script killed the browser. Nothing touched disk. Recover a 16-char base32 token that lives only in memory. "`strings` yields *many* results. Most of them lie."

*Challenge page*

![Challenge page|700](W3-what%20goes%20unwritten_1.png)

<br>

*Submit box: 16 base32 chars, raw or wrapped*

![Submit box|700](W3-what%20goes%20unwritten_2.png)

<br>

> [!quote] Given
> **File:** `marchetti-2026-14-libws.zip` (per team) → `library-workstation-firefox.dmp` (≈2 MB, `MDMP`)
> **Workstation:** LIB-WS-04, Windows 10 22H2, Firefox 119, session Fri 06/28 15:41–16:22

---

## 1 · Strings lie

`strings` returns about 7,000 lines, nearly all noise repeated 100+ times: fake search history ("LSSF eighth session", "Halberd 1974 monograph pdf"), Firefox prefs, HTTP headers, DLL names.

A regex for a clean 16-char base32 token (`[A-Z2-7]{16}`) finds **zero** hits in ASCII and UTF-16. The only lead is one UTF-16 line:

```
sessionRestoreToken:BI66PGGA
```

That's only **8** characters, half a token.

> [!warning] Common mistake
> Treating a minidump as a flat file. `strings` reads it in **file order**, but memory pages in a minidump don't have to be stored in address order.

---

## 2 · Parse the minidump

The header points to a stream directory with 4 streams:

| # | Stream | Notes |
|---|---|---|
| 0 | SystemInfo | |
| 1 | ThreadList | |
| 2 | ModuleList | |
| 3 | **Memory64List** | 480 × 4 KB pages, raw data from file offset `0x202c` |

> [!abstract] Memory64List
> A list of `(virtual address, size)` pairs. The page data follows **one after another in list order**. If the list isn't sorted by VA, pages that sit next to each other in memory can be far apart in the file.

Here the list is **not sorted**: the 480 pages form 57 separate runs.

---

## 3 · The token crosses a page boundary

`sessionRestoreToken:BI66PGGA` ends at offset **`0xffe`**, the last bytes of page `0x14100263000`.

| VA | List index | File offset | Starts with |
|---|--:|---|---|
| `0x14100263000` | 160 | `0xa202c` | … `sessionRestoreToken:BI66PGGA` (ends at page end) |
| `0x14100265000` | 161 | `0xa302c` | junk (what file order shows next) |
| **`0x14100264000`** | **360** | **`0x16a02c`** | **`5J4J2TNX|expires:1751659200`** |

Each fragment has a small header: `u32 length` + marker **`0xDEADB0BA`**, then UTF-16 text. Only these two blocks in the whole dump carry that marker, so they're the real record:

```
42 00 00 00 ba b0 ad de  s.e.s.s.i.o.n.R.e.s.t.o.r.e.T.o.k.e.n.:.B.I.6.6.P.G.G.A.
40 00 00 00 ba b0 ad de  5.J.4.J.2.T.N.X.|.e.x.p.i.r.e.s.:.1.7.5.1.6.5.9.2.0.0.
```

Rebuild memory in **virtual-address order** and the halves join up: `BI66PGGA` + `5J4J2TNX`.

---

## 4 · Solve script

```python
import re, struct, sys

DUMP   = sys.argv[1] if len(sys.argv) > 1 else "library-workstation-firefox.dmp"
MARKER = b"\xba\xb0\xad\xde"                 # 0xDEADB0BA tag in front of each fragment

d = open(DUMP, "rb").read()
assert d[:4] == b"MDMP"
_, _, nstreams, dir_rva = struct.unpack("<IIII", d[:16])

# Find the Memory64List stream (type 9) and map every page: VA -> file offset
for i in range(nstreams):
    stype, size, rva = struct.unpack("<III", d[dir_rva + 12*i : dir_rva + 12*i + 12])
    if stype == 9:
        count, base = struct.unpack("<QQ", d[rva:rva + 16])
        pages, off = {}, base
        for j in range(count):
            va, sz = struct.unpack("<QQ", d[rva + 16 + 16*j : rva + 32 + 16*j])
            pages[va] = (off, sz); off += sz
print("Memory64List pages:", len(pages))

# Rebuild memory in VIRTUAL-ADDRESS order, not file order
mem = b"".join(d[o:o + sz] for va, (o, sz) in sorted(pages.items()))

# Each fragment: [u32 length][DEADB0BA][UTF-16 text]
frags = []
for m in re.finditer(re.escape(MARKER), mem):
    n = struct.unpack("<I", mem[m.start() - 4 : m.start()])[0]
    text = mem[m.end() : m.end() + n].decode("utf-16-le", "ignore").split("\x00")[0]
    frags.append(text)
    print("fragment:", text)

record = "".join(frags)
token = re.search(r"sessionRestoreToken:([A-Z2-7]{16})", record).group(1)
print("\nrecord :", record)
print("TOKEN  :", token)
```

---

## Result

![Terminal output|700](W3-what%20goes%20unwritten_result.png)

```
Memory64List pages: 480
fragment: sessionRestoreToken:BI66PGGA
fragment: 5J4J2TNX|expires:1751659200

record : sessionRestoreToken:BI66PGGA5J4J2TNX|expires:1751659200
TOKEN  : BI66PGGA5J4J2TNX
```

> [!success] Token accepted

---

## 🚩 Flag

> [!check] Solved
> `BI66PGGA5J4J2TNX`

---

## 💡 Lessons

> [!tip]- Click to expand
> - A minidump is structured, not flat. Parse the stream directory and read memory through `Memory64List` (or let Volatility3 / `minidump` do it).
> - File order ≠ memory order. A string that crosses a 4 KB page boundary is broken in file order and only joins up when pages are sorted by virtual address.
> - A string ending exactly at a page end (`0xffe`/`0xfff`) is a strong hint the rest is on the next VA page.
> - When `strings` floods you with repeated decoys, look for **structure**: a length + magic-marker header pins down the real record.
> - Related: [[W2-A Cabin Worth]] · [[W5-Archaeology of Mistakes]] · [[W1-Everything Left Open]]
