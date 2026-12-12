# Top-Off Charger — Bank Hold (Profile P2): Proposed Design Edits

**Applies to:** [`top-off-charger-design.md`](top-off-charger-design.md) rev 0.24 and [`firmware/top-off-charger.yaml`](firmware/top-off-charger.yaml) V0.8.
**Purpose:** list every edit needed to add back the deferred **500 Ah bank hold** (design §2, "Deferred"), so that the charger can top-off/hold the 12 V 500 Ah bank after a bulk charge on the LiTime 80 A.
**Status:** **proposed, 2026-12-12. Nothing here is applied.** The design doc, the firmware and the board are unchanged. When the owner accepts these edits (with the decisions in §9), they become design rev 0.25 and a firmware V0.9 draft, gated as usual (design §9, `esp-firmware-validation`).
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
| Open items | O24–O30 | §8 |

Of rev 0.24 §2's four preconditions for the bank, **one is already met**: the bank report's ledger fix. Bank monitor V1.28 sources SOC from the INA228 CHARGE register with no deadband [S: bank repo `INA228 Monitor/battery-bank-monitor.yaml` header, V1.28 (c)], which is remedy 3 of the 08-26 report's §6.5 [S: bank repo `reports/LiFePO4_Report_2026-08-26.md` §6.5]. Confirm the device runs V1.32 (or later) before the first P2 session (O28).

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

The measured 3.73 mΩ is 2.6× the 10 kA figure [D: 3.73 ÷ 1.46], but it is a 2-min DC-IR, which includes polarisation, so the ohmic part is smaller by an unknown amount [I]. The resistance of the busbar, the lug and the wire between the lug and the holder adds to R and only helps; it is not counted. **Until O29 closes, RQ-5 is not shown met for the bank, and P2 does not run.** Two ways to close it:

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

### 2.4 Mating interface — owner decision D1

The charger lead today ends in the 5 A blade holder and insulated F2 QDs (design §5.3), made up again every session for the Cyclenbatt's tabs. The bank needs something else. Options:

| | A: keyed connector on the charger lead | B: second, bank-only lead |
|---|---|---|
| Build | XT60 (or equivalent, rated well above 5 A) at the charger end of the lead; a short **UPS adapter**: XT60 → 5 A blade → F2 QDs; the bank pigtail ends in the mating XT60 | Keep the UPS lead as is; build a second 16 AWG lead from TB2 to an XT60 that mates with the bank pigtail; only one lead on TB2 at a time |
| Polarity | Bank: keyed, so reversal is impossible at the permanent joint. UPS: still by procedure at the F2 tabs (RQ-6, unchanged) | Same |
| Cost | One more joint in the UPS path (more R_series, measured by T10) | Swapping leads on TB2 opens the enclosure every change |
| Recommended | **A** [I: fewer enclosure openings; the extra contact resistance is reporting-only] | — |

### 2.5 Lead length

The charger already sits in the basement on its own circuit (design O21, "owner: the charger is on a different, unmetered basement circuit"), so the bank lead can be short. Any length is safe for the ceiling (§1). For R_series, extend design §6.4's worked example: each foot of 16 AWG out and back adds 8.03 mΩ [D: 2 × 4.016 mΩ/ft].

---

## 3. Requirements (design §3)

