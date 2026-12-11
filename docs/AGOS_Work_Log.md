# AGOS work log: decisions, history and ideas

Purpose: a dated record of what was decided, built and verified, so later work
(and later assistant sessions) do not rely on memory. Add entries; do not
rewrite old ones. Mark each item as **decided** (user), **built** (code exists),
**verified** (what actually ran) or **idea** (not decided). Hardware results
belong in the saved logs, not here.

Related: [project context](AGOS_Project_Context.md), [thesis1 AGENTS](../AGENTS.md),
`agos_app/AGENTS.md`, `agos_app/gateway/README.md`.

## Current state (as of 2026-12-11)

| Part | State |
|---|---|
| Node A / B (`thesis1`, mode 4) | GPS + LoRa, send one `AGOS,POS,v=1` packet on `t`, listen otherwise. No auto beacon, ACK, mesh. |
| Radio | 433 MHz, BW125, **SF7**, CR4/5, sync 0x12, CRC, **10 dBm** configured (2 dBm until 2026-12-10, 17 dBm 2026-12-10, 10 dBm from 2026-12-11). Paper selects SF9 (not applied) and caps field tests at 10 mW ERP; 10 dBm configured is not a measured ERP (antenna gain and losses not known). |
| Master Gateway (`agos_app/gateway`) | LoRa receive-only ESP32 + Ra-02 + GPS (same as node A). Node table + CSV rows over USB serial, RX `dist_m`. Wi-Fi AP `AGOS-GATEWAY` + `GET /api/v1/snapshot` incl. `gateway_gps`. Wi-Fi AP boot seen on hardware; HTTP, GPS not yet verified. No LoRa TX/ACK, microSD, clock. |
| Flutter app (`agos_app` root) | Runs (user confirmed 2026-12-11). Offline Cebu map, demo readings. Settings has gateway address + Connect/Disconnect again (Wi-Fi wording). Live gateway data not yet seen on hardware. |

## 2026-12-11

**Decided (user):**
- Today's link test is **node A -> Master Gateway** instead of node A -> node B.
- Hardware: node A = ESP32 + LoRa + GPS; gateway = ESP32 + LoRa only.
- Gateway firmware lives in **`agos_app/gateway/`** as a separate PlatformIO project.
- Scope: **receive + log only** (no ACK). Node A keeps **manual `t` only**.
- Test setup: **two laptops**. Laptop 1 = node A (thesis1). Laptop 2 = gateway
  over USB + Flutter app. The phone uses USB only to install the app.

**Built:**
- `agos_app/gateway/`: `platformio.ini` (env `gateway`), `src/main.cpp`,
  `include/node_table.h`, verbatim copies of thesis1 `hardware.h`,
  `link_stats.h`, `test_log.h`; `tools/check_shared.py` (drift check);
  `tests/test_gateway.cpp` + copied stubs; `README.md`; `.gitignore` (keeps
  `logs/*.log` trackable despite the root `*.log` ignore).
- Gateway rows: `CFG` (mode=5, role=gateway, node `G`), `RX`, `SUM`, `NODE`,
  `NOTE`, `NOISE`. Keys: `n c s r f m h`.
- `thesis1/include/hardware.h`: comment pointing to the gateway copy (no value change).
- Docs updated: both AGENTS.md, both project-context files, thesis1 README.

**Verified (on the development PC, not on radio hardware):**
- `pio run -e gateway` succeeded, no warnings in gateway sources.
- `pio run -e node_a -e node_b` succeeded.
- Gateway host test passed; thesis1 host tests (position packet, link stats,
  node loop) passed.
- `check_shared.py` reports same / different / missing-checkout correctly.
- **Not yet done:** any over-the-air node A -> gateway reception.
- Gateway flashed on the gateway laptop (COM6, CP210x, ESP32-D0WD-V3): boot
  printed `PASS: Ra-02 initialized. LISTENING.` and
  `CFG,...,5,gateway,G,1,433000000,125000,7,4/5,8,0x12,1,17,Dec 11 2026 10:49:23`.
  Log: `agos_app/gateway/logs/device-monitor-261211-104957.log`. This shows the
  radio module answers over SPI; it is not yet a reception test.
- The gateway is **not** connected to the Flutter app: neither has a link
  implemented (see open question below).

**Known pitfalls found:**
- `pio` is not on PATH on these laptops; use
  `& "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe"` or the VS Code
  PlatformIO terminal.
