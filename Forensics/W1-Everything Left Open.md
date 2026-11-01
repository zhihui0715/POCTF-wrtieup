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
  - forensics/firefox
---

# Everything Left Open

> [!info] Challenge
> **POCTF 2026** · Forensics · Wave 1 · 67 pts
> A hotel security officer bagged a laptop a guest walked away from: still unlocked, browser open, data entered mid-form. An outside IT firm zipped it up. There's a flag in that session, but pay attention to the details.

*Challenge page*

![Challenge page|700](W1-everything%20left%20open_1.png)

<br>

> [!quote] Given
> `left-open-profile.zip` (generated per team)
> SHA-256 `900541b4877300a4f5dc2ebabc9eaf201f40141d9dc49cf915f3083ea1760c22`
>
> ```
> k-vance-profile/places.sqlite
> k-vance-profile/logins.json
> k-vance-profile/formhistory.sqlite
> k-vance-profile/sessionstore-backups/recovery.jsonlz4
> k-vance-profile/prefs.js
> README.txt
> ```

---

## 1 · Verify and triage

Check the hash first, then list the archive:

```bash
sha256sum left-open-profile.zip   # matches the hash on the challenge page
unzip -l left-open-profile.zip
```

It's a stripped-down Firefox profile. The challenge says "data entered mid-form", and Firefox saves unsubmitted form fields in the **session store** (`sessionstore-backups/recovery.jsonlz4`). That's the first file to open.

`prefs.js` backs this up: `browser.startup.page = 3` and `resume_from_crash = true` mean Firefox was set to restore the last session.

---

## 2 · Decompress the session store

`.jsonlz4` is Mozilla's LZ4 format: an 8-byte magic header `mozLz40\0`, then a raw LZ4 block. Strip the header and decompress:

```python
import json, lz4.block   # pip install lz4

raw = open("sessionstore-backups/recovery.jsonlz4", "rb").read()
assert raw[:8] == b"mozLz40\0"
session = json.loads(lz4.block.decompress(raw[8:]))
print(json.dumps(session, indent=1))
```

The only open tab is the SPR provenance page, and its `formdata` holds what was typed but never submitted:

```json
"url": "https://catalog.spr.org.uk/apparatus/provenance/lssf",
"formdata": {
  "id": {
    "workstation": "hollis-office-desktop-elena",
    "analyst-name": "K. Vance",
    "artifact-flag": "POCTF{109.1511.ZLU3IKOWA2IIMJNJ.TV57G73TNNI2K6HQFTQNHKNDL4}",
    "case-notes": "Subject: E. Marchetti disappearance. Chain of custody initiated 2026-06-29. See docket MARCHETTI/2026-14."
  }
}
```

The `artifact-flag` field is the flag.

---

## 3 · The rest of the profile

The hint says to watch the details, so I went through every file. Python's built-in `sqlite3` reads the databases without installing anything.

> [!example]- places.sqlite (history and bookmarks)
> | id | URL | rev_host |
> |:-:|---|---|
> | 1 | `catalog.spr.org.uk/` | `ku.gro.rps.golatac.` |
> | 2 | `catalog.spr.org.uk/lssf/session-records` | `ku.gro.rps.golatac.` |
> | 3 | `hollis.edu/special-collections/lssf-papers` | `ude.silloh.` |
> | 4 | Google Scholar: `marcus yee dissertation liminal` | `moc.elgoog.ralohcs.` |
> | 5 | Wikipedia: Society for Psychical Research | `gro.aidepikiw.ne.` |
> | 6 | Wikipedia: LZ4 | `gro.aidepikiw.ne.` |
> | 7 | Mozilla Support: Profile Manager | `gro.allizom.troppus.` |
> | **99** | `catalog.spr.org.uk/apparatus/provenance/lssf` | **`moc.ftcwolfrevoretniop.nimda.`** |
>
> Bookmark: **"flag draft (do not lose)"**, pointing at place id 3 (Hollis LSSF papers).

> [!example]- formhistory.sqlite (past form entries)
> - `search`: `eighth session lssf redacted`
> - `search`: `halberd office hours wednesday`
> - `email`: `e.marchetti@hollis.edu`

> [!example]- logins.json (saved passwords)
> The "encrypted" fields are plain Base64, so no `key4.db` is needed:
> - `hollis.edu`: `e.marchetti@hollis.edu` / `MnDayW3dnesd@y7`
> - `pastebin.com`: `anon-analyst` / `hunter2`

---

## 4 · Details that don't add up

> [!warning] Inconsistencies worth keeping for later waves
> - **Two different stories.** The challenge text says a hotel guest's laptop. `README.txt` says Elena's office workstation at Hollis University. The profile folder is named `k-vance-profile` (the analyst), but the form says workstation `hollis-office-desktop-elena`.
> - **The flag tab has a forged host.** Place 99 shows a `catalog.spr.org.uk` URL, but its `rev_host` reverses to `admin.pointeroverflowctf.com`. Every other entry's `rev_host` matches its URL. It also has an out-of-sequence id (99) and frecency 2000 against 100 for the rest.
> - **Activity after seizure.** The case notes say chain of custody started 2026-06-29. The last tab access, the last history visit and the last `hollis.edu` login use are all **2026-07-01 03:10 UTC**. Someone used this profile after it was supposedly bagged.
> - **Who filled the form?** `analyst-name` is K. Vance, the investigator, not Elena. The README asks "what she was about to submit", but the form data names the analyst.
> - Elena's password `MnDayW3dnesd@y7` ("Monday Wednesday") lines up with the `halberd office hours wednesday` search. The pastebin login was created 2026-06-30, the day after custody began.
>
> The intro hints that this is "just the first step", so these are probably leads for the next Forensics waves.

---

## 🚩 Flag

> [!check] Solved
> `POCTF{109.1511.ZLU3IKOWA2IIMJNJ.TV57G73TNNI2K6HQFTQNHKNDL4}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - Firefox keeps unsubmitted form input in the session store (`recovery.jsonlz4`, `sessionstore.jsonlz4`) so it can restore tabs after a crash. For an "unlocked laptop, form half-filled" scenario, that's where to look first.
> - `jsonlz4` is plain LZ4 with an 8-byte `mozLz40\0` header. Strip the header and use `lz4.block.decompress`.
> - `moz_places.rev_host` is the reversed hostname. Comparing it with the URL is a quick tamper check: a mismatch means someone edited the row by hand.
> - Firefox timestamps: `moz_places` and `formhistory` use microseconds since epoch; `logins.json` and the session store use milliseconds. Convert them before building a timeline.
> - Real `logins.json` values are encrypted with a key from `key4.db`. Always try Base64 first, since CTF authors often skip the real crypto.
