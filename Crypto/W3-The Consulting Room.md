---
event: POCTF 2026
category: Crypto
wave: 3
points: 200
status: solved
date: 2026-10-31
tags:
  - ctf/poctf
  - crypto/aes-cbc
  - technique/padding-oracle
---

# 🏥 The Consulting Room

> [!info] Challenge
> **POCTF 2026** · Crypto · **Wave 3** · 200 pts
> An AES-CBC encrypted record, no key, but a verification endpoint that confirms whether a blob is "structurally intact". Classic padding oracle.

*Challenge page*

![Challenge page|700](W3-the%20consulting%20room_1.png)

<br>

*Verification endpoint docs*

![Verification endpoint docs|700](W3-the%20consulting%20room_2.png)

<br>

> [!quote] Given
> **Encrypted record (hex, 80 bytes):**
> `0d569574af47ada4129cf8b223add19b3876ca49a704b49c41cfd45fd022a6a8726a743486f518b68574854cdc59ae8bf706e70bab9a6c8ad5c24f80603067a88684fb7eedd7cea11b296c72a6116cc1`
> **Oracle:** `POST /challenges/consulting-room/oracle` → `{"padding": "valid"}` or `{"padding": "invalid"}`

---

## 1 · Spot the vulnerability

The endpoint tells you whether the PKCS#7 padding of any blob is valid. That single bit of feedback is a **CBC padding oracle**. It lets you decrypt the record without ever knowing the AES key.

> [!abstract] CBC decryption
> ```
> plaintext_block = AES_decrypt(cipher_block) XOR previous_block
> ```
> `AES_decrypt(cipher_block)` needs the key. Call it the **intermediate** `I`. The oracle lets you recover `I` one byte at a time.

The record is 80 bytes = **5 blocks of 16**. Block 0 is the IV, so blocks 1–4 are the message.

---

## 2 · How one byte falls

Take two blocks `C_prev || C_target`. Send the oracle a forged pair `C_forged || C_target`. The server checks padding on `I XOR C_forged`.

1. **Last byte:** brute-force the last byte of `C_forged` (0–255). When padding is valid, the decrypted byte is `0x01`, so `I[15] = guess XOR 0x01`.
2. **Real plaintext:** `plaintext[15] = I[15] XOR C_prev[15]`.
3. **Next byte:** force padding `0x02 0x02`, brute-force byte 14 → `I[14]`. Keep going up the block.

> [!warning] The one gotcha
> A "valid" on the last byte could be an accidental `0x02 0x02` instead of `0x01`. After a hit, flip the second-to-last byte and re-check. If still valid, it was really `0x01`. (That's the `pad == 1` block.)

---

## 3 · Solve script

```python
import requests, time

BASE  = "https://pointeroverflowctf.com"
URL   = BASE + "/challenges/consulting-room/oracle"
TOKEN = "<your team API token>"
CT    = bytes.fromhex(
    "0d569574af47ada4129cf8b223add19b3876ca49a704b49c41cfd45fd022a6a8"
    "726a743486f518b68574854cdc59ae8bf706e70bab9a6c8ad5c24f80603067a8"
    "8684fb7eedd7cea11b296c72a6116cc1"
)
BS = 16
S = requests.Session()                       # reuse one connection = much faster
S.headers.update({"Authorization": f"Bearer {TOKEN}", "Content-Type": "application/json"})

def oracle(blob):
    while True:
        try:
            r = S.post(URL, json={"record": blob.hex()}, timeout=15)
            if r.status_code == 429:         # respect the 1000/min rate limit
                time.sleep(2); continue
            return r.json()["padding"] == "valid"
        except requests.RequestException:
            time.sleep(1)

def decrypt_block(prev, cur):
    inter = bytearray(BS)
    for pad in range(1, BS + 1):
        idx = BS - pad
        forged = bytearray(BS)
        for k in range(idx + 1, BS):
            forged[k] = inter[k] ^ pad
        for guess in range(256):
            forged[idx] = guess
            if oracle(bytes(forged) + cur):
                if pad == 1:                 # guard against a false 0x02 0x02 hit
                    forged[idx - 1] ^= 1
                    if not oracle(bytes(forged) + cur):
                        continue
                inter[idx] = guess ^ pad
                break
    return bytes(a ^ b for a, b in zip(inter, prev))

blocks = [CT[i:i+BS] for i in range(0, len(CT), BS)]
plain = b""
for i in range(1, len(blocks)):
    plain += decrypt_block(blocks[i-1], blocks[i])
    print(f"block {i}/{len(blocks)-1} done:", plain)

pad = plain[-1]
print("\nFLAG:", plain[:-pad].decode(errors="replace"))
```

---

## 4 · Result

The attack recovered the record block by block (~16 min, ~8–16k oracle requests). The final block ended with `}` followed by `\x06` × 6 — correct PKCS#7 padding, stripped automatically.

![Terminal output|700](W3-the%20consulting%20room_result.png)

```
block 1/4 done: b'POCTF{72.1511.O3'
block 2/4 done: b'POCTF{72.1511.O3UCIIAZPMTF4H4O.G'
block 3/4 done: b'POCTF{72.1511.O3UCIIAZPMTF4H4O.GH4CQSA5RSM3NY6WI'
block 4/4 done: b'POCTF{72.1511.O3UCIIAZPMTF4H4O.GH4CQSA5RSM3NY6WISJM23UTPI}\x06\x06\x06\x06\x06\x06'
```

---

## 🚩 Flag

> [!check] Solved
> `POCTF{72.1511.O3UCIIAZPMTF4H4O.GH4CQSA5RSM3NY6WISJM23UTPI}`

---

## 💡 Lessons

> [!tip]- Click to expand
> - A server that leaks "valid vs invalid padding" leaks everything. One bit per request is enough to decrypt AES-CBC with no key.
> - Use a `requests.Session` for the oracle. Reusing one TLS connection cut the runtime by more than half vs a fresh connection per request.
> - Handle the rate limit (HTTP 429) and network blips with retries, or a long run dies partway.
> - This is why real systems use authenticated encryption (AES-GCM) or encrypt-then-MAC. The server must reject tampered ciphertext *before* it ever checks padding.
> - Related: [[W1-Letters Never Sent]] · [[W2-The Apparatus Rapport]]
