---
event: POCTF 2026
category: Open Source Intelligence
wave: 4
points: 137
status: solved
date: 2026-11-13
tags:
  - ctf/poctf
  - osint/person
  - technique/file-metadata
---

# 🕯️ The Apparatus, Apport

> [!info] Challenge
> **POCTF 2026** · Open Source Intelligence · Wave 4 · 137 pts
> A parcel holds five files describing one unnamed historical figure. Four belong together, one is a decoy. Answer as `LASTNAME_YEAR`.

*Challenge page*

![Challenge page|700](W4-the%20apparatus%20apport_1.png)

<br>

> [!quote] Given
> `apport-recovered.zip` (the zip is kept locally and excluded from git)
> ```
> recovered.jpg   transcript.pdf   correspondence.eml   coordinates.gpx   unaccounted_transmission.txt
> ```
> "The year you choose must appear somewhere in the files."

---

## 1 · Read every file, including metadata

| File | Content | Points to |
|---|---|---|
| `correspondence.eml` | The Golden Dawn's "chief scribe and organiser", born in **Hackney in 1854**, took a **Highland Scots clan name** in Paris, translated ***Kabbalah Denudata***, the ***Key of Solomon*** and ***Abramelin*** | Mathers |
| `coordinates.gpx` | Waypoints: Hackney 1854, **Isis-Urania founding 1888**, Ahathoor Temple (Paris) 1894, death in Paris 1918 | Mathers' life |
| `transcript.pdf` | A lecture at the Isis-Urania Temple, "attribution withheld" | Golden Dawn |
| `recovered.jpg` | A ritual altar with four elemental weapons and a lamen in the East. **EXIF GPS = the Ahathoor waypoint** | Golden Dawn, Paris |
| `unaccounted_transmission.txt` | A "SEANCE.EXE" message with no sender and no link to anything else | **Decoy** |

*The "portrait" (`recovered.jpg`)*

![recovered.jpg|500](W4-the%20apparatus%20apport_2.png)

<br>

> [!success] Hidden giveaway
> The email header has `Message-ID: <recovered-fragment-mathers@archive>`. The body never names him, but the header does.

---

## 2 · Identify the figure

Every clue fits **Samuel Liddell MacGregor Mathers**:

- Born 8 January 1854 in Hackney, London
- Co-founded the Hermetic Order of the Golden Dawn and its first temple, Isis-Urania, in London (1888)
- Moved to Paris and added "MacGregor" to his name (the Highland clan name)
- Opened the Ahathoor Temple in Paris (1894)
- Translated *Kabbalah Denudata*, *The Key of Solomon* and *The Book of Abramelin*
- Died in Paris in 1918

---

## 3 · Pick the year

Years that appear in the files: 1854, 1887, 1888, 1894, 1918. The example `BLAVATSKY_1875` uses a **founding** year (the Theosophical Society), so I went with the founding of the first Golden Dawn temple.

> [!warning] Common mistake
> 1887 appears in the email date and the EXIF date, but those are dates on the documents, not events in his life. Pick a year that's actually part of his biography.

---

## Result

![File analysis summary|700](W4-the%20apparatus%20apport_result.png)

<br>

Answer submitted: **`MATHERS_1888`** ✅

---

## 🚩 Flag

> [!check] Solved
> `MATHERS_1888`
> This challenge records the solve as soon as the answer is accepted. No `POCTF{...}` string is shown.

---

## 💡 Lessons

> [!tip]- Click to expand
> - Read metadata as well as content: email headers (`Message-ID`), EXIF GPS and dates, GPX waypoint names and timestamps.
> - Cross-check: the photo's EXIF GPS matched a GPX waypoint, which confirmed the files belong together.
> - Expect a decoy. The challenge says one file "cannot be accounted for", so don't try to make every file fit.
> - Use the example answer to guess what kind of year they want (here, a founding).
> - Related: [[W2-A Borrowed Name]] (another person-identification challenge)
