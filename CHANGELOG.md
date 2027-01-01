# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased]

### Pending
- Open Item 14a (09-15 report): full discharge at May's load, host shut down first. This is the decisive capacity test
- Open Item 16 (09-15 report): coulomb-counted recharge to termination
- Boost EN shed (BOOST-DS-r1 DR-1/OP-2), closing the unattended-recovery gap, and the BOOST-DS-r1 §10 scope gate
- Top-off charger: tests T0–T17 (none run as numbered tests), the next board revision (O19), firmware validation (O4), and which file went to fab (O11)

### Added
- **`UPS-Monitor-Rev4/enclosure/render-*.jpeg`: four renders of the Rev 4 enclosure with the cover off** (owner, 2026-12-31), a plan and a high-angle view, each with and without the wiring. Modelled from the enclosure drawing and the KiCad boards. Wire routes, wire colours, and the gland, lever-nut and fuse positions are one possible layout. All four were replaced on 2027-01-01, without the Modem Monitor; the two wired views also show the DS18B20, taped to the top of the battery. Nothing is built yet
- **`UPS-Monitor-Rev4/enclosure/enclosure-200x200x130.dxf`: layout drawing of the 200 × 200 × 130 mm enclosure for Rev 4** (owner, 2026-12-31), drawn in LibreCAD at 1:1 in mm. It shows the box, base plate, battery, HDR-60-12 and Rev 4.1-MODEM board. The battery, PSU and board positions are placeholders, and the wiring is not drawn
- **`UPS-Monitor-Rev4/photos/`: five photos of the assembled Rev 4.1-MODEM board** (owner, 2026-12-31), two of them shown in the README. The README's status row now says assembled, not in service
- **`Modem-HA-PC-Monitor/`: a board and firmware V0.1 to meter the lead to one device**, one unit for the XB7 and one for the HA host (owner, 2026-12-08; added 2026-12-28). The folder holds the KiCad board, BOM, Gerbers, one shared ESPHome package and two device files. It reports voltage, current, power, energy and supply dips, and controls nothing. Both builds compile on ESPHome 2026.12.2 and the logic passed a simulated test; **nothing is flashed or bench-tested**. TB1 is pin 1 = GND, pin 2 = +, the reverse of Rev 3
- **`Top-Off-Charger/bank-hold-p2-design-edits.md`: proposed edits to add back the 500 Ah bank hold as profile P2** (owner, 2026-12-12). It covers the bank pigtail and its KLKD005 fuse (10 kA DC, UL 248-19, from the maker's datasheet), a reinstated RQ-8 and new RQ-13 and RQ-14, a profile select (FW-2) with P2 values, FW-5 as an open-path detector on the bank, the bank monitor's double FULL CHARGE event, a rewritten §10.3, P2 tests, O24–O30 and four owner decisions (D1–D4). RQ-5 is not yet shown met for the bank: P2 waits on the bank's minimum ohmic resistance (O29). **Nothing is applied:** design rev 0.24, firmware V0.8 and the board are unchanged
- **`UPS-Monitor-Boost-Rev1/ha-draft-psu-sense-lost.yaml`: draft Home Assistant bell notification** for the new PSU Sense Lost sensor (2026-12-28). For review; not deployed, and its entity id is to be confirmed after flashing

### Changed
- **Rev 4 wiring: the modem's return and the DS18B20's ground swap places** (owner, 2027-01-01). The return is soldered to the board's GND test pad, with an F2 quick disconnect to the modem cable, and all three sensor wires land on TB2. Both points are the same GND copper and neither goes to the GND bus, so a lost board ground wire should still only turn the modem off [I, bench test T1b]. Design doc revision 19 (§1.3, §3, §4.6, §5, items 10 and 42), the bench procedure, and the two wired renders. The board does not change
- **The modem's UPS no longer gets a Modem Monitor board** (owner, 2027-01-01). It added complexity and another point of failure, and a Kasa smart plug already meters that UPS's wall draw. The HA PC unit is still planned, and the Rev 4.1-MODEM board and its firmware do not change
  - `UPS-Monitor-Rev4/ups-monitor-rev4-design.md`: revision 18 (§1.1, §1.3), with what the plug and the INA260 do and do not show
  - `UPS-Monitor-Rev4/enclosure/`: the board is removed from the drawing, with nothing else in it changed, and the four renders are redone. The modem's lead now runs from the +BUS terminal's pin 3, through its 3 A fuse, straight to the cable gland
  - `Modem-HA-PC-Monitor/`: the modem unit is marked as dropped; its firmware file and notes are kept for reference
- **Rev 4 wiring: the DS18B20's ground is to be soldered to the board's GND test pad** (owner, 2026-12-31; moved to TB2 pin 2 on 2027-01-01, above), not run to the GND bus, so an open board ground wire no longer puts the bus voltage across the sensor [I]. Design doc revision 17 (§1.3, §4.6) and bench test T1b. This replaces revision 15's choice for Rev 4 only; the Boost Rev 1 board's sensor ground stays on the star
- **Rev 4 wiring: PSU_SENSE and the modem's return are to be 22 AWG** (owner, 2026-12-31), because TB2 is listed for 18 to 30 AWG. PSU_SENSE taps at the ideal diode's input, after the 7.5 A fuse, so a blown PSU fuse reads as an outage. Design doc revision 16 (§1.3, §3, items 25 and 42). The board does not change
- **Ground wiring: a load's return now lands on the board that makes its supply, not on the GND bus** (owner, 2026-12-28). With the return on the bus, one open board ground wire would raise the load's supply: modelled at about 20 to 27 V on the HA host's 18 V lead and 15 to 21 V on the XB7's 12 V lead [I; bench tests not yet run]. Neither board changes.
  - `UPS-Monitor-Boost-Rev1/boost-subsystem-design.md`: overvoltage path 5 (§8), test V6 (§10), R7 reopened (§11), ground rule (§12.1). The host's return goes to TB1 pin 2
  - `UPS-Monitor-Rev4/`: design doc revision 14 (§1.3, §3, §5, items 10 and 42) and bench test T1b. The modem's return goes to TB2 pin 2
  - `Modem-HA-PC-Monitor/README.md`: each unit's ground comes from its device's return wire
  - The UPS in service has two ground wires on its boost, so no single open wire causes this there [I]
  - The DS18B20's ground goes to the GND bus on both boards (Rev 4 design revision 15), leaving each small GND pole to the load's return. An open board ground wire may then damage the sensor and the XIAO [I], so V6 and T1b run with the sensor unplugged
- **README and `UPS-Monitor-Rev3/rev3-modem-monitor-design.md`: the plan to reuse a Rev 3 board on the XB7's lead is marked superseded** by the Modem / HA PC Monitor (owner, 2026-12-08)
- **`Top-Off-Charger/bank-hold-p2-design-edits.md`: owner decisions D1–D5 recorded** (owner, 2026-12-13). D1 = A (keyed connector), D2 = one 14.58 V ceiling for both profiles, D3 = A (the analysis drops hold-closed cycles), D5 = B (armed start, with the backup gap from the CV phase accepted). D4: the first P2 session is 9 h / 10 h, no session goes beyond a 24 h T_max, and a hold longer than 10 h needs capacity evidence. The earlier suggestion to set later hold lengths from FW-14's tail trend is withdrawn, because the 10 Ah pack never reached a tail floor in repeated holds (§4.5). O25 also asks for the makers' float voltage. New O34: the L6 timer's maximum setting, which P2 needs at about 11 h or more. Design rev 0.24, firmware V0.8 and the board are still unchanged
- **`UPS-Monitor-Boost-Rev1/ups-monitor-boost.yaml` V2.2: a lost `PSU_SENSE` wire no longer cuts a running host** (2026-12-28). V2.1 read the wire's loss on AC as an outage with the host off. A shed now needs proof that the battery carried the host in this outage and a bus below 13.15 V; the short boot window opens only after a power-on; charging current also releases a shed; and a PSU Sense Lost sensor reports the fault. The header's R8 note is corrected (DNP, not fitted). It compiles on ESPHome 2026.12.2 and passed a simulated test; **not flashed or bench-tested**. Design doc §12.4 and §12.6 updated
- **`Modem-HA-PC-Monitor/README.md`: wiring and commissioning notes for the HA PC unit** (2026-12-28). A warning that the boost board's TB2 and this board's TB1 have different pinouts, so a straight lead would be wrong; how to read the PC's shut-down current while Home Assistant is down; a dip test that keeps the board powered; and its 47 µF added to the boost's startup load. Documentation only
- **`UPS-Monitor-Rev4/ups-monitor-rev4.yaml` V4.5** (owner, 2026-12-28). The API `reboot_timeout` goes from 30 min to 0 s: the Home Assistant host has its own UPS, so it can be down while the modem runs, and each reboot made Last Outage Duration read short. The 15 min Wi-Fi reboot stays. The board gets its own API key (`api_key_ups_monitor_rev4`) and a new fallback hotspot password (`fallback_ap_password`); both must be added to `secrets.yaml`. No pin, threshold or shed logic changed. It compiles on ESPHome 2026.12.2; not flashed or bench-tested
- **`Modem-HA-PC-Monitor/README.md`: the modem unit is now fed from the modem's 12 V rail through its own inline fuse, not from the 12 V bus** (owner, 2026-12-28). It then turns off when Rev 4 sheds the modem, instead of drawing on a low pack with no network. The fuse size (1 A time-lag proposed) and the rail's restart with the board's 47 µF are still to be confirmed. Documentation only; nothing is wired
- **`Modem-HA-PC-Monitor` firmware V0.2** (owner, 2026-12-28). Lowest Voltage ignores readings below 5 V, so switching the lead off no longer hides real sags; it still counts as a supply dip. The fallback hotspot password is now `fallback_ap_password`, a new secret, on both units. Both compile on ESPHome 2026.12.2 and the logic passed the simulated test; not flashed or bench-tested

### Fixed
- **`UPS-Monitor-Rev4/ups-monitor-rev4.yaml` V4.6** (2026-12-30). The outage clock can no longer start at 0, which the firmware reads as "no outage open". After a boot, the first uptime value can be below 1 s, and it was stored as 0. A reboot during an outage could then count a second outage, reset its Ah and Wh to 0, and record no end for it. The clock now starts at 1 s or more. Modem shedding and survival sleep do not use this clock, and no pin, threshold or shed logic changed. It compiles on ESPHome 2026.12.3 with 0 errors and 5 deprecation warnings. A simulated test of the outage code fails on V4.5 and passes on V4.6; not flashed or bench-tested. The bench procedure now names V4.6 and records that Build B compiles from it

---

## [2026-12-06] — 2026-12-06

### Added
- **`UPS-Monitor-Rev3/rev3-modem-monitor-design.md`: a Rev 3 board re-purposed as the XB7 modem monitor** (owner, 2026-12-06). In the 12 V XB7 system, Rev 4 monitors the battery and a Rev 3 board, with a new XIAO ESP32-C3 and INA260, meters the XB7's lead downstream of Rev 4's U4. The note covers the wiring, the bus feed for the board's supply, F1 changed to 1 A with no fuse at the tap, the firmware requirements, the order of work and the commissioning checks. Nothing in it is built, wired or flashed

### Changed
- **README: Rev 3 is no longer to be retired after the split.** The Plan status row and the Rev 3 row of the monitor table now point to the design note. The 2026-12-02 entry below records the earlier plan

---

## [2026-12-02] — 2026-12-02

### Changed
- **Repository layout: one folder per monitor board.** `UPS-Monitor/` held the files of three boards: THT Rev 1, the Boost Rev 1 board, and the firmware that now runs on Rev 3. It is split with `git mv`, so each file keeps its history:
  - `UPS-Monitor-THT.kicad_pcb` and `UPS-Monitor-THT-Rev_1.zip` → `UPS-Monitor-THT-Rev1/pcb/`; the six `UPS-Monitor-THT*.png` renders → `UPS-Monitor-THT-Rev1/`
  - `ups-monitor.yaml` (V1.20, deployed) and `UPS_SurvivalSleep_Design_Summary_v12.md` → `UPS-Monitor-Rev3/`. Firmware lives with the board it runs on, and V1.20 runs on Rev 3. Both files are byte-unchanged
  - `boost-subsystem-design.md` and `ups-monitor-boost.yaml` → `UPS-Monitor-Boost-Rev1/`
  - the INA260, ESP32-C3 and D24V7F3 PDFs → `docs/datasheets/`
  - 42 references on 40 lines in 17 files now point to the new paths [M, per-site edit counts]. Plain-text paths in dated records keep the old path, because they record what the file was called at the time. Those records are the earlier entries in this file, the reports, the 09-15 data README and the Rev 4 reviews. The three comments in `ups-monitor-rev4.yaml` also keep it, so the firmware stays byte-unchanged
- **README: the planned split into two UPS systems** (owner, 2026-12-02). One is a 12 V system for the XB7, monitored by a Rev 4 board. The other has an 18 V output for the ASRock N100DC host, on the UPS for HA with Boost Rev 1 board. A new Status row says so, and the Rev 4 and Boost Rev 1 rows of the monitor table name their systems. Rev 3, the board in service, will be retired after the split, and its row says so. The rest of the README still describes the one UPS in service, which carries both

### Added
- **UPS-Monitor Rev 3 design files**, `UPS-Monitor-Rev3/pcb/`. Rev 3 is the monitor board in service, and V1.20 runs on it. Files copied from the KiCad project, each sha256-checked against its source: the board (2026-11-04 save), the project file, the Gerber zip (2026-10-08) and the BOM (2026-10-04).
  - **The Gerbers are the fabricated artwork; the board file is the as-built circuit.** Rev 3 was fabricated with a footprint for U4, a Pololu 5382 ideal diode, between TB1 (net BATT_IN) and the fuse (net BATT_RAW). On the built board a jumper across U4's positive pads replaces the diode (owner, 2026-12-02). The 2026-11-04 save draws that: U4 and BATT_IN are removed, and TB1 lands on BATT_RAW. The BOM predates the edit and still lists U4
  - A re-plot of the board file (KiCad 10.0.8) was diffed against the Gerber zip object by object [M]. Outline, paste and courtyard layers match. The drill file differs only in U4's four 1.14 mm holes. The masks differ only in U4's four pads. The silkscreen differences all lie inside U4's area. The copper differences are the BATT_IN, BATT_RAW and GND objects and the zone fill between U4 and TB1
  - Not copied: `fp-lib-table`, which points to an absolute local path; the footprints are stored in the board file. Also left out are the loose Gerbers (the zip holds them), the `.kicad_prl` view settings and a vendor PDF
- **UPS for HA with Boost Rev 1 design files**, `UPS-Monitor-Boost-Rev1/pcb/`: the board (the 2026-12-02 09:46 save, sha256 `87df85f3…`, the file named in the `ups-monitor-boost.yaml` V2.1 header), the project file, the Gerber zip and the BOM, each sha256-checked against the KiCad project. Not fabricated. The board embeds its 3D models, so it is 4.4 MB and was committed past the 500 KB large-file check
- **THT Rev 1 project file**, `UPS-Monitor-THT-Rev1/pcb/UPS-Monitor-THT.kicad_pro`, which holds the board's design rules. It comes from the same KiCad project as the board already in the repository, which is byte-identical to that project's copy. Its `fp-lib-table` points to an absolute local path and was not copied
- **Rev 4.0 board archive**, `UPS-Monitor-Rev4/pcb-rev4.0/`, taken from KiCad's 2026-11-12 14:25 backup. This is the save that section 7's DRC rows still describe, as do the parts of sections 3 to 6 that revision 11 did not change (design document revision 9). It holds the board (sha256 `2c31e871…`), the project, the schematic, the project symbol library, the four project footprints and the two `${KIPRJMOD}`-relative library tables. KiCad 10.0.8 DRC with schematic parity gives 54 violations (13 errors), 0 unconnected items and 56 parity differences [M], matching the 56 the design document cites
  - The pre-commit whitespace hook emptied 9 tab-only lines between S-expressions in each of the schematic and the symbol library. The netlist exported before and after is identical, and DRC gives the same counts [M]. All other files are byte-identical to the backup
  - Not copied: the `3d/` STEP models, which the backup does not contain, so 5 models will not load; the `.kicad_prl` view settings; the autosave
  - The design document's "Master file" note and its source list no longer say that the board and schematic are absent from the repository

### Fixed
- **README: the monitor in service is Rev 3, not THT Rev 1.** Rev 3 replaced THT Rev 1 between 2026-10-31 and 2026-11-04 [M, HA history]. The status row, block diagram, specification row, hardware section and status list now say so. The hardware section gains a table of the four monitor boards and their folders. The diagram no longer gives F1's rating, because the fuse fitted on Rev 3 is not recorded
- **README: F1 on Rev 3 is a 2 A fuse** (owner, 2026-12-02), which answers the bullet above. The block diagram gives the rating again, and the Rev 3 hardware paragraph states it. The board files and the BOM name only the holder, a Würth 696108003002, so the owner is the rating's only source
- **INA260 ALERT pending item closed by hardware.** It was "the firmware reads GPIO3 (D1), but the THT Rev 1 PCB routes ALERT to GPIO5 (D3)". Rev 3 routes ALERT to D1 = GPIO3, the pin V1.20 reads [M, KiCad pad positions]. The one-pin GPIO5 fix written for THT Rev 1 must not be applied. The README note says this. `ups-monitor.yaml` is unchanged, so its header pin map still describes THT Rev 1
- **Rev 4 design document, revision 13 (corrections only).** "The deployed board" in the document means THT Rev 1, but Rev 3 was already in service when revision 1 was written (2026-11-08). A note at the top now says so, and says that the comparisons with it in sections 3, 4.6 and 8.1 and open items 1 and 28 were not redone against Rev 3. The Sources entry is corrected. The status header now names the 19:53 board and the 19:48 BOM in `pcb/`, beside the 19:27 Gerbers that were uploaded, in place of "the BOM was not regenerated". Section 4.7 and Sources say the ALERT Pending item is closed

## [2026-11-16] — 2026-11-16

### Changed
- **UPS Monitor Rev 4 firmware V4.2** (`UPS-Monitor-Rev4/ups-monitor-rev4.yaml`), from the 2026-11-15 optimization review. The review was checked against the ESPHome 2026.10.2 source, TI SBOS656C and two compiles before it was applied. Still never flashed. No substitution value, interval, threshold or UPS behaviour changed: five non-comment lines differ from V4.1. The report is `UPS-Monitor-Rev4/ups-monitor-rev4-v4.2-review.md`.
  - **[O1] OTA:** authenticates with the API encryption key (`encryption:`) in place of a password. The esphome OTA port now refuses plaintext uploads. Saves 1,262 B of flash and 32 B of RAM [M]; the review estimated ~3.5 KB and 60 B.
  - **[O2] Board:** `variant: esp32c3` replaces `board: seeed_xiao_esp32c3`. HA's device model now reads `esp32-c3`.
  - **[O4] Dead text deleted:** the unused `lvd_voltage` substitution and the commented-out INA260 power channel.
  - **[O5] INA260 timing comments corrected:** the INA260 refreshes every 4.96 ms, not ~8.8 ms [AVG 4 × (1.1 ms + 140 µs)].
  - **Review corrections:**
    - **[O3] not applied.** ESPHome already compiles for size by default, so it changes nothing.
    - **Keep `ota_password` in `secrets.yaml`.** The review said to delete it, but the deployed Rev 1 monitor and the top-off charger still use it.
    - **O5's account of 8.8 ms was wrong.** The reset config 0x6127 is AVG=1, a 2.2 ms refresh.
  - **Settled from source, still held:**
    - unchanged sensor values are still sent to HA;
    - NVS writes are coalesced, to at most one per key per 60 s plus one per sleep entry;
    - the supervisor's ADC `sample()` takes all 8 samples;
    - the shed path's two INA260 reads cannot be merged into one burst read.
  - **Verified** on ESPHome 2026.10.2 / ESP-IDF 5.5.6:
    - config valid with 0 warnings (V4.1 warned about the OTA password);
    - full compile and link, 0 errors and 0 warnings;
    - bench Build B also compiles.
  - **Not verified:** anything on hardware.
- **Rev 4 bench procedure** now names V4.2. The only expected line that changes is the boot line's version.
- **UPS Monitor Rev 4 firmware V4.3** (`UPS-Monitor-Rev4/ups-monitor-rev4.yaml`), from a validation against the component datasheets and the ESPHome 2026.10.2 documentation (`UPS-Monitor-Rev4/ups-monitor-rev4-v4.3-review.md`). Three non-comment lines differ from V4.2 [M]. No pin, threshold, interval, filter or UPS logic changed. Still never flashed.
  - **[C1] `use_address: 10.0.0.232` removed.** That is the deployed Rev 1 board's address, and both files name the same API key secret. So `esphome logs`, `esphome run` and the dashboard, given the Rev 4 file, targeted the Rev 1 board. The tooling now uses `ups-monitor-rev4.local`. No address is reserved for the Rev 4 board yet, because it has not joined the network (the owner, 2026-11-16).
  - **[C2] "Battery Fully Charged":** `device_class: battery_charging` removed. Home Assistant shows that class as "Charging" when ON, and this sensor is ON for a full, idle pack. Name and entity ID unchanged.
  - **[C3] Two comments corrected:** the mDNS host name and the entity ID prefix were the Rev 1 board's.
  - **Checked, no change:**
    - the ESP32-C3 pins against datasheet v1.2 (strapping pins, pad power domains, power-up glitches, ADC range);
    - the INA260 address, bus speed, LSBs and CVRF bit against TI SBOS656C;
    - the DS18B20 85 °C filter against its power-on reset value.
  - **Could not be validated:** the battery thresholds. No cell or pack datasheet exists, so they stay placeholders (open item 14).
  - **Verified** on ESPHome 2026.10.2 / ESP-IDF 5.5.6:
    - config valid with 0 warnings;
    - full compile and link, 0 errors and 0 warnings; flash 985,656 B, RAM 116,322 B [M] (V4.2: 985,700 B and 116,322 B [M]);
    - bench Build B also compiles.
  - **Not verified:** anything on hardware.
- **Rev 4 bench procedure** now names V4.3 and points to the added checks in section 5 of the V4.3 review. The only expected line that changes is the boot line's version.

---

## [2026-11-15] — 2026-11-15

### Added
- **UPS Monitor Rev 4 bench commissioning procedure** (`UPS-Monitor-Rev4/ups-monitor-rev4-bench-procedure.md`), for firmware V4.1. Eleven tests (T1 to T11) with setup, steps, record blanks and pass/fail, written to be printed. The review's bench plan, expanded:
  - It names the rig: a bench supply as the battery, a separate PSU_SENSE supply, a survival blocker and a UART tap on GPIO21.
  - It names a bench-only build, which compiles clean on ESPHome 2026.10.2, with UART logging and an INA260 power-down button for a negative test of the stale-read rule.
  - Each expected log line says where it can be seen. Boot-time and survival-wake lines never reach the network log, because the API does not replay earlier lines.
  - All 88 expected lines were checked mechanically against the V4.1 format strings, with the substitutions resolved.

### Changed
- **UPS Monitor Rev 4 firmware V4.1** (`UPS-Monitor-Rev4/ups-monitor-rev4.yaml`), from a review of V4.0 against design doc section 8. Still never flashed. No substitution value from V4.0 changed. The report is `UPS-Monitor-Rev4/ups-monitor-rev4-v4.1-review.md`.
  - **Behaviour fixes:**
    - Priority -100 now re-anchors a mid-outage reboot on the debounced PSU-sense mains state. V4.0 still tested the bus against 13.15 V, so a reboot early in an outage counted a new outage and zeroed the restored Ah/Wh [F01].
    - A shed read now also needs the INA260's conversion-ready flag (CVRF) and a clean I2C result, which is section 8's "fresh from this poll" [F02].
    - A non-timer boot with the survival flag set now leaves survival sleep (exit reason 4) and lets the supervisor re-earn the shed. V4.0 re-shed on one sample [F03].
  - **New diagnostics:** Modem Shed Ineffective [F04]; PSU Decay To Threshold, for open item 6 [F05]; Survival Exit Test Current [F06]; Shed Path Stale Reads [F02].
  - **Optional gate, off by default:** exit reason 5 can be made to require a charging pack, which closes 8.1 deviation 1 without a measured rest voltage [F06].
  - **Robustness and housekeeping:**
    - The unused INA260 power channel is removed [F07].
    - The onset detector and capture scripts check their I2C results. A failed current read could reuse the voltage bytes, so 13.5 V read back as +13.5 A [F08].
    - LVD Imminent follows shed_voltage [F10].
    - Comments are corrected against the ESPHome 2026.10.2 and ESP-IDF 5.5.6 source, including the TB2, R8 and R1 notes open item 28 asks for [F09].
    - The values inherited from the previous pack are listed with TODOs [F11].
  - **Verified** on ESPHome 2026.10.2 / ESP-IDF 5.5.6:
    - config valid; the real compile succeeds, with 0 errors and `main.cpp` rebuilt;
    - `-Wall -Wextra` gives 0 warnings (V4.0 had one inherited `-Wformat`);
    - host-side tests of the generated supervisor and -150 lambdas: 30 checks pass.
  - **Not verified:** anything on hardware (open items 7, 15 to 17 and 28).

---

## [2026-11-09] — 2026-11-09

### Added
- **UPS Monitor Rev 4 design document** (`UPS-Monitor-Rev4/`, 2026-11-08). The board carries its own 12 V modem regulator (Pololu S13V25F12) in place of the BP-65, the Q1/Q2 enable network, and a PSU_SENSE readback on GPIO4. It is laid out, not fabricated, and has no firmware yet.

### Changed
- **Rev 4 design document, revision 2: the system it serves** (owner, 2026-11-09). A UPS dedicated to the XB7 at 12 V DC, with no host, no boost and no BP-65, the HDR-60-12 trimmed to 13.6 V, and a new Cyclenbatt 10 Ah pack. Section 1 now gives the topology, the XB7's figures from the earlier documents, the PSU and battery, a load and current budget (0.98–1.74 A continuous, 2.15 A peak at the bus [D]), and a runtime bracket of 3.06–8.46 h that no measurement on this pack supports yet [I]. Sections 4.4 and 4.5 are reworked at 13.6 V, replacing an assumed 13.8 V.
- **HDR-60-12 OVP range, found while writing revision 2.** Mean Well's current datasheet (file dated 2026-10-09) gives 14.2–16.2 V, latching, where `docs/bom.md` and `docs/specifications.md` give 13.8–16.2 V. At a 13.6 V set point the worst-case output is 13.898 V [D], which clears the first floor by 0.302 V and exceeds the second by 0.098 V. Recorded in the Rev 4 document (§1.5, open item 11); the two `docs/` files are unchanged.
- **Rev 4 design document, revision 3: peer review of revision 2.** The enable network is sound, but hardware cannot tell a correct MODEM_OFF from a wrong one. Any of these would shed the modem with a full pack: a deep-sleep hold that is never released, a shed on a NaN or stale reading, or ESPHome restoring GPIO5 HIGH at boot. Section 8 now requires all of the following:
  - a latched shed, released on debounced mains;
  - `gpio_hold_dis` at every mains poll, and a GPIO5 readback;
  - a valid-reading rule;
  - GPIO5 owned above priority 800;
  - survival-sleep entry tied to the shed;
  - plausibility alerts in both directions;
  - a commissioning test.

  The document also adds a recharge of up to 160 % of the PSU rating, set against the pack's 5.0 A label. It adds F1 at 2.5 A, six failure modes and open items 15 to 24. The runtime bracket's upper anchor is now the pack's 128 Wh nameplate, which gives 3.06–9.63 h [D]. Corrected:
  - U4's EN is an active-high enable; revision 1 said active-low.
  - The old on-battery margin is 50 mV, not 23.3 mV.
- **Enclosure fuse ratings and the OEM adapter, recorded in the Rev 4 document** (owner, 2026-11-09). The fuses are 3 A on the modem lead, 7.5 A on PSU positive and 10 A on the battery lead. The XB7's OEM adapter is on hand as a bypass. At the PSU's 160 % overload ceiling, the 7.20 A output is 96 % of the 7.5 A fuse [D]. Which fuse protects Rev 4's BUS lead is still open.
- **Rev 4 design document, revision 4: the owner's wiring answers** (owner, 2026-11-09).
  - The battery lead lands on INA260 VIN−, as the firmware header says.
  - The 3 A fuse sits between the board's MODEM terminal and the XB7's barrel jack, downstream of U4, so it does not protect the BUS lead.
  - The PSU_SENSE lead is unfused. The PSU feeds a partial short there at up to 7.20 A, and it hiccups only below 6.8 V [D]. So revision 4 recommends a 0.5–1 A fuse at the tap, and a tap on the bus side of the 7.5 A fuse, so that a blown PSU fuse reads as an outage.
  - The BUS lead now carries the whole load. It should be sized and fused at the bus end, above F1. Whether it has a fuse today is open (item 21).
- **Rev 4 design document, revision 5: the board as saved 2026-11-10 15:22, and firmware V4.0** (2026-11-10). Document only; the board and the firmware are unchanged.
  - Board: one 3-pole terminal replaces the BUS and MODEM blocks, R8 adds a 1-Wire pull-up, R1 to R8 lie flat, and the outline is 38.00 x 53.25 mm [M]. DRC gives 95 violations, 45 errors and 0 unconnected, with 41 schematic-parity items [M].
  - **Open before the board is ordered:** the 3-pole footprint is 3.50 mm pitch, and its Value names a part listed at 3.81 mm (item 26).
  - F1's field now names a 3.15 A link, where revision 3 chose 2.5 A (item 21). The BUS lead is 16 AWG and unfused (owner, 2026-11-09).
  - Firmware: new section 8.1 records what `ups-monitor-rev4.yaml` V4.0 implements. It compiles on ESPHome 2026.10.2 and has never been flashed. Every Rev 4 threshold in it is a placeholder (item 28).
- **Rev 4 design document, revision 6: the board as saved 2026-11-10 16:06, the owner's decisions, and the datasheets read** (2026-11-10). Document only; the firmware is unchanged, and the board edit is the owner's.
  - The 3-pole terminal's footprint is now 3.81 mm with 1.1 mm holes [M], which matches Phoenix's sheet for 5442769 [S] (item 26 closed). DRC gives 98 violations, 45 errors and 0 unconnected, with 41 schematic-parity items [M].
  - **F1 is 3.15 A** (owner), Schurter SPT 0001.2509. Its datasheet and the holder's drawing show no safety issue (item 21 closed). On record: the link's maximum dissipation at 1.5 x rated, 4.0 W, is above the holder's 1.6 W rated power acceptance [S]; in service the link makes at most 0.21 W [D: 2.15² x 0.140 ÷ 3.15].
  - **R8 is not fitted:** the sensor in service has its pull-up in its head (owner; item 27 closed). The board file does not yet mark R8 DNP [M]. PSU_SENSE pad 1 stays unconnected by decision (owner).
  - Every track width and thermal relief was checked against its load and its protection, and all pass [M; D: IPC-2221] (section 7). One exception: PSU_SENSE's 0.30 mm copper has no fuse behind it, so the recommended fuse at the tap is now 0.5 A (item 25).
  - Datasheets read: the HDR-60's overload wording (item 20 closed), U3, U4's current curve, the INA260 breakout's print, OSH Park's limits, and the ESP-IDF and ESPHome pages. Not obtained at revision 6: Phoenix's sheet for the 2-pole 5442756 (new item 30; supplied for revision 7).
  - **Corrected (revision 5's error):** the board's GND lead does not carry the same current as its BUS lead. It carries the difference between input and output, at most about 0.66 A [D: 2.15 − 1.49] (section 1.3).
- **Rev 4 design document, revision 7: U4's pin order and three datasheets supplied by the owner** (2026-11-10). Document only.
  - EN is next to VIN on U4's pin-header row (owner), as on the footprint [M] (item 8 closed).
  - The 2-pole terminal's Phoenix print (5442756) confirms 3.81 mm, 13.5 A and 200 V [S]. It has no dimensioned drawing, so the pin and hole stay inferred from the 3-pole part (item 30 narrowed).
  - The BUS lead is UL 1569 hook-up wire, 105 °C and 300 V [S]. Its sheet gives no current rating.
  - The enclosure fuses are Littelfuse MINI 32 V [S]. In a hard short F1 melts first: 22 A²s against a typical 122 A²s for the 10 A link [S]. Around 13 A the two fuses' gates overlap, so the order is not guaranteed.
  - **New finding:** the PSU's 7.20 A overload ceiling is over the 6.4 A that sheet allows a 7.5 A link at 20 °C [S] (section 1.5). It is not a prompt trip: the sheet's shortest opening time at 110 % of rating is 100 h [S]. Decide after the first recharge's logged peak (item 21).
  - Not confirmed: the part numbers on the wire and the fuses in hand against those sheets.

---

## [2026-11-02] — 2026-11-02

### Changed
- **Top-off charger design rev 0.16: S8–S17, the first sessions on the UPS's own pack.** Bench record only; firmware and board unchanged. S8 was the first real overload stop, on a pack that had skipped the P20, and S13 the first real T_max end. S15 and S17 reached DONE, S17 at VBUS 14.4322 V with BMS Cuts 0. S9, S10, S14 and S16 ended on real BMS cuts at 0.116–0.310 A [M, n = 4].
- **Top-off charger: the hold ceiling is a VBUS figure, 14.43 V.** The cut level rose about 50 mV between 10-31 and 11-01 [D, R_series unmeasured], and PSU setting minus VBUS went from about 31 mV to 12–18 mV [D], cause not established (O22).
- **Top-off charger: 7.42 Ah past float** [D: 0.254 + 6.9 + 0.263; the 6.9 Ah is the owner's P20 figure]. With the 2.5331 Ah delivered on 09-15 that is 9.95 Ah [I; falsifier: Open Item 14a delivering well under it]. No UPS float change on an [I]. Recommended, not decided: stop sessions and run 14a (O23).
- **Top-off charger O21 goes to n = 7,** and O20 gains two AC-on connects with no reset [M, n = 2].

### Fixed
- **Top-off charger design rev 0.17 (R13): the P20 has an Ah display.** The design had said since rev 0.5, and the README since 2026-10-16, that it counts nothing. It shows charging voltage, temperature, current and Ah and has no data port (owner, 2026-11-02), so the 6.9 Ah inside the 7.42 Ah past float is a display reading, accuracy unchecked. Open Item 16 stays unserved by this charger, because a P20 count is a different test from the UPS's own recharge (O10).

---

## [2026-10-31] — 2026-10-31

### Changed
- **Top-off charger firmware V0.5 is flashed** (2026-10-30, 12:25:15 EDT), with design rev 0.15. S6 at PSU 14.52 V ended in FAULT on a BMS cut at +98 s. S7 at PSU 14.47 V, the first full 8 h hold, ended DONE with 12 BMS Cuts and no FAULT. Recommended, not built: `bms_open_max_s` 300 s.
- **Top-off charger: the high rest is genuine.** A DMM on the pack's terminals read 14.42 V with the leads on and off, and VBUS read 14.4154 V, 11.15 h after DONE [M, n = 1]. The terminal does not float, and VBUS is the pack at rest. The reading carries no current, so it does not show whether the cells keep the tail or the BMS spends it.

### Fixed
- **Top-off charger design (R13).** Rev 0.13's "diffusion, not a drain" rested on one rest. On S7's rest a constant fall comes out with the right sign, 0.90 ± 0.09 mV/h, against S5's rise of 0.24 ± 0.03 mV/h, and the exponent differs, 0.659 ± 0.009 against 0.475 ± 0.015 [D, 639 1 min bins each]. The two are not separated until a rest past 48 h. Detail: design §11.1.

---

## [2026-10-30] — 2026-10-30

### Changed
- **Top-off charger firmware V0.5 and design rev 0.13: not flashed.** The owner's six changes; the board is unchanged. The start gate is now its own number, 14.40 V, because this pack read 14.354 V 14 h after a session and refused Start [M]. It does not raise the charge voltage. The hold is V_hold 14.38 V, T_hold 8 h and T_max 10 h, so the countdown timer must be settable above 10 h. The 8 h is a measurement, not balancing: hours 6 to 8 move about 0.5 mAh [D, extrapolated].
- **Top-off charger LED:** Waiting and Done inverted, so a powered board reads as on. The XIAO ESP32-C3 has no user LED [S: Seeed wiki], so this is the board's LED on GPIO3.

### Fixed
- **Top-off charger FW-5 (O18).** A 10 s block test replaces the single-tick test, which missed a BMS opening at the tail and let time at voltage count through it. A long open now ends in a new FAULT.
- **Top-off charger FW-4 (R13).** "The CHARGE register only rises" was false: the INA228's offset integrates, which could have read a healthy chip as cleared on a small session. Found by replay; the device never showed it.

### Added
- **Top-off charger persistence:** the edge pairs, cut count, end time and a lifetime session count survive an unplug, the boot re-seeds the Session card, and a 600 s checkpoint keeps a cut session's figures.
- **Top-off charger node health:** WiFi Signal, Free Heap, Loop Time, CPU Temperature, Flash Flush Time, ESPHome Version, IP Address and Status.
- **Top-off charger test T17,** a real QD pull on the tail. V0.5's replay against the five bench sessions passed 54 tests and caught all 29 planted faults [M], but replay is not a hardware test.

---

## [2026-10-29] — 2026-10-29

### Fixed
- **Top-off charger: the #2814's control pin** (design rev 0.12, R13). The board puts GPIO4_SW on U4 pad 1, which is the module's SW pin; ON is pad 8, which has no net [S, Pololu 0J1071 schematic; M, board file]. On the built board the switch was on whenever AC was on, whatever the firmware or the slide said [M, owner's DMM, 2026-10-28], and FW-13 did not see it: 1.66 mA against its 0.050 A placeholder floor. The owner reworked the board (SW clipped, pad 1 wired to pad 8), and the firmware has switched it on and off correctly since. Corrected in design §5, §5.2, §5.4, §7, §7.1 and §7.2, with a correction record in §7.2 that also names the commissioning session's own wrong diagnoses. The footprint is unchanged: the next board revision moves the net (O19).
- **Top-off charger: the INA228 VBUS-jumper build step** (design §5.4). §7 specified the jumper closed, but no build step said to close it, and it was found open before the first session.
- **UPS docs: the #5382's forward drop.** `docs/component-selection.md`, `docs/voltage-drop-analysis.md` and `docs/supplemental-analysis.md` modelled it as 5 mΩ. Its LM74700-Q1 regulates the drop to 13–29 mV, typ 20 mV, below about 2 A [S, TI SNOSD17G §6.5 p.6], so the battery floats at 13.27–13.29 V rather than 13.3 V [D]. Correction notes added; the original tables stand.

### Added
- **Top-off charger design §11.1, the first bench results:** five sessions on V0.4 and a second, new Cyclenbatt pack (not the UPS's, so not T11). Stop and the normal DONE proven; three BMS cuts at 14.310–14.315 V and 0.95–1.30 A, one of which FW-5 missed; hold floors of 0.16–0.34 mA at 14.30–14.40 V, against FW-6's assumed 30–50 mA balancer bleed.
- **Design O18–O21:** FW-5's single-tick test, and FW-6 counting time at voltage with no current (the fix waits for the owner); the U4 footprint; an ESP reset on each pack connect made with AC on; S5's 28 s current dropout.

### Changed
- `Top-Off-Charger/firmware/top-off-charger.yaml`: `use_address: 10.0.0.116`, so the Device Builder, which has no mDNS, can reach it for OTA. The firmware logic is unchanged; the flashed file is sha1 `95430a93a668`.
- `README.md`: the top-off charger's status, from pre-build to built and commissioning; the acceptance-test range corrected to T0–T16.

---

## [2026-10-22] — 2026-10-22

### Added
- `Top-Off-Charger/firmware/top-off-charger.yaml` V0.4, still a draft and **not validated**. It builds items #1, #2 and #6 of the 2026-10-22 robustness review (owner); #4, web_server authentication, is not built. Design doc rev 0.11.
  - **#1, lost session.** An AC loss, the L6 timer, a watchdog or a crash mid-session used to boot to Waiting with the previous session's record showing. A restored "session open" flag is now set and flushed at Start, and cleared when the record is written. If it is still set at boot, the board latches FAULT "reset during a session" and records that reason with Ah and times unknown (NaN). Blind spot: a reset in the ~1.5 s before the Start flush.
  - **#2, INA228 reset.** Every tick reads ADC_CONFIG and SHUNT_CAL back against the chip's own first read (not a copy of the firmware settings, R10). While charging, the CHARGE register must not fall below half its session peak. Either failure latches FAULT "INA228 reset", in every state for the read-back, and only an AC cycle clears it. R13 correction at the INA228 block and in the design doc: "an INA228 reset ends the session anyway" held only when the ESP reset too.
  - **#6, diagnostics.** "Reset Reason" (ESPHome `debug`) and "Uptime".
  - Design: FW-4, FW-9, States, O4, T9 and the revision history; **T16 added**, joining the list re-run after any firmware edit. The new ESPHome facts were read at 2026.10.0, the add-on's version.

### Fixed
- `Top-Off-Charger/firmware/top-off-charger.yaml` V0.4 **compiles**, the first time any version of it has been validated (owner, 2026-10-22). `esphome config` on 2026.10.0, the Device Builder add-on's version, failed on all four INA228 sub-sensors: since V0.1 they had no `name:`, and the INA2xx schema reads a dict without one as the name itself (the same code is in 2026.8.2). They now have names ending "Raw" and stay `internal`, so HA gets no new entities (R13 note at the INA228 block). After that: config valid, then a real compile with `main.cpp.obj` at 0 errors and 0 warnings and `firmware.ota.bin` built. RAM is 33.2 % [M: 106,776 of 321,296 bytes, compile log] and flash 52.4 % [M: 961,086 of 1,835,008 bytes]. A planted lambda fault failed the same build. Still a draft: T1–T16 have not been run, and the V0.1–V0.3 components have not been source-read at 2026.10.0 (design O4).
- `Top-Off-Charger/firmware/top-off-charger.yaml` V0.3, still a draft and **not validated**. If Start and Stop reached the control tick together, V0.2 started the session and dropped the Stop, logging "Stop ignored: no session running" for a session that had just begun. Stop now wins: the Start is cancelled and the switch never closes (R13 note at the site). The HA controls stay three separate buttons, Start, Stop and Acknowledge (owner). Stop ends the session with its record kept as "stopped: user"; there is no pause/resume. Design doc O4 and its status line updated; no spec change.

---

## [2026-10-16] — 2026-10-16

### Changed
- `README.md` rewritten for the system as it now runs. That means the N100DC host on the 18 V U3V70A boost (since 2026-08-29), the UPS-Monitor-THT Rev 1 PCB with firmware V1.20, the 2026-08-31 and 2026-09-15 reports, and the planned top-off charger (rev 0.10). It now opens with the 2026-09-15 capacity shortfall, 2.5331 Ah / 31.821 Wh onset to LVD [M], and the unattended-recovery gap. Figures are tagged [M]/[S]/[D]/[I], with a legend at the top. Documents from before August 2026 are labelled as describing the HA Green build. Claims retired:
  - the "Runtime 3.6 hours" and "Status Complete" badges, and the text's "~3.6 hours" at 14.9 W. These were May 2026 figures on the pre-boost load;
  - "Accessible capacity 4.18 Ah / 53.3 Wh" and the capacity-zone table, also May 2026;
  - "No DC-DC converter is used", false since the boost was fitted;
  - recharge "tapering to CV float over approximately 10–15 minutes". On 2026-09-15 the bus took 39 min 25 s to re-cross 13.15 V [D, 11:00:13.67 → 11:39:39], and 0.792 A [M] was still flowing at the report cutoff, 51 min 49 s after charge current was first seen [D, 11:00:13.67 → 11:52:03];
  - the 10–20 year battery lifespan in Key Specifications, a calendar-aging projection made before the shortfall;
  - graceful shutdown described as "< 12.2V for 1 min". It fires on the first of `cliff_imminent`, the 12.40 V warning or runtime < 8 min. 12.20 V is the critical-shutdown fallback.
- The 13 `docs/*.md` files each open with a dated currency note. It says the document describes the March 2026 HA Green build, gives what has changed since (the INA260 monitor, the N100DC host on the 18 V boost, today's load and the 2026-09-15 capacity result), and names what in that document no longer holds. Their bodies are unchanged. `docs/UPS_Final_Report.pdf` and `docs/ups_full_discharge_cycle_r6400.html`, charts of the March commissioning cycle, were linked from nowhere; the README now lists them.
- `HA Automation/README_HA_UPS_Integration.md` rewritten for the `ups_*_v3` chain now in service: the entities and their firmware conditions, the five automations and their guards, and what the test record shows about them. The automation YAML is linked by id at a pinned home-assistant-config commit, not copied (R10), and the notify service is a placeholder. The March 2026 version, which documented the retired Shelly-era `ups_*_v2` chain, is in git history. The README now lists the file under Current.
- `CITATION.cff`: the title now matches the README, `version` and `date-released` are 2026-10-16, and the keyword `shelly` is replaced by `esphome`, `INA260`, `coulomb counting` and `boost converter`. The abstract described the HA Green build, its "8+ hour runtime" and the Shelly monitoring. It now describes the system as it runs and quotes no performance figures.

### Removed
- `boost-subsystem-design.md` at the repo root. It was a byte-identical second copy of `UPS-Monitor/boost-subsystem-design.md`, which the top-off design and the 2026-08-31 report cite. The README's three links now point there.
- `UPS-Monitor/UPS_SurvivalSleep_Design_Summary_v11.md`. v12 supersedes it ("Added since v11") and nothing linked to it. It remains in git history.
- The UPS-MONITOR-V2 SMD board (ESP32-C3-MINI-1, TI INA228, AP63203 buck). It will not be built. Removed: `UPS-Monitor-Design-Brief-Rev3.1.md`, `Firmware_README.md`, `Test_Spec_UPS_Monitor.txt`, `UPS-MONITOR-V2-Rev3-final_reworked.kicad_pcb`, the `UPS-MONITOR-V2-*` BOM and CPL, and the `UPS-Monitor/.history` gitlink. That gitlink pointed at an unpublished nested repository holding a snapshot of the V2 design files. Also removed are the README's "Not deployed: UPS-MONITOR-V2" section and a parenthetical in survival-sleep v12 tying the next PCB revision to "the INA228/V2 direction". The UPS-Monitor-THT Rev 1 board is the only UPS monitor. "V2 board" in the top-off design is a different board: the battery-bank monitor's V2 Rev 1.1, from the Lifepo4-Battery-Banks project.
- `docs/CHANGELOG.md`, a second changelog (R10). Six of its entries were identical to this file's. Its one unique entry, [2026-03-10], and the matching Version History row moved here unchanged. Its Pending list was the stale one this file replaced.

### Fixed
- `README.md`: the 2026-04-05 and 2026-05-06 report links pointed into `docs/`; the reports are in `reports/`. The 06-18, 08-31 and 09-15 reports, the boost design, the monitor firmware and PCB, and the 09-15 data set were not linked at all. All relative links and anchors now resolve [M, checked against `git ls-files`].
- `README.md`: the "<1 ms" switchover is labelled as the ideal diode's design value. The 5 s telemetry cannot measure it.
- Top-off Open Item O7. Eight places in five `docs/` files (component-selection, design-rationale, safety, specifications, supplemental-analysis) gave 14.4–14.6 V as the Cyclenbatt BMS over-voltage cutoff. The label gives that range as the charge voltage [owner, 2026-09-21], and nothing in the repo gives the cutoff. A dated correction now follows each place; the original text is unchanged.

---

## [2026-10-08] — 2026-10-08

### Added
- `Top-Off-Charger/pcb/Top Off Charger- Oct 2026.pcb-eval.json` (35c07cc): this board's profile for the Tools repo's pcb-eval tools (netdrop, gnd_drop, dump, tracknet). Since Tools 077054a those tools hold no board's pads and refuse a board without a profile. It names the pads they held until 2026-10-08. Run on this board with no flag, they print the same figures as before apart from the profile line (whole GND pour 1.9645 mΩ [M, h = 0.1 mm]).

### Changed
- `Top-Off-Charger/pcb/`: the owner's 2026-10-08 11:00:58 save, rev 0.8, replaces the 17:09:17 one (e27eeab). VIN+ is re-routed on B.Cu and the power path is wider; TB1 moved 4.5 mm down so its labels can be read with U4 seated; the LED is on the left edge. All checks ran on the 10:48:22 save; the 11:00 save adds only U1's 3D models and its DRC set is identical. DRC 0 errors / 34 warnings / 0 unconnected [M, kicad-cli DRC with the board's own rules]. Schematic parity did not run (no schematic).
- `Top-Off-Charger/top-off-charger-design.md` rev 0.8 (e27eeab): §6.4's charge-path track resistance 37.33 → 12.17 mΩ [D, 2-D solve, §6.4]; §5.1 and §5.5 for the TB1 and LED moves, with the polarity table rewritten; §7, §7.3 and §7.4 for the rev 0.8 gate verdicts, pour and Kelvin figures, and an R13 record of a review session's 2026-10-06 edits to the board. O12 and O15 closed; O11, O13, O14 and O16 revised. The Gerbers are still to be exported (O11). §7 also gives the LF sha256 git stores for each board file beside the CRLF one KiCad writes (1ef6daa).

### Fixed
- `Top-Off-Charger/pcb/gnd_drop.py` (2389987): from the 2026-10-07 19:09 save on, TB2-2's enlarged pad covers the net tie's GND pad, and the tie's per-pad line read another node's voltage. It printed a Kelvin residual of 0.24–0.26 mΩ [D, false] where the solve gives 0.0000. A pad that loses all its copper to a later pad is now numbered last, and a pad left with no node is refused (O16(b)). Saves from 2026-10-06 15:16 to 22:29 give the same per-pad values as before [M, both scripts on all 17 saves, `--h 0.1`].
- R13, 2026-10-08: e27eeab, 1ef6daa and 2389987 shipped without these entries. They were added afterwards, in a commit of their own.

### Removed
- `Top-Off-Charger/pcb/gnd_drop.py`: moved to the Tools repo as `pcb-eval/solve/gnd_drop.py` (Tools cefe8a0, byte-identical to 2389987), with the other board review tools. Since Tools e6c198f the board file is a required argument; its default was the board beside the script. Design doc §7.3 and §7.4 point there.

---

## [2026-10-06] — 2026-10-06

### Changed
- `Top-Off-Charger/pcb/`: the owner's re-laid board, `Top Off Charger- Oct 2026.kicad_pcb` (saved 2026-10-06 15:16:19; 29.5 × 78 mm, was 31.5 × 95), and its `.kicad_pro` replace v7. The `.kicad_pro` differs only in the default pad width for new pads and the last plot path, so the design rules are unchanged. DRC gives 0 errors, 26 warnings (all silk or library) and 0 unconnected; schematic parity did not run, as there is no schematic. The Gerbers have not been exported from this layout.
- `Top-Off-Charger/top-off-charger-design.md` rev 0.7, for that layout. TB1's pins are swapped, so the PSU's +V lands on the lower screw. The terminal blocks are named as Phoenix 5442756 (O9 closed). The LED moved and turned 180°, XIAO D6/D7 became unplated holes, and three signals moved to B.Cu. The assembly order is set for the parts under the modules. §7.3 compares the electrical figures with rev 0.6, including what the B.Cu tracks cost the ground pour. Its §15 lists the changes.
- `Top-Off-Charger/pcb/`: the owner's 17:09:17 save of the same board replaces the 15:16:19 one. It adds a Kelvin GND: U2 pin 2 moves to a new net, GND_SENSE, joined to GND at TB2-2's pad by a net tie and a 0.5 mm track. DRC is unchanged: 0 errors, 26 warnings and 0 unconnected, the same 26 entries. The `.kicad_pro` differs only in the default size and drill of new pads.
- `Top-Off-Charger/top-off-charger-design.md`, still rev 0.7: the Kelvin GND takes the VBUS offset from 1.37–1.39 mV to ≤ 0.20 mV at 3.64 A (§5, §7.3). The lead is 24–30 in (owner), so §6.4's example now drops 58–73 mV at 3.64 A, not 146. New §7.4: the improvement study (Kelvin GND, a wider VIN+, 2 oz copper, a narrower +3V3, remote sense, a B.Cu VIN+), and the baseline and method for evaluating the owner's planned B.Cu VIN+ re-route (O15). O16 records the net tie's `REF**` reference and `gnd_drop.py` skipping R_shared without saying so.

### Fixed
- `Top-Off-Charger/top-off-charger-design.md` §7.3 and T10: the pour check probed TB2-2's screw. That adds the terminal's own clamp-to-pin drop, which is not measured and could trip the 1.5 mV threshold on a sound board. It now probes the solder joints, with new figures (R13 note at the site).
- `Top-Off-Charger/pcb/gnd_drop.py`: it took pad 2 of each terminal block as the GND pads. On the rev 0.7 board TB1's GND is pad 1, so it stopped with "expected two terminal-block GND pads". It now finds TB2's and TB1's GND pads by reference and net (R13 note at the site). `--self-test` adds a third direction: a board with no TB2 must be refused. Re-run on rev 0.6's v7, it reproduces the doc's rev 0.6 figures exactly.

---

## [2026-10-03] — 2026-10-03

### Added
- `Top-Off-Charger/pcb/`: the owner's charger board, `Top Off Charger- Oct 2026.kicad_pcb` (KiCad 10, v7 saved 2026-10-03 22:42:18), and its `.kicad_pro` design rules. DRC with those rules gives 0 errors, 26 warnings (all silk or library) and 0 unconnected. Schematic parity did not run, as there is no schematic. The `.kicad_prl` (per-user view state) is not committed, and the Gerbers are not exported yet.
- `Top-Off-Charger/pcb/gnd_drop.py`: a finite-difference solver for the voltage drop across the GND pour, which the design doc's §7.3 uses. `--self-test` checks it against a uniform strip with an exact answer and confirms that a pour cut in two is refused.

### Changed
- `Top-Off-Charger/top-off-charger-design.md` rev 0.6: a purpose-built board (§7) replaces the reuse of the V2 board and the lever nuts. Screw terminals TB1/TB2 and board copper replace most of the loose wiring. The status LED moves to GPIO3 (D1), on a 3 mm footprint, with a call-out for which leg goes in which pad (§5.5). Other additions: staged first power (§5.4), a ground-pour drop analysis (§7.3, falsified by T10) and the board's parts (§13). T7 now holds SDA to GND instead of unplugging the INA228. Open items O11–O14 are new. Rev 0.5 had no CHANGELOG entry; this one does not backfill it.

---

## [2026-09-21] — 2026-09-21

### Added
- `Top-Off-Charger/top-off-charger-design.md` rev 0.3: a pre-build design for a bench top-off / top-balance charger for the Cyclenbatt, which is removed from the UPS for each session. Moved from `Lifepo4-Battery-Banks/Top-Off Charger/` (rev 0.2, `680caed`) and scoped to this pack only. It includes from/to wiring tables with Wago splice nodes. Nothing is built, and the firmware is not written.

### Changed
- `Top-Off-Charger/top-off-charger-design.md` rev 0.4: the series resistor Rs is withdrawn, so GPIO4 drives the switch's ON pin directly. A continuity check before first power and a 5 mA pin drive strength take over Rs's job. The pin-leakage figure is corrected (R13).

---

## [2026-03-10] — 2026-03-10

### Added
- Ventilation holes documented in supplemental-analysis.md: 3 × ¼″ intake (low, PSU wall) + 3 × ¼″ exhaust (high, BP-65 wall)
- Chimney airflow analysis: holes contribute ~0.05W cooling (~1.5% of 3.5W load) — wall conduction dominates at this heat level; ΔT unchanged at ~2.8°C
- IP65 → IP4X rating note added (holes compromise water-jet resistance; non-issue for indoor floor installation)
- Bare wall warts baseline added to cost-analysis.md: ~$41/yr / ~$410 over 10 years; DIY UPS adds only ~$5/yr vs doing nothing
- Battery longevity analysis added to supplemental-analysis.md: 1–2%/yr calendar aging → 10–20 year realistic lifespan at 13.3V float, 63–75°F

### Changed
- **PSU model corrected throughout:** LRS-100-12 → HDR-60-12 (all docs, README, block diagram, datasheet link)
- **Adapter efficiency methodology corrected:** 82.5% assumed → actual measured efficiencies (XB7: 88% DoE Level VI confirmed from adapter label NBC56B120460VU; HA Green: 85% assumed, not characterized)
- **DC load figures corrected:** 13.7W → 14.5W DC typical (XB7 12.9W + HA Green 1.1W + Shelly 0.5W + BP-65 0.018W)
- **Kill-a-Watt measurement updated:** final combined window 2.538 kWh / 158.8 hr = 16.0W avg, 23.0W peak (6 days 14h 50min); average confirmed stable across all measurement windows
- **XB7 standalone measurement note:** reformatted to consistent kWh/hr style: 1.066 kWh / 72.4 hr = 14.7W avg
- **Voltage envelope corrected:** 11.74–13.26V → 11.71–13.11V (2A worst-case) throughout all docs
- **Runtime corrected:** 8.2h → 7.8h (112.5Wh ÷ 14.5W DC); AC-based reference 7.0h added to footnotes
- **Battery lifespan updated:** 7–10 years → 10–20 years throughout all docs
- **Annual electricity corrected:** $41/yr → $46/yr (14.5W DC ÷ 81% PSU efficiency × 8760h × $0.29/kWh)
- **BOM corrected:** 2-in-4-out terminal block replaced with Wago 221-415 lever nuts (10-pack); cost unchanged
- **Voltage drop analysis:** terminal blocks + butt splice → Wago lever nuts; Path 1 segment count corrected to 6; total resistance 40mΩ → 47.1mΩ; currents updated to 1.2A typical / 2.0A worst-case
- **Peak power updated:** 21.5W → 23.0W AC peak (measured); 19.5W → 20.2W DC peak (derived)
- **Thermal analysis:** heat load updated 2.1W → 3.5W; ΔT 1.7°C → 2.8°C; PSU efficiency at operating point corrected to 81%
- **README status:** components ordered/received ✓; combined measurement ✓; separate HA Green baseline item removed; build in progress
- **10-year cost comparison:** DIY total updated ~$654 → ~$714; BE600M1 price corrected $75 → $85; honest context updated to "roughly the same cost"

---

## [2026-03-06c] — 2026-03-06

### Changed
- Corrected total system load: ~13.8W → ~13.7W (13.17 + 0.50 + 0.02 = 13.69W)
- Clarified that DC values are estimates based on 82.5% assumed adapter efficiency
- Added "AC Measured" column to README performance table
- Updated terminology: "measured" → "estimated" for DC power values

---

## [2026-03-06b] — 2026-03-06

### Changed
- Updated combined power measurement: 74.1h test, 1.182 kWh, 15.96W AC / 13.17W DC
- Added peak load measurement: 21.4W AC / 17.66W DC
- Updated total system load estimate: ~13.7W DC (combined + Shelly + BP-65)
- Updated documentation in specs, design-rationale, supplemental-analysis

---

## [2026-03-06] — 2026-03-06

### Added
- Badges to README (license, status, runtime, switchover)
- Related Projects section linking to companion repositories
- CHANGELOG.md for version tracking

### Changed
- README header formatting with centered badges

---

## [2026-03-01] — 2026-03-01

### Added
- Combined system power measurement (13.68W DC typical)
- Extended power testing documentation

### Changed
- Updated runtime calculation based on combined load testing

---

## [2026-02-15] — 2026-02-15

### Added
- HA Green power measurement (0.73W DC typical, 2.56W DC peak)
- XB7 modem power measurement (12.14W DC typical, 16.75W DC peak)
- Kill-a-Watt testing methodology documentation

---

## [2026-01-15] — 2026-01-15

### Added
- Initial repository creation
- Complete design documentation
- Bill of materials with vendor links
- Wiring diagrams and specifications
- Design rationale and cost analysis
- Safety procedures
- Voltage drop analysis
- Thermal budget and FMEA
- System architecture diagrams

### Established
- MIT license
- Documentation structure in `/docs/`

---

## Version History Notes

This project uses date-based versioning (`YYYY-MM-DD`) based on significant milestones.

| Version | Milestone |
|:--------|:----------|
| 2026-03-10 | Build complete; all measurements finalized; documentation corrected |
| 2026-03-06 | README badges and cross-links added |
| 2026-03-01 | Combined system power testing complete |
| 2026-02-15 | Individual device power measurements |
| 2026-01-15 | Initial design documentation |
