---
event: POCTF 2026
category: Forensics
wave: 4
points: 137
status: solved
date: 2026-11-04
tags:
  - ctf/poctf
  - forensics/iot
  - technique/mqtt
  - technique/pcap
---

# 🏠 A Quiet Home

> [!info] Challenge
> **POCTF 2026** · Forensics · **Wave 4** · 137 pts
> Elena's HomeAssistant + Mosquitto stack. While her tracker sat at Hollis, someone unlocked her door with keypad slot 04 (assigned to M. Halberd), moved around the study, then locked up from inside. Find what they were carrying: a device serial that shouldn't be there.

*Challenge page*

![Challenge page|700](W4-a%20quiet%20home_1.png)

<br>

*Submit box: 16 base32 chars, raw or wrapped*

![Submit box|700](W4-a%20quiet%20home_2.png)

<br>

> [!quote] Given
> **File:** `marchetti-2026-14-elena-ha.zip` (per team) → `elena-ha-backup/`
> `configuration.yaml` · `home-assistant_v2.db` · `logs/mosquitto.log` · `pcaps/mqtt-capture.pcap`

---

## 1 · Who is slot 04?

`configuration.yaml` names the lock's keypad slots:

```yaml
code_slots:
  01: {name: "Elena",  enabled: true}
  04: {name: "M.H.",   enabled: true}    # committee member
  05: {name: "A.R.",   enabled: true}    # advisor spare
  06: {name: "R.M.",   enabled: true}    # sister
```

So the unlock code belongs to **M.H.**, Halberd.

---

## 2 · Broker log: a client that doesn't belong

`mosquitto.log` is mostly routine publishes from Elena's own devices (hue_bridge, roomba_j7, ecobee_thermostat, zwavejs2mqtt…). Filter those out and a stranger appears **30 s after the unlock**:

```
1719942420  front_door_lock  'zwave/lock.front_door/state'      ← unlocked
1719942450  New client connected from 192.168.1.47 as zwave_c4pf5
1719942451  Received PUBLISH from zwave_c4pf5 'zwave/rf_key_c4pf5/attributes' (256 bytes)
1719945390  homeassistant    'zwave/lock.front_door/state'      ← locked
1719945420  Client zwave_c4pf5 disconnected.
```

It arrives with the visitor and leaves with them. The log shows the topic and size but not the payload.

---

## 3 · Capture: read the payload

MQTT on port **1883 is plain text**, so the 256-byte publish can be read straight from `mqtt-capture.pcap`:

```json
zwave/rf_key_c4pf5/attributes
{"node_id": 47, "product_id": "0x0037", "product_type": "0x0217",
 "product_serial": "HFC7NDV75X7JPP34",
 "manufacturer": "Aeotec", "model": "MiniMote Key Fob (ZW088)"}
```

The capture also gives the order of events:

| Time | Topic | Payload |
|---|---|---|
| 1719942420 | `lock.front_door/state` | unlocked, `code_slot: 4` |
| 1719942450 | `rf_key_c4pf5/attributes` | **Aeotec key fob joins** |
| 1719942480 | `motion_hallway` | on |
| 1719942510 → 1719944520 | `motion_study` | on … off |
| 1719945360 | `lock.front_door/state` | locked, `code_slot: 4` |

> [!abstract] MQTT PUBLISH layout
> `0x30` (type 3, QoS 0) → variable-length "remaining length" → 2-byte topic length → topic → payload. No TLS on 1883 means anyone on the LAN (or the router capture) reads every message.

---

## 4 · HomeAssistant DB: the orphan device

`home-assistant_v2.db` lists **15 devices**, each with a 16-char base32 serial, so 14 are decoys. Join `devices` against `entities`:

| Device | Model | Serial | Entity? |
|---|---|---|---|
| Front Door Lock | Schlage Encode | `XKHPH6UB6KQYW2PM` | `lock.front_door` |
| … 13 more of Elena's devices | | | yes |
| **RF Key Fob (unknown pairing)** | **Aeotec MiniMote (ZW088)** | **`HFC7NDV75X7JPP34`** | **none** |

The `events` table shows how it got there, one second after it connected:

```json
{"node_id": 47, "type": "add_node_result", "result": "included_secure_smart_start"}
```

The visitor's key fob paired itself to Elena's Z-Wave hub via SmartStart. That fob is what they were carrying.

> [!warning] Common mistake
> Grabbing any serial from the DB. All 15 devices have token-shaped serials. The right one is the device that **isn't Elena's**: unknown name, no entity, joined mid-intrusion.

---

## 5 · Solve script