- `python` on the dev PC opens the Microsoft Store alias; use `py` or
  PlatformIO's `penv\Scripts\python.exe`.
- `thesis1/platformio.ini` `default_envs` is now `node_b` (user change): always
  pass `-e node_a`.
- `thesis1/platformio.ini` line 22 has a stray ` 9` under `lora_receiver`
  `lib_deps` (user's file; reported, not changed, awaiting user answer).
- `agos_app/gateway/` was uncommitted at the time of writing; laptop 2 needs it
  pushed or copied.
- Gateway cannot detect a node reboot when new seq numbers fall inside the old
  range (v=1 has no boot id): type `r` on the gateway after rebooting node A.

**Open questions (awaiting user):**
- ~~Phone link: Wi-Fi vs BLE~~ - decided later the same day, see below.
- Whether to delete the stray ` 9` line in `thesis1/platformio.ini`.

**Ideas (not decided):**
- Gateway ACK (`AGOS,ACK`) + node round-trip time, for paper test T4.
- Operator-started numbered POS burst on the node for PDR-vs-distance (T3).
- SF9 and a TX power within 10 mW ERP for field tests, per the paper.
- microSD CSV log and phone-set clock on the gateway, per the paper.

## 2026-12-11 (later): gateway Wi-Fi + app Connect

**Decided (user):** "build the wifi and connect button". The phone link is the
gateway's own **Wi-Fi access point** + the existing HTTP snapshot contract. This
supersedes the 2026-11-28 BLE-only decision recorded in `agos_app`.

**Built:**
- Gateway: `include/wifi_link.h`, `src/wifi_link.cpp` - soft AP SSID
  `AGOS-GATEWAY`, WPA2 bench password `agosgateway` (in source, printed at boot;
  not security), channel 1, max 4 stations, `http://192.168.4.1`.
  `WebServer` on port 80 in a FreeRTOS task on core 0: `GET /api/v1/snapshot`
  (`Cache-Control: no-store`, CORS `*` incl. `Allow-Private-Network`),
  `OPTIONS` 204, others 404. A mutex guards node-table writes (`record`, `clear`).
- Gateway: `include/app_packet_check.h` mirrors the app's `PositionPacket.parse`;
  `include/snapshot_json.h` builds the JSON from each node's latest
  app-acceptable payload with that packet's RSSI/SNR and age since reception.
  Packets the app would reject are still logged (`RX`) but not served.
- Gateway: new key `w` (Wi-Fi status: stations, snapshots served). Boot prints
  the AP name, password and address.
- App: Settings card restored to a `Gateway address` field (default
  `http://192.168.4.1`) + `Connect`/`Disconnect` (from the original a7ffb16
  form). BLE wording/icons replaced in Settings, the monitor error text, the map
  error banner, and two icons. Widget test updated; new client test parses the
  gateway's exact JSON.
- Docs: gateway README "Phone app link"; `gateway_protocol.md`; both AGENTS.md;
  both project-context files; app README; thesis1 README.

**Verified (on the development PC, not on hardware):**
- `pio run -e gateway` succeeded (RAM 16.6%, flash 62.9%).
- Gateway host test passed (app-packet rules, snapshot JSON, locking balanced).
- `flutter analyze`: no issues. `flutter test`: all tests passed.
- **Not yet done:** gateway Wi-Fi AP / HTTP on the board, phone joining it, the
  app showing a live node, and over-the-air node A -> gateway reception.

**Notes / pitfalls:**
- With node A on manual `t`, the app shows a current position only for ~5 s
  after each packet (fix age + time since reception <= 5000 ms in the app).
- Android may route requests over mobile data on a no-internet Wi-Fi: keep the
  Wi-Fi connection and turn mobile data off if Connect fails.
- Chrome preview offline: `flutter run -d chrome --web-port 7357 --no-web-resources-cdn`.

**Ideas (not decided):**
- Periodic auto-send on node A for the app demo (would change node behaviour).
- Gateway-side expiry of old records; AP password set per deployment.

## 2026-12-11 (later): gateway GPS

**Seen on hardware (user's gateway laptop, log
`agos_app/gateway/logs/device-monitor-261211-111212.log`):** the Wi-Fi build
booted with `PASS: Wi-Fi AP "AGOS-GATEWAY" ... http://192.168.4.1`. The app then
showed "Gateway unavailable" (request failed or timed out); cause not yet
found. Suggested checks: `w` on the gateway (stations / snapshots served), open
`http://192.168.4.1/api/v1/snapshot` in the phone browser, mobile data off.
The same log has one `RX` at -116 dBm with non-ASCII bytes (`result=unknown`),
not a node A packet.

**Decided (user):** add a GPS to the gateway; "Log + app marker": the gateway
logs its own position and gateway->node distance, and sends its position to the
app (gateway marker + distance/bearing). Same module and wiring as node A
(GPS TX -> GPIO16, GPS RX -> GPIO17, 9600 baud, same supply).

**Built:**
- Gateway: TinyGPSPlus 1.0.3; GPS parsing copied from the node (RMC status
  tracking, `position_packet.h` rules). `position_packet.h` is now a 4th
  verbatim shared header (`check_shared.py` updated). Keys `g` (status), `l`
  (1 Hz `GPS` rows). `FIX`/`TTFF` rows as on the node.
- Gateway `RX` row now has the node's columns: `...,result,local_fix,local_lat,
  local_lon,peer_lat,peer_lon,dist_m,payload`. **`LOG_SCHEMA` 1 -> 2** in
  `thesis1/include/test_log.h` (shared); node columns unchanged.
- Snapshot: optional `gateway_gps` object (fix re-judged at request time; the
  main loop copies the position every 250 ms under the table lock).
- Fixed during testing: the JSON formatter's 48-byte scratch buffer was too
  small for the gateway position (would have returned HTTP 500); now 96.
- App: `lib/models/gateway_position.dart` (parser, freshness, distance,
  bearing); gateway marker on the map while its fix is current; node sheet line
  "From gateway: 1.09 km · 090° E" (or why unavailable); Settings row
  "Gateway GPS".
- Docs: gateway README, `gateway_protocol.md`, both AGENTS.md, both project
  context files, app README.

**Verified (development PC only):**
- `pio run -e gateway` succeeded (RAM 16.7%, flash 64.0%).
- `pio run -e node_a -e node_b` succeeded; thesis1 host tests passed.
- Gateway host test passed (NMEA replay, fix loss/stale, RX `dist_m`, JSON).
- `check_shared.py`: all four headers same.
- `flutter analyze` no issues; `flutter test` 19 passed (incl. the gateway's
  exact JSON with `gateway_gps`).
- **Not yet done:** GPS on the gateway board, distance on real fixes, app
  showing the gateway marker; the "Gateway unavailable" cause.

**Notes:**
- `dist_m` and app distance use the node's *claimed* coordinates and the
  gateway's fix; both GPS errors add up. Not a measured range.
- Node A and B firmware still print `schema=1` until reflashed (columns same).

## 2026-12-11 (later): node A TX failure at 17 dBm; trying 10 dBm

**Seen on hardware (node A laptop, pasted by user; node A build
`Dec 11 2026 11:19:19`, 17 dBm):** the first two `t` presses each crashed node A
(`Guru Meditation Error: Core 1 panic'ed (Interrupt wdt timeout on CPU1)`, in
ISR context) and it rebooted. After the third boot, two `t` presses gave
`TX started` then `TX timeout` (seq 1 and 2, `NO_FIX`). The gateway log on the
development PC has no lines after 11:31:26, so it heard nothing then (assuming
its monitor was open). Node A also logged one 235-byte RX at -117 dBm with
non-ASCII bytes: noise or another 433 MHz device, not the gateway.

**Analysis (not proven):** the only radio change since the last working run
(12-09, node B at 2 dBm: 92 `TX complete`, 0 timeouts in
`logs/device-monitor-261209-212259.log`) is TX power 2 -> 17 dBm. No log shows a
successful send at 17 dBm. Suspects: 3.3 V sag during TX (radio resets, no
TX_DONE -> timeout) or RF/noise on DIO0 (interrupt storm -> watchdog), made worse
by a loose antenna. Suggested checks: antenna tight, USB port/cable, capacitors
at the Ra-02 pins, DIO0 wire.

**Decided (user):** try **10 dBm**.

**Built:** `LORA_TX_POWER_DBM = 10` in `thesis1/include/hardware.h` (copied to
the gateway; `check_shared.py` all same); CFG assertions in both host tests
updated; docs updated. Verified on the development PC: `node_a`, `node_b`,
`gateway` built; all thesis1 host tests and the gateway host test passed.
**Not yet done:** flashing node A (and the gateway, for matching `CFG` rows) and
seeing whether TX completes at 10 dBm.
