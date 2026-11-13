---
event: POCTF 2026
category: Open Source Intelligence
wave: 3
points: 102
status: solved
date: 2026-11-13
tags:
  - ctf/poctf
  - osint/business-records
  - technique/trademark-lookup
---

# 🧙 Strings Attached

> [!info] Challenge
> **POCTF 2026** · Open Source Intelligence · Wave 3 · 102 pts
> Subject: Michael Romaniello, illustrator, fine artist, comedian and YouTuber. He formed a company and filed trademark applications for it. Name the company.

*Challenge page*

![Challenge page|700](W3-strings%20attached_1.png)

<br>

> [!quote] Given
> **Subject:** Illustrator, fine artists, comedian, YouTuber.
>
> **Question:** Our subject is smart enough to [form a company], and even has trademark applications out for it. What is the name of this company?

---

## 1 · Decode the hint in the brief

The brief rambles about tabletop RPGs, then ends with:

> there is NOTHING more powerful than a **wizard with a gun**.

Searching "Michael Romaniello" with "comedian YouTuber" lands on the sketch channel **Wizards with Guns**, which he runs with Frank St. John. His own site, `michaelromaniello.com`, covers the "fine art & illustration" part.

![Wizards with Guns YouTube channel|700](W3-strings%20attached_2.png)

<br>

> [!warning] Common mistake
> Searching trademarks for "Wizard with a Gun" (singular) finds **Galvanic Games**, the studio behind the 2023 video game. Wrong owner. The channel name is plural: **Wizards with Guns**.

---

## 2 · Find the trademark application

Searching trademark sites for `"WIZARDS WITH GUNS"` turns up a live application:

| Field | Value |
|---|---|
| Serial | `99099833` |
| Filed | March 28, 2025 |
| Goods/services | Shirts, mugs, entertainment media production for the internet |
| Applicant type | Limited Liability Company |

Justia hides the owner's name behind a login, so it only proves the owner is *an* LLC.

---

## 3 · Name the LLC

The channel's website `wizcorp.tv` has the company name in the footer:

![wizcorp.tv footer: © Wizcorp LLC|500](W3-strings%20attached_3.png)

<br>

> [!success] Lead
> `© Wizcorp LLC, All Rights Reserved 2025`

---

## 4 · Confirm on the USPTO record

The official record is on USPTO **TSDR** (Trademark Status & Document Retrieval):

```
https://tsdr.uspto.gov/#caseNumber=99099833&caseSearchType=US_APPLICATION&caseType=DEFAULT&searchType=statusSearch
```

The "Current Owner(s) Information" section names the owner directly.

> [!abstract] Tip
> TSDR loads its sections collapsed. Expand **Current Owner(s) Information** to see the owner name, address and entity type.

---

## Result

![USPTO TSDR owner record for 99099833|700](W3-strings%20attached_result.png)

<br>

```
Owner Name:          Wizcorp, LLC
Owner Address:       Orlando, FLORIDA
Legal Entity Type:   LIMITED LIABILITY COMPANY
First Use:           Apr. 01, 2018   (the channel launched March 31, 2018)
```

Answer submitted: **`Wizcorp LLC`**

---

## 🚩 Flag

> [!check] Solved
> `POCTF{97.1511.55073687a50ac7f6.RUKZHF5E7TFZJ34MZCQVGAZZLC}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - For "what company does person X own", search trademarks by the **brand** name, not the person's name. The person rarely appears on the filing.
> - Trademark mirror sites (Justia, trademarkdir) often hide owner names. USPTO TSDR is free and shows everything. Search by serial number.
> - Copyright footers on official websites name the legal entity. Quick to check.
> - Watch singular vs plural. "Wizard with a Gun" and "Wizards with Guns" belong to different owners.
> - Related: [[W2-A Borrowed Name]], [[W5-The Preserved Moment]]