```python
import json, re, sqlite3, struct, sys
from pathlib import Path

BACKUP = Path(sys.argv[1] if len(sys.argv) > 1 else "elena-ha-backup")

# 1. Broker log: which client is not one of Elena's usual devices?
known = {"homeassistant", "ecobee_thermostat", "roomba_j7", "zwavejs2mqtt", "hue_bridge",
         "zigbee2mqtt", "garage_door_opener", "front_door_lock"}
for line in (BACKUP / "logs" / "mosquitto.log").read_text().splitlines():
    m = re.search(r"(?:connected from \S+ as|PUBLISH from|Client) (\w+)", line)
    if m and m.group(1) not in known or "front_door/state" in line:
        print("[log]", line)

# 2. Capture: plain-text MQTT PUBLISH payloads (classic pcap, Ethernet/IPv4/TCP)
pcap = (BACKUP / "pcaps" / "mqtt-capture.pcap").read_bytes()
off, fob = 24, None
while off < len(pcap):
    _, _, caplen, _ = struct.unpack("<IIII", pcap[off:off + 16])
    pkt = pcap[off + 16 : off + 16 + caplen]; off += 16 + caplen
    payload = pkt[14 + 20 + 20:]                       # skip Eth + IP + TCP headers
    if payload[:1] != b"\x30": continue                # MQTT PUBLISH
    i, mult, rem = 1, 1, 0                              # variable-length "remaining length"
    while True:
        b = payload[i]; rem += (b & 0x7F) * mult; mult *= 128; i += 1
        if b < 0x80: break
    tlen = struct.unpack(">H", payload[i:i + 2])[0]
    topic = payload[i + 2 : i + 2 + tlen].decode()
    msg = json.loads(payload[i + 2 + tlen : i + rem])
    if "lock" in topic or "rf_key" in topic:
        print("[pcap]", topic, msg)
    if "product_serial" in msg:
        fob = msg

# 3. HA database: the device with no entity, plus the pairing event
db = sqlite3.connect(BACKUP / "home-assistant_v2.db")
for name, model, ident in db.execute(
        "SELECT name, model, identifiers FROM devices "
        "WHERE id NOT IN (SELECT device_id FROM entities)"):
    print("[db] orphan device:", name, "|", model, "|", ident)
for (data,) in db.execute("SELECT event_data FROM events WHERE event_type='zwave_js_notification'"):
    print("[db] event:", data)

print("\nTOKEN:", fob["product_serial"])
```

---

## Result

![Terminal output|700](W4-a%20quiet%20home_result.png)

```
[log] 1719942450: New client connected from 192.168.1.47 as zwave_c4pf5 (p2, c1, k60).
[log] 1719942451: Received PUBLISH from zwave_c4pf5 (... 'zwave/rf_key_c4pf5/attributes', ... (256 bytes))
[log] 1719945420: Client zwave_c4pf5 disconnected.
[pcap] zwave/lock.front_door/state {'state': 'unlocked', 'code_slot': 4, 'changed_by': 'keypad_04'}
[pcap] zwave/rf_key_c4pf5/attributes {'node_id': 47, ..., 'product_serial': 'HFC7NDV75X7JPP34', 'manufacturer': 'Aeotec', 'model': 'MiniMote Key Fob (ZW088)'}
[pcap] zwave/lock.front_door/state {'state': 'locked', 'code_slot': 4, 'changed_by': 'keypad_04'}
[db] orphan device: RF Key Fob (unknown pairing) | MiniMote Key Fob (ZW088) | [["zwave", "HFC7NDV75X7JPP34"]]
[db] event: {"node_id": 47, "type": "add_node_result", "result": "included_secure_smart_start"}

TOKEN: HFC7NDV75X7JPP34
```

> [!success] Token accepted

---

## 🚩 Flag

> [!check] Solved
> `HFC7NDV75X7JPP34` (or `POCTF{HFC7NDV75X7JPP34}`)

---

## 💡 Lessons

> [!tip]- Click to expand
> - Baseline first: list the clients that always talk to the broker, then anything new stands out, especially right after a door event.
> - MQTT on 1883 is unencrypted. A router capture exposes every payload, including device serials. Real deployments should use TLS on 8883 and per-device credentials.
> - Cross-check three sources (broker log, pcap, HA DB). Each alone is partial: the log has no payload, the pcap has no device registry, the DB has no network context.
> - In a device registry, an entry with no entity and an "unknown pairing" name is a red flag. Check `zwave_js_notification` events for when it joined.
> - Z-Wave SmartStart lets a pre-provisioned device join automatically, so a visitor's fob can enrol itself silently.
> - Related: [[W2-A Cabin Worth]] · [[W3-What Goes Unwritten]] · [[W5-Archaeology of Mistakes]]
