---
event: POCTF 2026
category: Forensics
wave: 8
points: 141
status: solved
date: 2026-11-18
tags:
  - ctf/poctf
  - forensics/correlation
  - technique/log-analysis
  - technique/pcap
---

# ⚖️ The Accused

> [!info] Challenge
> **POCTF 2026** · Forensics · **Wave 8** · 141 pts · *Marchetti case finale*
> Three artifacts from the night Elena disappeared: Halberd's outbox, a partial capture of the apparatus controller's log directory, and a plaintext telnet session. Logs carry only operator and subject **codes**. Find Elena's session_id **and** name the operator. **One shot:** a wrong accusation closes the case for good.

*Challenge page*

![Challenge page|700](W8-the%20accused_1.png)

<br>

*Artifact and the one-shot accusation form*

![Accusation form|700](W8-the%20accused_2.png)

<br>

> [!quote] Given
> **File:** `marchetti-2026-14-final.zip` (per team) → `marchetti-2026-14/`
> `halberd_outbox.mbox` · `apparatus-controller-var.tar.gz` (`/var/log/apparatus/` + `/etc/passwd.fragment`) · `halberd_telnet_wipe.pcap` (06/28 23:40–23:42 UTC)

---

## 1 · The session logs

The tarball holds six rotated logs. The README explains why there are no names: rotation turns `session_<id>_<tag>.log` into `session_<id>.log.1`, **dropping the subject tag**.

| session_id | Date (UTC) | Operator | Frame | Subject | Protocol | Interlocks |
|---|---|---|---|---|---|---|
| `UF2NRXNDYXTMVV7S` | 06-14 14:00 | OPR_3 | I | SBJ_08 | STANDARD | ENGAGED |
| `4AH2VXVT4IS5PU5N` | 06-22 09:30 | OPR_5 | I | SBJ_22 | STANDARD | ENGAGED |
| `WK5SR2KEGO4SOIGQ` | 06-25 20:00 | OPR_9 | I | SBJ_17 | STANDARD | ENGAGED (aborted) |
| `237MGL5JSVLZPUH6` | 06-26 11:00 | OPR_12 | I | SBJ_19 | STANDARD | ENGAGED |
| `OOOFWOZBZAZKWKFZ` | 06-28 09:00 | OPR_3 | I | SBJ_11 | STANDARD | ENGAGED |
| **`3GP52KLTBTOMFUMT`** | **06-28 22:14** | **OPR_7** | **IV** | **SBJ_14** | **BYPASSED** | **OVERRIDE (operator)** |

The last one is the only Frame IV session (the apparatus the Circle decommissioned in 1974, see [[W7-Structural Failure]]). It's the only one with selection bypassed and interlocks overridden, and it ran on the night she vanished:

```
22:37:12  subject vitals: degrading (see #frame)
22:42:00  operator note: subject holding
22:58:00  operator note: subject accepting
23:02:41  subject response: transferred
```

---

## 2 · Resolve the operator code

`/etc/passwd.fragment` keeps each operator code in the GECOS field:

```
whitmore:x:1012:1012:Cornelius Whitmore,APP_OPR_3,,:/home/whitmore:/bin/bash
rennick:x:1023:1023:Aldous Rennick,APP_OPR_5,,:/home/rennick:/bin/bash
halberd:x:1047:1047:Marion Halberd,APP_OPR_7,,:/home/halberd:/bin/bash
boruvka:x:1052:1052:Nadia Boruvka,APP_OPR_9,,:/home/boruvka:/bin/bash
ostler:x:1061:1061:Rachel Ostler,APP_OPR_12,,:/home/ostler:/bin/bash
```

`APP_OPR_7` → **Marion Halberd**.

---

## 3 · The telnet wipe

Telnet is plain text, so the capture shows every keystroke. At 23:40, 37 minutes after the session closed:

```
login: halberd
$ cd /var/log/apparatus/sessions/
$ ls -1
session_QR66FUHUV3ZDNNOI.log.1 ... session_3GP52KLTBTOMFUMT.log.1
$ rm session_*_marchetti.log*        → No such file or directory
$ rm *marchetti*                     → No such file or directory
$ cat ../README
$ # rotator stripped the tag. nothing to grep.
$ exit
```

The attacker was hunting for a file tagged **`_marchetti`**. Rotation had already stripped the tag, so the wipe failed. `3GP52KLTBTOMFUMT` is the **only** log ID that appears both in the attacker's `ls` and in the tarball. The other IDs differ, most likely randomised per team.

> [!warning] Common mistake
> Treating the telnet login alone as proof. A stolen password could put anyone at `login: halberd`. The accusation rests on four independent sources agreeing: log, passwd, pcap **and** her own mail.

---

## 4 · The outbox: her own words

| Time (UTC) | From → To | Line |
|---|---|---|
| 06-28 **23:07** | Halberd → Steward | "**The Marchetti issue has been resolved.** … I have logged the session under the Frame IV catalog." |
| 06-28 23:47 | Whitmore → Halberd | "What you did tonight is now yours alone… do not name me in any record of it." |
| 06-29 08:10 | Halberd → Rennick | "I wouldn't read too much into a few days of missed messages." |
| 06-30 23:03 | Halberd → Steward | "There is nothing left in her hand that identifies me… The remaining records have been reduced." |

The 23:07 mail lands four minutes after `3GP52KLTBTOMFUMT` closed.

> [!abstract] Ruling out the others
> - **Whitmore (OPR_3):** only routine Frame I sessions. In mail he refuses and distances himself, an accessory to silence at most, not the operator.
> - **Boruvka (OPR_9):** ran the 06/25 SBJ_17 session, which ended *ABORTED* after the subject withdrew consent. Halberd's reply calls it "unremarkable throughout", another of her lies, but not the Marchetti session.
> - **Rennick (OPR_5), Ostler (OPR_12):** routine baselines only.

