---
event: POCTF 2026
category: Forensics
wave: 1
points: 67
status: solved
date: 2026-11-01
tags:
  - ctf/poctf
  - forensics/browser
  - technique/firefox-sessionstore
---

# 🕵️ Everything Left Open

> [!info] Challenge
> **POCTF 2026** · Forensics · **Wave 1** · 67 pts
> A laptop left unlocked with the browser open and a form half filled in. You get the zipped Firefox profile. The flag is somewhere in that session.

*Challenge page*

![Challenge page|700](W1-everything%20left%20open_1.png)

<br>

> [!quote] Given
> **File:** `left-open-profile.zip` (generated per team)
> **SHA-256:** `900541b4877300a4f5dc2ebabc9eaf201f40141d9dc49cf915f3083ea1760c22`

---

## 1 · Check the hash and unzip

The download matched the SHA-256 on the page. Inside is a `README.txt` and one Firefox profile:

```
k-vance-profile/
├── formhistory.sqlite
├── logins.json
├── places.sqlite
├── prefs.js
└── sessionstore-backups/
    └── recovery.jsonlz4
```

`README.txt` says the profile came from Elena Marchetti's office workstation, found unlocked mid-review, and asks: *"Find what she was about to submit."*

---

## 2 · Pick the right file

"Data entered mid-form" points at Firefox **session restore**. `prefs.js` confirms it is on:

```js
user_pref("browser.startup.page", 3);                    // restore previous session
user_pref("browser.sessionstore.resume_from_crash", true);
```

Firefox saves open tabs, scroll position and **typed form values** to `sessionstore-backups/recovery.jsonlz4`, so that file holds what she was typing.

> [!abstract] Mozilla `.jsonlz4` format
> ```
> 8 bytes   magic  "mozLz40\0"
> 4 bytes   decompressed size (little-endian)
> rest      one raw LZ4 block (no LZ4 frame header)
> ```
> Normal `lz4` CLI tools expect a frame header, so they reject this file. Skip the first 12 bytes and decode the block.

---

## 3 · Decode the session

The laptop's Python had no `lz4` package, so I wrote a small LZ4 block decoder instead of installing one. The decoded JSON has one tab with a `formdata` field:

```json
"url": "https://catalog.spr.org.uk/apparatus/provenance/lssf",
"formdata": {
  "id": {
    "workstation":   "hollis-office-desktop-elena",
    "analyst-name":  "K. Vance",
    "artifact-flag": "POCTF{109.1511.ZLU3IKOWA2IIMJNJ.TV57G73TNNI2K6HQFTQNHKNDL4}",
    "case-notes":    "Subject: E. Marchetti disappearance. ..."
  }
}
```

The `1511` in the flag is our team number, which matches the zip name `left-open-profile-team-1511.zip`.

---

## 4 · Check the details

The brief says to *"pay attention to the details"*, so I checked every other file and scanned all raw bytes for a second `POCTF{`. There was only one flag. The rest is story material, worth noting for later waves:

| Source | Finding |
|---|---|
| `logins.json` | "encrypted" fields are only Base64: `e.marchetti@hollis.edu` / `MnDayW3dnesd@y7`, `anon-analyst` / `hunter2` (pastebin.com) |
| `formhistory.sqlite` | searches: `eighth session lssf redacted`, `halberd office hours wednesday` |
| `places.sqlite` | bookmark **"flag draft (do not lose)"** → `hollis.edu/special-collections/lssf-papers` |
| `places.sqlite` | provenance page row has `rev_host` = `admin.pointeroverflowctf.com` reversed, which does not match its URL |
| history | Google Scholar search for *marcus yee dissertation liminal* |

> [!warning] Common mistake
> Don't trust the field names. Firefox only encrypts `logins.json` with `key4.db`, and that file isn't in this profile. Here the values are plain Base64.

---

## 5 · Solve script

```python
import json, re, sqlite3, sys
from pathlib import Path

PROFILE = Path(sys.argv[1] if len(sys.argv) > 1 else "k-vance-profile")

def lz4_block(src):
    """Minimal LZ4 block decoder (Mozilla .jsonlz4 has no frame header)."""
    out, i = bytearray(), 0
    while i < len(src):
        tok = src[i]; i += 1
        lit = tok >> 4
        if lit == 15:
            while True:
                b = src[i]; i += 1; lit += b
                if b != 255: break
        out += src[i:i + lit]; i += lit
        if i >= len(src): break                    # last sequence is literals only
        off = src[i] | src[i + 1] << 8; i += 2
        ml = tok & 15
        if ml == 15:
            while True:
                b = src[i]; i += 1; ml += b
                if b != 255: break
        for _ in range(ml + 4): out.append(out[-off])
    return bytes(out)

raw = (PROFILE / "sessionstore-backups" / "recovery.jsonlz4").read_bytes()
assert raw[:8] == b"mozLz40\0"
session = json.loads(lz4_block(raw[12:]))         # skip magic + 4-byte size

for win in session["windows"]:
    for tab in win["tabs"]:
        for e in tab["entries"]:
            print("[tab]", e["url"])
            for field, value in e.get("formdata", {}).get("id", {}).items():
                print(f"   {field:13} = {value}")

db = sqlite3.connect(PROFILE / "places.sqlite")
for title, url in db.execute(
        "SELECT b.title, p.url FROM moz_bookmarks b JOIN moz_places p ON p.id = b.fk"):
    print("[bookmark]", title, "->", url)

flag = re.search(r"POCTF\{[^}]+\}", json.dumps(session)).group()
print("\nFLAG:", flag)
```

---

## Result

![Terminal output|700](W1-everything%20left%20open_result.png)

```
[tab] https://catalog.spr.org.uk/apparatus/provenance/lssf
   workstation   = hollis-office-desktop-elena
   analyst-name  = K. Vance
   artifact-flag = POCTF{109.1511.ZLU3IKOWA2IIMJNJ.TV57G73TNNI2K6HQFTQNHKNDL4}
   case-notes    = Subject: E. Marchetti disappearance. Chain of custody initiated 2026-06-29. See docket MARCHETTI/2026-14.
[bookmark] flag draft (do not lose) -> https://hollis.edu/special-collections/lssf-papers

FLAG: POCTF{109.1511.ZLU3IKOWA2IIMJNJ.TV57G73TNNI2K6HQFTQNHKNDL4}
```

> [!success] Flag accepted

---

## 🚩 Flag

> [!check] Solved
> `POCTF{109.1511.ZLU3IKOWA2IIMJNJ.TV57G73TNNI2K6HQFTQNHKNDL4}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - Firefox session restore (`recovery.jsonlz4`, `previous.jsonlz4`, `sessionstore.jsonlz4`) keeps typed form values. A browser left open leaks whatever was in the form.
> - `.jsonlz4` is a raw LZ4 block behind a 12-byte header. Strip the header before decoding.
> - Know the profile map: `places.sqlite` = history + bookmarks, `formhistory.sqlite` = autocomplete, `logins.json` + `key4.db` = saved passwords.
> - A field called "encrypted" may only be Base64. Decode it before assuming you need a key.
> - Log side findings (creds, odd hosts, bookmarks). The brief hints this is "just the first step".
> - Related: [[W1-Letters Never Sent]] · [[W1-Read Me My Fortune]]
