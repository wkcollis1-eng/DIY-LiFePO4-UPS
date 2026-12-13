# Top-Off Charger — Bank Hold (Profile P2): Proposed Design Edits

**Applies to:** [`top-off-charger-design.md`](top-off-charger-design.md) rev 0.24 and [`firmware/top-off-charger.yaml`](firmware/top-off-charger.yaml) V0.8.
**Purpose:** list every edit needed to add back the deferred **500 Ah bank hold** (design §2, "Deferred"), so that the charger can top-off/hold the 12 V 500 Ah bank after a bulk charge on the LiTime 80 A.
**Status:** **proposed, 2026-12-12. Nothing here is applied.** The design doc, the firmware and the board are unchanged. When the owner accepts these edits (with the decisions in §9), they become design rev 0.25 and a firmware V0.9 draft, gated as usual (design §9, `esp-firmware-validation`).
**Review, 2026-12-12 (same day):** a check against the bank monitor's 2 s data (bank repo and InfluxDB) found that the start window §4.3 proposes is open for **8 to 56 s** after the LiTime stops, on three charges (§4.3a). As first written, §6 would have been refused at Start every time, and no hand-off a person can do meets 8 s. §4.3a, §4.8, §6, D5, O31 and O33 now carry that. Other additions are marked *(review)* where they appear.
**Second review, 2026-12-12:** a direct read of the raw InfluxDB rows for the same three charges found that **in CV the bank's bus voltage is the LiTime's source line**, V = intercept − R × I, with the intercept at 14.618–14.629 V and R at 5.42–6.36 mΩ [M, n = 3, §4.3a]. So the 14.58 V peak is that line at the cutoff current, not a voltage the bank chose, and the bank repo's "183 mV pk-pk balancing" above 14.4 V is mostly the current's taper times R [D]. During the taper the current also steps up by 7–14 A about once a minute, starting near 14.52 V [M, n = 2 charges]: candidate, a drop-in's BMS cycling on a cell overvoltage [I] (O33). On 09-30 the CV phase lasted about 2 min, not 18. RQ-13, §4.3, §4.3a, §4.4, §4.5, §6, T11-P2, O33 and §11 carry this, marked *(review 2)*.
**Decisions, 2026-12-13 (owner):** D1 = A, D2 = one 14.58 V ceiling, D3 = A, D4 = 9 h / 10 h for the first session with a 24 h ceiling, D5 = B (§9). D4 was reworked before it was decided: the 10 Ah pack never reached a tail floor in repeated holds (owner; design §11.1–11.2), so the suggestion that the tail trend set later hold lengths is withdrawn (§4.5). The decisions are recorded here only. The design doc, the firmware and the board are still unchanged, and the blocking items in §8 still block.
**Firmware draft, 2026-12-13:** [`firmware/top-off-charger-v0.10-p2-draft.yaml`](firmware/top-off-charger-v0.10-p2-draft.yaml) is **V0.10 DRAFT**, which applies §4 with D1–D5. It is numbered V0.10, not V0.9 as §8 says, because the charger already runs V0.9 B, and it is built on V0.9 B. `firmware/top-off-charger.yaml` here is still V0.8. **It is not flashed and not bench-tested, and the §8 blockers still block.**

How it was gated:
- **Compile:** ESPHome 2026.11.3 builds it with 0 errors and 0 compiler warnings. A planted lambda error fails that same build.
- **Host replay:** 73 tests pass on the real lambdas, and all 20 planted faults are caught.
- **P1 unchanged:** on 16 replay streams, P1 behaves exactly as V0.9 B does with the 14.58 V ceiling.

It departs from this doc in four places, each explained in its header entry (V0.10 items 2–6):
- (a) **Armed start:** it qualifies on VBUS ≥ 14.55 V for 2 s, not on "above `v_start_max`". On 07-16 the taper steps began from 14.3828 and 14.4482 V [M], which would have qualified at the wrong time.
- (b) **Start above 14.58 V is refused**, as V0.9 B already does, not FAULT as §4.8 says.
- (c) **A separate `v_bus_floor` of 10.0 V** stops a charge. P2's 14.30 V `v_start_min` is used only to gate Start, because that value would FAULT in the PSU's CC phase.
- (d) **In P2, a BMS trip or an open path ends with "charge path open"** (§4.4).

The replay builds §4.3a's three stop edges from its table values. It does not use the recorded 2 s rows, which §4.8 asks for.
Six P2 values are PLACEHOLDERS: `p2_v_start_min`, `p2_bms_i_dead`, `p2_bms_open_max_s`, `p2_arm_hi`, `arm_hi_s` and `t_arm_s`.
**Author:** William Collis (draft prepared with Claude)

Provenance tags follow the design doc's convention: **[M]** measured, **[S]** spec (document + page), **[D]** derived (formula shown), **[I]** inferred (with its falsifier). "Bank repo" means [`Lifepo4-Battery-Banks`](https://github.com/wkcollis1-eng/Lifepo4-Battery-Banks).

---

## 0. Summary

