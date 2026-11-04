---
event: POCTF 2026
category: Forensics
wave: 6
points: 141
status: solved
date: 2026-11-04
tags:
  - ctf/poctf
  - forensics/messaging
  - technique/sqlite
---

# ✍️ The Apparatus, Ectograph

> [!info] Challenge
> **POCTF 2026** · Forensics · **Wave 6** · 141 pts · *Apparatus series 6/8*
> Elena's Threshold messenger data directory. After she went silent, three messages were sent from her account by a device that isn't one of her registered devices. The token is that device's 16-char base32 id.

*Challenge page*

![Challenge page|700](W6-the%20apparatus%20ectograph_1.png)

<br>

*Case artifact and submit box*

![Case artifact|700](W6-the%20apparatus%20ectograph_2.png)

<br>

> [!quote] Given
> **File:** `marchetti-2026-14-threshold.zip` (per team) → `elena-threshold-data/`
> `threshold.db` · `config.json` · `attachments/` (5 files) · `unaccounted_transmission.txt`

---

## 1 · Map the database

`threshold.db` has `users` (14), `devices` (21), `sessions` (40), `threads` (10) and `messages` (58). Every device id is a 16-char base32 string, so 20 of the 21 are decoys.

`messages.sender_device_id` records **which device** sent each message, separately from `sender_id` (the account). That gap is the whole challenge: a message can say it's from Elena's account but come from someone else's hardware.

> [!warning] Red herrings
> The ten threads are written so each suspect looks motivated. `unaccounted_transmission.txt` and the voice-memo transcript ("The hand is not the medium's… The pen has never left the drawer") are flavour, not the token.

---

## 2 · Elena's devices

| Device id | Name | Fingerprint | Messages |
|---|---|---|--:|
| `6XQDEDUHPWFMNMVE` | Elena's MacBook **Pro** | Mac-M2 macOS 14.4 build-6E24C08 | 20 |
| `GZSNOSIHIU62F773` | Elena's iPhone 15 Pro | iPhone15,3 iOS 17.4 | 0 |
| `DWA2CYMFMTOEFMWK` | Elena's iPad | iPad13,2 iPadOS 17.3 | 0 |
| **`F2OSJY4PGTKDCMFI`** | **Elena's MacBook** | **MacBookAir-M2 macOS 14.5** | **3** |

The fourth device's name almost matches her MacBook Pro, but the hardware (MacBook **Air**) and OS version differ. It was registered **21 minutes after her last genuine message**.

---

## 3 · The messages after she went silent

Her last genuine message, from the MacBook Pro, forwards the ectograph transcript: *"Voice memo my phone recorded on its own tonight."* After that, three messages are sent as Elena, all from `F2OSJY4PGTKDCMFI`:

| +h | To | Message |
|--:|---|---|
| +1h | Delacroix | "You're right. Deleting. Please stop contacting me. I'm dropping the research." |
| +2h | Rennick | "I'm withdrawing from the program effective immediately. I'll be unreachable…" |
| +5h | Ren (sister) | "I'm going up to Marion's for the weekend. Research overnight, phone off. Don't worry." |

Each one silences a person who would go looking for her. The last points everyone at **Marion** Halberd.

> [!abstract] Sessions confirm it
> Elena's real devices log in from `192.0.2.x`. The impostor's two sessions come from **`203.0.113.121`** and **`203.0.113.250`**, a different network. It was still active three days later.

---

## 4 · Solve script

```python
import sqlite3, sys
from datetime import datetime, timezone

DB   = sys.argv[1] if len(sys.argv) > 1 else "threshold.db"
USER = "u_elena"
ts   = lambda t: datetime.fromtimestamp(t, timezone.utc).strftime("%m-%d %H:%M")

db = sqlite3.connect(DB)

print("Elena's devices:")
for did, name, fp, reg in db.execute(
        "SELECT id, device_name, device_fingerprint, registered_at FROM devices WHERE user_id=?", (USER,)):
    n = db.execute("SELECT count(*) FROM messages WHERE sender_device_id=?", (did,)).fetchone()[0]
    print(f"  {did}  {name:24} {fp:34} reg {ts(reg)}  msgs={n}")

# Her last message from her normal device = the moment she went silent
silent = db.execute("SELECT max(sent_at) FROM messages WHERE sender_id=? AND sender_device_id="
                    "(SELECT sender_device_id FROM messages WHERE sender_id=? "
                    " GROUP BY 1 ORDER BY count(*) DESC LIMIT 1)", (USER, USER)).fetchone()[0]
print(f"\nlast genuine message: {ts(silent)}")

print("\nsent as Elena after that:")
rows = db.execute("SELECT sent_at, sender_device_id, content FROM messages "
                  "WHERE sender_id=? AND sent_at>? ORDER BY sent_at", (USER, silent)).fetchall()
for t, did, body in rows:
    print(f"  {ts(t)}  {did}  {body[:60]}...")

ghost = {did for _, did, _ in rows}
assert len(ghost) == 1
ghost = ghost.pop()
for sid, ip, start in db.execute("SELECT id, ip_address, started_at FROM sessions WHERE device_id=?", (ghost,)):
    print(f"  session {sid} from {ip} at {ts(start)}")

print("\nTOKEN:", ghost)
```

---

## Result

![Terminal output|700](W6-the%20apparatus%20ectograph_result.png)

```
Elena's devices:
  6XQDEDUHPWFMNMVE  Elena's MacBook Pro      Mac-M2 macOS 14.4 build-6E24C08    reg 02-03 22:40  msgs=20
  GZSNOSIHIU62F773  Elena's iPhone 15 Pro    iPhone15,3 iOS 17.4                reg 02-03 22:50  msgs=0
  DWA2CYMFMTOEFMWK  Elena's iPad             iPad13,2 iPadOS 17.3               reg 07-03 09:46  msgs=0
  F2OSJY4PGTKDCMFI  Elena's MacBook          MacBookAir-M2 macOS 14.5           reg 07-02 18:21  msgs=3

last genuine message: 07-02 18:00

sent as Elena after that:
  07-02 19:20  F2OSJY4PGTKDCMFI  You're right. Deleting. Please stop contacting me. I'm dropp...
  07-02 20:20  F2OSJY4PGTKDCMFI  Aldous, I've thought about it. I'm withdrawing from the prog...
  07-02 23:20  F2OSJY4PGTKDCMFI  Ren I'm going up to Marion's for the weekend. Research overn...
  session SEBSITQZST42M6AB from 203.0.113.121 at 07-02 18:21
  session G2NED2664Y2FQBZF from 203.0.113.250 at 07-05 18:21

TOKEN: F2OSJY4PGTKDCMFI
```

The database uses 2024 epochs while the story is set in 2026. Only the relative order matters: device registered → three messages at +1h, +2h, +5h.

> [!success] Token accepted

---

## 🚩 Flag

> [!check] Solved
> `F2OSJY4PGTKDCMFI` (or `POCTF{F2OSJY4PGTKDCMFI}`)

---

## 💡 Lessons

> [!tip]- Click to expand
> - In messaging forensics, the account is not the person. Check **which device** sent each message, not only which user.
> - A look-alike device name ("MacBook" vs "MacBook Pro") is a classic impostor tell. Compare fingerprints, OS versions and registration times.
> - Anchor on the last message from the user's habitual device, then look at everything sent "as them" afterwards.
> - Session IPs from a different network back up a device-level finding.
> - Messages that tell each worried contact to stop looking are themselves evidence of a cover-up.
> - Related: [[W4-A Quiet Home]] · [[W2-A Cabin Worth]] · [[W2-The Apparatus Rapport]]