| ID | Change | Proposed text |
|---|---|---|
| RQ-5 | Restate | Add: **for the bank, the fuse is the KLKD005 at the + busbar (§2.2), rated 10 kA DC [S]. RQ-5 is met for P2 only once the bank's minimum ohmic resistance is shown ≥ 1.46 mΩ (§2.1, O29).** The ≥ 3.6 kA figure is a lower bound and cannot show it |
| RQ-7 | None | UPS-only; P2 does not touch the UPS bus |
| RQ-8 | **Reinstate** (withdrawn in rev 0.3) | Bank charge current is visible to the bank monitor: **P2− lands on the negative busbar, load side of the shunt** [rev 0.2, from the bank wiring summary v1.10 §4.1, §4.7] |
| RQ-9 / RQ-11 | Restate | "Met by siting" covers the bench. **For P2 the cells are the bank's, in the basement.** Confirm from the bank monitor's DS18B20 history that the bank stays above 32 °F through the coldest month, and record the minimum. No firmware check: HA stays out of the stop path. If the minimum comes within a few degrees of freezing, add a session-start check by hand (§6 step 3) |
| RQ-10 | Split | P1: 14.4–14.6 V (Cyclenbatt label). **P2: at or below the lowest "max charge voltage" on the five drop-ins' labels, and at or below 14.58 V** (RQ-13). The labels are not yet read (O25) |
| **RQ-13** | **New** | **Bank ceiling: raw VBUS ≤ 14.58 V.** Basis: the LiTime's measured peak, 14.5842 V [M, bank repo 08-26 report §3, peak-voltage row], which is below the bank monitor's 14.80 V overvoltage threshold [S, `battery-bank-monitor.yaml` substitutions]. The hold must not exceed what the bank's own charger applies |
| **RQ-14** | **New** | **The charger is the bank's only source during a session:** the LiTime is unplugged and the inverter is off. Met by procedure (§6). Why: a LiTime left connected that resumes charging at its 14.6 V setpoint [S: bank repo 08-26 report §3; I: that it resumes at all, falsifier: the LiTime manual] would take VBUS past RQ-13 (a FAULT, safe direction) or hold the bank above the PSU so the diode blocks, and an inverter's idle draw would bury FW-14's floor |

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
| `t_hold_s`, `t_max_s` | FW-6, FW-4 | 9 h, 10 h | **Owner decision D4** | §4.5 |
| `bms_i_from` | FW-5 | 0.100 A | 0.100 A | §4.4 |
| `bms_i_dead` | FW-5 | 0.020 mA | **1.0 mA PLACEHOLDER** | §4.4 |
| `bms_open_max_s` | FW-5 | 300 s | **30 s PLACEHOLDER** | §4.4 |
| `i_off_floor` | FW-13 | 0.050 mA | 0.050 mA | Instrument property, not the pack's: with the switch OFF the shunt carries 0 A for either pack (design FW-13's argument) |

**Optional simplification — owner decision D2: one ceiling, 14.58 V, for both profiles.** It removes the only hazardous mis-selection (P1 on the bank, §4.6) at the cost of 20 mV of P1's false-trip margin [D: 168 − 148 mV]. S5's hold sat at 14.4027 V [M] and S17's at 14.4322 V [M], both well inside 14.58 V.

### 4.3 FW-3 and FW-4 on the bank: the start window and the overload stop