---

## 5 · Solve script

```python
import re, struct, sys, tarfile
from pathlib import Path

CASE = Path(sys.argv[1] if len(sys.argv) > 1 else "marchetti-2026-14")

# 1. Tarball: operator codes -> names, and every session log's header
tar = tarfile.open(CASE / "apparatus-controller-var.tar.gz")
read = lambda m: tar.extractfile(m).read().decode()
passwd = next(m for m in tar if m.name.endswith("passwd.fragment"))
operators = dict((c, n) for n, c in re.findall(r"^\w+:x:\d+:\d+:([^,]+),(APP_OPR_\d+)", read(passwd), re.M))

print("sessions:")
logs = {}
for m in sorted((m for m in tar if m.name.endswith(".log.1")), key=lambda m: m.name):
    log = read(m)
    f = {}
    for k, v in re.findall(r"\] ([\w-]+)=(.+)", log):
        f.setdefault(k, v)                     # first value wins (last line repeats session_id)
    logs[f["session_id"]] = f
    odd = f["frame"] != "I" or f["subject-selection-protocol"] != "STANDARD"
    print(f"  {'>>' if odd else '  '} {f['session_id']}  {log[1:17]}  {f['operator']:11} frame={f['frame']:3}"
          f" {f['subject']:6}  protocol={f['subject-selection-protocol']:8}  interlocks={f['safety-interlocks']}")

# 2. Telnet capture: what the attacker typed, and which log IDs existed on the box
pcap = (CASE / "halberd_telnet_wipe.pcap").read_bytes()
off, typed, listed = 24, [], set()
while off < len(pcap):
    caplen = struct.unpack("<I", pcap[off + 8 : off + 12])[0]
    pkt = pcap[off + 16 : off + 16 + caplen]; off += 16 + caplen
    ip = 14; tcp = ip + (pkt[ip] & 15) * 4
    sport, dport = struct.unpack(">HH", pkt[tcp : tcp + 4])
    data = pkt[tcp + (pkt[tcp + 12] >> 4) * 4 :].decode(errors="ignore").strip()
    if dport == 23 and data: typed.append(data)
    listed |= set(re.findall(r"session_([A-Z2-7]{16})\.log", data))
print("\ntelnet input:", typed)

# 3. Mailbox: Halberd's own words right after the session
mbox = (CASE / "halberd_outbox.mbox").read_text()
print("mbox:", re.search(r"The Marchetti issue[^.]*\.", mbox).group(), "/",
      re.search(r"I have logged the session[^.]*\.", mbox.replace("\n", " ")).group())

token = (set(logs) & listed).pop()            # the one log ID seen both on disk and in the wipe session
session = logs[token]
print(f"\nTOKEN   : {token}")
print(f"ACCUSED : {operators[session['operator']]} ({session['operator']})")
```

---

## Result

![Terminal output|700](W8-the%20accused_result.png)

```
sessions:
     237MGL5JSVLZPUH6  2026-06-26 11:00  APP_OPR_12  frame=I   SBJ_19  protocol=STANDARD  interlocks=ENGAGED
  >> 3GP52KLTBTOMFUMT  2026-06-28 22:14  APP_OPR_7   frame=IV  SBJ_14  protocol=BYPASSED  interlocks=OVERRIDE (operator)
     4AH2VXVT4IS5PU5N  2026-06-22 09:30  APP_OPR_5   frame=I   SBJ_22  protocol=STANDARD  interlocks=ENGAGED
     OOOFWOZBZAZKWKFZ  2026-06-28 09:00  APP_OPR_3   frame=I   SBJ_11  protocol=STANDARD  interlocks=ENGAGED
     UF2NRXNDYXTMVV7S  2026-06-14 14:00  APP_OPR_3   frame=I   SBJ_08  protocol=STANDARD  interlocks=ENGAGED
     WK5SR2KEGO4SOIGQ  2026-06-25 20:00  APP_OPR_9   frame=I   SBJ_17  protocol=STANDARD  interlocks=ENGAGED

telnet input: ['halberd', '***********', 'cd /var/log/apparatus/sessions/', 'ls -1',
               'rm session_*_marchetti.log*', 'rm *marchetti*', 'cat ../README', 'ls -1',
               '# rotator stripped the tag. nothing to grep.', 'exit']
mbox: The Marchetti issue has been resolved. / I have logged the session under the Frame IV catalog with the standard designation.

TOKEN   : 3GP52KLTBTOMFUMT
ACCUSED : Marion Halberd (APP_OPR_7)
```

*Accusation accepted: case solved, Good Gumshoe awarded*

![Case solved|700](W8-the%20accused_3.png)

<br>

> [!success] Case solved

---

## 🚩 Flag

> [!check] Solved
> **Token:** `3GP52KLTBTOMFUMT`
> **Accused:** Prof. Marion Halberd

---

## 💡 Lessons

> [!tip]- Click to expand
> - With a one-shot answer, demand **independent agreement**: here the log, passwd mapping, telnet capture and mailbox all point the same way.
> - Anonymised logs are only as anonymous as their weakest join. A GECOS field turned `APP_OPR_7` back into a name.
> - Failed anti-forensics is evidence too: the `rm *marchetti*` attempts reveal what the attacker knew and was trying to hide.
> - Telnet sends everything in clear text, including commands, so a single capture records the whole cover-up.
> - Look for the outlier: one session out of six with Frame IV, bypassed selection and overridden interlocks.
> - Related: [[W7-Structural Failure]] · [[W6-The Apparatus Ectograph]] · [[W4-A Quiet Home]] · [[W2-A Cabin Worth]]
