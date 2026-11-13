---
event: POCTF 2026
category: Open Source Intelligence
wave: 7
points: 140
status: solved
date: 2026-11-13
tags:
  - ctf/poctf
  - osint/geolocation
  - osint/shipwreck
---

# 🚢 The View from Above

> [!info] Challenge
> **POCTF 2026** · Open Source Intelligence · Wave 7 · 140 pts
> A satellite image of a wreck off a beach. Find the ship and her history. How many crew were aboard when she ran aground?

*The satellite image given*

![Satellite view|700](W7-the%20view%20from%20above_1.png)

<br>

> [!quote] Given
> **Subject:** Ex-ship. Non-vessel. Un-boat.
>
> **Question:** How many members of her crew before she ran aground?

---

## 1 · Read the image

What the satellite view shows:

| Clue | What it suggests |
|---|---|
| Orange clay-tile roofs, low houses | Portuguese-speaking country (Brazil, Lusophone Africa) |
| Murky brown-green water | River estuary or delta mouth |
| Sandy point with a beach curving away | Small coastal town on a river mouth |
| Rusted hull lying offshore, broken up | Old wreck that was abandoned and never removed |

Together that points to **northern Brazil**, where big rivers like the Amazon and Parnaíba meet the Atlantic.

---

## 2 · Search for stranded ships in the region

Searching in Portuguese works better than English for Brazilian local history:

```
"navio encalhado" ponto turístico praia Pará OR Maranhão OR Ceará OR Piauí
```

This turns up **Tutóia, Maranhão**, a small town on the Parnaíba Delta. Its **Praia da Barra** looks out over the delta islands and a famous stranded ship: the **Aline Ramos**.

> [!warning] Common mistake
> Famous wrecks like the *Mara Hope* (Fortaleza) or Beira's *Macuti* (Mozambique) come up first in searches. Fortaleza is a high-rise city and the *Macuti* sits on the sand by a lighthouse, so neither matches a small orange-roofed town with a wreck lying offshore.

---

## 3 · Learn her history

| Fact | Detail |
|---|---|
| Original name | *Barão do Amazonas* |
| Built | 1963 |
| Renamed | **Aline Ramos**, 1978 ("ex-ship": she'd already had another name) |
| Cargo | Salt, from the Igoronhon salt works near Tutóia |
| Ran aground | **16 November 1981, about 19:40**, at the tip of Ilha do Caju, near the Carrapato bar |
| Afterwards | An insurance dispute followed, then she was towed to Praia da Barra and abandoned. Now a tourist spot you can walk to at low tide |
| Captain | Ruy Edi Ribeiro Gomes (capitão-de-cabotagem) |

The "old lady's retirement" in the brief = she was left to rot on the beach instead of being salvaged.

---

## Result

Local sources quote the maritime court record, which lists every crew role:

> 2 condutores motoristas, 2 moços de convés, 2 marinheiros de convés, 1 taifeiro, 1 moço de máquinas, radiotelegrafista, eletricista, chefe de máquinas, segundo maquinista, 1 mestre de pequena cabotagem, 1 carvoeiro, imediato, segundo piloto, comandante

```
2+2+2+1+1+1+1+1+1+1+1+1+1+1 = 17
```

No one was hurt. Answer submitted: **`17`** ✅

---

## 🚩 Flag

> [!check] Solved
> `POCTF{96.1511.036d06b9ee83a435.SFBFYITDT4UHZJD74I7SWMBYUF}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - Roof colour, water colour and coastline shape narrow a satellite image to a region quickly.
> - Search in the local language. "Navio encalhado" (stranded ship) finds local news and blogs that English searches miss.
> - Small-town wrecks become tourist spots, so travel blogs and local news carry their history.
> - Count from the role list, not just the headline number. Here the list adds up to the same 17.
> - Sources: imirante.com, portalimaranhao.com.br, rangeltur.site, viagensecaminhos.com
> - Related: [[W1-Where the Light Fails to Fall]] (also Brazil, also geolocation)
