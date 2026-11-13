---
event: POCTF 2026
category: Open Source Intelligence
wave: 5
points: 100
status: solved
date: 2026-11-13
tags:
  - ctf/poctf
  - osint/wayback-machine
  - technique/domain-pivot
---

# 🎂 The Preserved Moment

> [!info] Challenge
> **POCTF 2026** · Open Source Intelligence · Wave 5 · 100 pts
> Econo Foods: one grocery brand, many owners, several web domains over the years. Find the serving size of cake #006 on March 24, 2008.

*Challenge page*

![Challenge page|700](W5-the%20preserved%20moment_1.png)

<br>

> [!quote] Given
> "They began as an employee-owned chain, but later a larger distributor attempted to buy them out. Since each store was employee owned, they each had to decide to accept the buyout or not. Some did, some didn't. This means we have one brand, many stores, different owners at many stores, meaning several web domains over the years. Emphasis on the years."
>
> **Question:** What is the serving size for a #006 at our subject on March 24th, 2008?

---

## 1 · Read the hint properly

The description gives the method away:

- **"several web domains"**: the answer is not on the obvious domain.
- **"Emphasis on the years"** plus a fixed date (March 24, 2008): this is a Wayback Machine job.
- **"#006"** and "cake": look for a numbered cake catalog in a bakery section.

The distributor is Nash Finch, which ran Econofoods as a corporate banner. The stores that refused the buyout kept the Econo Foods name under their own owner.

---

## 2 · Check the corporate domain first (dead end)

`econofoods.com` on the Wayback Machine, nearest capture **March 9, 2008**:

![Corporate econofoods.com, March 2008|700](W5-the%20preserved%20moment_2.png)

<br>

Footer says **Copyright 2006 Nash Finch Company**. The menu has Home, Your Store, Weekly Ad, Our Brands, Floral, Pharmacy and Health. No bakery, no cake catalog.

> [!warning] Common mistake
> Stopping at `econofoods.com`. It's the brand's main domain, but in 2008 it belonged to the distributor. The challenge tells you the brand had several owners, so check the others.

---

## 3 · Pivot to the independent owner's domain

Searching for the independent stores turned up **T&C Markets** of Brillion, Wisconsin, run by the Tadych family. They owned the Econo Foods stores in Brillion, Clintonville, Sturgeon Bay, Houghton, Iron Mountain and Marquette. Old directory listings (Yahoo Local) gave their domain: **`econotnc.com`** (Econo + T&C).

> [!success] Second domain found
> `econotnc.com` = "Welcome to Econo Foods & T&C Markets". The left menu has **Decorative Cakes** and **Wedding Cakes**.

![econotnc.com homepage, March 30, 2008|700](W5-the%20preserved%20moment_3.png)

<br>

Other domains that came up but weren't needed for 2008: `tadychseconofoods.com` and `shoptadychs.com`. The "Tadych's" branding only started in 2009, so they fit the "over the years" story but not this date.

---

## 4 · Find #006 on the exact date

- `cakeorders.shtml` (Decorative Cakes) is an order form with sheet sizes ("1/4 Sheet, up to 20 servings"). No numbered cakes.
- `weddingcakes.html` is a gallery of numbered photos. The Wayback Machine has a capture from the exact date: **`20080324105704`**.

```
https://web.archive.org/web/20080324105704/http://www.econotnc.com/weddingcakes.html
```

Each photo carries a label: cake number, **SERVING SIZE**, and tier sizes.

![Wedding cake gallery, March 24, 2008|700](W5-the%20preserved%20moment_4.png)

<br>

> [!abstract] The answer is in the image
> The serving sizes are printed on the photos, not in the page text. `get_page_text` / Ctrl+F for "006" returns nothing. Scroll and read the images.

---

## Result

Capture dated **MAR 24 2008**, cake **#006**:

![Cake #006 serving size|700](W5-the%20preserved%20moment_result.png)

<br>

```
#006   SERVING SIZE: 195/209   6", 10", 12", 16"
```

> [!warning] Don't mix up #005 and #006
> #005 sits right next to #006 and has the same numbers (195/209, same tiers). Read the label in the top-left box of the photo.

Answer submitted: **`195/209`**

---

## 🚩 Flag

> [!check] Solved
> `POCTF{94.1511.87a216c45b392512.FYJEJLMG6DRL2F7HXPINCEMHO2}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - A brand isn't one website. Franchises, co-ops and partial buyouts mean each owner can run a separate domain. Map the owners first, then their domains.
> - Old directory listings (Yahoo Local, Yellow Pages) and local news about acquisitions are good for finding a business's older domains.
> - Wayback Machine URL trick: `web.archive.org/web/YYYYMMDD/<url>` jumps to the nearest capture. Check the timestamp in the URL bar to confirm you got the exact date.
> - 2000s small-business sites put lots of data inside images. If text search fails, look at the pictures.
> - Related: [[W4-A Peculiar Game]] (reading data out of an old document)
