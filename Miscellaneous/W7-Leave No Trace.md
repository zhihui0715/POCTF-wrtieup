---
event: POCTF 2026
category: Miscellaneous
wave: 7
points: 140
status: solved
date: 2026-11-13
tags:
  - ctf/poctf
  - misc/web-recon
  - technique/http-headers
  - technique/png-chunks
---

# 👣 Leave No Trace

> [!info] Challenge
> **POCTF 2026** · Miscellaneous · Wave 7 · 140 pts
> An "abandoned" personal homepage. A 16-char nonce is split into four 4-char fragments, hidden across four different HTTP surfaces.

*Challenge page*

![Challenge page|700](W7-leave%20no%20trace_1.png)

<br>

*The site as a visitor sees it*

![M. Lange's homepage|600](W7-leave%20no%20trace_2.png)

<br>

> [!quote] Given
> `https://pointeroverflowctf.com/challenges/leave-no-trace/site/` (per-team, needs login)

---

## 1 · Read the hints

The page text is a checklist of places to look:

| The site says | Look at |
|---|---|
| "If you're only looking at what's on the page…" | page source, headers |
| "Please do not scrape" | `robots.txt` |
| "no cookies, no trackers" | cookies, metadata |

> [!warning] Common mistake
> The site needs your POCTF login. Tools like `curl` without your session cookie get `401 Please log in`. Use the browser's DevTools, or run `fetch()` from the page's own console so the cookie is sent.

---

## 2 · Check every surface

I ran this in the browser console on the site page. It requests the page plus common files and prints status, interesting headers and body:

```javascript
const base = location.href;
const paths = ['', 'robots.txt', 'sitemap.xml', '.well-known/security.txt',
               'humans.txt', 'favicon.png', 'nothing-here-404'];
const boring = ['content-security-policy', 'permissions-policy', 'date', 'vary',
                'strict-transport-security', 'x-frame-options', 'referrer-policy',
                'x-content-type-options', 'server', 'content-encoding'];
for (const p of paths) {
  const r = await fetch(base + p, {credentials: 'include'});
  const h = {};
  r.headers.forEach((v, k) => { if (!boring.includes(k)) h[k] = v; });
  console.log(p || '/', r.status, h, (await r.text()).slice(0, 500));
}
```

> [!tip] Hide the noise
> Filtering out standard security headers leaves only the unusual ones, which is where custom data shows up.

---

## 3 · The four fragments

### 1/4 · HTML comment

View source (Ctrl+U). A comment sits between `</head>` and `<body>`:

```html
<!-- site: personal-static; fragment 1/4: 1825 -->
```

### 2/4 · Response header

DevTools → Network → the page → Headers:

```
X-Powered-By: handwritten HTML
X-Site-Fragment: 2/4:f80d
```

### 3/4 · robots.txt

```
# Personal site — please respect crawl-delay.
User-agent: *
Crawl-delay: 5
Disallow: /drafts/
Disallow: /notes/private/
Disallow: /.rev-dde8/     # build tag; ignore
Disallow: /_backup/
```

All the disallowed paths return 404, so they're decoys. The fragment is in the path name itself: `dde8`.

> [!warning] Unlabelled
> This is the only fragment without a `3/4` label. It still fits: 4 hex chars, a separate HTTP surface, the one empty slot, and a "build tag; ignore" comment trying to wave you off.

### 4/4 · PNG metadata

`favicon.png` is only 161 bytes and is served with `Cache-Control: no-store`. PNG files are made of chunks, and `tEXt` chunks hold key/value text. This snippet lists them:

```javascript
const b = new Uint8Array(await (await fetch('favicon.png')).arrayBuffer());
let i = 8;                                   // skip the 8-byte PNG signature
while (i < b.length) {
  const len  = (b[i] << 24 | b[i+1] << 16 | b[i+2] << 8 | b[i+3]) >>> 0;
  const type = String.fromCharCode(...b.slice(i + 4, i + 8));
  const data = String.fromCharCode(...b.slice(i + 8, i + 8 + len));
  console.log(type, len, type === 'tEXt' ? data.replace('\0', ' = ') : '');
  i += 12 + len;                             // 4 len + 4 type + data + 4 CRC
}
```

```
IHDR 13
tEXt 41 Description = personal-site favicon; ignore
tEXt 17 Fragment = 4/4:ecf0
IDAT 22
IEND 0
```

No-code option: `exiftool favicon.png` or `strings favicon.png` shows the same text.

---

## 4 · Assemble and submit

| # | Fragment | Surface |
|:-:|:-:|---|
| 1 | `1825` | HTML comment |
| 2 | `f80d` | `X-Site-Fragment` header |
| 3 | `dde8` | `robots.txt` path |
| 4 | `ecf0` | `tEXt` chunk in `favicon.png` |

`1825-F80D-DDE8-ECF0` was accepted.

---

## 🚩 Flag

> [!check] Solved
> Nonce: `1825-F80D-DDE8-ECF0`

---

## 💡 Lessons

> [!tip]- Click to expand
> - A web page is more than its visible text: source, headers, `robots.txt`, and every file it loads.
> - `robots.txt` lists what the owner wants hidden, so it's one of the first files to read in recon.
> - Images can carry text. Check PNG `tEXt` chunks and EXIF data, especially on small files with odd caching.
> - Comments like "ignore" or "build tag" are misdirection. Check them anyway.
> - Run `fetch()` from the page console when a site needs your login. The session cookie comes along for free.
> - Related: [[W1-Everything Left Open]] (Forensics, same "look at everything" mindset)