**Uncertainty first: the figures below are estimates, not bounds** [I; falsifier: the first P2 session's opening current]. Their errors run both ways. The unmeasured contact, fuse and TB2 resistances and the bank's polarisation would lower the current. The 3.73 mΩ DC-IR overstates the bank's ohmic resistance (§2.1), which would raise it. **The only firm bound is the PSU's: ≤ 3.64 A at any pack voltage FW-3 admits** [D, design §4.1].

Current at Start ≈ (VBUS_held − OCV_bank) ÷ R_down, where R_down is everything after the VBUS sense point [D]:

- R_down = 15 mΩ (shunt [S, Adafruit #5832]) + 2.36 mΩ (VIN− track, rev 0.8 [D, design §6.4]) + 3.73 mΩ (bank DC-IR [M]) + R_lead = **21.09 mΩ + R_lead** [D].
- R_lead at design §6.4's 24–30 in is 16.1–20.1 mΩ [D], so R_down = **37.2–41.2 mΩ**. At 10 ft out and back (40 mΩ), it is 61.1 mΩ [D].
- With VBUS held at 14.432 V [M, S17], **2.0 A needs OCV ≥ 14.432 − 2.0 × R_down = 14.358 V (short lead) or 14.310 V (10 ft)** [D].
- At OCV 14.30 V: 3.55 A, 3.20 A, 2.16 A for the three R_down values [D]. The first two are near or at the PSU's CC band (2.39–3.64 A [D, design §4.1]), so the PSU, not the bank, sets the current.
- At OCV 14.39 V: 1.13 A, 1.02 A, 0.69 A [D].
- **Sensitivity to the bank term:** with the bank's resistance taken as 0, the short lead gives R_down = 33.5 mΩ, and 2.0 A then needs OCV ≥ 14.365 V. At 14.30 V the estimate is 3.9 A, so the PSU's CC limit governs; at 14.39 V it is 1.26 A [D].

**So the overload stop is the live question for P2, not the ceiling.** A bank started low in the window can draw above 2.0 A until its terminal voltage rises. Whether that lasts longer than the cumulative t_ol, 300 s, is T11-P2's first result. For comparison: the LiTime terminated at a **6.48 A** taper at 14.58 V [M, bank repo 08-26 report §3], about C/77 [D: 500 ÷ 6.48 = 77.2]. That was at 150 mV more drive than this PSU gives [D: 14.58 − 14.432].

**`v_start_min` P2 = 14.30 V (PLACEHOLDER)** does two jobs:

1. **It refuses a bank that did not finish on the LiTime,** or that has rested for days. The bank rests at about 13.35 V in stasis [M, bank README, 7.4 mA at 13.35 V]. Holding it at 14.43 V from there would run the PSU in overload until FW-4 stops it, which is the RQ-12 fault the P20 exists to avoid for P1.
2. **It bounds the start current** to the figures above.

If T11-P2 shows the overload stop firing at 14.30 V, raise `v_start_min`. **Do not raise `t_ol_s` for P2:** RQ-12 is the PSU's own rating [S, HDR-30-SPEC p.2].

### 4.4 FW-5 on the bank: an open-path detector, not a BMS-trip detector

Two facts change what FW-5 can see:

1. **Five BMSs in parallel.** When one drop-in's BMS cuts, the other four take its share, so the bus current steps down by roughly one battery's share and does not fall to zero [I: equal sharing assumed; falsifier: none from the bus, which cannot see inside the five drop-ins (bank repo standing caveat)]. FW-5's signature (a fall to ~0) therefore fires only if the **charge path** opens: the fuse, a lug or the connector. **All five opening is not detected:** see "Limit" below.
2. **The bank monitor's draw always flows through the charger's shunt during a hold.** The monitor is powered from the busbars [S, bank README, "What is drawing it"]. While the PSU holds the bus above the bank's rest, the PSU supplies the monitor. It draws 7.4 mA at 13.35 V, about 98.8 mW [D: 7.4 mA × 13.35 V], so about **6.85 mA at 14.432 V** [D: 98.8 mW ÷ 14.432 V; I: constant-power buck]. With the path intact, the charger's current therefore never falls below ~6.85 mA. With the path open it reads 0.

So for P2:

- **`bms_i_dead` = 1.0 mA (PLACEHOLDER).** It sits about 6.8× under the monitor floor [D: 6.85 ÷ 1.0] and about 230× above CHARGE's own 0.0043 mA noise [D: 1.0 ÷ 0.0043; noise from design FW-5, rev 0.24]. An intact path cannot read dead, so P1's false-cut problem (design FW-5, S22) does not arise.
- **`bms_open_max_s` = 30 s (PLACEHOLDER).** P1 waits 300 s because the Cyclenbatt's BMS reconnects on its own after 28 s to more than 122 s [M, design FW-5]. A P2 open is a fuse, a lug or a connector, which never reconnects on its own, so waiting longer buys nothing [I; falsifier: a P2 open that recovers by itself].
- **Fault text for P2:** "charge path open (fuse / lug / connector)". The "BMS trip" pair stays published, because it is still the before-and-after current.
- **Limit: all five BMSs open is not detected.** The busbars and the monitor stay connected, so the charger still carries the monitor's ~6.85 mA, above `bms_i_dead`. The session runs on and credits time at voltage with no battery taking charge, and can end in DONE. **Effect:** no cell is on the charger, so nothing is over-charged and the ceiling still holds; the cost is a session that did nothing, reported as DONE. Five simultaneous opens at 14.43 V would need every drop-in's BMS to trip [I: none has been seen at the LiTime's 14.58 V, falsifier: the bank monitor's history at absorb]. **Candidate fix (O30):** set P2's `bms_i_dead` above the monitor floor, e.g. 10 mA, so the monitor alone reads dead. That is safe only if the cell-side tail stays well above zero through a whole hold, which T11-P2 must show first; otherwise it ends healthy sessions. A report-only cross-check from the bank monitor's shunt (cell-side current ≈ 0) can flag it after the fact, but HA stays out of the stop path.
- **Not attempted:** detecting one drop-in's cut from its step-down. That would be a new rule with no data behind it. FW-14's windows will show any such steps for analysis after the fact.

### 4.5 FW-6 on the bank: T_hold and T_max — owner decision D4

The Cyclenbatt's 9 h and 10 h came from its own tails (design FW-6) and do not carry over. What is known about the bank:

- The LiTime's own absorb showed **10.7 min of balancing activity**, 183 mV pk-pk [M, bank repo 08-26 report §3, n = 1 charge].
- Design FW-6's sizing rule is hold time = imbalance ÷ bleed rate. Neither is known for the bank, and **this hold cannot measure the bleed rate.** The floor less the monitor's draw (FW-14, §4.7) is the aggregate current into five batteries: balancer bleed plus five BMS draws plus self-discharge, plus any cell still charging. It is an upper bound on the bleed [I], and sizing a hold from it would make the hold too short.

**Suggested, not decided:** run the first P2 session at P1's **T_hold 9 h / T_max 10 h**, so the L6 timer setting and the record layout need no change. Later sessions follow design FW-14's trend reading: the corrected floor should fall session by session and then stop, and where it stops is the residual. That trend, not one session's floor, says whether more holds help. The bank's capacity test is the only check on what they did. L6 must still be set above T_max (design §13, countdown timer row).

### 4.6 Mis-selected profile

| Selected | Connected | Effect | Verdict |
|---|---|---|---|
| P2 | Cyclenbatt | Ceiling 14.58 V (stricter); Start refused below 14.30 V (the Cyclenbatt read 14.354 V 14 h after a DONE [M, design FW-3], so a long rest can refuse Start); FW-5 dead at 1.0 mA, armed at 2.0 mA. A Cyclenbatt tail falls through 2 mA to 0.1–0.3 mA [M, design §11.1] gradually, so its last non-dead means drop under 2.0 mA before any block reads under 1.0 mA, and V0.8's arming rule (dead counts only while the larger of the last two non-dead means is ≥ 2 × `bms_i_dead`) **disarms FW-5 for the rest of the session** [D: code read, V0.8 `ref >= BMS_I_ARM`]. Early trips from ≥ 0.1 A are still caught | **Safe direction, with a blind spot:** the session runs to DONE or T_max at the PSU's voltage, under the 14.58 V ceiling and inside RQ-10. A tail-level open, or an O21 dropout, goes unseen; the ceiling, T_max, L6 and the pack's BMS still stand. No FAULT is promised |
| P1 | Bank | **Ceiling 14.60 V: 20 mV above RQ-13** [D]; FW-5's 300 s open wait; dead at 0.020 mA, which an intact bank path never reaches | **The only hazardous case.** It stays under the LiTime's 14.6 V setpoint and the monitor's 14.80 V, but it breaks RQ-13. D2 (one 14.58 V ceiling) closes it |

### 4.7 FW-9 and FW-14 on the bank

- **FW-9:** add the **profile** to the session record, and keep a **Sessions Started count per profile**. The "reset during a session" record names the profile, so the owner knows which pack the cut session was on.
- **FW-14 tail floor:** on P2 it includes the monitor's ~6.85 mA (§4.4). Removing that leaves the **aggregate current into the five batteries**, not a bleed rate (§4.5). Two ways to remove it, both downstream (FW-14's rule):
  1. Subtract a fixed figure measured with the bank monitor's own current at rest.
  2. **Preferred:** use the bank monitor's shunt as the second instrument. It reads the cell-side current, I_charger − I_monitor [I: from "its return running through the shunt", bank README], so the two INA228s give the monitor's draw by difference, every window. The bank monitor's 2.4 mA shunt-channel offset [M: bank repo `INA228 Monitor/Battery-Bank-Monitor-Commissioning-Report.md`, Tier 2] is 35 % of the 6.85 mA it would measure [D: 2.4 ÷ 6.85], so unless that offset is taken at rest just before the session, this is a rough cross-check, not a replacement for option 1.
- **Inverter off is a precondition (RQ-14).** Any idle draw on the bus lands in the floor.

### 4.8 Validation

Unchanged gate (design §9): `esp-firmware-validation`, then a host replay. P2 adds these replay cases:

- Profile locked outside IDLE.
- The profile snapshot governs the whole session even if the select is changed mid-session.
- A 1.0 mA dead floor with a 6.85 mA intact level.
- A 30 s open → FAULT.
- A reset during a P2 session → FAULT "reset during a session", with the profile recorded.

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

---

## 6. Procedure — §10.3 rewritten

Replace "*Withdrawn in rev 0.3*" with:

### 10.3 Bank (P2)

1. **Bulk on the LiTime to termination.** The bank monitor logs FULL CHARGE when it stops (§5). Never use this charger for bulk: from 100 Ah down it could take up to 42 h [D, rev 0.2: 100 Ah ÷ 2.39 A], and the PSU would run in overload throughout (RQ-12).
2. **Unplug the LiTime, and confirm the inverter is off** (RQ-14).
3. Check the bank temperature on the bank monitor's DS18B20: above 32 °F (RQ-9).
4. Countdown timer **OFF** (AC dead). Mate the charger to the bank pigtail (§2.4). With option A, the keyed connector sets polarity; check the pigtail's capped end before the first use.
5. Set the timer to T_max plus a margin, and switch it on. The board boots **OFF**, in P1.
6. Select **P2**. Wait until VBUS is inside P2's start window, 14.30 V to 14.40 V. The LED shows **Ready to charge** when Start will be accepted. Press **Start**.
7. The session ends by itself, in **Done** or **Fault**. Set the timer **OFF**, then unmate. Cap the pigtail.
8. Reconnect the bank's normal charging and backup arrangement.

**What the hold cannot show:** whether cells inside the five drop-ins balance. The bus cannot see inside them, which is the bank study's standing caveat.

---

## 7. Commissioning tests for P2 (design §11)

| Test | P2 run | Why |
|---|---|---|
| T0 | The PSU and VBUS warm, on the bank | The ceiling margin (148 mV, §4.2) is checked on the real lead |
| T4 | Ceiling trip at 14.58 V, both directions | P2 has its own ceiling (RQ-13) |
| T10 | R_series on the bank lead | It moves the reporting split, not a stop |
| **T11-P2** | First supervised hold | Sets `v_start_min`, `bms_i_dead`, `bms_open_max_s` and T_hold/T_max for P2; gives the opening current against t_ol (§4.3) and the floor (§4.7) |
| T15 | Switch failed-on, with the bank connected | The bank's low impedance holds VBUS nearer V_SET than the Cyclenbatt does, which thins FW-13's margin against Ready (design FW-13) |
| T17a | A real pull of the connector while the current is ≥ `bms_i_from` (0.100 A), early in the hold | Proves the trip path: FAULT on the first dead block, ≤ ~20 s [D: design FW-5, V0.8 `bms_trip = ref >= BMS_I_FROM`], before the open timer |
| T17b | A real pull from the tail, once the block means are below `bms_i_from` (ideally near the ~6.85 mA floor) | Proves the 30 s open → FAULT (§4.4). If the bank's tail never falls below 0.100 A inside T_max, T17b cannot run on the bank: record that, and rely on the host replay until it can |
| New: T18 | The profile lock (§4.1) and both mis-selections (§4.6) | On the bench, before the bank |

---

## 8. New open items

| ID | Item | Status |
|---|---|---|
| O24 | Mating interface for the bank (§2.4) | **Open: owner decision D1** |
| O25 | The five drop-ins' label "max charge voltage" figures (RQ-10, RQ-13) | **Open.** Read each label; if any is under 14.58 V, P2's ceiling becomes that figure, and V_SET's margin must be rechecked |
| O26 | P2 opening current and time above 2.0 A (§4.3) | **Open: T11-P2** |
| O27 | Bank monitor FULL CHARGE double event (§5) | **Open: owner decision D3** |
| O28 | Bank monitor firmware version on the device | **Open.** §0's precondition rests on V1.28 or later running, not only being in the repo |
| O29 | Bank minimum ohmic resistance, for RQ-5 (§2.1) | **Open. Blocks P2.** Needs ≥ 1.46 mΩ for the KLKD005's 10 kA. From the drop-ins' datasheets or a fast-step measurement |
| O30 | All five BMSs open is not detected (§4.4) | **Open.** Candidate: P2 `bms_i_dead` above the monitor floor, only if T11-P2 shows the cell-side tail stays clear of zero |

---

## 9. Decisions for the owner

| ID | Decision | Recommended |
|---|---|---|
| D1 | Mating interface: keyed connector on the charger lead (A) or a second lead (B) | A |
| D2 | One 14.58 V ceiling for both profiles, or 14.60 V for P1 and 14.58 V for P2 | One ceiling: it closes the only hazardous mis-selection |
| D3 | Bank monitor FULL CHARGE handling (A, B or C) | A, until the first sessions are in |
| D4 | First P2 session's T_hold / T_max | 9 h / 10 h, as P1 |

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
| §9 | FW-2 reinstated; P2 column in FW-3, FW-4, FW-5, FW-6, FW-9, FW-14; mis-selection table |
| §10.3 | As §6 |
| §11 | P2 tests (§7) |
| §12 | O24–O30 |
| §13 | KLKD005; 10 × 38 holder; ring lugs; 16 AWG pigtail; XT60 pairs if D1 = A |
| §15 | Rev 0.25 row |

---

## 11. Sources

- This repo: [`top-off-charger-design.md`](top-off-charger-design.md) rev 0.24 (§2, §3, §4.1, §6, §8, §9, §10, §11, O21); [`firmware/top-off-charger.yaml`](firmware/top-off-charger.yaml) V0.8 (substitutions); `CHANGELOG.md` (S17's 14.4322 V).
- Bank repo, `Lifepo4-Battery-Banks`: commit `680caed`, `Top-Off Charger/top-off-charger-design.md` rev 0.2 (§5.2, §6.2, §6.3, FW-2, FW-6, FW-7, §10.3); `README.md` (3.73 mΩ DC-IR; 7.4 mA monitor draw at 13.35 V; the monitor powered from the busbars with its return through the shunt); `reports/LiFePO4_Report_2026-08-26.md` §3 (14.5842 V peak, 6.48 A taper, 10.7 min of balancing activity) and §6.5 (ledger remedies); `INA228 Monitor/Battery-Bank-Monitor-Commissioning-Report.md` Tier 2 (2.4 mA offset); `INA228 Monitor/battery-bank-monitor.yaml` V1.32 (header V1.28; `charge_threshold_a`, `full_charge_v_min`, `anchor_taper_max_a`, `overvoltage_threshold`; `is_charging` and `Absorption Phase`).
- Littelfuse, *KLKD Series Midget 10x38mm Fuses* datasheet, revised 2022-11-14, p.2 (interrupting ratings), via [Mouser](https://www.mouser.com/datasheet/2/240/KLKD_Datasheet-3311512.pdf), read 2026-12-12.