| Area | Change | Where |
|---|---|---|
| Board, PSU, switch, ideal diode, INA228 shunt | **None** | §1 |
| Battery connection | New permanent bank pigtail with a **KLKD005** at the + busbar; − on the **load side** of the bank shunt; a mating interface (owner's choice) | §2 |
| Requirements | RQ-8 reinstated; RQ-5 and RQ-9/RQ-11 restated for the bank; new RQ-13 (bank ceiling) and RQ-14 (sole source) | §3 |
| Firmware | FW-2 reinstated as a profile select (P1 UPS, P2 bank); P2 values for FW-3, FW-4, FW-5, FW-6, FW-9, FW-14 | §4 |
| Bank monitor | Decide how a hold's end is treated by the bank monitor's FULL CHARGE event | §5 |
| Procedure | §10.3 rewritten | §6 |
| Tests | P2 runs of T0, T4, T11, T15, T17a, T17b | §7 |
| Start window | **Measured at 8 to 56 s wide** after the LiTime stops [M, n = 3]; the start must be the firmware's (armed start, owner decision D5) | §4.3a, §6 |
| Open items | O24–O34 | §8 |

Of rev 0.24 §2's four preconditions for the bank, **one is already met**: the bank report's ledger fix. Bank monitor V1.28 sources SOC from the INA228 CHARGE register with no deadband [S: bank repo `INA228 Monitor/battery-bank-monitor.yaml` header, V1.28 (c)], which is remedy 3 of the 08-26 report's §6.5 [S: bank repo `reports/LiFePO4_Report_2026-08-26.md` §6.5]. Two versions matter, so confirm both before the first P2 session (O28). The ledger precondition needs V1.28 or later on the device. §5's description of the FULL CHARGE events was read from V1.32, so it holds only if the device runs V1.32; on any other version, re-read §5 against that version's YAML. *(review: this paragraph said "V1.32 (or later)" and O28 said "V1.28 or later")* HA does not show which it is: `sensor.battery_bank_monitor_esphome_version` reads "2026.11.2 (config hash 0x7a410d0d, built 2026-12-05 19:52:41 -0500)" [M, HA `/api/states`, 2026-12-12], which is the ESPHome version and the build, not the YAML's V-number.

---

## 1. What does not change

- **PSU HDR-30-15.** Its overload ceiling of 3.64 A [D, design §4.1] is 0.0073 C on 500 Ah [D: 3.64 ÷ 500], far inside anything the bank accepts. The PSU's own limit, RQ-12 (≤ 2.0 A except a transient ≤ t_ol), is the binding constraint, not the bank (§4.3 below).
- **#2814, #5382, D24V7F3, XIAO, LED, board copper.** The current through them is set by the PSU, not the battery, so every rating in design §4.2, §6.4 and §7 holds as written.
- **INA228 and its 15 mΩ shunt.** 3.64 A drops 55 mV [D, design §7], inside ±163.84 mV.
- **I_max = 5.0 A.** It is the Cyclenbatt's RQ-1. It cannot be reached through this PSU, so it is kept for both profiles.
- **The raw-VBUS ceiling argument** (design §9, "Voltage ceiling"). V_batt ≤ VBUS still holds because the ideal diode keeps I ≥ 0, so a longer lead to the bank changes R_series (reporting only) and never the trip.

---

## 2. Connection and fusing (design §5.3, §6)

### 2.1 Prospective fault current

**≥ 3.6 kA** [D: 13.3 V ÷ 3.73 mΩ = 3,566 A; 3.73 mΩ is the bank's 2-min DC-IR [M, bank repo `README.md` KPI table], which overstates the ohmic resistance, so this is a lower bound]. This is rev 0.2 §6.2's figure, carried forward. **It is a floor, not a ceiling.** The fuse must interrupt the *largest* prospective current, so §2.2's rating is only shown sufficient once the bank's **minimum** resistance is known (O29).

**What the bank must exceed** [D: R_min = V_max ÷ I_rating, with V_max = 14.6 V, the LiTime's setpoint, above the 14.5842 V measured peak]:

| Rating to rely on | Bank ohmic resistance needed | Per drop-in, five in parallel, equal [I] |
|---|---|---|
| 10 kA DC (UL 248-19) | **≥ 1.46 mΩ** | ≥ 7.3 mΩ |
| 50 kA DC (UL 248-14) | ≥ 0.292 mΩ | ≥ 1.46 mΩ |

The measured 3.73 mΩ is 2.6× the 10 kA figure [D: 3.73 ÷ 1.46], but it is a 2-min DC-IR, which includes polarisation, so the ohmic part is smaller by an unknown amount [I; falsifier: method 2 below giving a first-millisecond ΔV ÷ ΔI equal to the 2-min figure]. The resistance of the busbar, the lug and the wire between the lug and the holder adds to R and only helps; it is not counted. **Until O29 closes, RQ-5 is not shown met for the bank, and P2 does not run.** Two ways to close it:

1. **Makers' figures:** each drop-in's published internal (AC or ohmic) resistance, combined in parallel. Mixed brands make this five datasheets (R16).
2. **Measurement:** a scope across the busbars through a known load step (the ~75 A heater step of the 08-26 report is one). The first-millisecond ΔV ÷ ΔI approximates the ohmic resistance [I: polarisation takes longer than ~1 ms to build; falsifier: no flat after the instantaneous drop].

The 5 A mini blade now on the charger lead **cannot serve the bank**. Its kit has no published interrupt rating (design §6.2, O2), and even a branded mini blade is typically rated around 1 kA DC [I: rev 0.2 used 1,000 A at 32 VDC for the ATC-5, from a distributor listing].

### 2.2 Bank fuse — Littelfuse KLKD005

| | |
|---|---|
| Part | **Littelfuse KLKD005**, 10 × 38 mm, fast-acting, 5 A, 600 V ac/dc |
| DC interrupting rating | **10 kA (UL 248-19); 50 kA (UL 248-14)** [S: Littelfuse KLKD datasheet, rev. 2022-11-14, p.2, "Specifications"]. Both are above the 3.6 kA floor; whether they are above the **maximum** depends on O29 (§2.1). Quote 10 kA, the lower figure |
| Holder | Inline 10 × 38 mm holder rated ≥ 5 A and ≥ the fuse's DC voltage class, with a maker's datasheet (R16) |
| Location | At the **+ busbar**, as close to the ring lug as the holder allows (design §6.1's rule) |

**Correction to rev 0.2:** its KLKD figure (50 kA at 600 VDC) was [I], from a distributor listing. The maker's datasheet now supports it as [S], and adds the lower UL 248-19 figure, 10 kA, which is the one to quote as the floor.

### 2.3 Pigtail (reinstated from rev 0.2 §5.2, §6.3)

| Conductor | From | Via | To | Wire |
|---|---|---|---|---|
| P2+ | Bank **positive busbar** stud, ring lug | KLKD005 holder, within inches of the lug | mating interface + | 16 AWG red |
| P2− | Bank **negative busbar, load side of the DROK shunt**, ring lug | — | mating interface − | 16 AWG black |

**Never land P2− on a battery − terminal or the battery side of the shunt.** That would hide the charge current from the bank monitor (RQ-8, §3). The pigtail stays installed and capped between sessions.

*(review, O32)* **The + busbar is always live:** there is no main disconnect, only the five drop-ins' 100 A terminal fuses [owner, 2026-12-12]. Landing P2+ on the stud is live work at the full prospective current of §2.1. Fit the pigtail with the KLKD005 **out of its holder**, land P2− first and P2+ last, and use insulated tools. Between sessions, the KLKD005 holder is the pigtail's only isolation point: pull the fuse before any work on the pigtail or the mating interface.

*(review)* "The DROK shunt" means the bank monitor's own shunt: the DROK panel meter is retired [bank repo 08-26 report §7.1], but its 200 A / 75 mV manganin shunt stays in the negative cable, low-side, as the INA228's 375 µΩ shunt [S: bank repo `INA228 Monitor/battery-bank-monitor-wiring-summary-v1_10.md`, header and parts table]. The busbar between battery − and that shunt is the battery side. On a shared stud, seat the heavy cable lugs against the busbar and stack the 16 AWG ring lug on top, so no bank current passes through the small lug.

### 2.4 Mating interface — owner decision D1

The charger lead today ends in the 5 A blade holder and insulated F2 QDs (design §5.3), made up again every session for the Cyclenbatt's tabs. The bank needs something else. Options:

| | A: keyed connector on the charger lead | B: second, bank-only lead |
|---|---|---|
| Build | XT60 (or equivalent, rated well above 5 A) at the charger end of the lead; a short **UPS adapter**: XT60 → 5 A blade → F2 QDs; the bank pigtail ends in the mating XT60 | Keep the UPS lead as is; build a second 16 AWG lead from TB2 to an XT60 that mates with the bank pigtail; only one lead on TB2 at a time |
| Polarity | Bank: keyed, so reversal is impossible at the permanent joint. UPS: still by procedure at the F2 tabs (RQ-6, unchanged) | Same |
| Cost | One more joint in the UPS path (more R_series, measured by T10) | Swapping leads on TB2 opens the enclosure every change |
| Recommended | **A** [I: fewer enclosure openings; the extra contact resistance is reporting-only; falsifier: T10 on the adapter path putting the UPS hold's R_series beyond what design §6.4 allows] | — |

*(review)* **Gender:** the side that is live when unmated takes the **female** (shrouded) XT60: the bank pigtail, and the pack end of the UPS adapter. The charger lead takes the male. The bank pigtail is live at all times behind the KLKD005, with ≥ 3.6 kA behind that (§2.1), so its exposed contacts are the ones to shroud.

### 2.5 Lead length

The charger already sits in the basement on its own circuit (design O21, "owner: the charger is on a different, unmetered basement circuit"), so the bank lead can be short. Any length is safe for the ceiling (§1). For R_series, extend design §6.4's worked example: each foot of 16 AWG out and back adds 8.03 mΩ [D: 2 × 4.016 mΩ/ft].

---

## 3. Requirements (design §3)

| ID | Change | Proposed text |
|---|---|---|
| RQ-5 | Restate | Add: **for the bank, the fuse is the KLKD005 at the + busbar (§2.2), rated 10 kA DC [S]. RQ-5 is met for P2 only once the bank's minimum ohmic resistance is shown ≥ 1.46 mΩ (§2.1, O29).** The ≥ 3.6 kA figure is a lower bound and cannot show it |
| RQ-7 | None | UPS-only; P2 does not touch the UPS bus |
| RQ-8 | **Reinstate** (withdrawn in rev 0.3) | Bank charge current is visible to the bank monitor: **P2− lands on the negative busbar, load side of the shunt** [rev 0.2, from the bank wiring summary v1.10 §4.1, §4.7] |
| RQ-9 / RQ-11 | Restate | "Met by siting" covers the bench. **For P2 the cells are the bank's, in the basement.** Confirm from the bank monitor's DS18B20 history that the bank stays above 32 °F through the coldest month, and record the minimum. No firmware check: HA stays out of the stop path. If the minimum comes within a few degrees of freezing, add a session-start check by hand (§6 step 3). *(review)* The limit to check against is the drop-ins' own minimum charge temperature, read off the same labels as O25. Some makers set it above 32 °F, so 32 °F is a floor, not the limit |
| RQ-10 | Split | P1: 14.4–14.6 V (Cyclenbatt label). **P2: at or below the lowest "max charge voltage" on the five drop-ins' labels, and at or below 14.58 V** (RQ-13). The labels are not yet read (O25) |
| **RQ-13** | **New** | **Bank ceiling: raw VBUS ≤ 14.58 V.** Basis: the LiTime's measured peak, 14.5842 V [M, bank repo 08-26 report §3, peak-voltage row], which is below the bank monitor's 14.80 V overvoltage threshold [S, `battery-bank-monitor.yaml` substitutions]. The hold must not exceed what the bank's own charger applies. *(review 2)* **The basis is weaker than it reads.** The 14.58 V is the LiTime's source line at its cutoff current [D: 14.6183 − 6.29 A × 5.424 mΩ = 14.584 V, 11-13 fit, §4.3a], so it is set by the lead's resistance and where the charger stops, not by the bank. And the current-step events of §4.3a begin at 14.52 V [M, n = 2: 14.5197 V on 11-13, 14.5238 V on 09-30], so the LiTime's peak may already sit above a cell's limit (O33). 14.58 V stays the FAULT ceiling until O25 and O33 answer; whether to lower it (14.50 V would keep 68 mV over V_SET [D: 14.50 − 14.432]) waits for that [M], not for the [I] |
| **RQ-14** | **New** | **The charger is the bank's only source during a session:** the LiTime is unplugged and the inverter is off. Met by procedure (§6). *(review)* With D5 = B the LiTime is unplugged just after Start, not before it (§4.3a). Why: a LiTime left connected that resumes charging at its 14.6 V setpoint [S: bank repo 08-26 report §3; I: that it resumes at all, falsifier: the LiTime manual] would take VBUS past RQ-13 (a FAULT, safe direction) or hold the bank above the PSU so the diode blocks, and an inverter's idle draw would bury FW-14's floor. *(review)* While the PSU holds the bus above the bank, the PSU also serves any inverter load, so an inverter left on with a load takes the PSU into its CC band and FW-4's overload stop. **The unattended moment:** for the whole session (up to T_max plus the set-up of §6) the bank backs up nothing, because the inverter is off. If mains fails, the PSU dies with it, the board loses power, and the session ends as FAULT "reset during a session" on restore (FW-9). The bank is then left as it was, inverter still off, until the owner returns. The owner should decide whether that window is acceptable (D5). Whether the LiTime resumes on its own is partly answered: after each of three stops it delivered nothing for 40 to 69 min, to the end of the data read [M, n = 3, §4.3a: current −0.01 to −0.03 A, which is the monitor's draw]. Whether it was still plugged in then is the owner's fact |

---

## 4. Firmware (design §9)

### 4.1 FW-2 — profile select (reinstated)

- `select` entity **Profile**: `P1 UPS 10 Ah`, `P2 Bank 500 Ah`. **Resets to P1 at every boot** (rev 0.2), so P2 is always a deliberate choice.
- It can be changed **only in IDLE**. In CHARGING, DONE or FAULT a change is refused and logged; an Acknowledge returns to IDLE first.
- The profile in force is **snapshotted at Start** into the session, and every check in the session reads the snapshot, never the live select.
- The profile is published and written into the restored session record (FW-9).

### 4.2 Parameters by profile

P1 values are V0.8's, unchanged. P2 values marked **PLACEHOLDER** are set from T11-P2 (§7).

| Substitution | FW | P1 (V0.8) | **P2 (proposed)** | P2 basis |
|---|---|---|---|---|
| `v_ceiling` | FW-4 | 14.60 | **14.58** | RQ-13. Margin to the held VBUS: 14.58 − 14.4322 = 148 mV [D; S17's VBUS, M], against P1's 168 mV [D] |
| `v_start_min` | FW-3 | 10.0 | **14.30 PLACEHOLDER** | §4.3. Confines Start to a bank fresh off the LiTime's absorb |
| `v_start_max` | FW-3 | 14.40 | 14.40 | As P1: a bank resting above what the PSU pushes blocks the diode |
| `v_hold` | FW-6 | 14.38 | 14.38 | As P1; recheck at T11-P2 against the bank's tail drop |
| `i_max` | FW-4 | 5.0 | 5.0 | §1 |
| `i_overload`, `t_ol_s` | FW-4 | 2.0 A, 300 s | 2.0 A, 300 s | RQ-12 is the PSU's, so it does not change with the battery |
| `t_hold_s`, `t_max_s` | FW-6, FW-4 | 9 h, 10 h | **9 h, 10 h** for the first session; no P2 session beyond a 24 h T_max | D4, owner 2026-12-13 (§4.5) |
| `bms_i_from` | FW-5 | 0.100 A | 0.100 A | §4.4 |
| `bms_i_dead` | FW-5 | 0.020 mA | **1.0 mA PLACEHOLDER** | §4.4 |
| `bms_open_max_s` | FW-5 | 300 s | **30 s PLACEHOLDER** | §4.4 |
| `i_off_floor` | FW-13 | 0.050 mA | 0.050 mA | Instrument property, not the pack's: with the switch OFF the shunt carries 0 A for either pack (design FW-13's argument) |

**Optional simplification — owner decision D2: one ceiling, 14.58 V, for both profiles.** It removes the only hazardous mis-selection (P1 on the bank, §4.6) at the cost of 20 mV of P1's false-trip margin [D: 168 − 148 mV]. S5's hold sat at 14.4027 V [M] and S17's at 14.4322 V [M], both well inside 14.58 V.

### 4.3 FW-3 and FW-4 on the bank: the start window and the overload stop

**Uncertainty first: the figures below are estimates, not bounds** [I; falsifier: the first P2 session's opening current]. Their errors run both ways. The unmeasured contact, fuse and TB2 resistances and the bank's polarisation would lower the current. The 3.73 mΩ DC-IR overstates the bank's ohmic resistance (§2.1), which would raise it. **The only firm bound is the PSU's: ≤ 3.64 A at any pack voltage FW-3 admits** [D, design §4.1].

Current at Start ≈ (VBUS_held − OCV_bank) ÷ R_down, where R_down is everything after the VBUS sense point [D]:

- R_down = 15 mΩ (shunt [S, Adafruit #5832]) + 2.36 mΩ (VIN− track, rev 0.8 [D, design §6.4]) + 3.73 mΩ (bank DC-IR [M]) + R_lead = **21.09 mΩ + R_lead** [D].
- R_lead at design §6.4's 24–30 in is 16.1–20.1 mΩ [D], so R_down = **37.2–41.2 mΩ**. A 5 ft lead (10 ft of conductor, out and back, 40.2 mΩ) gives 61.2 mΩ [D: 21.09 + 10 × 4.016]. *(review: this read "10 ft out and back (40 mΩ) … 61.1 mΩ"; the currents below are unchanged at 3 significant figures)*
- With VBUS held at 14.432 V [M, S17], **2.0 A needs OCV ≥ 14.432 − 2.0 × R_down = 14.358 V (short lead) or 14.310 V (10 ft)** [D].
- At OCV 14.30 V: 3.55 A, 3.20 A, 2.16 A for the three R_down values [D]. The first two are near or at the PSU's CC band (2.39–3.64 A [D, design §4.1]), so the PSU, not the bank, sets the current.
- At OCV 14.39 V: 1.13 A, 1.02 A, 0.69 A [D].
- **Sensitivity to the bank term:** with the bank's resistance taken as 0, the short lead gives R_down = 33.5 mΩ, and 2.0 A then needs OCV ≥ 14.365 V. At 14.30 V the estimate is 3.9 A, so the PSU's CC limit governs; at 14.39 V it is 1.26 A [D].

**So the overload stop is the live question for P2, not the ceiling.** A bank started low in the window can draw above 2.0 A until its terminal voltage rises. Whether that lasts longer than the cumulative t_ol, 300 s, is T11-P2's first result. For comparison: the LiTime terminated at a **6.48 A** taper at 14.58 V [M, bank repo 08-26 report §3], about C/77 [D: 500 ÷ 6.48 = 77.2]. That was at 150 mV more drive than this PSU gives [D: 14.58 − 14.432]. *(review 2)* Measured at the bus, that is; the LiTime's own drive is about 14.62 V behind about 5.4 mΩ [M, §4.3a CV fits], so 14.58 V is what was left of it at the cutoff current.

**`v_start_min` P2 = 14.30 V (PLACEHOLDER)** does two jobs:

1. **It refuses a bank that did not finish on the LiTime,** or that has rested for days. The bank rests at about 13.35 V in stasis [M, bank README, 7.4 mA at 13.35 V]. Holding it at 14.43 V from there would run the PSU in overload until FW-4 stops it, which is the RQ-12 fault the P20 exists to avoid for P1.
2. **It bounds the start current** to the figures above.

If T11-P2 shows the overload stop firing at 14.30 V, raise `v_start_min`. **Do not raise `t_ol_s` for P2:** RQ-12 is the PSU's own rating [S, HDR-30-SPEC p.2].

### 4.3a The start window is open for 8 to 56 s *(review, 2026-12-12)*

**[M], n = 3 charges**, bank monitor VBUS and current. Sources:
- 07-16: 2 s rows in bank repo `data/ina228/events/charge_2026-07-16_litime_80A.csv`, with `data/ina228/stasis_ma60_2026-07-16_2026-08-26.csv.gz` (1-min means) for the later points.
- 09-30 and 11-13: InfluxDB, read through the owner's Grafana dashboard *Battery Bank - updated* (panels Voltage, Current and Temperature) on 2026-12-12, in 1 s buckets of the monitor's 2 s change-only rows.
- *Calibration:* the same read of 07-16 gives exactly the CSV's crossings below, and 14.068 V at 10 min. The HA history export holds only hourly means before 2026-11-28; its 07-16 means match the CSV time-weighted (61.31 A and 54.06 A [D]), so the clocks agree.

Time is measured from the stop edge, the first row under 0.5 A after the LiTime stops. Rows are about 2 s apart, so each time is ± 2 s.

| | 07-16 | 09-30 | 11-13 |
|---|---|---|---|
| Stop edge, UTC | 19:50:54 | 20:49:35 | 16:30:22 |
| Last charging row | 6.367 A, 14.5842 V | 7.130 A, 14.5846 V | 6.289 A, 14.5811 V |
| Current 5 min before the stop | 27.2 A | 78.7 A (13.78 V, still in bulk) | 17.0 A |
| First row ≥ 14.55 V before the stop | 110 s | 12 s | 222 s |
| Below 14.40 V (`v_start_max`) | 44 s | 6 s | 42 s |
| Below 14.30 V (P2 `v_start_min`) | 100 s | 14 s | 50 s |
| **Window, 14.40 → 14.30 V** | **56 s** | **8 s** | **8 s** |
| Below 14.20 V | 204 s | 44 s | 102 s |
| VBUS 10 min after the stop | 14.068 V | 13.948 V | 13.945 V |
| Largest 2 s fall in the first 15 min | 17 mV | **129 mV** (+4 to +6 s) | **49 mV** (+48 to +50 s; 93 mV over +46 to +50 s) |
| Battery Pack temperature | 70.6–72.7 °F | 67.2–69.1 °F | 61.9–63.4 °F |
| Current back above 0.5 A afterwards | none in 69 min | none in 40 min | none in 59 min |

So the window was **8 to 56 s** wide [M, n = 3], and nothing in three charges lets it be predicted. The bank report's two-exponential fit agrees that the window is short: its value at the stop edge is already 14.085 V [D: 13.3042 + 0.1699 + 0.6105, bank repo 08-26 report §5.1], because 1-min means do not resolve these first minutes.

The LiTime stopped at 6.3 to 7.1 A each time, but after 12 s to 222 s above 14.55 V. The stop looks like a current threshold, not a timed absorption [I; falsifier: a later stop above 8 A, or one after a fixed time whatever the current].

**The steps are not relaxation.** On 09-30 and 11-13, VBUS fell 93–129 mV within 2–4 s, with the bank shunt reading only the monitor's draw (−0.025 A). Something inside the bank changed state. Candidates [I]:
- a drop-in's BMS reconnecting after a cell-overvoltage cutoff, with the other four charging it through the busbars, which the bank shunt cannot see;
- a balancer switching.

*Falsifier:* clamp-meter readings on each drop-in's own lead across a stop edge. Current flowing between drop-ins at the step supports the first candidate; none rules it out. This is O33. If it is a BMS cutoff, the LiTime's 14.58 V peak is already tripping a cell, and RQ-13's ceiling and the §4.4 BMS-trip discussion both need it.

*(review 2)* **The same events show during the LiTime's taper, where the bank shunt can see them.** Raw 2 s InfluxDB rows, read directly on 2026-12-12 (not through the dashboard):
- **In CV the bus voltage is the LiTime's source line.** Least-squares fits of V on I through CV: V = 14.6286 − 6.355 mΩ × I (07-16, n = 525, R² 0.99960); 14.6242 − 5.466 mΩ (09-30, n = 62, R² 0.99998); 14.6183 − 5.424 mΩ (11-13, n = 414, R² 0.99968) [M]. Every step's dV/dI lies on the same line: −5.99 to −6.28 (07-16, 11 steps), −5.34 to −5.55 (09-30, 16), −5.21 to −5.32 mΩ (11-13, 12) [M]. A change in the charger would move V and I together along the bank's line instead, so the steps come from the bank [D].
- **The steps (11-13):** +7.1 to +12.3 A in one 2 s row at 16:23:58, 16:25:00, 16:26:02, 16:27:06, 16:28:18 and 16:29:40 UTC, gaps 62, 62, 64, 72 and 82 s, each followed 6–12 s later by a fall of 2.6–5.7 A [M, n = 6]. The first came from 18.35 A / 14.5197 V; on 09-30 from 18.25 A / 14.5238 V, with up-steps of +14.23 and +7.56 A [M]. 07-16 differs: first from 39.07 A / 14.3828 V, then 28.49 A / 14.4482 V, gaps 292 and 198 s [M].
- **Fit to the first candidate [I]:** a drop-in whose BMS has cut rests at a relaxed OCV; on reconnect it draws ~10 A until its high cell trips again within ~10 s, then stays off for ~50–70 s. A passive balancer bleeds tens of mA at most, which cannot make a 10 A step [I: the drop-ins' BMS models are not recorded, so no spec]. *Falsifier,* easier than the stop edge: clamp each drop-in's lead through the taper below about 20 A. One drop-in (or a few) at ~0 A between up-steps and carrying the ~10 A spike supports it; all five stepping together, or none reaching ~0 A, refutes it.
- **Not established:** which drop-in, whether the cycling balances anything, the cells' voltages, and why R fell by about 0.9 mΩ between 07-16 and 09-30 (n = 3).

**Limits.** Three charges, at 62–73 °F, all on the bank monitor's INA228, not the charger's. The offset between the two instruments' VBUS is unmeasured (T0-P2, §7). The raw rows end 2026-11-28 in HA's recorder; the Influx rows were read through a dashboard query, whose own aggregation is unknown, but they reproduce the 07-16 CSV exactly. *(review 2)* The direct raw read reproduces the table's last charging rows for 09-30 and 11-13 exactly (7.130 A / 14.5846 V; 6.289 A / 14.5811 V) [M], so for those rows the dashboard caveat is closed.

**What it changes:**

1. **§6 as first written is refused at Start.** Unplugging the LiTime, checking the temperature, mating, setting the timer and selecting P2 takes minutes. By 3.5 min the bank was under 14.20 V on all three charges, and FW-3 refuses below 14.30 V. The bank only falls further, so "wait until VBUS is inside the window" never ends.
2. **A person cannot meet the window.** Even set up in advance, a Start pressed after the unplug has 8 s (09-30, 11-13). Raising `v_start_max` to about 14.55 V moves the opening to the stop edge, but VBUS was under 14.30 V by 14 s on 09-30 [M]. A design that works only when someone reacts within 14 s fails the "no help coming" test.
3. **Lowering `v_start_min` to what a slow set-up reaches is not a fix.** At 10 min (13.95–14.07 V), §4.3's static estimate is 9.8–13.1 A [D: (14.432 − 14.068) ÷ 0.0372 and (14.432 − 13.945) ÷ 0.0372]. The PSU then sits in its CC band for as long as the bank takes to recover, against the 300 s cumulative `t_ol_s`. Nothing measured bounds that time.
4. **§4.3's current model does not fit a relaxing bank.** (VBUS − OCV) ÷ R_down treats the OCV as fixed. In the window it is falling, and on two of three charges it fell in a step. The current after Start is set by the charge the bank takes to stop that relaxation, which this model does not contain [I; falsifier: T11-P2's opening current and its first 5 min matching the static estimate within §4.3's spread].

**So the start must be the firmware's, not a person's.** The options are owner decision D5 (§9):

| | What | Cost |
|---|---|---|
| A | **Attended hand-off.** Set up during the LiTime's CV phase, leave the charger in IDLE, unplug the LiTime at the stop edge, press Start on Ready | **Fails on the data**: 8 s on two of three charges [M] |
| A2 | As A, with P2 `v_start_max` raised to about 14.55 V | **Fails on the data**: 14 s from the stop edge to under 14.30 V on 09-30 [M] |
| B | **Armed start (new FW-3 mode).** In P2, an Arm command while VBUS is above `v_start_max`. The firmware starts itself on the first tick at or below `v_start_max` (and at or above `v_start_min`), provided VBUS was above `v_start_max` for N s before it: a falling edge out of a charge. The control tick is 500 ms [S: `firmware/top-off-charger.yaml`, line 64 comment], against a shortest measured window of 8 ± 2 s. With no edge inside T_arm, the arm lapses to IDLE | The LiTime is still plugged in at Start. RQ-14 becomes "the LiTime has terminated and does not resume; unplug it after Start", with the 14.58 V ceiling as the backstop. It did not resume on any of three charges, in 40 to 69 min [M]. A new rule with no data behind it from the charger itself: needs its own replay cases, built from these three edges (§4.8). A step like 09-30's can carry VBUS from above 14.40 V to 14.34 V in one 2 s row; at a 500 ms tick it still lands inside the window |
| C | Lower `v_start_min` and accept CC operation | Breaks RQ-12's intent. Not recommended |

**What the PSU meets at an armed start.** The LiTime stopped at 6.3–7.1 A, but at 14.58 V; P2 holds 14.432 V, and the HDR-30-15 cannot deliver that current: it is rated 2 A / 30 W [S, HDR-30-SPEC p.2], and in overload it limits itself to 2.39–3.64 A [D, design §4.1]. The bank is still polarised when B starts it: on 07-16 it took 27.2 A at 14.456 V five minutes before the stop [M]. So expect the PSU in its CC band at Start, with VBUS below V_SET, until the bank's demand falls under 2.0 A [I; falsifier: T11-P2's opening current under 2.0 A]. The hazard is bounded by the PSU's own limit; the cost is a session ended by FW-4's 300 s overload stop. That time is what T11-P2 must measure first, at an armed start, not at a Start pressed on a rested bank. *(review 2)* **A reconnecting drop-in adds to it.** In the taper a reconnect drew 7–14 A extra from the LiTime [M, n = 2 charges, above]; from the HDR-30-15 the same event means CC operation (2.39–3.64 A) until that battery has charged back up, and every such episode is counted against the 300 s cumulative `t_ol_s`. At 11-13's pattern, about 10 s high in each ~60–80 s cycle, 300 s lasts about 30 cycles [D: 300 ÷ 10]. At the hold voltage the cycling probably does not occur, since 14.432 V is about 90 mV under the 14.52 V where it began [I; falsifier: T11-P2 showing CC excursions on a period near 1 min]. The armed start is the exposed moment: it fires at 14.40 V within seconds of the LiTime's stop, where §4.3a's steps show batteries reconnecting.

**Recommended, not decided: B.** A and A2 are kept only to record why they fail. Replay the three edges above through the armed-start logic before writing V0.9 (§4.8).

**A precondition that B shares with A and A2:** the charger in IDLE (switch OFF) stays mated to a bus the LiTime is driving at up to 14.58 V and 80 A. Before the first attempt, check this against design §6 and §7: the reverse blocking of the #5382 and #2814, the INA228's VBUS rating, and whether anything on the board is fed from the battery side. Until then it is unconfirmed.

### 4.4 FW-5 on the bank: an open-path detector, not a BMS-trip detector

Two facts change what FW-5 can see:

1. **Five BMSs in parallel.** When one drop-in's BMS cuts, the other four take its share, so the bus current steps down by roughly one battery's share and does not fall to zero [I: equal sharing assumed; falsifier: none from the bus, which cannot see inside the five drop-ins (bank repo standing caveat)]. FW-5's signature (a fall to ~0) therefore fires only if the **charge path** opens: the fuse, a lug or the connector. **All five opening is not detected:** see "Limit" below.
2. **The bank monitor's draw always flows through the charger's shunt during a hold.** The monitor is powered from the busbars [S, bank README, "What is drawing it"]. While the PSU holds the bus above the bank's rest, the PSU supplies the monitor. It draws 7.4 mA at 13.35 V, about 98.8 mW [D: 7.4 mA × 13.35 V], so about **6.85 mA at 14.432 V** [D: 98.8 mW ÷ 14.432 V; I: constant-power buck; falsifier: the charger's own floor at the start of T11-P2, before any cell is charging, reading nearer 7.4 mA (constant current) than 6.85 mA]. With the path intact, the charger's current therefore never falls below ~6.85 mA. With the path open it reads 0.

So for P2:

- **`bms_i_dead` = 1.0 mA (PLACEHOLDER).** It sits about 6.8× under the monitor floor [D: 6.85 ÷ 1.0] and about 230× above CHARGE's own 0.0043 mA noise [D: 1.0 ÷ 0.0043; noise from design FW-5, rev 0.24]. An intact path cannot read dead, so P1's false-cut problem (design FW-5, S22) does not arise.
- **`bms_open_max_s` = 30 s (PLACEHOLDER).** P1 waits 300 s because the Cyclenbatt's BMS reconnects on its own after 28 s to more than 122 s [M, design FW-5]. A P2 open is a fuse, a lug or a connector, which never reconnects on its own, so waiting longer buys nothing [I; falsifier: a P2 open that recovers by itself].
- **Fault text for P2:** "charge path open (fuse / lug / connector)". The "BMS trip" pair stays published, because it is still the before-and-after current.
- **Limit: all five BMSs open is not detected.** The busbars and the monitor stay connected, so the charger still carries the monitor's ~6.85 mA, above `bms_i_dead`. The session runs on and credits time at voltage with no battery taking charge, and can end in DONE. **Effect:** no cell is on the charger, so nothing is over-charged and the ceiling still holds; the cost is a session that did nothing, reported as DONE. Five simultaneous opens at 14.43 V would need every drop-in's BMS to trip [I: none has been seen at the LiTime's 14.58 V, falsifier: the bank monitor's history at absorb]. *(review 2)* That still holds for all five at once: on all three charges the current was still 6.3–7.1 A at the LiTime's stop [M, n = 3]. Single cuts, under §4.3a's [I], are seen at 14.52–14.58 V. **Candidate fix (O30):** set P2's `bms_i_dead` above the monitor floor, e.g. 10 mA, so the monitor alone reads dead. That is safe only if the cell-side tail stays well above zero through a whole hold, which T11-P2 must show first; otherwise it ends healthy sessions. A report-only cross-check from the bank monitor's shunt (cell-side current ≈ 0) can flag it after the fact, but HA stays out of the stop path.
- **Not attempted:** detecting one drop-in's cut from its step-down. That would be a new rule with no data behind it. *(review 2)* There is now bus data from the LiTime's taper (§4.3a: 7–14 A steps, about once a minute, under the [I]), but none at hold currents, where a drop-in's share is far smaller. FW-14's windows will show any such steps for analysis after the fact.

### 4.5 FW-6 on the bank: T_hold and T_max — owner decision D4

The Cyclenbatt's 9 h and 10 h came from its own tails (design FW-6) and do not carry over. What is known about the bank:

- The LiTime's own absorb showed **10.7 min of balancing activity**, 183 mV pk-pk [M, bank repo 08-26 report §3, n = 1 charge]. *(review 2)* **Most of that 183 mV is not balancing.** On the rows at or above 14.4 V, the current's swing times the lead resistance gives 189.1 mV [D: 29.75 A × 6.355 mΩ, 07-16], against 183.0 mV measured; 09-30 gives 178.1 against 177.1 mV, and 11-13 184.5 against 179.5 mV [D]. The voltage trace holds nothing about the batteries beyond what the current shows. What the current does show is §4.3a's steps [I: BMS cycling], not a measured balance current. The bank repo's claim is not corrected yet (owner's call).
- Design FW-6's sizing rule is hold time = imbalance ÷ bleed rate. Neither is known for the bank, and **this hold cannot measure the bleed rate.** The floor less the monitor's draw (FW-14, §4.7) is the aggregate current into five batteries: balancer bleed plus five BMS draws plus self-discharge, plus any cell still charging. It is an upper bound on the bleed [I; falsifier: a corrected floor below the five BMSs' published standby draw combined, which would mean another term is negative], and sizing a hold from it would make the hold too short.
- *(review)* **The hold may sit below the drop-ins' balance threshold.** The bank report places the LiTime's 10.7 min of balancing activity "above 14.4 V" [M, bank repo 08-26 report Figure 3 caption]. The hold's VBUS is 14.432 V at the charger, and lower at the bank by the lead's IR drop, so at most about 32 mV above that level [D: 14.432 − 14.40]. Each drop-in's balance-start voltage is a maker's figure (O25). If it is above the hold, the hold balances nothing however long it runs, and D4 is moot. *(review 2)* The "above 14.4 V" location rests on the 183 mV figure above, which is mostly the taper times R, so no balance threshold has been measured. O25's labels are now the only source. This leaves the point unsupported, not refuted.

**Decided (owner, 2026-12-13, D4):**

- **First P2 session: T_hold 9 h / T_max 10 h**, as P1, so the L6 timer setting and the record layout need no change.
- **Ceiling: no P2 session with T_max above 24 h.** The basis is RQ-14's backup gap: the inverter is off from the CV phase (D5 = B) to the session's end, so the house has no backup for T_arm + T_max plus the hand-off. 24 h is the owner's judgement on that gap, not a measured figure.
- **A session longer than 10 h needs capacity evidence, not tail evidence:** a capacity test on the bank before and after, or the UPS pack's 14a test (design O23) showing that holds add capacity at all. Nothing shows that yet.
- L6 must be set above T_arm + T_max + a margin (design §13, countdown timer row). Its maximum setting is not recorded (O34), so it bounds T_max above 10 h only once known.

*(decision)* **Withdrawn: "later sessions follow design FW-14's trend reading … where it stops is the residual."** That rule lengthens holds while the corrected floor is still falling, and on the 10 Ah pack the floor never stopped falling:
- S4's floor (0.251 mA) was still falling at the end. S19's tail fell in all 45 windows. S17's fitted floor (0.1575 mA) was refuted by S18's last windows. S21 was still falling at 0.106 mA net (design §11.1–11.2) [M]. The owner confirms that no floor was reached in repeated 9 h holds.
- Design rev 0.22 bounds any bleed at 14.43 V on that pack under about 0.11 mA [D], against FW-6's assumed 30–50 mA [I]. A hold there does not top-balance through a bleed the tail can see.
- On the bank the batteries' share sits under the monitor's ~6.85 mA (§4.4): about 5–15 mA [I: the 10 Ah pack's 0.1–0.3 mA tails scaled by 500 ÷ 10; falsifier: T11-P2's corrected floor], the same size as what must be subtracted.

So a trend rule would ratchet every session up to the ceiling. **FW-14 still logs the floor, report-only, and no hold length is set from it.**

*(decision)* **Why per-session length matters more on the bank than on the 10 Ah pack:** a P2 hold can start only on a LiTime stop edge (§4.3a, armed start), and the three LiTime charges §4.3a read were 07-16, 09-30 and 11-13 [M, n = 3; whether others came between them was not checked]. So holds cannot be run back-to-back. That is why D4 sets a ceiling instead of leaving length to repeated short sessions.

### 4.6 Mis-selected profile

| Selected | Connected | Effect | Verdict |
|---|---|---|---|
| P2 | Cyclenbatt | Ceiling 14.58 V (stricter); Start refused below 14.30 V (the Cyclenbatt read 14.354 V 14 h after a DONE [M, design FW-3], so a long rest can refuse Start); FW-5 dead at 1.0 mA, armed at 2.0 mA. A Cyclenbatt tail falls through 2 mA to 0.1–0.3 mA [M, design §11.1] gradually, so its last non-dead means drop under 2.0 mA before any block reads under 1.0 mA, and V0.8's arming rule (dead counts only while the larger of the last two non-dead means is ≥ 2 × `bms_i_dead`) **disarms FW-5 for the rest of the session** [D: code read, V0.8 `ref >= BMS_I_ARM`]. Early trips from ≥ 0.1 A are still caught | **Safe direction, with a blind spot:** the session runs to DONE or T_max at the PSU's voltage, under the 14.58 V ceiling and inside RQ-10. A tail-level open, or an O21 dropout, goes unseen; the ceiling, T_max, L6 and the pack's BMS still stand. No FAULT is promised |
| P1 | Bank | **Ceiling 14.60 V: 20 mV above RQ-13** [D]; FW-5's 300 s open wait; dead at 0.020 mA, which an intact bank path never reaches | **The only hazardous case.** It stays under the LiTime's 14.6 V setpoint and the monitor's 14.80 V, but it breaks RQ-13. D2 (one 14.58 V ceiling) closes it. *(review)* **Also:** P1's `v_start_min` is 10.0 V, so P1 admits a rested bank (about 13.35 V). §4.3's static estimate there is about 29 A [D: (14.432 − 13.35) ÷ 0.0372], so the PSU runs in its CC band until FW-4's 300 s overload stop ends it in FAULT. That is the safe direction, inside RQ-12's transient allowance, but it is a whole t_ol of PSU stress, and D2 does not close it. T18 should include it |

### 4.7 FW-9 and FW-14 on the bank

- **FW-9:** add the **profile** to the session record, and keep a **Sessions Started count per profile**. The "reset during a session" record names the profile, so the owner knows which pack the cut session was on.
- **FW-14 tail floor:** on P2 it includes the monitor's ~6.85 mA (§4.4). Removing that leaves the **aggregate current into the five batteries**, not a bleed rate (§4.5). Two ways to remove it, both downstream (FW-14's rule):
  1. Subtract a fixed figure measured with the bank monitor's own current at rest.
  2. **Preferred:** use the bank monitor's shunt as the second instrument. It reads the cell-side current, I_charger − I_monitor [I: from "its return running through the shunt", bank README; falsifier: with the charger holding and no cell charging, the bank shunt reading I_charger rather than about 0], so the two INA228s give the monitor's draw by difference, every window. The bank monitor's 2.4 mA shunt-channel offset [M: bank repo `INA228 Monitor/Battery-Bank-Monitor-Commissioning-Report.md`, Tier 2] is 35 % of the 6.85 mA it would measure [D: 2.4 ÷ 6.85], so unless that offset is taken at rest just before the session, this is a rough cross-check, not a replacement for option 1.
- **Inverter off is a precondition (RQ-14).** Any idle draw on the bus lands in the floor.

### 4.8 Validation

Unchanged gate (design §9): `esp-firmware-validation`, then a host replay. P2 adds these replay cases:

- Profile locked outside IDLE.
- The profile snapshot governs the whole session even if the select is changed mid-session.
- A 1.0 mA dead floor with a 6.85 mA intact level.
- A 30 s open → FAULT.
- A reset during a P2 session → FAULT "reset during a session", with the profile recorded.
- *(review, if D5 = B)* The three stop edges of §4.3a as recorded VBUS traces: armed start must start on each, inside 14.30–14.40 V, including 09-30's 129 mV step. Also: no edge within T_arm → back to IDLE; VBUS entering the window from below (a rested bank) → no start; Start while VBUS is above 14.58 V → FAULT, as now.

---

## 5. Bank monitor interaction — owner decision D3

**What the bank monitor will do during a hold** [S: `battery-bank-monitor.yaml` V1.32, `is_charging` and `Absorption Phase` binary sensors, read 2026-12-12]:

1. `is_charging` presses when the bank shunt reads above **+0.05 A for 30 s** (`charge_threshold_a`).
2. `Absorption Phase` presses when **V ≥ 14.20 V and I > 0 for 60 s**, which sets `absorption_reached`.
3. When `is_charging` releases (**60 s below +0.05 A**), a **FULL CHARGE** event fires if `absorption_reached` is set and the CV tail was ≤ `anchor_taper_max_a` (10 A). It increments `total_full_charge_count`, closes the cycle's stats (Ah in/out, coulombic efficiency), and re-anchors SOC.

**So one LiTime charge plus one hold produces two FULL CHARGE events:** one when the LiTime stops, and one when the hold ends. The second closes a "cycle" with almost no discharge in it, which corrupts the per-cycle efficiency series. If the hold's tail at the bank shunt falls under 50 mA, the second event can also fire **mid-hold** [I; falsifier: the bank shunt reads above 0.05 A through a whole hold].

Options:

| | What | Cost |
|---|---|---|
| A | Accept it, and mark hold-ended cycles in the analysis | No firmware change on a live backup system. Every report must exclude them by hand |
| B | Bank monitor gains a "hold in progress" input (an HA `input_boolean` read by the monitor, observability layer only) that suppresses the FULL CHARGE event and lets the anchor re-seed at the hold's end | A CORE change on the backup monitor, which needs its own review and gate |
| C | Treat the hold's end as the real anchor, and suppress the LiTime's | Same as B, plus the LiTime's anchor history changes meaning |

**Recommended, not decided: A for the first P2 sessions, then decide B or C from what they show.** No change to the bank monitor until then.

*(review)* **A need not be done by hand.** The charger already publishes its state, so HA's recorder and InfluxDB hold every session's CHARGING interval, and those rows are written by the charger, not by an analyst. An analysis script can drop any bank-monitor cycle whose closing FULL CHARGE event falls inside a P2 session window, or within a few minutes after one. That makes A a rule applied in one place (the analysis reads the charger's record rather than keeping its own list) with no change to the bank monitor. The FW-9 profile field (§4.7) is what lets the script tell a P2 window from a P1 one.

---

## 6. Procedure — §10.3 rewritten

Replace "*Withdrawn in rev 0.3*" with:

### 10.3 Bank (P2)

*(review: re-ordered for §4.3a. The start window is open for 8 to 56 s after the LiTime stops [M, n = 3], so the person sets up before the stop edge and the firmware starts itself on it. Written for D5 = B. If D5 is not B, P2 has no workable procedure on this evidence.)*

1. **Bulk on the LiTime.** Never use this charger for bulk: from 100 Ah down it could take up to 42 h [D, rev 0.2: 100 Ah ÷ 2.39 A], and the PSU would run in overload throughout (RQ-12).
2. Check the bank temperature on the bank monitor's DS18B20 against RQ-9.
3. **When the LiTime reaches CV** (the bank monitor's Absorption Phase turns on; on 07-16 that came about 18 min before the stop [M, bank report §3]; *(review 2)* on 09-30 about 1 min before it [M], so better: set up before the CV phase, as soon as the LiTime's current starts to fall): countdown timer **OFF** (AC dead). Mate the charger to the bank pigtail (§2.4). With option A, the keyed connector sets polarity; check the pigtail's capped end before the first use.
4. Set the timer to T_arm, plus T_max, plus a margin, and switch it on. The board boots **OFF**, in P1.
5. **Switch the inverter off** (RQ-14). The backup gap starts here, at the CV phase, not at the stop edge.
6. Select **P2** and **Arm**. VBUS is above `v_start_max`, so the charger waits for the falling edge. If VBUS is already below 14.40 V, the LiTime has stopped and the window has passed: Arm is refused. Unmate, and treat this LiTime charge as the bank's normal full charge.
7. **The charger starts itself at the stop edge** (§4.3a, armed start). Once the LED shows Charging, unplug the LiTime. There is no hurry: on three charges it did not resume in 40 to 69 min [M]. If no edge comes within T_arm, the charger returns to IDLE: unmate.
8. The session ends by itself, in **Done** or **Fault**. Set the timer **OFF**, then unmate. Cap the pigtail.
9. Reconnect the bank's normal charging and backup arrangement, and switch the inverter back on (RQ-14's backup gap ends here).

T_arm must cover the CV phase. That was about 18 min on 07-16 [M, n = 1, bank report §3]; 30 min is a starting figure [I; falsifier: the bank monitor's Absorption Phase durations on the next charges].

*(review 2)* **The CV phase is not 18 min on every charge.** From the first row at or above 14.20 V to the stop edge: 1039.5 s (07-16), **132.0 s (09-30)**, 850.0 s (11-13) [M, n = 3, raw InfluxDB 2 s rows]. On 09-30 the bank monitor's Absorption Phase first reported at 20:48:31 UTC, about 64 s before the stop edge [M]. So step 3's cue can leave about 1–2 min for steps 3–6, which is not enough. The figures bound T_arm from below (30 min covers all three), but they do not give a cue a person can act on. That cue is the falling bulk current, or simply staying with the charge [I; falsifier: a charge whose CV phase starts more than T_arm before the stop].

**What the hold cannot show:** whether cells inside the five drop-ins balance. The bus cannot see inside them, which is the bank study's standing caveat.

---

## 7. Commissioning tests for P2 (design §11)

| Test | P2 run | Why |
|---|---|---|
| T0 | The PSU and VBUS warm, on the bank | The ceiling margin (148 mV, §4.2) is checked on the real lead |
| T0-P2 *(review)* | Mated, switch OFF, LiTime unplugged, bank at rest: read the charger's VBUS and the bank monitor's VBUS side by side for 10 min (0 A in the lead) | RQ-13's 14.58 V is a charger-INA228 number set from a bank-INA228 peak, and §4.3a's window was timed on the bank's instrument. The offset between them is unmeasured |
| T4 | Ceiling trip at 14.58 V, both directions | P2 has its own ceiling (RQ-13). *(review)* Run it on the resistive load, like design T4, not on the bank: raising V_SET toward 14.58 V into the bank's low impedance would put the PSU in its CC band |
| T10 | R_series on the bank lead | It moves the reporting split, not a stop |
| **T11-P2** | First supervised hold | Sets `v_start_min`, `bms_i_dead`, `bms_open_max_s` and T_hold/T_max for P2; gives the opening current against t_ol (§4.3) and the floor (§4.7). *(review 2)* Also logs any CC excursions on a period near 1 min, the signature of a drop-in's BMS reconnecting (§4.3a, O33) |
| T15 | Switch failed-on, with the bank connected | The bank's low impedance holds VBUS nearer V_SET than the Cyclenbatt does, which thins FW-13's margin against Ready (design FW-13) |
| T17a | A real pull of the connector while the current is ≥ `bms_i_from` (0.100 A), early in the hold | Proves the trip path: FAULT on the first dead block, ≤ ~20 s [D: design FW-5, V0.8 `bms_trip = ref >= BMS_I_FROM`], before the open timer |
| T17b | A real pull from the tail, once the block means are below `bms_i_from` (ideally near the ~6.85 mA floor) | Proves the 30 s open → FAULT (§4.4). If the bank's tail never falls below 0.100 A inside T_max, T17b cannot run on the bank: record that, and rely on the host replay until it can |
| New: T18 | The profile lock (§4.1) and both mis-selections (§4.6) | On the bench, before the bank |
| New: T19 *(review)* | A dry run of §6 steps 3–7 on one real LiTime charge with V0.9, the switch held OFF by a test build that logs "would start" instead of starting: log the stop edge on both instruments | Shows that the armed start fires on a real edge, and where, before a session depends on it. Adds a fourth edge to §4.3a, the first on the charger's own INA228 |

---

## 8. New open items

| ID | Item | Status | Blocks the first P2 session? *(review)* |
|---|---|---|---|
| O24 | Mating interface for the bank (§2.4) | **D1 = A (owner, 2026-12-13): keyed connector on the charger lead.** Open until it is built | Yes: there is nothing to mate to |
| O25 | The five drop-ins' label "max charge voltage" figures (RQ-10, RQ-13) | **Open.** Read each label; if any is under 14.58 V, P2's ceiling becomes that figure, and V_SET's margin must be rechecked. *(review)* From the same labels or manuals, also read the **minimum charge temperature** (RQ-9) and the **balance-start voltage** (§4.5: a hold below it balances nothing). *(decision, 2026-12-13)* Also the makers' **float or storage voltage**: if they put long-term holding well under the hold's 14.43 V, that argues against any P2 session longer than 10 h (§4.5) | Yes: RQ-13's ceiling depends on it |
| O26 | P2 opening current and time above 2.0 A (§4.3) | **Open: T11-P2** | No: T11-P2 measures it |
| O27 | Bank monitor FULL CHARGE double event (§5) | **D3 = A (owner, 2026-12-13):** accepted; the analysis drops cycles closing inside a P2 window (§5). B or C to be decided from the first sessions | No |
| O28 | Bank monitor firmware version on the device | **Open.** §0's precondition rests on V1.28 or later running, not only being in the repo. *(review)* §5 rests on V1.32 itself (§0). HA's ESPHome version sensor does not give the V-number | Yes |
| O29 | Bank minimum ohmic resistance, for RQ-5 (§2.1) | **Open. Blocks P2.** Needs ≥ 1.46 mΩ for the KLKD005's 10 kA. From the drop-ins' datasheets or a fast-step measurement | **Yes** |
| O30 | All five BMSs open is not detected (§4.4) | **Open.** Candidate: P2 `bms_i_dead` above the monitor floor, only if T11-P2 shows the cell-side tail stays clear of zero | No: its effect is a wasted session, not a hazard |
| O31 *(review)* | The start window is 8 to 56 s wide [M, n = 3] (§4.3a) | **D5 = B (owner, 2026-12-13): armed start.** Open until §4.8's replay cases pass and T19 has run | Yes: as first written, §6 is refused at Start, and a person cannot meet 8 s |
| O33 *(review)* | The 93–129 mV steps in VBUS just after the 09-30 and 11-13 stops (§4.3a) | **Open.** A drop-in BMS reconnecting after a cell-overvoltage cutoff, or a balancer [I]. Clamp each drop-in's lead across a stop edge. *(review 2)* The same events show in the LiTime's taper as +7 to +14 A steps about once a minute, from about 14.52 V [M, n = 2 charges, §4.3a], which a balancer cannot make [I]. The easier test is a clamp on each lead through the taper below about 20 A | No, but if it is a BMS cutoff, RQ-13's ceiling needs it before a long hold. *(review 2)* It also bears on the armed start's overload time (§4.3a) |
| O32 *(review)* | Is there a main fuse or disconnect between the batteries and the + busbar, and which side of it is the pigtail's stud on? | **Answered (owner, 2026-12-12):** each drop-in has a 100 A terminal-mounted fuse on its positive, and there is **no main disconnect** between the batteries and the + busbar. So the + busbar and the pigtail stud are downstream of five fuses in parallel and are always live. Each fuse's resistance adds to its battery's path, which can only raise §2.1's R (helps RQ-5; not counted, part unknown). Consequence in §2.3 | **Closed** |
| O34 *(decision, 2026-12-13)* | The L6 countdown timer's maximum setting (design §13): it must exceed T_arm + T_max + a margin | **Open: owner's fact** | Yes, even at T_max 10 h: P2 adds T_arm (30 min, §6) to the 10 h + margin P1 already needs, so the timer must reach about 11 h or more [D: 0.5 + 10 + margin] |
| — *(review)* | Firmware V0.9 through the design §9 gate, with §4.8's replay cases | — | **Yes** |
| — *(review)* | T18 on the bench | — | **Yes** |

---

## 9. Decisions for the owner

| ID | Decision | Recommended | **Decided (owner, 2026-12-13)** |
|---|---|---|---|
| D1 | Mating interface: keyed connector on the charger lead (A) or a second lead (B) | A | **A.** The pigtail stud is always live (O32), so polarity is keyed, not remembered |
| D2 | One 14.58 V ceiling for both profiles, or 14.60 V for P1 and 14.58 V for P2 | One ceiling: it closes the only hazardous mis-selection | **One 14.58 V ceiling for both profiles** |
| D3 | Bank monitor FULL CHARGE handling (A, B or C) | A, until the first sessions are in | **A**, applied by the analysis script from the charger's own session record (§5) |
| D4 | First P2 session's T_hold / T_max | 9 h / 10 h, as P1 | **9 h / 10 h first; no session beyond a 24 h T_max; longer than 10 h only on capacity evidence, never on the tail trend** (§4.5) |
| D5 *(review)* | How Start meets the 8–56 s window (§4.3a): attended hand-off (A), A with a raised P2 `v_start_max` (A2), firmware armed start (B), or lower `v_start_min` (C). Includes accepting RQ-14's backup gap, which with B starts at the CV phase | B. A and A2 fail on the 09-30 and 11-13 data | **B**, with RQ-14's backup gap from the CV phase accepted |

---

## 10. Design-doc edits when accepted (rev 0.25)

| Section | Edit |
|---|---|
| Header | "System" line names both packs; revision 0.25 summary |
| §2 | "Deferred" paragraph → "**The bank hold (P2)**": points here; notes the ledger fix is done (§0) |
| §3 | RQ-5, RQ-8, RQ-9/11, RQ-10 as §3 above; add RQ-13, RQ-14 |
| §5.3 | Add the bank pigtail rows and the interface from D1 |
| §6.2 | Add the bank column: KLKD005 [S], ≥ 3.6 kA [D]; R13 correction to rev 0.2's [I] |
| §8 | L7 for P2 is "five drop-in BMSs, each guarding only its own battery"; L8 for P2 is the KLKD005 |
| §9 | FW-2 reinstated; P2 column in FW-3, FW-4, FW-5, FW-6, FW-9, FW-14; mis-selection table; the armed start from D5 (§4.3a) |
| §10.3 | As §6 |
| §11 | P2 tests (§7), with T0-P2 and T19 *(review)* |
| §12 | O24–O34 |
| §13 | KLKD005; 10 × 38 holder; ring lugs; 16 AWG pigtail; XT60 pairs if D1 = A |
| §15 | Rev 0.25 row |

---

## 11. Sources

- This repo: [`top-off-charger-design.md`](top-off-charger-design.md) rev 0.24 (§2, §3, §4.1, §6, §8, §9, §10, §11, O21); [`firmware/top-off-charger.yaml`](firmware/top-off-charger.yaml) V0.8 (substitutions); `CHANGELOG.md` (S17's 14.4322 V).
- Bank repo, `Lifepo4-Battery-Banks`: commit `680caed`, `Top-Off Charger/top-off-charger-design.md` rev 0.2 (§5.2, §6.2, §6.3, FW-2, FW-6, FW-7, §10.3); `README.md` (3.73 mΩ DC-IR; 7.4 mA monitor draw at 13.35 V; the monitor powered from the busbars with its return through the shunt); `reports/LiFePO4_Report_2026-08-26.md` §3 (14.5842 V peak, 6.48 A taper, 10.7 min of balancing activity) and §6.5 (ledger remedies); `INA228 Monitor/Battery-Bank-Monitor-Commissioning-Report.md` Tier 2 (2.4 mA offset); `INA228 Monitor/battery-bank-monitor.yaml` V1.32 (header V1.28; `charge_threshold_a`, `full_charge_v_min`, `anchor_taper_max_a`, `overvoltage_threshold`; `is_charging` and `Absorption Phase`).
- *(review)* Bank repo `data/ina228/events/charge_2026-07-16_litime_80A.csv` (2 s rows to 19:54:58 UTC) and `data/ina228/stasis_ma60_2026-07-16_2026-08-26.csv.gz` (1-min means), read 2026-12-12 for §4.3a; the owner's Grafana dashboard *Battery Bank - updated* (InfluxDB; panels Voltage, Current, Temperature), read 2026-12-12 for the 07-16, 09-30 and 11-13 stop edges; bank repo `INA228 Monitor/battery-bank-monitor-wiring-summary-v1_10.md` (the DROK shunt kept as the monitor's shunt); HA `/api/states` and `/api/history` on 2026-12-12 (ESPHome version sensor; no LiTime charge from 11-28 to 12-12).
- *(review 2)* InfluxDB 1.12.4, database "Home Assistant", the bank monitor's raw 2 s change-only rows of `battery_bank_monitor_battery_current`, `_battery_voltage` and `_cv_absorption_elapsed`, read directly (InfluxQL, no aggregation) on 2026-12-12 for the 07-16, 09-30 and 11-13 charges, with V and I paired within 1 s: the CV fits, step events and CV-phase lengths in §4.3a and §6. The owner's Grafana snapshot of 11-13's taper (16:21–16:31 UTC) prompted the read.
- Littelfuse, *KLKD Series Midget 10x38mm Fuses* datasheet, revised 2022-11-14, p.2 (interrupting ratings), via [Mouser](https://www.mouser.com/datasheet/2/240/KLKD_Datasheet-3311512.pdf), read 2026-12-12.
