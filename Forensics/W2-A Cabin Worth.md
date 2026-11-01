---
event: POCTF 2026
category: Forensics
wave: 2
points: 119
status: solved
date: 2026-11-01
tags:
  - ctf/poctf
  - forensics/sqlite
  - technique/sqlite-wal
  - crypto/aes-gcm
---

# 🗄️ A Cabin Worth

> [!info] Challenge
> **POCTF 2026** · Forensics · **Wave 2** · 119 pts
> Elena's Joplin data directory, imaged while Joplin was still running. One note was deleted the night she disappeared, and the app had not checkpointed yet. Recover the deleted entry.

*Challenge page*

![Challenge page|700](W2-a%20cabin%20worth_1.png)

<br>

*Case artifact*

![Case artifact|700](W2-a%20cabin%20worth_2.png)

<br>

> [!quote] Given
> **File:** `marchetti-2026-14-joplin.zip` (per team)
> `database.sqlite` (4 KB) · `database.sqlite-wal` (156 KB) · `database.sqlite-shm` · Joplin 2.14.20 (Linux)

---

## 1 · Spot where the data lives

The main database is only **4096 bytes**, one page. The WAL is **156 KB**. All the real content is still in the write-ahead log.

> [!abstract] How SQLite WAL works
> In WAL mode, SQLite doesn't overwrite pages in `database.sqlite`. It appends each changed page as a new **frame** in `-wal`. A **checkpoint** later copies the frames back into the main file and resets the WAL.
> Joplin was killed before a checkpoint, so every old page version is still in the WAL, including pages from before the delete.

WAL layout: a 32-byte header (magic `0x377f0682`, page size 4096, salts), then frames of `24-byte header + 4096-byte page`. The frame header's second field is the **commit marker**. It is non-zero on the last frame of a transaction.

```
38 frames, commit frames: 2, 5, 8, 11, 14, 17, 21, 33, 37
```

---

## 2 · Rebuild the database at each commit

Opening the database normally replays the whole WAL and shows the final state, with the note already gone. To go back in time, copy the database and **cut the WAL off right after a commit frame**. SQLite only replays frames up to the last complete commit it finds.

| Snapshot | Notes table |
|---|---|
| frame 33 | 5 notes, including **"Delacroix — 06/28 confirmation"** |
| frame 37 | 4 notes; the Delacroix id now sits in `deleted_items` |

The last transaction (frames 34–37) is the delete.

> [!warning] Common mistake
> Running `sqlite3 database.sqlite` on the original files replays the full WAL and may checkpoint it. That destroys the evidence. Always work on copies.

---

## 3 · The note is encrypted

At frame 33 the Delacroix note has an empty `body`, `encryption_applied = 1` and a long Base64 `encryption_cipher_text`. The `settings` table says exactly how it was encrypted:

```
note.encryption.algorithm       AES-256-GCM
note.encryption.kdf             PBKDF2-HMAC-SHA256
note.encryption.kdf_iterations  200000
note.encryption.blob_layout     salt(16) || nonce(12) || ciphertext || tag(16), base64
note.password_hint              my good widdle boy!
```

> [!abstract] Not real Joplin E2EE
> Real Joplin end-to-end encryption uses master keys in a separate table. This scheme is the challenge's own design, and the settings table is the instruction sheet.

---

## 4 · Guess the password

The hint is "my good widdle boy!", a pet. The `shopping` note says:

```
Horatio: kibble (big bag, the salmon one he actually eats) +
         new chew toy, the ribbed one from last time
```

The password is **`horatio`** (lowercase). GCM's auth tag tells you instantly whether a guess is right.

---

## 5 · Solve script

```python
import base64, hashlib, os, shutil, sqlite3, struct, sys, tempfile
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

PROFILE  = sys.argv[1] if len(sys.argv) > 1 else "elena-joplin-profile"
PASSWORD = "horatio"                     # hint: "my good widdle boy!" -> the dog in her shopping note
PAGE     = 4096                          # page size from the WAL header

wal = open(os.path.join(PROFILE, "database.sqlite-wal"), "rb").read()
frames = (len(wal) - 32) // (24 + PAGE)
commits = [i for i in range(frames)
           if struct.unpack(">I", wal[32 + i*(24+PAGE) + 4 : 32 + i*(24+PAGE) + 8])[0]]
print("WAL frames:", frames, "| commit frames:", commits)

def snapshot(last_frame):
    """Copy the db plus the WAL cut off after `last_frame`, so SQLite replays only up to there."""
    d = tempfile.mkdtemp()
    shutil.copy(os.path.join(PROFILE, "database.sqlite"), d)
    open(os.path.join(d, "database.sqlite-wal"), "wb").write(wal[:32 + (last_frame+1)*(24+PAGE)])
    return sqlite3.connect(os.path.join(d, "database.sqlite"))

def notes(db):
    try: return {r[0]: r for r in db.execute("SELECT id, title, encryption_cipher_text FROM notes")}
    except sqlite3.OperationalError: return {}

prev = {}
for k in commits:
    cur = notes(snapshot(k))
    for nid in prev.keys() - cur.keys():
        _, title, blob = prev[nid]
        print(f"\n[deleted at frame {k}] {title}")
        raw = base64.b64decode(blob)
        salt, nonce, ct = raw[:16], raw[16:28], raw[28:]
        key = hashlib.pbkdf2_hmac("sha256", PASSWORD.encode(), salt, 200_000)
        print(AESGCM(key).decrypt(nonce, ct, None).decode())
    prev = cur
```

---

## Result

![Terminal output|700](W2-a%20cabin%20worth_result.png)

```
WAL frames: 38 | commit frames: [2, 5, 8, 11, 14, 17, 21, 33, 37]

[deleted at frame 37] Delacroix — 06/28 confirmation
From Delacroix (Signal, 06/28 22:14):
  "Your suspicion about the record is correct. There were eight,
   not seven. The eighth was scrubbed by the Committee ..."

My reply (Signal, 06/28 22:47):
  "I have what I need. Copying my working notes here in case my
   phone dies — the working flag on my transcription is
   POCTF{110.1511.SHUYNGI2KL6QWGWK.5GFVT3ID3G22YGBVCV6UWWCX4B}. ..."
```

> [!success] Flag accepted

---

## 🚩 Flag

> [!check] Solved
> `POCTF{110.1511.SHUYNGI2KL6QWGWK.5GFVT3ID3G22YGBVCV6UWWCX4B}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - A tiny `.sqlite` next to a big `-wal` means the data hasn't been checkpointed. Old page versions, including deleted rows, are still in the WAL.
> - Cut the WAL at each commit frame to get a snapshot per transaction, then diff the snapshots to see exactly what changed and when.
> - Never open the original evidence with SQLite. It can replay and checkpoint the WAL. Work on copies.
> - Weak password + good crypto = weak crypto. AES-256-GCM with 200k PBKDF2 rounds fell to a pet name found in another note.
> - Story leads for later waves: an "eighth session" scrubbed by "the Committee", a redacted medium on the LSSF Circle 1892 roster, the 1893 Bath session, and "her" qualifier phrasing in the 1974 monograph (Halberd).
> - Related: [[W1-Everything Left Open]] · [[W3-The Consulting Room]]
