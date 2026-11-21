---
event: POCTF 2026
category: Steganography
wave: 2
points: 128
status: solved
date: 2026-11-21
tags:
  - ctf/poctf
  - steg/git
  - technique/git-metadata
  - technique/timestamp-deltas
---

# 🗃️ Commit to Memory

> [!info] Challenge
> **POCTF 2026** · Steganography · Wave 2 · 128 pts
> A git bundle of a dull side project: 60 commits, two files, boring messages. `grep` and `strings` find nothing. The flag is in the gaps between commit timestamps.

*Challenge page*

![Challenge page|700](W2-commit%20to%20memory_1.png)

![Artifact|700](W2-commit%20to%20memory_2.png)

<br>

> [!quote] Given
> `commits-team-1511.bundle` (per-team) + `README.txt` ("The repository's file contents are uninteresting. The payload is elsewhere.")

---

## 1 · Clone the bundle

```bash
git clone commits-team-1511.bundle repo
cd repo
```

```
warning: remote HEAD refers to nonexistent ref, unable to checkout
```

The bundle's only ref is `refs/heads/main`, but HEAD points at `master`, so nothing gets checked out. Work from `origin/main` instead:

```bash
git log origin/main --oneline | wc -l    # 60
```

---

## 2 · Rule out the obvious places

| Where | What's there |
|---|---|
| File contents | README stub + CHANGELOG, one line per commit. Nothing. |
| Commit messages | "fix typo", "bump patch", "reformat with black"... and the list repeats near the end |
| Author / committer | Always `dev <dev@localhost>` |
| Unreachable objects | None. 181 objects in the pack, all reachable |

The hint says *"Not everything git remembers is in your working tree."* Git also stores **when** each commit happened.

---

## 3 · The timestamps

```bash
git log origin/main --reverse --format='%at %h %s'
```

```
1717232400 479336f initial commit
1717232480 6675b71 add README
1717232559 80be50e fix typo in README
1717232626 e3bda4e add license
1717232710 27d4d74 update .gitignore
1717232780 2fe92cb add basic structure
1717232903 b6f3340 wire up config loader
```

The first commit is at a round number (`1717232400` = 2024-06-01 09:00 UTC). After that the gaps are uneven:

| Gap | Seconds | ASCII |
|---|:-:|:-:|
| initial → add README | 80 | `P` |
| add README → fix typo | 79 | `O` |
| fix typo → add license | 67 | `C` |
| add license → .gitignore | 84 | `T` |
| .gitignore → basic structure | 70 | `F` |
| basic structure → config loader | 123 | `{` |

Each gap in seconds is one ASCII character. 60 commits give 59 gaps, and 59 characters is exactly the flag length.

> [!tip] Why `strings` can't see it
> The flag never exists as bytes anywhere. Each timestamp alone is a normal-looking Unix time. Only the **difference** between neighbours carries data.

---

## 4 · Solver

```bash
git log origin/main --reverse --format=%at | python3 -c "
import sys; t=[int(x) for x in sys.stdin]
print(''.join(chr(b-a) for a,b in zip(t,t[1:])))"
```

```
POCTF{100.1511.TYM3F7UHIT5JRZDM.7HHJUETEX4LWTZO3HA76RYOYJ4}
```

> [!note] Use `--reverse`
> `git log` lists newest first. Without `--reverse` every gap comes out negative and `chr()` throws.

---

## 🚩 Flag

> [!check] Solved
> `POCTF{100.1511.TYM3F7UHIT5JRZDM.7HHJUETEX4LWTZO3HA76RYOYJ4}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - A git commit stores more than files: author, committer, two timestamps, timezone and parents. Any of them can carry data.
> - When every message and file looks deliberately boring, look at the numbers around them.
> - Deltas hide data well: each value looks normal alone, only the differences mean something.
> - `git log --format` is the quickest way to dump metadata. `%at` = author time, `%ct` = committer time.
> - If a bundle clone says "remote HEAD refers to nonexistent ref", use `origin/<branch>` directly.
> - Related: [[W5-The Hidden Path]] (also data in measurements, not text)
