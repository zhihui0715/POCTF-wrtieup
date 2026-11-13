---
event: POCTF 2026
category: Open Source Intelligence
wave: 2
points: 102
status: solved
date: 2026-11-13
tags:
  - ctf/poctf
  - osint/person
  - technique/official-source
---

# ✈️ A Borrowed Name

> [!info] Challenge
> **POCTF 2026** · Open Source Intelligence · Wave 2 · 102 pts
> Subject: Frank Abagnale Jr., the "Catch Me If You Can" con man turned fraud consultant and speaker. Where was he in January 2026?

*Challenge page*

![Challenge page|700](W2-a%20borrowed%20name_1.png)

<br>

> [!quote] Given
> **Subject:** Consultant and motivational speaker, grifter, con man.
>
> **Question:** Where was the subject in January of 2026?

---

## 1 · Work out what kind of answer it is

The brief says he "still makes his living" in cybersecurity. His living is paid speaking. So the question is really: **which speaking gig did he do in January 2026, and where?**

A speaker's own website usually logs recent engagements with dates and places. That beats news articles for an exact month.

> [!warning] Common mistake
> Searching "Frank Abagnale 2026" mostly returns SEO junk ("net worth 2026" pages, AI chat bots). None of it has dates or places. Go to his own site.

---

## 2 · Check his official site

`abagnale.com` describes him as a fraud and cybercrime authority. It also says his company only sells his public speaking engagements, which are booked through Keppler Speakers.

![abagnale.com bio|700](W2-a%20borrowed%20name_2.png)

<br>

That fits the brief's complaint: the "former" con man is selling cybersecurity talks.

---

## 3 · Find the January 2026 entry

The homepage has a "What's New" list of past events. Searching the page for `2026` gives two hits:

| Entry | Date | Place |
|---|---|---|
| 2026 Innovation Tour (WITHCLUTCH) | No single date | 19 cities across the U.S. |
| **ROKT employee presentation** | **January 9, 2026** | **Nassau, Bahamas** |

Only the second one is dated January 2026.

> [!success] Answer
> **Nassau, Bahamas**: a cybersecurity talk to 820 ROKT employees on January 9, 2026.

---

## Result

![Nassau, Bahamas, January 9, 2026 entry on abagnale.com|700](W2-a%20borrowed%20name_result.png)

<br>

```
Nassau, Bahamas - January 9, 2026
Frank Abagnale conducting a cybersecurity presentation to 820 ... employees of ROKT
```

Answer submitted: **`Nassau, Bahamas`**

---

## 🚩 Flag

> [!check] Solved
> `POCTF{92.1511.6c2d2530edde705a.I7PXEU5ZZESMDPRC3HPIUJYCOL}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - For "where was person X on date Y", start with the person's own site or social media. Public speakers keep event logs as advertising.
> - Ignore the "net worth 2026" SEO pages. They're auto-generated and contain no dated facts.
> - Read the flavour text for the angle. "Makes his living" pointed straight at paid speaking gigs.
> - Background: Alan C. Logan's book *The Greatest Hoax on Earth* (2020) disputes many of Abagnale's claimed cons, which is why the brief calls him a grifter still.
> - Related: [[W5-The Preserved Moment]] (same category, different technique)
