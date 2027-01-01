# UPS Monitor Rev 4: design document

**Status (2026-12-01):** the Rev 4.1-MODEM board saved 2026-12-01 19:27 is the board to order:
the 16:25 save with the REF\*\* placeholders deleted, and its Gerbers and drill file exported
again. Section 4.9 is the pre-order evaluation of both saves; the 19:27 save is within OSH
Park's limits and its fabrication files match it. Those Gerbers and that drill file are the uploaded set, in [`pcb/`](pcb/). The board file beside them is the 19:53 save: fills aside, the 19:27 board with TB2's Value and Description set. The BOM there is the 19:48 export (open item 5). Rev 4 firmware V4.4 is written and compiles; no Rev 4
firmware has been flashed or bench-tested (sections 4.8, 4.9 and 8.1).
**Document revision:** 19 (2027-01-01): the modem's return and the DS18B20's ground swap places: the return is soldered to the board's GND test pad, and the sensor's ground goes to TB2 pin 2 (sections 1.3 and 4.6; item 42). Wiring only; the board does not change. Revision 18 (2027-01-01): the separate Modem Monitor board is dropped from this UPS (sections 1.1 and 1.3). Wiring only; the board does not change. Revision 17 (2026-12-31): the DS18B20's ground is to be soldered to the board's GND test pad, not run to the GND bus (sections 1.3 and 4.6). Wiring only; the board does not change. Revision 16 (2026-12-31): both TB2 leads are to be 22 AWG, and PSU_SENSE taps at the #5382's input, after the 7.5 A fuse (sections 1.3 and 3; items 25 and 42). Wiring only; the board does not change. Revision 15 (2026-12-28): the DS18B20's ground goes to the GND bus, so TB2 pin 2 holds only the modem's return (section 1.3). Revision 14 (2026-12-28): the modem's return moves from the GND bus to the board, TB2 pin 2, so that one open GND wire cannot over-voltage the modem (sections 1.3, 3 and 5; item 42). Wiring only; the board does not change. Revision 13 (2026-12-02): corrections only, to the status, the deployed board and the closed ALERT item; no design change. Revision 12 (2026-12-01) added section 4.9, the pre-order evaluation of the
2026-12-01 16:25 save, with TB2's 2026-11-30 pin order and the bench procedure corrected to
match. Where section 4.9 and an earlier section disagree about the board, section 4.9
describes the board being ordered. Revision 11 (2026-11-28) brought F1, the BUS terminal, the track widths and the
BOM into line with the Rev 4.1-MODEM board saved 2026-11-28 12:06. Revision 10 added section
4.8 for that board's pin changes and 12 V readback, and firmware V4.4 follows them. The DRC
rows of section 7, and the parts of sections 3 to 6 that revision 11's history entry does not
name, still describe the board saved 2026-11-12 14:25 (revision 9); open item 41 lists what
remains. See the revision history at the end.
**Dates and times:** dates from revision 2 on are UTC. Clock times (the board's saves, the
BOM's 16:09) and revision 1's dates are local, EST (UTC−5). Revisions 2 and 3 were written on the
evening of 2026-11-08, local time.
**Master file:** `UPS-Monitor-Rev 4.1-MODEM.kicad_pcb` from revision 10 (section 4.8), and
`UPS-Monitor-Rev 4.kicad_pcb` before it. This repository holds a 4.1-MODEM board in [`pcb/`](pcb/), and the Rev 4 board and schematic as saved 2026-11-12 14:25 in [`pcb-rev4.0/`](pcb-rev4.0/). The board is the
master; the schematic was
synced from it on 2026-11-08 and has trailed it since: KiCad's schematic-parity DRC lists 56
differences (section 7). Where the two disagree, this document follows the board.
**Deployed board (correction, 2026-12-02):** "the deployed board" in this document means UPS-Monitor-THT Rev 1. It was the
wrong board from revision 1: UPS-Monitor Rev 3 had replaced THT Rev 1 between 2026-10-31 and 2026-11-04 [M, HA history;
confirmed by the owner 2026-12-02]. The repository then held only the THT Rev 1 board, and the deployed firmware's header
still describes it. Every comparison with "the deployed board" in sections 3, 4.6 and 8.1 and open items 1 and 28 was made
against THT Rev 1 and has not been redone against Rev 3. Rev 3's TB2 and ALERT routing are in the
[README](../README.md#hardware-ups-monitor-rev-3).

Figures carry the repository's provenance tags: **[M]** measured, **[S]** specification or prior
document, **[D]** derived by the arithmetic shown, **[I]** inferred and not yet tested (with the
observation that would falsify it). An [M] with no other source was read from the board file
saved 2026-11-12 14:25 (sha256 2c31e87128c91911…), by parsing the file and running KiCad 10's
`kicad-cli pcb drc`. Heights tagged "3D models" were read from the board's KiCad 3D export: they
are the models' heights, not the parts'. The 14:25 save moves U4, F1, TB2, Q1, Q2, R1 to R8 and
H2 from the 2026-11-11 16:18 save (sha256 415fe99d8ba69b35…), itself a re-layout of the
2026-11-10 16:06 save (sha256 02d74bea98f1b086…). Text that names "the 2026-11-11 board", "the
16:06 board" or "the 15:22 board" describes that earlier layout and is kept as history, except
where section 7 says it was re-checked. Positions are board coordinates in mm.

---

## 1. The system, the board, and the moment it has to survive

### 1.1 Scope

This UPS has one load: the Xfinity XB7 cable modem, at 12 V DC (owner, 2026-11-09).
- **Not on this system:** the N100DC host and its 18 V Pololu U3V70A boost (owner,
  2026-11-09). BOOST-DS-r1, its EN shed (DR-1/OP-2) and the README's unattended-recovery gap
  do not apply to it.
- **Removed:** the Victron BP-65. The firmware shed through Q1 (section 4.4) is now the only
  low-voltage disconnect above the battery's own BMS (section 1.6).
- **PSU:** a Mean Well HDR-60-12, trimmed to 13.6 V (owner, 2026-11-09; section 1.5).
- **Battery:** a new Cyclenbatt 12 V 10 Ah LiFePO4 pack (owner, 2026-11-09; section 1.6). No
  capacity, resistance or discharge-phase figure measured on the previous pack applies to it.

The board sits on the UPS's 12 V bus.
- It measures the battery branch's voltage, current and power with an INA260, and temperature
  with a DS18B20. It reports both to Home Assistant through ESPHome on a XIAO ESP32-C3.
- **New in Rev 4:** it powers the modem from its own 12 V regulator (U4), in place of the
  BP-65 [S: schematic note]. It also reads whether the PSU's output is present.
- **No separate meter on the modem's lead** (owner, 2027-01-01, revision 18). The
  [Modem Monitor](../Modem-HA-PC-Monitor/) planned on 2026-12-08 is not being built: it would add
  a board, a fuse and a shunt in the modem's own lead, each one more thing that can fail.
  - **On mains:** a Kasa smart plug meters the UPS's wall draw (owner). That figure includes the
    PSU's losses and any charging, so it is not the modem's power alone.
  - **On battery:** the INA260 reads the whole load on the pack, which is the modem, U4's losses
    and the board. GPIO10 shows whether the modem's 12 V rail is up.
  - **Not available:** the modem's own voltage, current and energy, and short dips on its lead.

### 1.2 The unattended moment

A long overnight outage with nobody home. "Working" at that moment means all of the following:
- The modem stays powered while the battery has margin.
- The modem is shed only on battery, and only when the firmware asks.
- No loss of function in the monitor (crash, reset, brown-out, XIAO unplugged) can turn the
  modem off. The firmware requirements in section 8 close the cases where the output is wrong.
- When mains returns, the modem comes back on whatever the firmware is doing.

The enable network in section 4.4 makes the second and fourth promises hold in hardware. It
makes the third hold for any failure that leaves GPIO5 floating or low.

Hardware cannot tell a correct HIGH on GPIO5 from a wrong one. A hold that is never released, or
a shed on a bad reading, sheds the modem at the next outage with a full pack (section 5). Only
the firmware and its commissioning test close those cases (section 8, open items 15 to 17).

### 1.3 Topology

```
120 VAC ─► HDR-60-12, 13.6 V ─┬─► Pololu #5382 ideal diode ─► 12 V bus (Wago)
                              │                                │
                              └─► PSU_SENSE (board)            ├─► INA260 VIN+ ─ shunt ─ VIN− ─► Cyclenbatt 10 Ah
                                                               │
                                                               └─► BUS (board) ─► F1 ─┬─► U3 3.3 V ─► monitor
                                                                                      └─► U4 12 V ─► terminal pin 3 (MODEM +) ─► XB7
```

- **Mains present:** the PSU holds the bus at its set point less the #5382's drop
  (section 1.5). The pack floats, and the PSU carries the board and the modem.
- **Mains lost:** the #5382 blocks, and the pack carries the board and the modem through the
  INA260. U4 holds the modem at 12 V while the bus falls (section 1.4).
- **BUS lands on the bus side of the INA260 (VIN+), not on Battery+.** All of the system's
  load now passes through BUS: 0.98 to 1.28 A at float (section 1.7).
  - If BUS were on Battery+, that current would bypass the shunt on battery. The INA260 would
    read about 0 A while the pack discharged.
  - On mains it would read the load as about 1 A of charge that the pack is not taking [D].
  - The board's net is now named BUS, and its terminal pad carries a "+" on the silk [M]. The
    schematic still calls it BATT_RAW, a name that invites that wiring (open item 10).
- **The modem's return lands on the board, soldered to the GND test pad** (owner, 2027-01-01,
  revision 19). Revisions 14 to 18 had it on the board at TB2 pin 2, which is the same GND copper.
  The +BUS terminal's one GND pole holds the wire to the GND bus, alone.
  - **Why:** U4 holds 12 V above the board's own GND. With the modem's return on the GND bus, an
    open GND lead lets the board's GND rise toward BUS, and the 12 V rail rises with it. A model
    gives about 15 to 21 V at the modem on battery, against the 13.2 V design window [I: 11.8 to
    12.8 V bus, 13 W, 147 to 1047 µF at the load. U4's lockout, overvoltage protection and output
    capacitance, and the XB7's input capacitance, are not published. Falsified by the optional
    bus-return run of bench test T1b].
  - With the return on the board, the same model never exceeds 12.0 V [I]. Either wire coming off
    then only turns the modem off.
  - **Separate poles.** Do not put the return and the GND lead in one ferrule or under one screw.
    If the pair pulled out together, they would stay joined to each other but not to the board,
    which is the fault again.
  - Add no other link from the return to the GND bus: it would hide a lost wire.
  - **Current:** the GND lead now carries the board's whole input current, 2.15 A at peak. That is
    about 4 mV in 6 in of 16 AWG [D: 2.15 A × 0.5 ft × 4.016 mΩ/ft], contacts not included, and
    PSU Sense Voltage reads low by it. The GND test pad carries the modem's 1.49 A peak. It meets
    the GND zone through four 0.5 mm thermal spokes on each layer, the same as TB2 pin 2, and the
    +BUS GND pad joins it solidly [M: Rev 4.1-MODEM zone fills].
  - **Why the test pad and not TB2 pin 2** (revision 19): the peak no longer depends on TB2's small
    (M1.6) screw, the path to the +BUS GND pad is shorter, 28 mm against 44 mm in a straight line
    [D: pad positions], and the DS18B20 lands whole on TB2.
  - **Fit:** the return is 22 AWG. The pad is 2.0 mm with a 1.0 mm hole
    [M: `UPS-Monitor-Rev 4.1-MODEM.kicad_pcb`]; 20 AWG would be tight and 18 AWG does not go in
    [I; falsified by a trial fit]. At the modem's 1.49 A peak, 22 AWG drops about 24 mV per foot
    [D: 1.49 A × 16.14 mΩ/ft].
  - **Tie the return down beside the pad.** If the joint breaks, the modem only turns off, but the
    loose end then sits near 12 V through the modem, and it must not reach another part of the board.
  - **An F2 (0.250 in) quick disconnect joins the return to the modem cable** (owner, 2027-01-01),
    so the board comes out without unsoldering.
    - Put the female, fully insulated, on the modem cable and the male on the board's wire. Pulled
      apart under power, the modem's end sits near 12 V through the modem; the board's end is GND.
    - Label the modem's end. The battery's terminals are F2 too, and this lead on Battery− would be
      the GND-bus fault above.
    - Size each crimp terminal to its own wire: the return is 22 AWG, the modem cable may not be.
  - **The DS18B20 lands on TB2: ground on pin 2, +3V3 on pin 3, DQ on pin 4** (owner, 2027-01-01,
    revision 19). If the GND lead opens, the sensor's ground moves with the board's, so the sensor is
    not a path to the bus [I; falsified if a meter finds continuity from the sensor's ground to the
    GND bus with both +BUS leads off the board]. Its probe is taped to the top of the battery.
  - **TB2's wires:** TB2 is listed for 18 to 30 AWG. PSU_SENSE on pin 1 is 22 AWG (owner,
    2026-12-31). The sensor's three wires are 28 AWG (owner, 2027-01-01), so they are in range.
  - **Superseded:** revision 17 (owner, 2026-12-31) put these two the other way round, the sensor's
    ground on the test pad and the modem's return on TB2 pin 2. It was never wired.
  - **Superseded:** revision 15 (owner, 2026-12-28) ran the sensor's ground to the GND bus. An open
    GND lead would then have made the sensor the board's only path to the bus, with up to about the
    BUS voltage across it, and could have damaged the sensor and the XIAO [I].
  - **Superseded:** the owner's 2026-11-09 layout, never wired, returned the modem to the GND bus.
    The GND lead then carried only the difference between input and output, at most about 0.66 A
    [D: 2.15 − 1.49, Kirchhoff's current law on the board's three power terminals].
  - **Corrected 2026-11-10 (revision 6).** Revision 5 said here that the GND lead "carries the
    same current as its BUS lead". That was wrong: it counted U4's input current and missed that
    the modem's share returned on the GND bus, not through the board. Revision 14's wiring makes
    the two currents equal.
- **Today's tap looks bus-side.** At the 2026-11-05/06 equilibrium, with the board then in
  service, the INA260 read a median of +0.7 mA (n = 17,606) [M: Top-Off design §10.2, rev 0.20].
  A tap on Battery+ would have shown that board's ~35 mA as a standing +35 mA [D].
  - This stays [I] until the wiring is traced. The enclosure wiring was replaced between
    2026-10-31 and 11-04 (owner) and is not drawn in this repository.
  - `docs/wiring.md` is the March 2026 build.

### 1.4 The modem: Xfinity XB7

| Item | Value | Basis |
|---|---|---|
| Input | 12 V DC nominal. Comcast publishes no DC input range. The ±10 % (10.8 to 13.2 V) used in `docs/` comes from IEC 62368-1 design practice | [S: `docs/specifications.md`; I] |
| Connector | 5.5 x 2.1 mm barrel, centre-positive | [S: `docs/wiring.md`] |
| OEM adapter | NBC56B120460VU, 12.0 V / 4.6 A, DoE Level VI (at least 88 %) | [S: adapter label, per `docs/specifications.md`] |
| Power, spot figure | 12.2 W DC, the figure the reports have used since April 2026 | [S: 04-05 and 05-06 reports] |
| Power, from the wall | 12.9 W DC typical and 17.9 W DC peak | [D: 14.7 W and 20.3 W AC on the OEM adapter [M: Kill-a-Watt, `docs/specifications.md`] x 0.88] |
| Power, on battery | Up to about 14.4 W: May 2026's 14.9 W, less about 0.5 W for the monitor, if all of the 2.2 W the 08-31 report could not attribute is the XB7 | [M: 14.9 W / 1.18 A, 05-06 report; D: 14.9 − 0.5; I: 08-31 report, open item 6] |
| Lowest input on record | About 11.71 to 11.74 V at its terminals, computed at the BP-65's 11.80 V disconnect for 2.0 and 1.2 A | [S: `docs/voltage-drop-analysis.md`]. Trips seen at 11.77 V, and after 11.675 V of telemetry [M: README] |
| Switchover | No interruption seen at the XB7 in the 2026-08-29, 09-01 or 09-15 outages. 5 s telemetry cannot resolve under 1 ms | [M: README] |
| Restart | About 3 to 5 min from power to a working Wi-Fi AP | [S: survival-sleep design v12, which gives ~3–4 min and ~4–5 min in two places] |
| Network role | It is the gateway whose Wi-Fi the monitor uses. While the modem is shed, the monitor has no network and reports nothing | [S: firmware header, item ⑦; 09-15 report §5] |

**The x 0.88 is a floor, not a measurement.** It is DoE Level VI's minimum efficiency, not the
adapter's efficiency at about 13 W out of its 55 W. So the DC figures above may read low.
- At 0.92, for example, the peak would be 18.7 W [D: 20.3 x 0.92].
- The failed-shed peak current at the bus would then be 2.24 A instead of 2.15 A
  [D: (18.7 ÷ 0.85 + 0.45) ÷ 10.0 V].
- The first outage will measure bus power directly.

**What Rev 4 changes for the modem:**
- U4 holds the modem's input at 12 V ±4 %, which is 11.52 to 12.48 V [S: Pololu #4984; D]. It
  does so at any bus voltage from 2.8 to 22 V [S]. The XB7 no longer sees the bus.
- The low edge of that band is 0.19 V under the lowest input on record [D: 11.71 − 11.52], and
  inside the inferred ±10 % [D]. Measure U4's output at its VOUT header joint (U4 pad 5) at
  first power; the 2026-11-12 board has no test points (open item 13).
- Behind U4 the XB7 is a constant-power load on the bus. Its bus current rises as the pack
  falls (section 1.7).

### 1.5 The PSU: Mean Well HDR-60-12 at 13.6 V

| Item | Value | Basis |
|---|---|---|
| Rating | 12 V, 4.5 A, 54 W | [S: HDR-60-SPEC, file dated 2026-10-09] |
| Adjust range | 10.8 to 13.8 V. `docs/design-rationale.md` and `docs/component-selection.md` give 10.2 to 13.8 V | [S] |
| Set point | 13.6 V (owner, 2026-11-09). Whether the trimmer is lacquered at this setting is not recorded | — |
| Tolerance | ±1.0 %, including set-up, line and load regulation; ±0.03 %/°C | [S] |
| Ripple and noise | 120 mVp-p max | [S] |
| Over-voltage protection | 14.2 to 16.2 V. "Shut down o/p voltage, re-power on to recover." `docs/bom.md` and `docs/specifications.md` give 13.8 to 16.2 V, from a source revision they do not record | [S] |
| Overload | 105 to 160 % of rated power. Constant-current limiting from 50 to 100 % of rated output voltage; hiccup below 50 %; recovers automatically (p. 2, read 2026-11-10; open item 20, closed) | [S] |
| Efficiency | 88 % typical (230 VAC, rated load) | [S] |
| Hold-up | 12 ms typical at 115 VAC, full load | [S] |
| Set-up / rise | 500 ms / 50 ms at 115 VAC, full load | [S] |

**Why 13.6 V is now possible.** The 13.3 V float was a ceiling set by the XB7 on the bus.
- It kept the modem's terminals at 13.11 to 13.14 V at most [S: `docs/voltage-drop-analysis.md`],
  at the cost of holding the previous pack near 65 % SOC [S: README, Operating Modes item 1;
  05-06 report §4.3].
- Behind U4 the modem sees 11.52 to 12.48 V whatever the bus does. The bus limit on this board
  is now U4's 22 V input maximum [S], not the modem [D].

**At the bus:**
- The bus floats at 13.571 to 13.587 V [D: 13.6 V less the #5382's regulated 13 to 29 mV, per
  the 2026-10-29 correction in `docs/component-selection.md`].
- That is 0.8 V under the bottom of the label's 14.4 to 14.6 V charge range [D: 14.4 − 13.6].
- It is 0.71 V under the lowest BMS cut seen on the bench pack (section 1.6) [D: 14.310 − 13.6].

**Margin to the PSU's own OVP**, by the method of Top-Off §4.1:
- Worst-case output: 13.6 + 0.136 (1 %) + 0.102 (25 °C x 0.03 %/°C) + 0.060 (half of 120 mVp-p)
  = 13.898 V [D, for an assumed 25 °C rise].
- Against the 14.2 V floor on the 2026-10-09 datasheet: 0.302 V of margin [D].
- Against the 13.8 V floor in the repository's earlier figures: the set point is 0.2 V under
  it, and the worst case is 0.098 V over it [D].
- **The OVP latches.** A trip would leave the PSU off with mains present [S].
  - The pack would carry the modem, and PSU_SENSE would read about 0 V.
  - The board would treat that as an outage and shed at 11.8 V.
  - Nothing would recover until AC is cycled at the PSU [D].
  - Which range the installed unit has is open item 11.

**Recharge:**
- After an outage the pack gets the PSU's output less the load: 3.22 to 3.52 A at rated
  current [D: 4.5 A − 0.98 to 1.28 A].
- On 2026-09-15 the PSU ran briefly into its overload band: 77.66 W, 143.8 % of nameplate
  [D: 09-15 report §7.4]. It was a transient of minutes [S: Top-Off §4.1].
- At the Rev 4 load, the same 77.66 W at an assumed 13.0 V bus would put 4.64 to 4.95 A into
  the pack [D: 77.66 W ÷ 13.0 V = 5.97 A, less 1.02 to 1.34 A of load].
- **That is the bottom of the range, not a bound** (peer review, S1). The 143.8 % shows only
  that the limit is at least that high. The datasheet allows up to 160 % [S]. At 160 % and a
  13.0 V bus:
  - read as current, 1.6 x 4.5 A = 7.20 A, which puts 5.86 to 6.18 A into the pack [D];
  - read as power, 1.6 x 54 W = 86.4 W [D], and 86.4 W ÷ 13.0 V = 6.65 A, which puts 5.31 to
    5.63 A into the pack [D].
- **Both exceed the 5.0 A** that the bench pack's "max charge .5c" label allows
  [S: Top-Off §11.1; D: 0.5 x 10 Ah].
- **Whether the pack draws enough to reach the PSU's limit is not measured** [I]. It depends on
  two things:
  - the headroom over the charge plateau, which the 13.6 V set point raises by 0.3 V;
  - the resistance of the battery branch.
  This is falsified if the first recharge's logged peak into the pack stays at or under 5.0 A
  (open item 19).
- **If the pack does reach the limit,** the PSU spends much of the recharge in its overload band.
  The datasheet lists that band under PROTECTION, not under OUTPUT: "105 ~ 160% rated output
  power", with "Constant current limiting within 50% ~100% rated output voltage" and "Hiccup
  mode when output voltage <50%", each recovering automatically [S: HDR-60-SPEC, 2026-10-09,
  p. 2]. So between 6.8 V and 13.6 V it limits current and keeps running (open item 20, closed).
- **The BMS's charge over-current limit is not documented.** A trip there would drop the load
  suddenly, and the PSU's latching OVP has only 0.302 V of margin [I].
- **The #5382 can carry it.** It is rated 10 A, < 10 mΩ, on an LM74700-Q1 [S: Pololu #5382
  product page, read 2026-11-10], so 7.20 A is 72 % of its rating [D].
- **The PSU-positive fuse is the tight one.** The enclosure fuses PSU positive at 7.5 A and the
  battery lead at 10 A (owner, 2026-11-09).
  - At the 160 % ceiling the PSU's 7.20 A is 96 % of the 7.5 A fuse [D: 7.20 ÷ 7.5]. The
    6.18 A into the pack is 62 % of the 10 A fuse [D: 6.18 ÷ 10].
  - 96 % is above the rule-of-thumb 75 % (section 1.7), and above what the fuse's own sheet
    allows. The owner supplied the sheet for the enclosure's blade fuses (2026-11-10):
    Littelfuse MINI, 32 V. It allows a 7.5 A link 6.4 A of continuous load at 20 °C and 6.0 A
    at 40 °C, and a 10 A link 9.2 A and 8.6 A [S: Littelfuse MINI 32 V datasheet, revised
    2024-09-27, p. 3, derating table, which includes a 20 % margin].
    - The PSU's 7.20 A ceiling is over the 7.5 A link's allowance. Its rated 4.5 A is inside
      it, and so is the 10 A link's 6.18 A [D: against 6.4 A and 9.2 A].
    - It is not a prompt trip. At 110 % of rating, 8.25 A, the sheet's shortest opening time
      is 360 000 s, which is 100 h [S: same, p. 3; D: 1.1 x 7.5]. The sheet does not say what
      hours above the allowance do to the link.
  - The first recharge's logged peak decides whether the PSU gets there (open item 19). The
    PSU's output is the pack's current plus the 0.98 to 1.28 A load (section 1.7).
  - A PSU fuse that opens leaves the PSU running with no path to the bus. Section 5's row for
    that case applies if PSU_SENSE taps on the PSU side of that fuse. Where it taps is not
    recorded. Tapping on the bus side of the fuse turns that case into an ordinary outage
    (section 3).

### 1.6 The battery: a new Cyclenbatt 12 V 10 Ah LiFePO4

| Item | Value | Basis |
|---|---|---|
| Identity | New Cyclenbatt 12 V 10 Ah LiFePO4. Whether it is the "second, new Cyclenbatt 12.8 V 10 Ah" pack used on the top-off bench from 2026-10-28 is not recorded (open item 12) | Owner, 2026-11-09; [S: Top-Off §11.1] |
| Build | 4S LiFePO4, sealed: no balance taps, no BMS telemetry | [S: README, for the previous pack of this model; I for this one] |
| Label | The bench pack reads "12.8 V 10 Ah" and "max charge .5c 14.6v max". The previous pack's label gives a 14.4 to 14.6 V charge voltage and charging only above 32 °F, with no upper charge temperature | [S: Top-Off §11.1; §3, RQ-9 to RQ-11] |
| BMS | 10 A discharge rating; under-voltage cutoff 10.0 V. The over-voltage cutoff is not documented | [S: `docs/component-selection.md`; `docs/specifications.md` and its 2026-10-16 correction, for the previous pack; I for this one until open item 12 closes] |
| BMS cuts seen | On the bench pack, three cuts on charge at VBUS 14.310 to 14.315 V and 0.95 to 1.30 A (2026-10-28) | [M: Top-Off §11.1] |
| Capacity | Nameplate 10 Ah. Not measured on this pack (section 1.8, open item 14) | [S] |
| Float | 13.6 V set point, 13.571 to 13.587 V at the bus (section 1.5). The SOC that holds is not measured | [D; I] |
| Temperature | DS18B20 on TB2 (section 4.6) | — |

**Protection on this system**, top to bottom:
1. Over-voltage: the PSU's own OVP, 14.2 to 16.2 V, or 13.8 to 16.2 V (open item 11), latching
   [S].
2. Over-voltage: the BMS, cutoff undocumented [S].
3. Under-voltage: the firmware shed at 11.8 V, on battery only (section 8). It is not
   independent of the firmware.
4. Under-voltage: the BMS at 10.0 V [S for the previous pack; I for this one, open item 12]. U4
   runs down to 2.8 V input [S], so it adds no floor of its own.
5. Over-current: F1 for the board and the modem (section 4.1), the 10 A fuse on the battery
   lead (owner, 2026-11-09), and the BMS's 10 A [S for the previous pack; I for this one].

### 1.7 Load and current budget

**Inputs:**
- XB7: 12.2 to 14.4 W typical and 17.9 W peak (section 1.4).
- U4 efficiency: 85 to 95 % [S: Pololu #4984]. Pololu's efficiency graph for this module, read
  2026-11-12, gives about 96 % at 1.0 to 1.5 A out with 12 V in [S: section 4.3]. The budget
  below keeps 85 % as its floor, because the graph has no curve between 5 and 12 V in.
- The board's own ~35 mA [S: firmware header], taken as 0.45 W [D: about 35 mA x 12.8 V].

**Power at the bus** = XB7 ÷ efficiency + 0.45 W [D]:
- Typical, low: 12.2 ÷ 0.95 + 0.45 = 13.29 W.
- Typical, high: 14.4 ÷ 0.85 + 0.45 = 17.39 W.
- Peak: 17.9 ÷ 0.85 + 0.45 = 21.51 W.
- The schematic note's 13.4 W is the low end. It implies 94 % efficiency [D: 12.2 ÷ (13.4 − 0.45)].

**Current at the bus** = power ÷ bus voltage [D]:

| Bus voltage | Typical, 13.29 to 17.39 W | Peak, 21.51 W |
|---|---|---|
| 13.58 V, float (from the PSU) | 0.98 to 1.28 A | 1.58 A |
| 12.8 V, mid-discharge | 1.04 to 1.36 A | 1.68 A |
| 11.8 V, the shed threshold | 1.13 to 1.47 A | 1.82 A |
| 10.0 V, the BMS cutoff, if the shed fails | 1.33 to 1.74 A | 2.15 A |

**What the figures bound:**
- **F1** (section 4.1), a 5 A Littelfuse 0251005.MXL very-fast-acting link. Its sheet allows
  3.75 A for continuous operation [S: Littelfuse 251 datasheet, p. 2, note 1, "standard
  derating of 25%"; D: 5 x 0.75].
  - The highest continuous current is 1.74 A, with a failed shed at the BMS cutoff: 35 % of the
    5 A rating and 46 % of the 3.75 A allowance [D: 1.74 ÷ 5; 1.74 ÷ 3.75].
  - Down to the shed threshold it is 1.47 A: 29 % and 39 % [D: 1.47 ÷ 5; 1.47 ÷ 3.75].
  - The 2.15 A peak is 43 % and 57 % [D: 2.15 ÷ 5; 2.15 ÷ 3.75], so even the peak sits inside
    the continuous allowance.
  - Uncertainty: the sheet's temperature re-rating applies on top of the 25 %. Read off its
    plot, it is about 100 % at 25 °C and about 92 % at 125 °C [S: same, p. 2]. The enclosure's
    temperature is not measured.
  - Revision 9 described the 3.15 A Schurter time-lag link the 2026-11-12 board named.
- **U4:**
  - Peak output 1.49 A [D: 17.9 W ÷ 12 V], against the 2.5 A Pololu lists [S].
  - Typical loss 0.64 to 2.54 W [D: 12.2 x (1/0.95 − 1); 14.4 x (1/0.85 − 1)]. Pololu warns
    the module can get hot enough to burn [S].
  - At the graph's 96 % [S], which holds with 12 V or more in, the typical loss is 0.51 to 0.60 W
    and the peak 0.75 W [D: 12.2, 14.4 and 17.9 x (1/0.96 − 1)]. The bus is above 12 V at
    float and at mid-discharge (table above). The 2.54 W end, and 3.16 W at peak [D: 17.9 x
    (1/0.85 − 1)], apply only if efficiency below 12 V in falls toward the graph's 5 V curve
    [I: falsified by the bench test in section 4.3].
- **Board copper:** the narrowest tracks on the modem's path are VIN at 1.5 mm and
  +12V_MODEM at 1.1 mm, each run on both layers (section 4.1) [M]. One 1.5 mm track carries
  about 3.21 A at a 10 °C rise and one 1.1 mm track about 2.56 A, against peaks of 2.15 A and
  1.49 A that two tracks share. (Revision 9 gave 3.95 A for the 2026-11-12 board's single
  2.0 mm track, and revision 7 3.7 A for the 16:06 board's 1.85 mm.)
  - [D: IPC-2221 external layers, 0.048 x 10^0.44 x A^0.725, with A = 81.4 mil² (59.1 mil x
    1.378 mil) and 59.7 mil² (43.3 mil x 1.378 mil).]
  - The board's stackup records 35 µm (1 oz) copper on both layers [M]. Revisions 1 to 4 assumed
    it.
- **BMS:** the 2.15 A peak against its 10 A rating [S].
- **PSU at float:** 22 to 28 % of its 4.5 A rating [D: 0.98 ÷ 4.5; 1.28 ÷ 4.5].

### 1.8 Runtime: an estimate, not a measurement

**This pack has not been discharged.** Its usable energy between the 13.6 V float and the
11.8 V shed is unknown. The figures below are a bracket from arithmetic, not a prediction.

Runtime = usable Wh ÷ bus power, 13.29 to 17.39 W [D]:
- At the 53.271 Wh the previous pack delivered in May 2026 from a 13.3 V float [M: 05-06
  report]: 3.06 to 4.01 h.
- At this pack's nameplate, 128 Wh (10 Ah x 12.8 V) [S: label; D]: 7.36 to 9.63 h. Revision 2
  used the original 9 Ah design's 112.5 Wh here [S: `docs/specifications.md`], which gave 6.47 to
  8.46 h.

Neither end is a bound. A new pack should beat the old pack's May figure, and a 13.6 V float
should start it fuller than 13.3 V did, but neither is measured [I]. The falsifier is the first
coulomb-counted discharge of this pack to the shed (open item 14).

## 2. Block diagram

```
BUS+ (Wago bus) ── F1 ── VIN ─┬─ U3 Pololu D24V7F3 ── +3V3 ── XIAO, INA260 logic, DS18B20, R1
                              └─ U4 Pololu S13V25F12 (EN) ── +12V_MODEM ── terminal pin 3 ── XB7
                                         ▲
GPIO5 MODEM_OFF ── R2/R3 ── Q1 ──────────┘  (Q1 pulls EN low = modem OFF)
                             ▲
PSU_SENSE ─┬─ R4/R5 ── Q2 ───┘  (Q2 clamps Q1's base while mains is present)
           └─ R7/R6, C7 ── GPIO4 (ADC)
INA260 (U2) ── I2C GPIO6/7, Alert GPIO3 (R1 pull-up)      DS18B20 (TB2) ── GPIO10 (R8 pull-up, DNP)
Rev 4.1-MODEM (section 4.8): DS18B20 (TB2) ── GPIO2;  +12V_MODEM ── R9/R10 ── GPIO10 (MODEM_12V_SENSE)
```

## 3. Interfaces

| Ref | Part | Pin 1 | Pin 2 | Pin 3 | Pin 4 |
|---|---|---|---|---|---|
| BUS | Phoenix 1984620 (PT 1,5/3-3,5-H), 3.5 mm, 3-pole, on KiCad's PT-1,5-3-3.5-H footprint | BUS, silk "+BUS", to F1. It lands on the bus side of the INA260 (section 1.3) | GND, silk "GND": to the GND bus, alone (section 1.3) | +12V_MODEM (U4 output), silk "+12V" and "MODEM": to the 3 A fuse and the XB7's 5.5 x 2.1 mm centre-positive barrel | |
| TB2 | 4-pole, 2.54 mm, on KiCad's TE 282834-4 footprint; its Value names VN04A1500000G | +3V3, silk "+" | DQ (GPIO10), silk "DQ", placed between pads 2 and 3 | GND, no silk label | PSU_SENSE, silk "PSU_SENSE" |

**Revision 9: the two small terminals are now one, TB2** (2026-11-12 board) [M].
- The 2-pole PSU_SENSE block is gone. PSU_SENSE is TB2's pad 4.
- TB2's order is new again: pad 1 +3V3, pad 2 DQ, pad 3 GND, pad 4 PSU_SENSE.
- Wire it by the table above and a meter, not by an earlier revision of this document and not by
  the silk alone: the GND pole has no label.
- **Rev 4.1-MODEM swaps pads 2 and 3:** pad 1 +3V3, pad 2 GND, pad 3 DQ (GPIO2), pad 4
  PSU_SENSE (section 4.8).

**One 3-pole block replaces revision 4's separate BUS and MODEM blocks** [M]. Its only GND pole
is the board's return; the modem's return goes to the GND test pad, not to the GND bus
(section 1.3, revision 19).

**The BUS terminal is a Phoenix PT 1,5/3-3,5-H, order number 1984620** [M: the board's Value
field, 2026-11-28 12:06]. It replaced the 2026-11-12 board's 3.81 mm Phoenix 5442769 (revision
9) and is first seen on a 2026-11-22 save [M] (open item 26).
- **Pad order since 2026-11-20** (owner): pad 1 BUS, pad 2 GND, pad 3 +12V_MODEM [M]. The
  2026-11-12 board had +12V_MODEM on pad 1 and BUS on pad 3. Wire by the table above and a
  meter, not by an earlier revision of this document.
- The silk names each pole: "+BUS" beside pad 1, "GND" beside pad 2, "+12V" and "MODEM" beside
  pad 3 [M] (open item 36, closed).
- The pads are 3.50 mm apart with a 1.2 mm drill; pad 1 is 2.2 mm, pads 2 and 3 are 2.0 mm [M].
  The catalogue gives the 3.5 mm pitch [S: Phoenix Contact, COMBICON compact catalogue, p. 2].
  The footprint is KiCad's generated one for this part [M: its name]; no Phoenix drawing of
  1984620 has been read, so the pin against the 1.2 mm hole is not checked.
- The footprint's courtyard is 8.69 x 11.59 mm and overhangs the board outline by 0.36 mm on
  the left and 0.13 mm at the bottom [M]. No copper or hole is involved.

**Ratings.** 1984620 is rated 17.5 A by IEC and 10 A and 300 V by UL, for 26 to 16 AWG wire
[S: same, p. 2]. Its strip length and screw torque were not read. The BUS lead pair is 16 AWG
(owner, 2026-11-09), the largest wire the block takes.
- Revision 9's figures for 5442769 (13.5 A, 200 V, 3.81 mm, a 1.1 mm hole) no longer apply.
- **Hold the block while tightening.** Revision 9 took this from the 5442769 sheet's
  application note; 1984620's own sheet was not read for it.
- **TB2 carries PSU_SENSE as its fourth pole** (2026-11-12 board).
  - Its footprint is KiCad's TE 282834-4: 2.54 mm pitch, 1.30 mm holes, 2.10 mm pads [M].
    Revision 9 gave 1.20 mm in error; every save read since 2026-11-13 has 1.30 mm [M]. The
    16:18 board's 2-pole TE 282834-2 and revision 7's Phoenix 5442756 are no longer on the
    board.
  - Its Value field is a footprint-style name, "TerminalBlock_VN04A1500000G_1x04_P2.54mm_
    Horizontal", and its 3D model is TE's [M]. No maker's sheet for either part has been read.
    This document claims no current, voltage or wire-size rating and no body height for it
    (open item 30). The BOM inherits that Value, so the BOM line does not name a part (item 5).
  - In service PSU_SENSE carries about 0.23 mA (section 4.5); a fault current is the tap fuse's
    job (below).

**No pole is left unconnected any more** [M]. The 16:06 and 16:18 boards' 2-pole PSU_SENSE block
had one NC pole, by decision (owner, 2026-11-10). On the 2026-11-12 board PSU_SENSE is one pole
of TB2.
- The decision behind the NC pole stands: no ground wire runs with the sense lead. The PSU's
  negative already reaches the board through the GND bus and the board's GND pole, and the two
  dividers return that way.

**Test points:** none [M]. The 16:18 board's VIN test point was removed on 2026-11-12; the 16:06
board's GND, 3V3, MODEM_EN and +12V MODEM test points went on 2026-11-11.
- U4 stands on the top side (section 4.3), so its five header joints are soldered on the back.
  Probe them there: pad 1 MODEM_EN, pad 2 VIN, pads 3 and 4 GND, pad 5 +12V_MODEM [M].
- The only silk left at U4 is "GND", beside pads 3 and 4, on the front under the module [M].
  The 16:18 board's "MODEM_EN" and "+12V MODEM" labels are gone.

**PSU_SENSE wiring.** It is wired to the Mean Well HDR-60-12 output, upstream of the Pololu #5382
ideal diode, so it reads about 0 V with mains off (owner, 2026-11-08). With mains on it reads the
PSU's 13.6 V set point (section 1.5). The commissioning backfeed
test measured 0.10 V there [M: commissioning test, as recorded 2026-11-08].

**The PSU_SENSE lead is unfused** (owner, 2026-11-09). **Fuse it at the tap end, at 0.5 A**
(recommended; revision 4 said 0.5 to 1 A; open item 25):
- **The board's sense copper is the thinnest unprotected conductor on it.**
  - On the 2026-11-12 board the track is 0.50 mm wide throughout, with no via: 15.73 mm on the
    back from TB2 pad 4 to R7, then 14.09 mm on the front to R4 [M]. The 16:18 board's 0.20 mm
    segment is gone.
  - A 0.50 mm track carries 1.45 A for a 10 °C rise and fuses near 4.6 A [D: IPC-2221 and
    Preece, 35 µm copper]. That is still below the 4.73 to 7.20 A the PSU can feed into a
    short.
  - A 0.5 A time-lag link's 1.05 A overload warms it 4.8 °C; a 1 A link's 2.1 A warms it
    23 °C [D].
  - Revision 7 gave 3.1 A, 11 °C and 54 °C for the 16:06 board's 0.30 mm track.
- **The PSU does not protect a thin sense wire.** It hiccups only when a fault pulls its output
  below 50 %, which is 6.8 V [S: section 1.5; D]. A partial short that holds the output above
  that is fed continuously in the overload band, 4.73 to 7.20 A [D: 1.05 x 4.5; 1.6 x 4.5]. If
  the #5382 fails short, the pack can feed the fault as well.
- **The 7.5 A PSU-positive fuse does not protect it either.** It is rated above the PSU's
  maximum output (section 1.5). And if the tap is on the PSU side of that fuse, the sense wire is
  not in its path at all.
- **It costs no accuracy.** The sense load is about 0.23 mA (section 4.5). Even 10 Ω of fuse
  resistance against the dividers' 118 to 122 kΩ is under 85 ppm [D: 10 ÷ 118k].
- **It fails safe.** A blown sense fuse looks like the wire coming off (section 5). The mirror
  alert in section 8 reports it.
- **Where to tap.** Tap between the 7.5 A fuse and the #5382, still upstream of the diode so the
  pack cannot backfeed it. Then a blown PSU fuse reads as an ordinary outage and the shed logic
  handles it, rather than leaving the PSU running with no path to the bus (section 1.5). For
  Rev 4 the owner has chosen this point: the #5382's input, in 22 AWG (2026-12-31). Not the PSU's
  second + terminal, which is ahead of the fuse. Where the enclosure in service taps is not
  recorded.

**TB2 pin order is a wiring hazard.**
- The 2026-11-12 board runs pad 1 +3V3, pad 2 DQ, pad 3 GND, pad 4 PSU_SENSE [M]. That is the
  third order in three layouts: the 16:18 board ran DQ / GND / +3V3, and revisions 1 to 7
  described 3V3 / GND / DQ.
- The deployed board's JST-XH ran GND / DQ / 3V3 [M: `UPS-Monitor-THT.kicad_pcb` in the repo].
  The DS18B20's own order is GND / DQ / VDD.
- The silk does not label every pole [M]. "+" sits 0.80 mm from pad 1 along the row and
  "PSU_SENSE" beside pad 4. "DQ" sits between pads 2 and 3, 1.13 mm from pad 2 and 1.41 mm
  from pad 3, and pad 3 (GND) has no label (open item 1).
- PSU_SENSE now sits beside GND. A sense lead landed one pole over, on pad 3, shorts the PSU's
  output through the sense lead, which is unfused today (below; section 5) [D].
- On Rev 4.1-MODEM pad 3 is DQ, so a sense lead landed one pole over puts the PSU's 13.6 V on
  GPIO2 instead, with nothing in series (section 4.8; item 40) [D].
- **From 2026-11-30** TB2 runs pad 1 PSU_SENSE, pad 2 GND, pad 3 +3V3, pad 4 DQ (section 4.9)
  [M]. PSU_SENSE sits beside GND again: a sense lead one pole over, on pad 2, shorts the PSU
  through the lead until it is fused (item 25); two poles over, on pad 3, it puts 13.6 V on
  the +3V3 rail [D]. DQ (pad 4) now has only +3V3 beside it.
- Still check the pins with a meter before the sensor goes on (see section 9).

## 4. Circuit blocks

### 4.1 Input and fuse
BUS + reaches F1, a Littelfuse 0251005.MXL axial link standing on the back, and leaves as VIN.
- Track widths along each load path, on the 2026-11-28 12:06 board [M]:
  - BUS, terminal pad 1 to F1 pad 1: 2.2 mm on both layers, 5.34 mm long.
  - VIN, F1 pad 2 to U4 pad 2: 1.5 mm on both layers, about 24.7 mm, in one chain through C5,
    U3's VIN pin, C4 and C6. Two vias, 0.6 mm with a 0.3 mm drill, tie the layers. The only
    wider copper is two 2.2 mm stubs under 0.15 mm long, at U4 pad 2 and C4 pad 1.
  - +12V_MODEM, U4 pad 5 to terminal pad 3: 1.1 mm on both layers, 22.4 mm on the back and
    24.4 mm on the front. A 0.25 mm stub on the back, 16.6 mm long, feeds R9 (section 4.8).
  - No via sits on BUS, +12V_MODEM or PSU_SENSE. The non-GND vias are VIN's two and one each
    on Q1's and Q2's base nets.
  - Revision 9 gave the 2026-11-12 board's single-layer widths: BUS 2.5 mm, VIN 2.0 and
    1.5 mm, +12V_MODEM 2.0 and 2.5 mm.
  - Section 7 checks every net's width against its load and against the fuse behind it.
- Track resistance, both layers together [D: pcb-eval netdrop, a 2-D solve of the copper with
  its pads, 35 µm, on the 09:28 and 10:32 saves; these nets' tracks are unchanged at 12:06]:
  - BUS 0.377 mΩ, VIN 2.048 mΩ, +12V_MODEM 4.525 mΩ.
  - Terminal to U4's input, copper only: 2.43 mΩ, which drops 5.2 mV at the 2.15 A peak. F1's
    cold resistance, 15.8 mΩ, adds 34 mV [S: Littelfuse 251, p. 2; D: 2.15 x 0.0158].
  - U4's output to the terminal: 6.7 mV at the 1.49 A peak [D: 1.49 x 4.525 mΩ].
  - Length ÷ width x 0.49 mΩ per square, the method of earlier revisions, gives 0.59, 4.05 and
    4.99 mΩ [D]. It counts the track under each pad, so it overstates the VIN chain most.
  - Revision 9 had 8.71 and 7.73 mΩ on the 2026-11-12 layout.
- F1 now carries U4 (the modem) as well as U3, which is the whole system's load.
  - The schematic note puts that at about 1.1 to 1.2 A at 12 to 11.8 V [S: schematic note, D:
    13.4 W bus load / V].
  - Section 1.7 bounds it at 0.98 to 1.74 A continuous and 2.15 A peak [D].
- The owner first gave 2 to 2.5 A (2026-11-08). A time-lag, DC-rated link is advised (schematic
  note). Section 1.7 gives the margin at each end of that range.
- **Revision 3 advised 2.5 A** (peer review, S4; superseded below). A failed shed at the BMS
  cutoff runs a 2 A link at 87 % and a 2.5 A link at 70 % [D: 1.74 ÷ 2.0, 1.74 ÷ 2.5]. Down
  to the shed threshold the figures are 74 % and 59 % [D: 1.47 ÷ 2.0, 1.47 ÷ 2.5]. Only
  2.5 A stays under the 75 % guidance in both cases [D: 70 % and 59 %].
- **The board now names a 5 A very-fast-acting link** [M: F1's fields on the 2026-11-28 12:06
  board, "FUSE BRD MNT 5A 125VAC/VDC AXIAL, 0251005.MXL"; owner, 2026-11-25]. It supersedes
  the 3.15 A time-lag link chosen on 2026-11-10 (open item 21).
  - **The link.** 0251005 is a Littelfuse PICO II 251, 5 A, rated 125 V, interrupting 300 A at
    125 VDC [S: Littelfuse 251 datasheet, revised 2024-09-26, p. 2, row 0251005]. The bus is
    13.6 V DC, far inside that. What the pack can deliver into a short is not recorded here.
  - The schematic note advised a time-lag link (above); this one is very-fast-acting
    [S: same, p. 1].
  - **Its gates** [S: same, p. 1]: it carries 100 % of rating for at least 4 h and opens
    within 1 s at 200 %, which here are 5 A and 10 A [D]. The sheet gives no opening time
    between those. Its average time-current curve is too coarse to read for the 5 A line, so
    no time is quoted from it.
  - **Its continuous allowance** is 3.75 A, after the sheet's standard 25 % derating [S: same,
    p. 2, note 1; D: 5 x 0.75]. Section 1.7's currents sit inside it: 1.74 A failed-shed,
    1.47 A to the shed threshold and 2.15 A peak are 46 %, 39 % and 57 % of it [D].
  - **Its loss** is 73 mW at the 2.15 A peak, on its 15.8 mΩ cold resistance [S: same, p. 2;
    D: 2.15² x 0.0158]. The sheet's nominal drop at rated current is 0.11 V.
  - **The copper behind it survives the worst the link allows.** The VIN run, 1.5 mm on both
    layers, rises 5.7 to 8.7 °C at 5 A, which the link may carry for 4 h or more, and 27 to
    42 °C even if 10 A were held, which it opens within 1 s [D: IPC-2221, external, 35 µm;
    section 7].
  - **Inrush is not checked.** Its melting I²t is 4.14 A²s [S: same, p. 2], against 22 A²s
    for the 3.15 A time-lag link revision 9 described [S: Schurter, p. 3]. Plugging the bus in
    charges C4 and the modules' input capacitors through F1; that current was not measured.
    Measure it, or watch for a link that opens on connection (open item 41).
  - **No holder.** F1 stands on the back on a vertical axial footprint, soldered in (section
    6). A blown link is replaced with an iron, not by hand.
- Revision 9's figures for the 3.15 A Schurter 0001.2509 time-lag link and its Würth
  696108003002 holder are in that revision (commit b1980f4); their datasheets stay under
  Sources.
- **The BUS lead's own fuse must be rated above F1,** so that a fault on the board opens F1 and
  not the lead.
  - The enclosure has three fuses (owner, 2026-11-09):
    - 3 A on the modem lead, between terminal pin 3 (+12V_MODEM) and the XB7's barrel jack;
    - 7.5 A on PSU positive;
    - 10 A on the battery lead.
  - **The 3 A fuse is downstream of U4,** so it does not protect the BUS lead and needs no
    coordination with F1. The XB7's 1.49 A peak is 50 % of it [D: 1.49 ÷ 3].
    - The fuse's sheet allows a 3 A link 2.5 A of continuous load at 20 °C and 2.2 A at 60 °C
      [S: Littelfuse MINI 32 V datasheet, p. 3], so 1.49 A is inside it.
    - Its typical cold resistance is 33.75 mΩ, which drops 50 mV at 1.49 A ahead of the XB7
      [S: same, p. 2; D: 1.49 x 0.03375] (open item 13).
    - A short that U4 feeds at its 5.1 A limit is 170 % of the link, which the sheet opens
      within 600 s [S: same, p. 3, the 135 % gate; D: 5.1 ÷ 3].
  - **The BUS lead pair is 16 AWG, about 6 in long, with no fuse of its own** (owner,
    2026-11-09). In Rev 4 that lead
    carries the whole system's load: 0.98 to 1.74 A continuous and 2.15 A peak (section 1.7).
    Rev 1's lead carried only the board's ~35 mA.
    - Its protection is the 10 A battery fuse and the 7.5 A PSU fuse, both upstream of it.
      The US electrical code's small-conductor rule allows 16 AWG copper a 10 A device with
      continuous load up to 8 A [S: NEC 240.4(D)(2), as quoted by secondary sources; the code
      text itself was not read]. That rule is for building wiring and is used here as a
      benchmark only. The lead's 1.74 A continuous is far under it [D].
    - The owner supplied the hook-up wire's sheet (2026-11-10): CnC Tech UL 1569, PVC, rated
      105 °C and 300 V, flame class VW-1. Its 16 AWG is 26 strands of 0.254 mm, 1.25 mm²,
      2.40 mm over the insulation, and 14.6 Ω/km at most [S: CnC Tech, UL 1569 Hook-Up Wire,
      P/N 1569-XX-1-0500-0XX-1-TS, pp. 1, 2]. That is inside the terminal's 16 AWG limit
      [S: Phoenix COMBICON compact catalogue, p. 2].
      - Each 6 in conductor is 2.2 mΩ and dissipates 0.22 W at 10 A [D: 14.6 Ω/km x 0.1524 m;
        10² x 0.0022].
      - The sheet gives no current rating, so the 10 A benchmark above still stands on the
        code's figure alone. The marking on the lead itself was not read.
    - The terminal takes 17.5 A (IEC) and 10 A (UL) [S: Phoenix COMBICON compact catalogue,
      p. 2], and the BUS track, 2.2 mm on both layers, rises 14.6 to 22.5 °C at a sustained
      10 A [D: IPC-2221]. So the lead, the terminal and the track ahead of F1 all stand behind
      the 10 A fuse. The terminal's UL figure equals that fuse's rating, with no margin.
      - On the 2026-11-28 12:06 board that track is 5.34 mm long on each layer (26.3 mm on the
        2026-11-12 board, where revision 9 gave 57 °C for its single 2.5 mm track). Its edge
        comes no nearer than 4.47 mm to H3's centre [M].
    - Selectivity: the upstream fuses are 10 A and 7.5 A against F1's 5 A, and F1's melting
      I²t is 4.14 A²s [S: Littelfuse 251 datasheet, p. 2]. The owner supplied the enclosure
      fuses' sheet (2026-11-10): Littelfuse MINI blade fuses, 32 V DC, interrupting 1000 A.
      Typical I²t is 122 A²s for the 10 A link and 82 A²s for the 7.5 A [S: Littelfuse MINI
      32 V datasheet, revised 2024-09-27, pp. 1, 2].
      - **In a hard short on the board F1 melts first.** The 10 A link needs 29.5 times F1's
        melting I²t and the 7.5 A link 19.8 times [D: 122 ÷ 4.14; 82 ÷ 4.14]. Those are
        typical values, and F1's clearing I²t at 12 V is on neither sheet [I: falsified by a
        bench short on VIN that opens the 10 A link].
      - **From 10 A up the order is not guaranteed.** F1 opens 10 A (200 %) within 1 s
        [S: Littelfuse 251, p. 1]. The 10 A link may open in 0.75 s at 13.5 A (its 135 %
        gate, 0.75 to 600 s) [S: Littelfuse MINI, p. 3; D: 1.35 x 10]. Neither sheet gives a
        time between those gates. Revision 9 found the same overlap around 13 A for the
        3.15 A link.
      - **Between 5 and 10 A only F1 can open.** The upstream links are under their ratings
        there, and the PSU's 7.20 A ceiling is 96 % of the 7.5 A link [D: 7.20 ÷ 7.5]. F1's
        sheet gives no opening time short of 4 h below 200 %, so such a fault may run for a
        long time; the copper behind F1 carries it (above). Revision 9 gave the Schurter
        link's gates here.
      - If the 10 A link does open first, the pack is off the bus while the PSU carries the
        load. The INA260 would then read the PSU-held bus and no pack current, as it does
        with a full pack at float, and the next outage would drop the modem at once
        [I: falsified by a section 8 alert that fires with the battery lead open].
- Bulk decoupling on VIN: C4 47 µF 63 V aluminium electrolytic, 63YXJ47M6.3X11 [M: board
  field] (revision 9 said 50 V), plus C5 and C6 0.1 µF X7R.
  - **C6 is U4's input capacitor.** Its VIN pad sits on the VIN track 3.3 mm of 1.5 mm copper,
    on each layer, from U4 pad 2 [M: path trace, 2026-11-28 12:06]. Its GND pad returns
    through the pour.
  - **How far it may sit** (owner's question, 2026-11-11). A 0.1 µF ceramic helps a switcher
    only while the copper to it adds little inductance beside its own. Keep it within about
    10 mm of track of U4's VIN pin [I: a rule of thumb of about 1 nH per mm of trace;
    falsified if a scope at U4's VIN pin shows less input ripple with C6 moved closer]. At
    3.3 mm it is well inside that. No move is needed.
  - C6 now sits under the upright module, 8.9 mm below the module's lowest surface above it
    [M: 3D models]. The 2026-11-11 board's short hazard, C6's VIN pad 0.85 mm from a GND large
    hole on U4's back, went with the bottom-side mount.
  - C5 sits beside U3.

### 4.2 3.3 V supply
U3 is a Pololu D24V7F3 step-down module in a 1x3 socket: pin 1 +3V3, pin 2 GND, pin 3 VIN.
- +3V3 feeds the XIAO's 3V3 pin (pad 12), the INA260's VCC, the DS18B20, R1 and R8.
- The XIAO's 5V pin (pad 14) is not connected [M].
- Decoupling: C1 10 µF X5R, C2 and C3 0.1 µF.
- U3 takes 4 to 36 V in and gives 600 mA continuous at most, with short-circuit and
  over-temperature protection and no reverse-voltage protection [S: Pololu #5592 product page,
  features list, read 2026-11-10]. The page gives no figure for its short-circuit current.
- On the 2026-11-28 12:06 board the +3V3 trunk is 1.0 mm and its branches are 0.50 mm, with
  nothing thinner [M: 52.6 mm of 1.0 mm and 33.3 mm of 0.50 mm, all front copper]. A 1.0 mm
  track carries about 2.39 A at a 10 °C rise [D: IPC-2221, external, 35 µm]. The 2026-11-12
  board's trunk was 1.5 mm, 63.4 mm long.
  - The 2026-11-11 board's 0.30 mm stub to R1 and the 0.20 mm segment inside its end are gone.
  - A 0.50 mm track rises only about 1.4 °C at U3's 600 mA (IPC-2221, external, 35 µm)
    [D: 0.6 = 0.048 x ΔT^0.44 x 27.1^0.725, with 27.1 mil² = 19.7 mil x 1.378 mil]. So U3
    limits before the copper does.
- The 16:06 board's 0.30 mm branches to TB2, R8 and the 3V3 test point are gone; that test
  point was removed.

### 4.3 Modem 12 V (U4)
U4 is a Pololu #4984 S13V25F12, a 12 V ±4 % step-up/step-down regulator [S: Pololu #4984 page].
- It stands **upright on the top side**, on a right-angle 1x5 header, and uses only the
  module's 0.1 in row, in the order EN, VIN, GND, GND, VOUT [S: Pololu product picture + STEP
  hole positions, per schematic note]. The 2026-11-11 board hung it flat from the bottom side.
  **EN is next to VIN on the module's row** (owner, 2026-11-10), as on the footprint, whose
  pad 1 is MODEM_EN and pad 2 VIN [M] (open item 8, closed).
- EN is an active-high enable. A 475 kΩ internal pull-up to VIN enables the module by default,
  and driving EN low puts it to sleep. The rising threshold is 1.0 to 1.2 V and the falling
  threshold typically 100 mV lower [S: Pololu #4984 page].
  - **Correction (revision 3):** revisions 1 and 2 called EN "active-low". That was an error in
    revision 1's text, found by the peer review. The circuit was never affected: Q1 pulls EN low
    to turn the modem off, and the 475 kΩ pull-up holds it on, as section 4.4 always described.
- Input 2.8 to 22 V, with reverse-voltage protection to 20 V. Output 12 V ±4 %, 2.5 A in the
  spec table [S: Pololu #4984 page].
- It has soft-start, input under-voltage lockout, output over-voltage protection, over-current
  protection and thermal shutdown, at about 500 kHz [S].
- Quiescent current is 10 to 35 mA enabled at no load. Disabled, it draws 2 to 10 µA per volt
  of VIN, including the EN pull-up [S]. That is 24 to 118 µA at the 11.8 V shed threshold
  [D: 2 x 11.8; 10 x 11.8].
- The module is 22.9 x 22.9 x 9.7 mm, with two M2 holes [S]. A second row of four larger
  3.5 mm-pitch holes carries VIN, GND and VOUT; this board does not use it.
  - The module's two M2 holes are unplated (owner, 2026-11-11).
  - On the 2026-11-11 board, with the module flat on the bottom side, that row lay over the
    board's solder tails. Upright on the 2026-11-12 board, the module lies over no tail
    [M: 3D models; section 6]. The large holes are still live VIN, GND and VOUT copper, now
    open to loose wire and probes.
- Its output, loss and current are budgeted in section 1.7. What it does for the XB7 is in
  section 1.4.
- **The 2.5 A is the spec table's figure, not the figure at this board's input** (peer review,
  S6). A buck-boost's output limit falls as its input falls. Pololu's maximum-continuous-output
  curve for the 12 V version passes about 2.3 A at 9 V and 2.7 A at 12 V [S: Pololu #4984,
  "Maximum continuous output current" graph, read by eye to about ±0.1 A, 2026-11-10]. That
  gives about 2.4 A at 10.0 V and 2.65 A at 11.8 V [D: linear between those two points], both
  above the 1.49 A peak (open item 23, curve part closed). Its output current limit is 5.1 A
  [S: same page].
  - The page gives that curve for room temperature in still air, with no added heat sinking
    [S: Pololu #4984 page, read 2026-11-12]. A warm enclosure is not room temperature.
- **Its efficiency at this board's inputs** [S: Pololu #4984, efficiency graph, read by eye
  2026-11-12]: about 96 % at 1.0 to 1.5 A out with 12 V in, 95 to 95.5 % with 20 V in, and
  85 to 89 % with 5 V in.
  - The graph has no curve between 5 and 12 V in. The bus falls below 12 V late in a
    discharge (section 1.7), so the budget keeps 85 % as its floor there.
  - **The bench test that settles it** (open item 33): feed U4 from a bench supply at 10.0,
    11.0, 11.8, 12.0 and 13.6 V; load its output with 10 Ω (1.2 A) and then 8 Ω (1.5 A),
    resistors rated 18 W or more, or an electronic load; read η = VOUT x IOUT ÷ (VIN x IIN)
    with meters at the module's pins.
- **Mounting on the 2026-11-12 board** [M: 3D models, unless tagged otherwise]:
  - The module's model is 22.86 x 22.86 x 9.57 mm, against Pololu's 22.9 x 22.9 x 9.7 mm [S].
    Its back stands 0.5 mm inside the board's right edge (x 50.45 against 50.92).
  - Its lower edge sits 2.2 mm above the board in the model. That gap is set by the header's
    spacer [I: falsified by the header's own drawing, once its part number is known].
    The owner gives the header as 2.5 mm (2026-11-28); section 4.8 uses it for R9 and R10.
  - Pololu supplies the module with a straight 1x5 header only [S: Pololu #4984 page, included
    hardware]. The right-angle header is the owner's own part, and its part number is not yet
    recorded (open item 31).
  - The footprint's courtyard and front fab outline still draw the module lying flat, from
    x 47.13 to 70.09, past the board edge [M]. That is why DRC finds U4's courtyard over H2
    (section 7; open item 35).
  - The 2026-11-11 board's 2.8 mm floor clearance [D: 15 − 2.5 − 9.7] and the plan to trim
    U4's header tails no longer apply. U4's five joints are on the back like any through-hole
    part's.
- **Which way the module faces sets its pin order** [D]. Turning the module to face the other
  way reverses its row along the header. The footprint expects EN, VIN, GND, GND, VOUT on pads
  1 to 5. Reversed, the module's GND pins land on pad 2 (VIN) and pad 3, and its VIN on pad 4
  (GND), so VIN is shorted to GND behind F1 at first power.
  - The 3D view shows the module's component side toward the board's interior [M]. That this
    face puts the module's EN pin on pad 1 has not been checked against the module (open item
    32).
  - The board has no silk mark for the module's face (section 5).
- **Its temperature is unchecked.** Pololu warns the module can get hot enough to burn
  (section 1.7). Upright on the top side it sits in the enclosure's air, with C6 under it.
  At first power, measure its temperature at the XB7's peak load (open item 23).

### 4.4 Modem-enable logic (Q1, Q2)
Q1 and Q2 are 2N3904 transistors, formed-lead TO-92 (Diotec, 2.54 mm).
- Their footprints are in-line TO-92 at 2.54 mm pad pitch. Pad 1 goes to GND (emitter), pad 2
  is the base and pad 3 the collector [M: pad nets]. Check that order against the part's
  marking before soldering.
- On the 2026-11-12 board Q1 sits at (32.59, 49.33), turned 180°, and Q2 at (27.50, 43.09),
  both under the XIAO (section 6) [M]. The 2026-11-11 board turned both so that pad 1 faced
  U4's large-hole row; with U4 upright that hazard is gone.
- **Q1** pulls U4's EN low, which turns the modem off. GPIO5 (MODEM_OFF) drives its base
  through R2 100k, and R3 100k holds the base to GND.
- **C8, 10 nF from Q1's base to GND, is new on the 2026-11-12 board** [M: pad nets]. The BOM
  names it a 50 V X7R radial ceramic, K103K10X7RF53L2 [M: BOM of 2026-11-12 13:29].
  - With R2 and R3 it makes a time constant of about 0.5 ms [D: 10 nF x (100k ∥ 100k)].
  - Its purpose is not recorded. It reads as a filter that keeps a short glitch on GPIO5 from
    turning the modem off [I: falsified by the owner's stated reason for it].
  - Its courtyard overlaps Q1's, Q2's and R7's, but its fab outline clears theirs by 1.04,
    0.87 and 0.67 mm [M] (section 7).
- **Q2** shorts Q1's base to GND whenever PSU_SENSE is up. PSU_SENSE drives Q2's base through
  R4 100k, and R5 22k holds that base to GND.

| GPIO5 (MODEM_OFF) | Mains (PSU_SENSE) | Q2 | Q1 | Modem |
|---|---|---|---|---|
| high-Z (ESP off, reset, crashed, unplugged) | any | any | off (R3) | **ON** |
| low | any | any | off | **ON** |
| high | present (over about 3.0 to 3.3 V) | on | off (base clamped) | **ON** |
| high | absent | off (R5) | on | **OFF** |

**Design figures.** These are worked at the PSU's 13.6 V set point at PSU_SENSE (owner,
2026-11-09; section 1.5). Revision 1 of this document used an assumed 13.8 V.
- **Mains override threshold:** about 3.0 to 3.3 V [D: VBE 0.55 to 0.6 V [I] x 122/22].
- **GPIO5 at reset:** high-Z with no pull [S: ESP32-C3 datasheet v2.4, Table 2-1]. R3 is
  what keeps the modem on through boot.
- **Q1 drive:** base current about 21 µA [D: (1.65 − 0.6) V / 50 kΩ]. It sinks U4's EN
  pull-up, which runs from the bus [D: V / 475 kΩ]:
  - 24.8 µA at the 11.8 V shed threshold, where Q1 is meant to be on. Forced β is 1.18 [D].
  - At most 30.4 µA from a freshly topped pack resting at 14.42 V [M: owner's DMM, Top-Off
    §11.1]. Forced β is 1.45 [D].
- **Q2 drive:** its base sees a Thevenin source of 2.45 V and 18.0 kΩ [D: 13.6 x 22/122;
  100k ∥ 22k]. Base current is about 103 µA [D: (2.45 − 0.6) V / 18.0 kΩ]. It sinks R2's
  33 µA [D: 3.3 V / 100 kΩ], so forced β is about 0.32 [D].
- **Saturation check:** both transistors are deep in saturation [I]. That is falsified if
  MODEM_EN reads above about 0.2 V with GPIO5 high and mains absent.
  - Probe it at U4 pad 1's joint on the back, against pad 3 or 4.
  - The 2026-11-12 board has no test points (section 3).

### 4.5 Mains readback (PSU_ADC)
R7 100k runs from PSU_SENSE to PSU_ADC, R6 18k from PSU_ADC to GND, and C7 0.1 µF from PSU_ADC
to GND. PSU_ADC goes to XIAO pad 3 (D2 = GPIO4, ADC1).
- **Scale:** the pin sees 18/118 = 0.1525 of PSU_SENSE, which is 2.07 V at the 13.6 V set
  point [D].
- **Range:** ADC1 at its 12 dB setting reads 0 to 2500 mV with a calibrated total error of
  ±35 mV [S: ESP32-C3 datasheet v2.4, Table 5-6, p. 56]. That covers up to 16.4 V at the
  terminal [D: 2.5 V x 118/18].
  - That spans the PSU's whole OVP band, up to 16.2 V [S: section 1.5].
  - So PSU_ADC can watch the set point's margin to the OVP: 14.2 V reads 2.17 V [D].
- **Uncalibrated accuracy at 13.6 V:** about ±0.23 V from the 1 % RNMF14 parts the board now
  lists for R6 and R7 [M; D: (100/118) x 2 % x 13.6 V]. Revision 4's ±1.15 V was for the 5 %
  parts the board listed then. Add ±0.23 V from the ADC [D: 35 mV x 118/18].
  That is fine as a mains-present signal but rough as a voltage.
- **Calibrated accuracy:** a one-point calibration against a DMM at the terminal removes both
  errors at the set point. The residual should be tens of mV [I]. That is falsified if a day's
  readings drift more than about 0.1 V from DMM spot checks.
- **Source impedance:** 15.25 kΩ [D: 100k ‖ 18k]. With C7 that is a 1.5 ms time constant [D].
  100 nF is also the datasheet's own test condition for its linearity figures [S: Table 5-5].
- **If the PSU_SENSE wire comes off:** R5 holds Q2 off (no override) and the ADC reads 0 V.
- **Load on the PSU:** about 0.23 mA for both dividers together [D: 13.6/122k + 13.6/118k].
- **Not a wake source.** 2.07 V is under the ESP32-C3's minimum input-high level,
  0.75 x 3.3 = 2.475 V [S: `../docs/datasheets/esp32-c3_datasheet.pdf` v1.2, Table 14; D].
  - So PSU_ADC cannot wake the chip from deep sleep as a digital input.
  - It does not need to: Q2 restores the modem in hardware when mains returns (section 4.4).

### 4.6 Monitoring (INA260, DS18B20)
**INA260 (U2)** is an Adafruit breakout in a 1x8 socket: 1 VCC (+3V3), 2 GND, 3 SCL, 4 SDA,
5 Alert.
- Pins 6 to 8 (VBus, Vin+, Vin−) are not connected on this PCB [M]. The measured current runs
  through the breakout's own terminal block, as on the deployed board (schematic note).
- The breakout carries the I2C pull-ups [S: firmware header].
- R1 10k pulls Alert up to +3V3. On the deployed board this resistor is called R2, and firmware
  V4.0's comments still use that name (section 8.1).

**DS18B20** connects on TB2 to GPIO10 (GPIO2 on Rev 4.1-MODEM, section 4.8). On Rev 4.1-MODEM
its ground goes to TB2 pin 2, not to the GND bus (section 1.3, revision 19).
- **R8, 4.7 kΩ from DQ to +3V3, is now on the board** [M]. Revisions 1 to 4 said this board had
  no 1-Wire pull-up, which was true of the saves they described. The deployed board has none
  [M].
- **The sensor in service carries its own pull-up, in its head** (owner, 2026-11-08 and
  2026-11-10). It is 4.7 kΩ (owner, 2026-11-28).
- **R8 is therefore not fitted (DNP)** (owner, 2026-11-10; open item 27, closed). The footprint
  stays on the board.
  - The 2026-11-12 board marks R8 DNP [M].
  - The BOM regenerated 2026-11-12 13:29 still lists R8 at quantity 1 [M] (open item 5), as
    the 2026-11-11 16:14 BOM did.
- A replacement sensor with no pull-up of its own needs R8 fitted.
- R8 lies wholly under the INA260 breakout (section 6). Fitting it later means lifting the
  breakout off its socket.

### 4.7 XIAO ESP32-C3 pin map
Rev 4.1-MODEM changes D0 and D10; section 4.8 has its pin table.
The XIAO sits on an 8.5 mm female header and a 2.5 mm male header, so its underside is 11 mm
above the board (owner, 2026-11-11; revision 7 said about 10 mm).

| Pad | XIAO | GPIO | Net |
|---|---|---|---|
| 2 | D1 | GPIO3 | Alert (INA260) |
| 3 | D2 | GPIO4 (ADC1) | PSU_ADC |
| 4 | D3 | GPIO5 | MODEM_OFF |
| 5 | D4 | GPIO6 | SDA |
| 6 | D5 | GPIO7 | SCL |
| 11 | D10 | GPIO10 | DQ (1-Wire) |
| 12 / 13 | 3V3 / GND | | +3V3 / GND |
| 1, 7-10, 14 | D0, D6-D9, 5V | | not connected |

The strapping pins (GPIO2/8/9) and UART pins (GPIO20/21) are deliberately unused (schematic
note). Rev 4.1-MODEM uses GPIO2 for DQ (section 4.8). The underside pads 15 to 23 cannot be
reached through the sockets.

The pad nets in this table were re-read from the 15:22 board [M]. Firmware V4.0 uses the same
six GPIOs [S: `ups-monitor-rev4.yaml`; section 8.1].

**Footprint check against Rev 1.** Rev 1's custom XIAO footprint names its pads by function.
The pad it calls "GPIO3" sits fourth from D0, which is the D3 position (GPIO5). So Rev 1's
ALERT reaches GPIO5 while the firmware reads GPIO3 [M: pad positions in
`UPS-Monitor-THT.kicad_pcb`; this was the CHANGELOG's Pending item, closed 2026-12-02 because Rev 3, the board in service, routes ALERT to GPIO3]. Rev 4's footprint numbers
pads 1 to 14 in Seeed's order. The two rows pair D0/5V, D1/GND, D2/3V3, D3/D10, D4/D9, D5/D8
and D6/D7, and run counter-clockwise seen from the top, as on the module [M: pad positions,
2026-11-08]. Rev 4 therefore puts Alert on GPIO3, where the firmware already reads it.

### 4.8 Rev 4.1-MODEM: pin changes and the 12 V readback (revision 10)
The board is `UPS-Monitor-Rev 4.1-MODEM.kicad_pcb`, saved 2026-11-28 12:06, 700,557 bytes,
SHA-256 beginning 61e357b4ea31caa5 [M]. No schematic sits beside it. This section records its
pin changes and the new readback only; the rest of the document describes the 2026-11-12 board,
and item 41 lists what has changed since.

**Pin changes** [M: pad nets]:

| XIAO pad | GPIO | 2026-11-12 board | Rev 4.1-MODEM |
|---|---|---|---|
| D0 | GPIO2 | not connected | DQ (net `GPIO2`), to TB2 pad 3 |
| 11 (D10) | GPIO10 | DQ (1-Wire) | MODEM_12V_SENSE, the R9/R10 tap |

- Pads 2 to 6, 12 and 13 carry section 4.7's nets. D6 to D9 (pads 7 to 10) and 5V (pad 14)
  are still not connected [M].
- R8 (4.7 kΩ, DQ to +3V3) stays DNP [M]. The probe head's own pull-up is 4.7 kΩ (owner,
  2026-11-28; section 4.6).

**TB2** [M]: pad 1 +3V3, pad 2 GND, pad 3 DQ (GPIO2), pad 4 PSU_SENSE. Pads 2 and 3 have
swapped against section 3.
- The silk matched this copper on the 09:28 save of the same day [M]. It was not re-read on
  the 12:06 save. Meter TB2 before the sensor goes on, as section 3 says.
- PSU_SENSE now sits beside DQ, not GND. A sense lead landed one pole over no longer shorts the
  PSU; it puts 13.6 V on GPIO2, with nothing in series [D] (item 40).
- **Superseded 2026-11-30:** TB2 is now pad 1 PSU_SENSE, pad 2 GND, pad 3 +3V3, pad 4 DQ
  (section 4.9).

**GPIO2 is a strapping pin.** It does not select the boot mode, but Espressif recommends
pulling it up [S: ESP32-C3 datasheet v2.1, Table 3-3, note 2].
- The probe head's pull-up does that while the probe is fitted. With no probe GPIO2 floats at
  reset, because R8 is DNP.
- Section 4.7's "strapping pins deliberately unused" no longer holds for GPIO2. Firmware V4.4
  sets `ignore_strapping_warning` on the pin for this reason.

**The 12 V readback (R9, R10).** R9 100 kΩ (RNMF14FTC100K) runs from +12V_MODEM to the tap,
and R10 33 kΩ from the tap to GND [M: footprint fields]. R10 has no part number on the board
(item 38). The tap, net MODEM_12V_SENSE, goes to D10 (GPIO10). Both lie flat on the DIN0204
footprint, like R1 to R8 (section 6).
- **What it adds.** Before it, nothing on the board read U4's output.
  - The INA260 measures the battery branch (section 1.3).
  - The firmware's "MODEM_OFF Readback Fault" reads only the GPIO5 pad, and "Modem Shed
    Ineffective" infers the modem's load from the INA260's current. A bus load that is not the
    modem fools the second; the bench procedure's 0.53 A blocker is there to do that (T4).
  - The readback reads U4's output itself, so the blocker cannot fool it.
- **Levels** [D unless tagged]:
  - The ratio is 33/133 = 0.248. At 12.00 V the pin sees 2.977 V, and the divider draws
    90.2 µA, or 1.08 mW.
  - Over U4's ±4 % (11.52 to 12.48 V) [S: Pololu #4984 page], R9's 1 % [S: Stackpole, p. 1]
    and R10's 5 % (assumed: no part number), the pin sees 2.729 to 3.236 V.
  - VIH is 0.75 x VDD at least, and the pin takes VDD + 0.3 V at most [S: ESP32-C3 datasheet
    v2.1, Table 5-4]. With VDD 3.3 V ±4 % [I: U3's output tolerance was not read], those are
    2.574 V and 3.468 V in the worst corners. The margins are 0.155 V and 0.232 V.
  - With U4 disabled, its output should fall to 0 V, and the pin with it [I: falsified if
    "Modem 12V Present" stays ON in bench test T4].
  - The pin sees a 24.8 kΩ source [D: 100k ∥ 33k], so it needs no internal pull.
- **Limits.**
  - GPIO10 is read as a digital input. It shows that U4's output is up, not how close it is to
    tolerance.
  - The tap is on the board, upstream of the modem lead's 3 A fuse (section 3). A blown fuse or
    an unplugged modem still reads ON.
  - The modem carries this node's network. Home Assistant sees an OFF only after the network is
    back; ON while "Modem Shed" is ON is the case it sees live.
- **Placement** [M: fab outlines]. R9 lies along y 56.74, from x 38.03 to 41.63, and U4's fab
  body spans x 39.91 to 43.68, so R9's +12V_MODEM end sits under U4's pin-1 end. R10 clips the
  same end by about 0.3 mm.
  - The owner gives U4's header as 2.5 mm and judges R9 and R10 clear of the module
    (2026-11-28). If 2.5 mm is the height of the module's lower edge, the gap above an RNMF14
    body, 1.78 mm across [S: Stackpole, p. 2], is 0.72 mm [D]. The 3D model's 2.2 mm (section
    4.3) would leave 0.42 mm [D].
  - Check it on the assembled board (item 29).

**DRC, 12:06 save** [M: `kicad-cli` 10, `pcb drc` with zone refill, schematic parity requested,
all severities]: "Found 111 violations", "Found 0 unconnected items", 20 errors and 91 warnings.
Schematic parity was not checked: there is no schematic to check against.
- 9 errors come from the REF\*\* screw placeholders over the holes (item 4).
- 7 are courtyard overlaps that were there before R9 and R10 [M: 09:28 and 10:32 saves]: F1/C1,
  C4/C6, C4/C1, C8/Q1, C8/Q2, U1/H3 and H3/+BUS.
- 4 come from R9 and R10. Each one's courtyard overlaps U4's, and R9 pad 2 (+12V_MODEM) and R10
  pad 1 (GND) sit inside U4's courtyard. The owner accepts them on the clearance above
  (2026-11-28). Give them commented exclusions (item 24).
- The 91 warnings were not reviewed one by one.
- One teardrop zone still carries the tap's earlier net name, "12V_PSU" [M]. DRC does not flag
  it. Regenerate the teardrops, or delete that zone, before the Gerbers (item 41).

**Firmware V4.4** (2026-11-28) follows these pins [S: `ups-monitor-rev4.yaml`, V4.4]:
- DQ on GPIO2, with `ignore_strapping_warning`.
- A new binary sensor, "Modem 12V Present", on GPIO10: an input with no pull and a 2 s on/off
  delay. It is information only; nothing drives GPIO5 from it.
- No threshold, interval, filter or UPS logic changed. The 2026-11-12 board needs V4.3.
- Its configuration is valid and it compiles on ESPHome 2026.11.1: a real compile, exit 0, no
  warnings, a 989,008-byte OTA image, RAM 36.1 % and flash 53.9 % [M, 2026-11-28]. The bench
  procedure's Build B compiles too.
- It has not been flashed or bench-tested. The bench procedure checks the readback in T1, T4
  and T8.

### 4.9 Pre-order evaluation of the 2026-12-01 16:25 save (revision 12)
The board is `UPS-Monitor-Rev 4.1-MODEM.kicad_pcb`, saved 2026-12-01 16:25:17, SHA-256
beginning 7625079a53e19991 [M]. No schematic sits beside it. It was read with KiCad 10.0.8's
`kicad-cli` and the pcb-eval scripts in the Tools repository, on a copy; the board itself was
not written. The baseline is the same day's 10:53 save (SHA-256 b67fe61e…).

**Verdict: do not order this save as it stands.** One thing must change, and the
fabrication files must be regenerated after it. Everything else below is either clean or the
owner's call.

**Must fix before ordering**
1. **Delete the three REF\*\* placeholders** (item 4). They are SparkFun `Screw_M3` footprints
   with a 3.1 mm NPTH, each concentric with H1, H2 or H3 (3.2 mm NPTH) [M]. They are:
   - 9 of the 20 DRC errors and all 3 co-located-hole warnings;
   - both of the fabrication check's out-of-limits verdicts, hole-to-hole gap −3.15 mm and mask
     web 0.0498 mm (one pair, H2 and its placeholder) [M];
   - two hits at each hole centre in the drill file, tool T8 3.1 mm ×3, then T9 3.2 mm ×3 [M];
   - three lines of the BOM, at quantity 3 [M].
   The finished holes would still be 3.2 mm, but a fab house is free to query or reject a
   double-drilled hole [I: falsified by an order that goes through with them].
2. **Then regenerate the Gerbers, the drill file and the BOM** (item 37). Today's archive
   matches this save (below), so it is stale the moment the placeholders go.

**Owner's calls, not blockers**
- **BUS terminal hole.** The part is now Amphenol Anytek YO0301500000G (below). Its drawing
  gives a pin of 0.80 × 0.50 mm and recommends a 1.30 mm PCB hole [S: Anytek DWG 8YO0001
  rev H]. The footprint drills 1.2 mm [M], which leaves 0.26 mm over the pin's 0.943 mm
  diagonal [D: √(0.80² + 0.50²); 1.2 − 0.943]. TB2 went from 1.20 to 1.30 mm on 2026-11-13 for
  the same reason. At 1.30 mm the rings are 0.45 mm (pad 1, 2.2 mm) and 0.35 mm (pads 2 and 3,
  2.0 mm) [D].
- **BOM fields.** R8 carries the DNP attribute [M], but the BOM lists it as fitted: export with
  DNP parts excluded. TB2's Value is still a footprint name (item 5).
- **Silk at the edges** [M: text extents against the outline]. "PSU_S", TB2 pad 1's label, is
  0.70 mm tall against the board's own 0.80 mm minimum (DRC `text_height`) and runs 0.09 mm
  past the right edge. The three "+12V" labels (the BUS terminal's and both of U4's) run 0.08
  to 0.30 mm past the bottom edge, and "F1 - 0251005.MXL" 0.11 mm. The fab clips silk at the
  outline, so the tail of each may be lost [I]. They are the wiring labels, so the owner may
  want them pulled in.
- **BUS 3D model.** It is still the Phoenix 1984620 model. This affects the 3D view only.

**DRC** [M: `kicad-cli pcb drc --severity-all --refill-zones --schematic-parity`]: "Found 116
violations", "Found 0 unconnected items": 20 errors, 96 warnings. Against the 10:53 save, run
the same way, the set is identical.
- Errors: 12 courtyard overlaps, 6 NPTH inside a courtyard, 2 PTH inside a courtyard. 9 are the
  placeholders. The other 11: U1/H3, U4/R9 and U4/R10 (with the 2 PTH errors; accepted by the
  owner on 2026-11-28, section 4.8), F1/C1, C4/C6, C4/C1, C8/Q1, C8/Q2 and H3/BUS.
- Warnings by kind include 20 silk-to-edge (above), 3 co-located holes (the placeholders), 2
  library warnings (U1, U4: their library is not in this machine's table) and 1 text height
  ("PSU_S"). The others were not reviewed one by one.
- **Schematic parity was not checked:** "Schematic parity tests require a fully annotated
  schematic." There is no schematic beside the board (item 5). Nothing here checks the board
  against an intended circuit, only against itself.

**Fabrication limits** [M: pcb-eval `fabcheck`, OSH Park 2-layer profile]: out of limits only
on the placeholder pair above. Smallest PTH annular ring 0.130 mm (U2 pad 7) against 0.127;
copper to the edge 0.500 mm (+12V_MODEM, front) against 0.381; narrowest track 0.25 mm; smallest
drill 0.30 mm. Via count 78 (80 on the 10:53 save).

**Gerbers and drill file in the board folder** [M]: all 16 layers are geometrically identical
to a fresh export from this save, and the loose files to the zip; the drill file is identical
in text. The check fires on a known-bad input: against the 10:53 save's export, F.Cu differs
(16 and 25 shapes unique to each side) and B.Cu too (18 and 7). Zone fills are current: a
refilled copy exports the same copper.

**Changes since the 10:53 save** [M: board diff]:
- The BUS terminal's Value names "TERM BLK 3P SIDE ENT 3.5MM PCB, YO0301500000G"; its pads are
  unchanged.
- **R9's feed** (+12V_MODEM to R9) moved from 0.25 mm on the back to 0.60 and 0.64 mm on the
  front. By the method section 7 used for 0.25 mm (0.88 A at a 10 °C rise), 0.60 mm carries
  1.65 A at 10 °C [D: IPC-2221 external, 1 oz]. U4's 5.1 A limit still lies past the charts,
  so the short-to-GND point of item 41 is narrowed, not closed.
- PSU_ADC's back diagonal became a via and front track; R1 pad 2 went from 1.5 to 1.45 mm; 5
  GND vias were removed near x 42.2 and 2 added. The GND pour went from 1392.1 to 1388.5 mm².
- **GND** [D: 2-D DC solve, h 0.1 mm, ideal vias, one mesh per board, so n = 1 each]: U4's GND
  pad to the BUS terminal's GND, 1.1886 to 1.1648 mΩ; the worst GND drop 0.696 to 0.684 mV at
  section 1.7's loads. Other rails unchanged. No floating copper islands. This compares two
  layouts on one model; it does not predict a measured drop.

**Pins against firmware V4.4** [M: pad nets]. All seven match, so V4.4 needs no code change:

| XIAO | GPIO | Net and parts | V4.4 |
|---|---|---|---|
| D0 | GPIO2 | DQ, to TB2 pad 4; R8 4.7 kΩ to +3V3, DNP | `one_wire` GPIO2 |
| D1 | GPIO3 | /Alert to U2 pad 5; R1 10 kΩ to +3V3 | INA260 Alert, GPIO3 |
| D2 | GPIO4 | PSU_ADC: R7 100 kΩ from PSU_SENSE, R6 18 kΩ and C7 0.1 µF to GND | ADC, `psu_divider_ratio` 6.556 = 118/18 |
| D3 | GPIO5 | /MODEM_OFF: R2 100 kΩ to Q1's base, R3 100 kΩ and C8 10 nF to GND | script `modem_off_set` |
| D4, D5 | GPIO6, 7 | SDA, SCL to U2 | `i2c` |
| D10 | GPIO10 | MODEM_12V_SENSE: R9 100 kΩ from +12V_MODEM, R10 33 kΩ to GND | Modem 12V Present |

- Q2's base comes from PSU_SENSE through R4 100 kΩ, with R5 22 kΩ and C10 33 µF to GND, and
  its collector holds Q1's base low while PSU_SENSE is up (section 4.4) [M].
- **R10 is now named**, RNMF14FTC33K0, 1 % [M] (item 38). GPIO10 sees 2.816 to 3.143 V [D:
  11.52 × 32.67 ÷ 133.67 and 12.48 × 33.33 ÷ 132.33, R9 and R10 each 1 % against U4's ±4 %].
  The margins become 0.242 V over VIH and 0.325 V under the pin's maximum, in section 4.8's
  VDD corners.
- **The firmware's comments** said TB2 pad 3 for DQ, and R2 for ALERT's pull-up. A comment-only
  update of 2026-12-01 corrects them; every non-comment line is unchanged [M: a diff of the
  non-comment lines], and `esphome.project.version` stays "4.4".

**TB2, reordered 2026-11-30** [M: pad nets and silk]: pad 1 PSU_SENSE ("PSU_S"), pad 2 GND
("GND"), pad 3 +3V3 ("+"), pad 4 DQ ("DQ"), each label at its own pad. This closes item 1's
silk points and voids item 40's premise; section 3 gives the new slip hazards. The bench
procedure put supply B and the PSU's sense lead on pad 4, which is now GPIO2 with nothing in
series. It is corrected to pad 1, and T1 now meters TB2 against its silk before anything is
connected.

**The BUS terminal: Amphenol Anytek YO0301500000G** [S: Anytek DWG 8YO0001 rev H, read
2026-12-01; R16: the drawing's part-number table covers YO03…, the 3-pole member]: 3.50 mm
pitch, side entry; 10 A cULus and 12 A TÜV, 300 V; 16 to 24 AWG; 0.2 N·m on an M2 screw; strip
5 to 6 mm; −40 to 105 °C. The 16 AWG leads are at the top of its wire range. Its body sits
about 0.69 mm inside the board edge [D: drawing depth against the footprint]. Revision 11's
Phoenix 1984620 ratings no longer apply; 10 A is the same UL figure.

**Silk checked** [M]: F1's rating, "F1 - 0251005.MXL", is on the back (item 34 closed); U4's
face marker "PARTS" is there (item 32); C4's "+" and "−" are on the back beside its pads; the BUS
terminal reads "+BUS", "GND" and "+12V" "MODEM".

**Not checked:** schematic parity (no schematic); the 96 warnings one by one; thermal rise
beyond the R9 feed; the BOM against a distributor's stock.

**Follow-up: the 19:27 save, the board to order.** The owner deleted the placeholders, saved at
2026-12-01 19:27:19 (SHA-256 beginning 4d93b77bb1af0aef) and exported the Gerbers and drill
file again [M]. Read the same way as the 16:25 save:
- **What changed:** only the three REF\*\* footprints, 36 footprints to 33. Outline, tracks
  (119), vias (78), zones (75) and texts are unchanged [M: board diff].
- **DRC:** "Found 104 violations", "Found 0 unconnected items": 11 errors, 93 warnings. Against
  the 16:25 save exactly the 9 placeholder errors and 3 co-located-hole warnings are gone,
  and nothing is new [M]. The 11 errors are those listed above. Schematic parity still not
  checked.
- **Fabrication limits:** "ALL WITHIN OSH 2-LAYER LIMITS" [M: `fabcheck`]. 3 NPTH (H1 to H3);
  smallest PTH ring 0.130 mm (U2 pad 7); smallest mask web between different nets 0.448 mm
  (U4 pads 2 and 3); copper to the edge 0.500 mm.
- **Gerbers and drill file in the board folder:** all 16 layers geometrically identical to a
  fresh export with the board's own plot settings, and to the zip [M]. The drill file matches
  a fresh export in text and the zip byte for byte [M]. It is one file with plated and
  unplated holes together; 3.2 mm ×3 is the only large tool, one hit per mounting hole, and
  the 3.1 mm tool is gone [M]. The check fires on the change: the 16:25 export's F.Mask and
  B.Mask each have 3 openings this one lacks (the placeholders'), and its F.Cu is the same [M].
- **Unchanged, still the owner's calls:** the BUS terminal's 1.2 mm holes (drill tool 1.20 mm
  ×3), the silk at the edges and "PSU_S", the BUS 3D model.
- **BOM:** not regenerated; the folder's BOM.csv is still the 16:25 file, with the three
  placeholders and R8 [M] (item 5). The fab does not use it; the parts order does.

## 5. Failure modes

| Event | Result | Basis |
|---|---|---|
| ESP crashes, resets, browns out or is unplugged | Modem stays ON | 4.4 truth table |
| Firmware asserts MODEM_OFF while mains is present | Modem stays ON | Q2 override |
| PSU_SENSE wire comes off with mains present | No override, and the ADC reads "mains absent". The firmware sheds only if the battery is also ≤ 11.8 V, which it should not be while mains is charging it [I]. Survival sleep could also start: see the survival-sleep row below. A blown PSU_SENSE fuse (section 3) looks the same. Firmware V4.0 raises "PSU Sense Lost" after 60 s in this state, and starts survival sleep only after a latched shed (section 8.1) | Falsified by a float voltage at or below 11.8 V |
| PSU_SENSE lead shorts while unfused | The PSU feeds the fault at up to its 7.20 A ceiling, and hiccups only if the fault pulls its output below 6.8 V. A thin sense wire can overheat | Section 3: fuse at the tap; open item 25 |
| Mains lost | Q2 keeps the override until the HDR output decays below about 3 V, so MODEM_OFF works only after that decay | **Decay time unmeasured** (open item 6) |
| ESP deep-sleeps after shedding the modem | GPIO5 may float, and R3 then turns the modem back ON unless the pin is held. Firmware V4.0 latches the pad HIGH with both hold calls before it sleeps, and counts every wake that finds the pad LOW ("Shed Hold Lost Count", section 8.1) | **Untested on hardware** (open item 7) |
| ESP reboots during a latched shed (crash, watchdog, OTA) | The modem comes back on: V4.0 keeps the latch in RAM only. The firmware sheds again after about 20 s of valid readings at or below 11.8 V [D: 10 mains polls + 10 valid reads, at 1 s each; both placeholders] | Section 8.1; by design, so that no stored state can shed at boot |
| INA260 unreadable or implausible on a survival wake | V4.0 leaves survival sleep and boots normally, with the modem on (exit reason 2). With no valid reading it never sheds again, so a depleted pack runs to the BMS's 10.0 V cutoff | Section 8.1, deviation 2: on any doubt the modem stays on |
| Shed pack rests at or above 13.0 V during survival sleep, with PSU_ADC reading mains absent | V4.0 leaves survival sleep (exit reason 5) and the modem comes back on, on battery. The firmware sheds again at 11.8 V, and the cycle can repeat [I] | Section 8.1, deviation 1. Falsified by a shed pack that rests below 13.0 V (open item 14) |
| U4 fitted facing the wrong way on its right-angle header | Its row lands reversed on pads 1 to 5: the module's GND pins on pad 2 (VIN) and pad 3, its VIN on pad 4 (GND), its VOUT on pad 1 (MODEM_EN) and its EN on pad 5. At first power VIN is shorted to GND behind F1, which opens [D] | Section 4.3: no silk marks the module's face; check its pins against the pads before soldering (open item 32). The 2026-11-11 board's solder-tail hazard under U4 went with the bottom-side mount (section 6) |
| The board's GND lead opens | With the modem's return on the board, at the GND test pad: the board and the modem lose power, and the lead stays at or below 12.0 V [I]. With the return on the GND bus: about 15 to 21 V on the modem lead on battery [I] | Section 1.3, revisions 14 and 19; untested, bench test T1b (item 42) |
| F1 blows, U4 fails, or the 3 A modem-lead fuse opens | Modem off. Nothing on the board bypasses F1 or U4. Recovery is to plug the XB7 into its OEM adapter (NBC56B120460VU) on mains: a one-plug bypass. The adapter is on hand (owner, 2026-11-09); keep it beside the UPS | Design trade: the modem now depends on F1, U4 and this board; open item 22 |
| Firmware never sheds on battery (down, or running with no INA260 reading) | Modem stays ON and the pack runs to the BMS's 10.0 V cutoff, where the next row applies. With the BP-65 removed, nothing else sheds it. With no valid reading this is the intended direction: an invalid reading never sheds (section 8) | Sections 1.1 and 1.6; F1 at that point in section 1.7 |
| Pack hits BMS cutoff, then recovers | Everything restarts, and U4's EN pull-up brings the modem back without firmware | 4.3 |
| HDR-60-12 OVP trips | The PSU shuts off with mains present. PSU_SENSE reads about 0 V, so the board sees an outage: the pack carries the modem, and the firmware sheds at 11.8 V. Nothing recovers until AC is cycled at the PSU | OVP latches [S: HDR-60 datasheet]; margin in section 1.5; open item 11 |
| GPIO5 left HIGH after a shed: the deep-sleep hold never released | Hidden on mains, because Q2 holds the modem on. At the next outage the modem sheds as soon as the HDR output decays, **with a full pack** | Peer review, C1. Section 8: drive LOW, then release the hold, at every mains poll, plus a readback alert; open items 15 to 17 |
| Shed on an invalid reading (NaN, a stale value, or 0 V from a failed read) | Modem off with a full pack, for the rest of the outage once the shed is latched | Peer review, C1. Section 8: the valid-reading rule; open item 15 |
| ESPHome restores GPIO5 HIGH at boot, before `on_boot` runs | On battery, the modem sheds at boot, whatever charge the pack holds | Peer review, C1. Section 8: GPIO5 kept out of the switch and output components; open item 15 |
| PSU running, but its path to the bus open (#5382 open, or a PSU or bus lead off) | PSU_SENSE stays up, so Q2 blocks any shed. The pack carries the modem to the BMS's 10.0 V cutoff with no warning | Peer review, C2. Section 8: plausibility alert; open item 18 |
| No latch: the bus recovers above 11.8 V once the modem's load is gone | The modem cycles off and on as the load comes and goes | Peer review, S2. Section 8: latch the shed; open item 15 |
| Survival sleep entered with mains present (PSU_SENSE wire off, pack at float, near 0 A) | The monitor goes dark between 120 s wakes with mains present. The modem is unaffected | Peer review, S3. Section 8: entry tied to the latched shed, plus the mirror alert; open item 18 |

Firmware V4.0 implements the section 8 measure named in each "Peer review" row (section 8.1).
None of them has run on hardware.

## 6. Mechanical and assembly

**Board:**
- Outline 36.88 x 51.46 mm, measured on the centre line of the Edge.Cuts rectangle [M]. The
  2026-11-11 board was 37.78 x 51.46 mm and the 16:06 board 38.00 x 53.25 mm [M].
- 2 layers, 1.60 mm thick, 35 µm copper, and one GND zone that fills both layers [M].
- Fabricator per back silk: OSH Park ("Nov 2026").
- The back-silk "Board Size: 36.88 x 51.46 mm" text agrees with the outline [M]. Its
  "1 1/2" x 2"" is nominal: the board is 1.45 x 2.03 in [D: ÷ 25.4].

**Mounting holes:** three 3.2 mm non-plated holes [M]: H1 at (24.93, 28.32), H2 at (47.56,
27.96) and H3 at (26.02, 70.33).
- H2 moved on 2026-11-12 from (19.45, 46.38), under the XIAO, to the top right corner beside
  TB2. H3 sits where the 2026-11-11 board's H4 was, within 0.01 mm; the schematic still calls
  that hole H4 (section 7) [M].
- **Hardware is M2.5 nylon,** standoffs and screws (owner, 2026-11-09). An M2.5 screw has
  0.35 mm of play all round in a 3.2 mm hole [D: (3.2 − 2.5) ÷ 2].
- H1 sits under the INA260 and gets a standoff to support its overhang (owner).
  - **That standoff is a rest, not a fastening.** The breakout's two mounting holes are
    17.78 mm from its header row [S: Adafruit INA260 (PID 4226) fabrication print, read
    2026-11-10; D: 0.90 − 0.10 − 0.10 in].
    - On the 2026-11-12 board U2's socket row is at y 34.02, as on the 2026-11-11 board. That
      puts the holes at y 16.25, about 8.5 mm beyond the board's edge at y 24.70 [D].
    - H1 is 5.70 mm from the row [D: 34.025 − 28.325], so it lines up with neither hole (open
      item 9, this part closed).
  - **The rest must be no taller than 11.0 mm,** the breakout's underside on its 8.5 + 2.5 mm
    header stack (owner, 2026-11-11). A taller one lifts the breakout's pins partly out of its
    socket, which gives an intermittent I2C fault [D].
- H3 sits under U3. H2 now sits under no module; its centre is 3.57 mm from the upright U4's
  nearest face [D: 31.53 − 27.96, from the 3D models]. U4's flat-mount courtyard still
  overlaps it in DRC (section 4.3).
- **Keep the hardware nylon.** The nearest non-GND front copper to each hole's centre, on the
  2026-11-28 12:06 board, is [M]:
  - H1: a 0.50 mm +3V3 track, 2.29 mm. A metal head or washer wider than 4.6 mm would sit on
    it [D: 2 x 2.29].
  - H2: a 0.50 mm PSU_SENSE track, 2.51 mm.
  - H3: the 1.0 mm +3V3 trunk, 2.51 mm. BUS, ahead of F1 and behind only the 10 A battery
    fuse, is 4.47 mm away (terminal pad 1 and its track).
  - Revision 9 gave the 2026-11-12 board's 1.86, 4.42 and 2.80 mm.
- **Three "REF\*\*" M3 screw placeholders still sit over the holes.** They cause 9 of the 13 DRC
  errors (section 7). The owner deletes them when the board is finalised (open item 4).
- **The bottom standoffs are 15 mm** (owner, 2026-11-11). The 3D view's Würth 15 mm standoffs
  are therefore the real length, not placeholders. F1's floor clearance depends on them
  (below).

**F1 on the bottom side** (2026-11-28 12:06 board):
- F1 is a Littelfuse 0251005.MXL axial link standing upright on the back, on KiCad's
  R_Axial_DIN0309 vertical footprint: 5.08 mm pad pitch, 0.8 mm drills, pad 1 BUS at
  (24.83, 64.07), pad 2 VIN at (24.83, 69.15) [M]. There is no holder and no cover.
- **Its floor clearance is not known.** How far the standing link reaches below the board was
  not measured. Measure it on the fitted part against the 15 mm standoffs (open item 41).
- **Its leads are bare.** The pad 1 lead is BUS, ahead of F1 and behind only the 10 A battery
  fuse; the pad 2 lead is VIN. Nothing conductive may sit under the board near it. The
  enclosure is ABS [S: `../docs/wiring.md`].
- The footprint draws no courtyard [M], so DRC does not check F1 against its neighbours.
- Revision 9 described a Würth 696108003002 fuse holder at (45.10, 63.08), 3.5 mm above the
  floor, with F1's pad 2 tail under U4. None of that applies to this board.

**Parts named on the 2026-11-28 12:06 board** [M: each footprint's Value field]. This is what a
regenerated BOM would list; the board folder's 09:31 BOM.csv is older (section 7).

| Ref | Part |
|---|---|
| BUS | Phoenix 1984620, PT 1,5/3-3,5-H, 3-pole, 3.5 mm |
| C1 | 10 µF 25 V X5R radial, FG18X5R1E106MRT00 |
| C2, C3, C5, C6, C7 | 0.1 µF 50 V X7R radial, K104K10X7RF53L2 |
| C4 | 47 µF 63 V aluminium electrolytic, 63YXJ47M6.3X11 |
| C8 | 10 nF 50 V X7R radial, K103K10X7RF53L2 |
| C10 | 33 µF 25 V X5R radial, FG16X5R1E336MRT00 |
| F1 | Littelfuse 0251005.MXL, 5 A very-fast, axial |
| Q1, Q2 | 2N3904 |
| R1 | 10 kΩ, RNMF14FTC10K0 |
| R2, R3, R4, R7, R9 | 100 kΩ, RNMF14FTC100K |
| R5 | 22 kΩ, RNMF14FTC22K0 |
| R6 | 18 kΩ, RNMF14FTC18K0 |
| R8 | 4.7 kΩ, RNMF14FTC4K70, **DNP** |
| R10 | 33 kΩ; no part number. Its Description reads "RES 33KOHM 1% 1/4W AXIAL" (item 38) |
| TB2 | 4-pole, 2.54 mm; its Value is a footprint name, VN04A1500000G (items 5 and 30) |
| U1 | XIAO ESP32C3, socketed |
| U2 | Adafruit INA260 breakout, socketed |
| U3 | Pololu D24V7F3, socketed |
| U4 | Pololu S13V25F12 (#4984), upright |

- The three REF\*\* M3 screw placeholders are not excluded from the BOM [M] (item 4); H1 to H3
  and the two test pads, GND and PSU, are.

**U4 upright on the top side** (2026-11-12 board):
- The module stands on a right-angle 1x5 header, the owner's own part (section 4.3; open item
  31). Its back is 0.5 mm inside the board's right edge [M: 3D models].
- Its five header joints are soldered on the back (section 3). Its own two M2 holes go unused;
  they are unplated (owner, 2026-11-11).
- Under it in plan lie only C6, 8.9 mm below the module, and F1's pad 2 tail, 2.42 mm below
  [M: 3D models].
- It dissipates 0.51 to 0.60 W in typical service at the graph's 96 % [S], and up to 2.54 W at the
  budget's 85 % floor (section 1.7).
- **Which way it faces sets its pin order.** Fitted the wrong way, it shorts VIN to GND behind
  F1 (sections 4.3 and 5; open item 32).
- The 2026-11-11 board's hazards under U4 are gone [M]: the 30 plated pads inside its
  courtyard (and their DRC errors), C6's and F1's tails near the large-hole row, the plan to
  tape that row with Kapton, and the back silk "Trim flush, Kapton over hole row on the module
  back". U4's M2 holes no longer lie over TB2's or F1's pads.

**The XIAO, the INA260 and U3 each sit 11 mm up:** an 8.5 mm female header on a 2.5 mm male
header (owner, 2026-11-11). The figures below are pads inside each module's outline on the
2026-11-12 board [M], unless tagged otherwise.

**Under the XIAO** (11 mm clearance):
- R1 to R5, both pads of each. R6 and R7 are no longer under it.
- C3: body 3.6 mm [S: distributor listings for K104K10X7RF53L2]. C7 is no longer under it.
- C8, new on 2026-11-12: its model's top is 3.89 mm, as is C3's, 7.10 mm below the XIAO
  [M: 3D models].
- H2 is no longer under it (mounting holes, above).
- All three pads of Q1 and of Q2. These are the tallest parts here: their models' tops are
  at 7.30 mm, 3.70 mm below the XIAO's underside [M: 3D models]. Revision 8 read about 8.1 mm
  from the render. The TO-92 body is 4.6 mm tall [S: Diotec 2N3904 datasheet, version
  2026-03-10, p. 3]. The seated height on formed leads is not measured (open item 29).
- The XIAO's edge is 0.70 mm from the INA260 breakout's edge [D], with both at 11 mm.

**Under the INA260:**
- Parts: C2, H1 and its rest standoff, both pads of R8 (DNP), and TB2's pads 3 (GND) and 4
  (PSU_SENSE).
- The breakout overhangs the board's top edge by 11.9 mm [D: 24.70 − 12.79].
- R8's courtyard no longer overlaps U2's. That DRC error of revision 7 is gone.
- **TB2's top is 1.92 mm below the breakout's underside in the 3D models** [M: 3D models,
  TB2's top at 8.50 mm, the INA260's underside at 10.42 mm]. On the owner's 11.0 mm stack it
  is about 2.5 mm [D: 11.0 − 8.50]. TE's drawing was not read (open item 30). On assembly,
  check that the breakout seats fully in its socket without resting on TB2.
  - Revision 8 had the 2-pole PSU_SENSE block about 0.5 mm under the breakout [D: 3D render].
- TB2's screws for poles 3 and 4 (x 37.03 and 34.49) sit under the breakout, whose edge is at
  x 38.30 [M]. Wire TB2 before seating the breakout.

**Under U3:**
- C1's pad 1, and H3 with its screw.
- U3 covers about 1.7 mm of the back of the BUS terminal's body [D: 3D render]. The terminal is
  about 8.6 mm tall [D: render], under U3's 11 mm.
- The BUS screws are about 1.9 mm from U3's edge [D], so a driver blade up to 3.8 mm wide fits,
  straight down only. Wire BUS before seating U3.
- **C4 must stand upright.**
  - It is a 6.3 x 11.0 mm can by its footprint (the Panasonic EEU-FR1H470 sheet was not read),
    so its top is at U3's 11 mm underside.
  - Its edge is 0.43 mm from U3's outline in plan [D: 37.775 − 3.15 against 34.20].
  - A lean of about 2° toward U3 [D: atan(0.43 ÷ 11)] puts the can under U3's edge and stops
    U3 seating.
  - Solder it seated and upright, or leaning slightly away from U3.

**Resistors:** R1 to R8 now lie flat, on 5.08 mm axial footprints with 0.7 mm drills
(`R_Axial_DIN0204_L3.6mm_D1.6mm_P5.08mm`) [M].
- Revisions 1 to 4 described upright resistors on 2.54 mm pads, kept under 8 mm tall (owner,
  2026-11-08). That limit no longer applies to them.
- The parts are Stackpole RNMF14 mini metal film (owner, 2026-11-08).
- The body is 3.30 x 1.78 mm [S: Stackpole RNF/RNMF datasheet, 3/30/2023, p. 2]. They give
  1 % / ±50 ppm on the R6/R7 divider [S: p. 1].
- The board's Value fields now name them [M]: R1 10 kΩ, R2, R3, R4 and R7 100 kΩ, R5 22 kΩ,
  R6 18 kΩ, R8 4.7 kΩ.

**Assembly order:**
1. Solder the parts that go under the modules before their sockets. Seat C4 upright.
2. Trim every solder tail flush (owner, 2026-11-11).
3. Fit F1 upright on the back. Its leads are bare: keep the board's underside clear (above).
4. Check which way U4's module faces against its pads (section 4.3; open item 32). Then fit
   it upright on its right-angle header and solder the five joints on the back.
5. Fit each screw before the module above it: H1's rest (11.0 mm at most) before the INA260,
   and H3 before U3. H2 sits under no module. The module has to come out to reach its screw
   again.
6. Wire BUS and TB2 while U3 and the breakout are out (section 3 for the pole order). Their
   screws sit at or under the module edges.
7. Check TB2 with a meter before the sensor goes on. Then seat the modules.

## 7. Verification status (2026-11-12; partly 2026-11-28)

| Check | Result |
|---|---|
| DRC, 2026-11-12 14:25 board | 54 violations, 13 errors, 0 unconnected, 56 schematic-parity items [M: `kicad-cli pcb drc`, all severities, schematic parity on, no zone refill, with the project's footprint and symbol library tables beside the board]. Run without those tables, the same board reports 56 violations, including 3 library-footprint issues that come from the run, not the board [M]; an interim review on 2026-11-12 quoted that run in error. The 2026-11-11 16:18 save gave 91, 39, 0 and 51; the 16:06 save 98, 45, 0 and 41; the 15:22 save 95, 45, 0 and 41, the same with and without a refill; the 2026-11-09 20:12 save 90, 43, 0 and 38 [M] |
| DRC errors by type | 7 courtyard overlaps and 6 NPTH inside courtyard [M]. Nine come from the three REF** screw placeholders over H1, H2 and H3: all 6 NPTH errors and 3 overlaps. One is U4's courtyard over H2, because U4's footprint still draws the module lying flat (section 4.3; open item 35). Three are C8's courtyard over Q1's, Q2's and R7's; their fab outlines clear by 0.67 mm or more (section 4.4). The 2026-11-11 board's 30 PTH-inside-courtyard errors under U4 are gone. No clearance, copper or unconnected errors [M]. Review each, and give each deliberate one a DRC exclusion with a comment saying why (open item 24). |
| DRC warnings by type | 16 library-footprint mismatch, 8 silk overlap, 7 silk-to-edge, 5 silk over copper, 3 co-located holes (screw placeholders over H1/H2/H3), 2 text height [M]. None is a copper or clearance finding; not reviewed one by one for this revision |
| Schematic parity vs 2026-11-12 board | 56 [M]: 19 footprint-to-symbol mismatches; 13 field mismatches; 7 net conflicts (BUS pads 1 to 3, F1 pad 1, TB2 pads 2 to 4); 8 footprints missing from the board (H4, MODEM, the PSU_SENSE block and the five removed test points); 7 extra on the board (R8, C8, H2, H3 and the three REF** placeholders); 2 duplicate references (REF**). The schematic is still the 2026-11-08 18:48 save and has not followed the board since (open item 5). The TB2 conflicts are the pin changes of section 3 |
| Netlist, read from the 2026-11-12 board's pads | Agrees with sections 3, 4 and 4.7, and with the pins firmware V4.0 uses [M]: XIAO pads 2 to 6, 11, 12 and 13, and the INA260's pads 1 to 5 |
| Fabrication limits, 2026-11-12 board | Smallest via drill 0.30 mm, smallest plated pad drill 0.70 mm (R1), via annular ring 0.15 mm, narrowest track 0.25 mm, copper to the outline's centre line 0.53 mm (F1 pad 1 and the BUS track) [M]. Each clears the OSH Park 2-layer limit: 10 mil drill, 5 mil annular ring, 6 mil trace and space, 15 mil board-edge keepout, which are 0.254, 0.127, 0.1524 and 0.381 mm [S: OSH Park 2-layer service page, read 2026-11-10; D: mil x 0.0254]. The review tool's profile holds the same four figures; **it was not re-run on this board**. On the 2026-11-11 board its verdict, "OUTSIDE OSH LIMITS: hole-to-hole edge gap, mask web, different-net pads", came only from the three REF** screw placeholders |
| GND pour | **Not re-measured on the 2026-11-12 board** (a check that did not run for this revision). That board has one GND zone filling both layers and 85 vias, of which only the one on SDA is not GND [M]. The 2026-11-11 board had 89, with non-GND vias on PSU_SENSE, SCL and SDA. DRC reports 0 unconnected [M], so every GND pad and via reaches the pour, but islands and part-covered vias were not counted. Earlier saves: 15:22 board, 13 islands on the front and 6 on the back, each tied to GND by a via or a plated pad; one GND via, at (35.05, 39.05), sat only partly inside the front fill [M]. 16:06 board: of 84 GND vias the check flagged one, at (16.75, 66.75), 9/16 inside the fill and 0.37 mm from BUS pad 1 [M] |
| Track widths against load, 2026-11-28 12:06 board | Every power track was measured by net and layer [M: pcb-eval dump]. BUS 2.2 mm on both layers. VIN 1.5 mm on both layers, with two vias. +12V_MODEM 1.1 mm on both layers, plus a 0.25 mm stub to R9 on the back. +3V3 1.0 mm trunk and 0.50 mm branches, front only. No via on BUS, +12V_MODEM or PSU_SENSE. At a 10 °C rise one track carries 4.24 A at 2.2 mm, 3.21 A at 1.5 mm, 2.56 A at 1.1 mm, 2.39 A at 1.0 mm, 1.45 A at 0.50 mm and 0.88 A at 0.25 mm [D: IPC-2221 external, 0.048 x ΔT^0.44 x A^0.725, 35 µm]. For a pair on both layers the rise is a range: the current split equally between two tracks, to one track of twice the width [D]. Against those: 2.15 A peak on BUS (0.4 to 0.7 °C) and VIN (0.8 to 1.3 °C), 1.49 A on +12V_MODEM (0.6 to 0.9 °C), under 0.14 A on +3V3 [D: 0.45 W ÷ 3.3 V, section 1.7], and milliamps elsewhere. **Every net passes.** The signals are 0.25 mm, and 0.30 mm on GPIO2 and MODEM_EN; PSU_SENSE is 0.50 mm, all on the front; nothing is thinner than 0.25 mm [M] |
| Track widths against the protection behind them, 2026-11-28 12:06 board | Behind F1 (5 A, 0251005): VIN, 1.5 mm on both layers, rises 5.7 to 8.7 °C at 5 A, which the link may carry for 4 h or more, and 27 to 42 °C if 10 A were held, which it opens within 1 s [D; S: Littelfuse 251, p. 1] (section 4.1). Ahead of F1: BUS, 2.2 mm on both layers, rises 14.6 to 22.5 °C at the battery lead's 10 A fuse [D], over 5.34 mm. Behind U4: +12V_MODEM, 1.1 mm on both layers, rises 9.9 to 15.2 °C at U4's 5.1 A output limit [D; S: Pololu #4984], and the modem lead has its own 3 A fuse. Behind U3: 0.50 mm rises about 1.4 °C at 600 mA [D; section 4.2]. **Two exceptions.** PSU_SENSE's 0.50 mm copper has no fuse behind it until the lead is fused (section 3; open item 25). **R9's 0.25 mm feed** has only U4's 5.1 A limit behind it: one such track carries 0.88 A at a 10 °C rise [D], and 5.1 A lies far beyond the range IPC-2221's charts cover, so no rise is quoted. A short from it to GND may overheat it and open it [I: falsified by a bench short at U4's limit that leaves the track intact] (open item 41). Revision 9 gave 52 °C and 57 °C as the 2026-11-12 board's worst cases |
| Thermal reliefs, 2026-11-12 board | **Not re-measured** (a check that did not run for revision 8 or 9). The 16:06 figures below were for that board's two GND zones; the 2026-11-11 and 2026-11-12 boards have one zone on both layers, and its spoke settings and per-pad spoke counts were not read. Re-measure before fabrication (open item 24). 16:06 board: both GND zones use thermal reliefs with 0.5 mm spokes and a 0.5 mm gap; every spoke measured 0.49 to 0.50 mm wide [M: fill sampled on a ring around each pad]. Every GND pad has at least 2 spokes on each layer: BUS pad 2 has 4 + 4 (front + back), U4's GND pins 4 + 4 and 2 + 2, U3, U2 and C4 2 + 2, Q1 and Q2 3 + 3, the rest 2 to 4 per layer. BUS, VIN and +12V_MODEM pads connect by tracks, not zones. The GND lead carries at most about 0.66 A (section 1.3), which is 0.08 A per spoke at BUS pad 2 [D: 0.66 ÷ 8]. Even the 10 A upstream fuse through those 8 spokes is 1.25 A each, under the 1.45 A a 0.5 mm spoke carries at a 10 °C rise [D]. **All pass** |
| Schematic ERC | Not re-run. It was 0 on 2026-11-08 18:48 [M] |
| BOM CSV in the board folder | **Written 2026-11-28 09:31**, before the 10:32 and 12:06 saves [M: file times], so it does not describe the 12:06 board. Against that board's fields it names YO0401500000G for the BUS terminal where the board names 1984620, lacks R9 and R10, lists R8 at quantity 1 although the board marks R8 DNP, lists the three REF\*\* placeholders at quantity 3, and gives TB2 a footprint name as its Value [M]. Section 6 lists the parts the board's own fields name. Regenerate after the last save (open items 5 and 37) |
| Gerber archive in the board folder | Written 2026-11-28 09:31 (zip 09:32), before the 10:32 and 12:06 saves [M: file times], so it does not describe the 12:06 board. Regenerate before ordering (open item 37) |
| Terminal block against its footprint | **BUS, 2026-11-28 12:06 board:** Phoenix 1984620 (PT 1,5/3-3,5-H) on KiCad's PT-1,5-3-3.5-H footprint, 3.50 mm pitch with 1.2 mm holes [M]; the catalogue gives 3.5 mm [S: Phoenix COMBICON compact catalogue, p. 2]. No dimensioned drawing was read, so the pin against the hole is not checked (section 3; open item 26). **TB2:** 4 poles on KiCad's TerminalBlock_TE_282834-4 footprint, 2.54 mm with 1.30 mm holes [M]; its Value names VN04A1500000G; no maker's sheet read (open item 30). Revision 9's 5442769 at 3.81 mm, and its 1.20 mm for TB2's holes, are superseded |
| Datasheets read for revision 6 | F1's link and holder, the 3-pole terminal, the PSU's overload wording, U3, U4's current curve, the INA260 breakout's print, the OSH Park limits, and the ESP-IDF and ESPHome pages section 8 cites. Each is cited where it is used and listed under Sources |
| Datasheets supplied by the owner for revision 7 | The 2-pole terminal (Phoenix 5442756), the hook-up wire (CnC Tech UL 1569) and the enclosure's blade fuses (Littelfuse MINI 32 V). The part numbers on the wire and the fuses in hand were not read against those sheets. The 2026-11-11 board no longer uses 5442756 (section 3) |
| Owner's facts for revision 8 (2026-11-11) | U4's header gap 2.5 mm; U4's M2 holes unplated; every solder tail trimmed; bottom standoffs 15 mm; each top module on an 8.5 mm female and a 2.5 mm male header, 11 mm up. Fit figures that follow from them are in sections 4.3 and 6. Several rest on KiCad's 3D view, not on drawings, and are tagged so |
| Owner's facts for revision 9 (2026-11-12) | U4 stands upright on the top side, on a right-angle header; F1's holder is on the bottom side, with no cover. The header's part number and the module's label are not yet recorded (open item 31). Fit figures are in sections 4.3 and 6, read from the 3D models and tagged so |
| Datasheets read for revision 9 | Pololu #4984: the efficiency graph, the still-air note on the current curve and the included-hardware list (section 4.3). TE's sheet for TB2 was not read (open item 30) |
| Fabricated / assembled / powered | **No** |
| U4 pin order on the actual module | EN is next to VIN on the module's 0.1 in row (owner, 2026-11-10). The footprint agrees: pad 1 MODEM_EN, pad 2 VIN, pads 3 and 4 GND, pad 5 +12V_MODEM [M] (open item 8, closed). **Upright on a right-angle header, which way the module faces now sets the order** (section 4.3; open item 32) |
| Rev 4 firmware | V4.0 written. Its configuration is valid and it compiles on ESPHome 2026.10.2: real compile, exit 0, and `-Wall -Wextra` adds no warning to the deployed firmware's baseline [M, 2026-11-09]. **Never flashed or bench-tested** (section 8.1) |
| System, section 1 (2026-11-09) | PSU set point 13.6 V and the new pack (owner). The installed PSU's OVP range, U4's output and the new pack's capacity are **not checked** (open items 11, 13 and 14) |
| Rev 4.1-MODEM board, 2026-11-28 12:06 | DRC: 111 violations, 20 errors, 91 warnings, 0 unconnected; schematic parity not checked, no schematic [M]. Errors by cause in section 4.8. The rows that name the 12:06 board, and the BOM, Gerber and terminal rows, describe it; the other rows describe the 2026-11-12 board (item 41) |
| Firmware V4.4, 2026-11-28 | Configuration valid; real compile on ESPHome 2026.11.1, exit 0, no warnings, 989,008-byte OTA image [M]. The bench procedure's Build B compiles too. **Never flashed or bench-tested** (section 4.8) |
| Owner's facts for revision 10 (2026-11-28) | The probe head's pull-up is 4.7 kΩ. U4's header is 2.5 mm, which clears R9 and R10. VIN is 1.5 mm on both layers. The tap's net is named MODEM_12V_SENSE |
| Datasheets read for revision 11 (2026-11-28) | Littelfuse 251 datasheet, revised 2024-09-26, pp. 1 and 2, for F1. Its p. 2 table was read as an image, because text extraction misplaces its rows. Phoenix COMBICON compact catalogue, p. 2, for 1984620's ratings. No drawing of 1984620 was read |
| Rev 4.1-MODEM board, 2026-12-01 16:25 (revision 12) | DRC: 116 violations, 20 errors, 96 warnings, 0 unconnected, the same set as the 10:53 save's; schematic parity not checked, no schematic [M]. Fabrication check out of limits only on the REF\*\* placeholder at H2. Gerbers and drill file in the board folder match this save [M]. All seven firmware pins match V4.4 [M]. **Not ready to order until the placeholders are deleted and the fabrication files regenerated.** Section 4.9 has every figure |
| Rev 4.1-MODEM board, 2026-12-01 19:27, the board to order (revision 12) | The 16:25 save less the three REF\*\* placeholders, nothing else changed [M]. DRC: 104 violations, 11 errors, 93 warnings, 0 unconnected; parity not checked. "ALL WITHIN OSH 2-LAYER LIMITS". Gerbers and drill file in the board folder match this save; the BOM does not (item 5). Section 4.9 |
| Firmware V4.4, comment update 2026-12-01 | Comments only (TB2's new order, R10's part, ALERT's pull-up): non-comment lines identical to V4.4 [M]. Configuration valid and real compile on ESPHome 2026.11.1, exit 0, no warning lines, a 989,008-byte OTA image as on 2026-11-28 [M]. **Never flashed or bench-tested** |
| Datasheets read for revision 12 (2026-12-01) | Amphenol Anytek drawing 8YO0001 rev H, for the BUS terminal YO0301500000G (section 4.9). TB2's maker's sheet is still unread (item 30) |

## 8. Firmware requirements for Rev 4

**Why these matter.** Hardware cannot tell a correct HIGH on GPIO5 from a wrong one (section
1.2). Revision 3 adds the requirements below from the peer review (C1, C2, S2, S3). Each one
closes a case where a wrong MODEM_OFF sheds the modem with a full pack, or where the pack runs
down with no warning (section 5).

Firmware V4.0 now implements them. Section 8.1 says how, which values are still placeholders,
and where it departs from this list.

- **GPIO5 (MODEM_OFF):** output, LOW at a cold boot and on restore (modem on). Drive HIGH only
  when battery ≤ 11.8 V **and** mains is absent [S: schematic note].
  - **Only valid readings can shed.** The battery test passes only on N consecutive valid
    INA260 readings at or below 11.8 V.
    - A reading is valid only if it is fresh from this poll, not NaN, and in a plausible range.
    - A NaN, a stale value or a 0 V from a failed read never counts toward a shed. On any doubt,
      the modem stays on.
    - The N consecutive readings also debounce the trip against the XB7's peaks, which draw
      1.82 A at 11.8 V (section 1.7).
    - V4.0 uses N = 10 and a range of 5.0 to 16.0 V, both placeholders (section 8.1; open
      item 28).
  - **Mains is absent only when debounced.** PSU_ADC must read below the mains-present threshold
    for longer than the HDR decay (open item 6).
  - **Latch the shed.** Once GPIO5 goes HIGH, keep it HIGH for the rest of the outage. Do not
    release it because the bus recovers above 11.8 V after the load drops; that would cycle the
    modem. Release only on mains, debounced for longer than the HDR decay.
  - **Release the hold on every mains poll, not just on the edge.** On debounced mains, drive
    GPIO5 LOW, then call `gpio_hold_dis`.
    - A held pad keeps its level until the hold is released. On release "the gpio will be set
      to the default mode, so, the gpio will output the default level if this function is
      called. If you don't want the level changes, the gpio should be configured to a known
      state before this function is called" [S: ESP-IDF v5.5.5 GPIO reference, ESP32-C3,
      `gpio_hold_dis`, read 2026-11-10]. That is why the LOW comes first.
    - Q2 hides a stuck HIGH while mains is up. It shows only at the next outage, as a shed with
      a full pack (section 5).
  - **Read it back.** Configure GPIO5 as input and output and read the pad at every poll. Alert
    when the level read differs from the level commanded, and whenever it reads HIGH with mains
    present (open item 16).
  - **Own the pin from the first instruction.** Keep GPIO5 out of ESPHome's `switch` and
    `output` components.
    - A GPIO switch is set up at priority 800 and can restore a saved state. `on_boot` runs at
      600 by default, after it: the page gives "Defaults to `600`", and at 800 "This is where
      all hardware initialization of vital components is executed" [S: esphome.io, ESPHome core
      configuration, `on_boot`, read 2026-11-10].
    - Drive GPIO5 from a lambda at a priority above 800 that reads the wake cause first.
    - On ESPHome 2026.10.2, the version V4.0 was compiled on, hardware components and restoring
      globals are set up at priority 800 and data components at 600 [S: `esphome/core/component.h`
      and `components/globals/globals_component.h` in that release]. V4.0's lambda runs at 900.
    - That it runs first on the device is still to be seen on hardware (open item 28).
  - **On a timer wake from survival sleep, it stays HIGH only if PSU_ADC still reads mains
    absent.** If mains is back, drive it LOW and release the hold. Survival sleep reboots the
    ESP every 120 s [S: README, Operating Modes item 7]. A firmware that drives GPIO5 LOW at
    every boot would power the modem up at every wake [D].
  - **Commissioning test** (open item 17):
    1. Force a shed on battery.
    2. Let survival sleep start.
    3. Restore mains, and wait two wake periods.
    4. Cut mains again.
    5. Pass: the modem stays on. That proves the hold was released.
  - The deployed firmware already reads the wake cause (`ups-monitor.yaml`, line 590).
  - **Deep-sleep hold.** On the ESP32-C3, `gpio_hold_en` alone does not hold a digital pad
    through deep sleep; `gpio_deep_sleep_hold_en` is also needed [S: ESP-IDF GPIO reference,
    ESP32-C3].
  - Whether the held level survives the ROM boot on a timer wake is not documented there. Test
    it (open item 7).
- **GPIO4 (PSU_ADC):** ADC at 12 dB attenuation, averaged.
  - Multiply by 118/18 = 6.556 nominal [D], then replace that with DMM ÷ reading. V4.0 still
    holds the nominal 6.556.
  - The mains-present threshold must sit between the 0.10 V backfeed [M] and the 13.6 V set
    point.
  - To time the HDR decay, sample faster than the decay itself. A slow poll gives only a bound.
- **On battery comes from PSU_ADC, not from a bus threshold.**
  - The deployed firmware sets `on_battery` when the bus falls below 13.15 V [S: README]. That
    is 50 mV under the old 13.2 V float [D: 13.2 − 13.15].
  - Revision 2 gave 23.3 mV here, from the README. The README's own figures do not support it:
    its 13.1970 V mean is 47.0 mV above 13.15 V [D].
  - At a 13.571 to 13.587 V float that threshold is 0.42 to 0.44 V down [D]. A full pack could
    hold the bus above it for some time on battery [I].
- **Re-derive on this pack.** The discharge-phase thresholds (Plateau ≥ 12.65 V, Knee 12.40 to
  12.65 V, Cliff ≤ 12.40 V), the runtime estimator's capacity and the Ri baselines were set on
  the previous pack, at a 13.3 V float [S: README].
  - The host-shutdown ladder (`cliff_imminent`, `voltage_warning`, `voltage_critical`) has no
    host to shut down on this system (section 1.1).
  - Set the replacements from this pack's first discharge (open item 14).
  - **The 11.8 V shed threshold is inherited too** [S: schematic note]. It was set on the
    previous pack. Re-derive it from the same discharge.
- **Survival-sleep entry.** The deployed firmware enters on the load collapse at the BP-65's trip
  (on battery, −0.30 A < I < +0.20 A) [S: README].
  - With no BP-65, that collapse is the board's own shed. Entry therefore follows the shed.
  - The board's own draw after a shed, about −35 mA, sits inside that window [D].
  - **Enter only when the shed is latched,** not on the current window alone (peer review, S3).
    With the PSU_SENSE wire off, a pack at float on mains reads "on battery" with a current near
    0 A, which also sits inside the window.
- **Plausibility alerts** (peer review, C2 and S3). These raise an alert only. Neither one drives
  GPIO5, and neither overrides Q2 (open item 18).
  - **PSU running, bus not fed:** PSU_ADC reads mains present while the INA260 reads a
    sustained discharge of about 1 A, the modem's load (section 1.7). Wait longer than the HDR
    decay before alerting. Q2 blocks every shed in this state, so this alert is the only
    warning before the BMS cutoff.
  - **The mirror:** PSU_ADC reads mains absent while the INA260 reads the pack charging or
    holding at float. This means the PSU_SENSE wire is off.
- **Unchanged from the deployed firmware:**
  - INA260 on I2C GPIO6/7, at the address set by the module's A0 jumper (0x40 on this build)
    [S: firmware header].
  - Alert on GPIO3, now pulled up by R1. Do not carry over any GPIO5 Alert workaround for
    Rev 1's routing (section 4.7): GPIO5 is MODEM_OFF on this board.
  - DS18B20 on GPIO10, except on Rev 4.1-MODEM, where firmware V4.4 reads it on GPIO2
    (section 4.8).
- Run the ESP firmware validation gate (compile, not just config-valid) before flashing. V4.0
  passed it on 2026-11-09 (section 7). Run it again after any edit.

### 8.1 What firmware V4.0 implements

Everything in this section is read from [`ups-monitor-rev4.yaml`](ups-monitor-rev4.yaml), V4.0
[S]. The firmware compiles (section 7). **It has never been flashed, so nothing below has run
on hardware.**

**Pin ownership and boot:**
- GPIO5 appears only in one script, `modem_off_set`. No ESPHome switch or output uses it.
- The script sets the level, configures the pad as input and output with no pulls, and sets
  the level again. It then enables both holds (`gpio_hold_en`, `gpio_deep_sleep_hold_en`) or
  releases both.
- It does not call `gpio_reset_pin`, which would enable the pad's pull-up.
- An `on_boot` lambda at priority 900 drives the pad LOW and releases the holds on every wake
  except a survival timer wake.

**Supervisor, once a second:**
- **Mains:** present when PSU_ADC x 6.556 is at or above 7.0 V. The state changes only after
  10 polls agree, in either direction. A NaN counts as absent. "Mains Present" publishes
  nothing until that debounce has run once.
- **Shed:** only with mains debounced absent and 10 consecutive valid readings at or below
  11.80 V. A reading is valid when it is fresh, not NaN, and between 5.0 and 16.0 V.
- **Latch:** held in RAM. It releases on debounced mains.
- **Pad:** rewritten and read back at every poll. Two mismatches raise "MODEM_OFF Readback
  Fault".

**Survival sleep:**
- **Entry:** shed latched, on battery, and −0.30 A < I < +0.20 A for 30 s.
- The pad is latched HIGH with both holds as the last action before sleep.
- The ESP wakes every 120 s, for at most 10,800 wakes, which is 15 days [D: 10,800 x 120 s].
- **On each timer wake:**
  1. Read the pad as an input before anything else. LOW means the hold was lost, and "Shed
     Hold Lost Count" goes up by one.
  2. Sample PSU_ADC.
  3. Read the INA260's bus voltage, with up to two re-reads 20 ms apart.
  4. Leave survival sleep if an exit below applies. Otherwise latch the pad HIGH again and
     sleep.
- **Exits.** Each one drives the pad LOW and releases the holds:

| Reason | Condition |
|---|---|
| 1 | PSU_ADC reads mains present on two samples 50 ms apart |
| 5 | The bus reads at or above 13.0 V on both reads while PSU_ADC reads absent |
| 2 | The INA260 is unreadable, or its reading is implausible |
| 3 | The wake count reaches 10,800 |

**Alerts.** Both only raise an entity. Neither drives GPIO5:
- **"PSU Running Bus Not Fed":** mains present and current below −0.50 A, for 60 s.
- **"PSU Sense Lost":** mains absent, with either current above +0.20 A, or the bus above
  13.15 V and the current within ±0.20 A, for 60 s.

**New entities:** Mains Present, Modem Shed, MODEM_OFF Readback Fault, PSU Running Bus Not Fed,
PSU Sense Lost, PSU Sense Voltage, Modem Shed Count and Shed Hold Lost Count.

**Placeholders.** None of these values is measured. Each stays a placeholder until the
measurement named beside it (open item 28):

| Substitution | Value | Set it from |
|---|---|---|
| `psu_divider_ratio` | 6.556 | DMM ÷ reading at first power |
| `mains_present_v` | 7.0 V | The HDR decay (open item 6). It must sit between the 0.10 V backfeed and 13.6 V |
| `mains_debounce_polls` | 10 | The HDR decay (open item 6) |
| `shed_voltage` | 11.80 V | This pack's first discharge (open item 14) |
| `shed_valid_reads_n` | 10 | The XB7's peaks on that discharge |
| `shed_plausible_v_min`, `shed_plausible_v_max` | 5.0 V, 16.0 V | Owner's choice |
| `psu_not_feeding_i_a` | −0.50 A | The modem's measured draw on this board |
| `plausibility_alert_delay` | 60 s | The HDR decay (open item 6) |
| `survival_exit_v` | 13.0 V | The shed pack's resting voltage (open item 14) |

**Where V4.0 departs from section 8:**
1. **A second way out of survival sleep.** Section 8 releases the shed only on mains. V4.0 also
   leaves survival sleep on exit reason 5.
   - It covers a PSU_SENSE wire that is off when mains returns: the charging pack lifts the
     bus, and PSU_ADC never sees it.
   - It relies on 13.0 V sitting above the voltage a shed pack rests at. That is not measured
     [I: falsified by a shed pack resting at or above 13.0 V; open item 14].
2. **The fail-safe exit turns the modem on.** On exit reason 2 the ESP boots normally, with the
   modem on. This follows "on any doubt, the modem stays on". On a depleted pack it runs the
   pack toward the BMS cutoff (section 5).
3. **The latch does not survive a reboot.** Any reboot during a shed turns the modem back on
   until the supervisor earns the shed again, about 20 s later (section 5).
4. **Between about 3.0 to 3.3 V and 7.0 V on PSU_SENSE, the firmware reads mains absent while
   Q2 still holds the modem on** (section 4.4). A shed commanded in that band takes effect
   only when the HDR output decays through Q2's threshold (open item 6).

**Comments in V4.0 that still describe the deployed board.** They do not change behaviour:
- Lines 84, 1255 to 1256 and 2303 call TB2 a JST-XH in the order 3V3, DQ, GND, and say the
  sensor module's built-in pull-up means no external resistor. On Rev 4, TB2 is a screw
  terminal in the order 3V3, GND, DQ, and R8 is on the board (sections 3 and 4.6).
- Lines 85 and 3126 to 3130 call the Alert pull-up R2. On Rev 4 it is R1 (section 4.6).

## 9. Open items

**Items 1, 4, 5 and 10 are board edits. Close them before the board is ordered** (peer
review). Item 26 was one; the 16:06 board closes it. Revision 6 closes items 20, 21, 26 and 27
and narrows items 8, 9, 11, 23 and 25 from the datasheets read on 2026-11-10. Revision 7
closes item 8 and narrows items 21 and 30, from the owner's answer and the three sheets the
owner supplied that day. Revision 8 (the 2026-11-11 16:18 board and the owner's facts that day)
closes the clearance half of item 23 and the header-gap part of item 29, replaces the part in
item 30, and brings items 1, 3, 4, 5, 13, 24 and 25 up to that board. Revision 9 (the
2026-11-12 14:25 board and the owner's facts that day) brings items 1, 3, 4, 5, 13, 23, 24, 25,
29 and 30 up to that board and opens items 31 to 37. Revision 12 (the 2026-12-01 16:25 board,
section 4.9) closes item 34 and item 1's silk points, names R10 (item 38), voids item 40's
premise, and brings items 4, 5, 24, 25, 37 and 41 up to that board. Item 4 was the one board
edit blocking the order; **the 19:27 save closes it** (section 4.9).

1. **TB2:** the pin order differs from the deployed board, and the 2026-11-12 board changes it
   a third time: pad 1 +3V3, pad 2 DQ, pad 3 GND, pad 4 PSU_SENSE [M] (section 3). Pad 3 (GND)
   has no silk label, and "DQ" sits between pads 2 and 3 [M]. Label GND and move "DQ" to pad 2.
   Still meter the pins before connecting the sensor. (The 2026-11-11 board ran DQ / GND /
   +3V3, each label within 0.5 mm of its own pad.)
   **Silk RESOLVED on the 2026-12-01 16:25 board:** TB2 was reordered on 2026-11-30 to pad 1
   PSU_SENSE, pad 2 GND, pad 3 +3V3, pad 4 DQ, and each pad carries its own label ("PSU_S",
   "GND", "+", "DQ") [M] (section 4.9). Metering stays: bench test T1 now meters TB2 against
   its silk before anything is connected.
2. ~~**1-Wire pull-up:** where is the deployed DS18B20's pull-up?~~ **RESOLVED 2026-11-08:** it
   is in the sensor lead (owner). The 15:22 board adds R8 as well; see item 27.
3. ~~**Back silk:** the "Board Size" text is stale.~~ **RESOLVED on the 15:22 board:** it reads
   38mm x 53.25mm, which is the outline [M]. The 2026-11-11 board's text reads 37.78 x 51.46,
   which is again the outline [M], and the 2026-11-12 board's 36.88 x 51.46, again the outline
   [M].
4. **REF\*\* screw placeholders:** three remain, over H1, H2 and H3. They cause 9 of the
   2026-11-12 board's 13 DRC errors, 5 parity items and the 3 co-located-hole warnings, and on
   the 2026-11-11 board they were the fabrication tool's only out-of-limits verdict (section 7).
   The owner deletes them when the board is finalised.
   **Still present on the 2026-12-01 16:25 board, and now the one must-fix before ordering**
   (section 4.9). They cause 9 of its 20 DRC errors, its 3 co-located-hole warnings, both of
   the fabrication check's out-of-limits verdicts, a second drill hit at each hole centre
   (T8 3.1 mm under T9 3.2 mm), and 3 lines of the BOM [M]. Delete them, then regenerate the
   Gerbers, drill file and BOM (item 37).
   **RESOLVED in the 2026-12-01 19:27 save:** all three deleted, and nothing else changed [M]
   (section 4.9).
5. **Schematic:** it is still the 2026-11-08 18:48 save and trails the 2026-11-12 board by 56
   parity items (section 7): the 3-pole terminal, the horizontal resistors, R8, C8, the BUS net
   name, the 4-pole TB2 with PSU_SENSE on pad 4, the moved and renamed holes and the removed
   test points.
   **BOM CSV:** the board folder's BOM was written 2026-11-28 09:31, before the 10:32 and 12:06
   saves [M: file times]. Against the 12:06 board it names YO0401500000G for the BUS terminal
   (the board names 1984620), lacks R9 and R10, lists R8 at quantity 1 and the three REF\*\*
   placeholders at quantity 3, and gives TB2 a footprint name as its value [M]. **R8 is DNP**
   (item 27), and the board marks it so [M]. Set TB2's Value to the part number, name R10's
   part (item 38), exclude R8 and the placeholders from the BOM, then regenerate it after the
   last board save. Section 6 lists what the board's fields name.
   **2026-12-01 16:25 board:** the BOM in the board folder now names YO0301500000G for the BUS
   terminal and lists R9 and R10, with R10 as RNMF14FTC33K0 [M]. It still lists R8 at
   quantity 1 although the board marks it DNP, lists the three REF\*\* placeholders, and gives
   TB2 a footprint name as its Value [M]. No schematic sits beside that board, so parity was
   not checked (section 4.9). The 19:27 export did not regenerate the BOM: it is still the
   16:25 file, placeholders and R8 included [M].
   **2026-12-01 19:32:** the owner regenerated the BOM. The placeholders are gone, but it
   still lists R8 at quantity 1 with no DNP mark, and TB2's Value is still a footprint name
   [M]. The copy committed beside the board, `pcb/BOM.csv`, is that export with one change:
   R8's Designation reads "DNP - 4.7K RNMF14FTC4K70". Its quantity stays 1, the count of
   footprints. TB2's Value is still open.
   **TB2's Value RESOLVED in the 2026-12-01 19:53 save:** it reads "TERM BLK 4P SIDE ENT
   2.54MM PCB, VN04A1500000G", as does the 19:48 BOM export [M]. The 19:48 save that first
   carried it had lost one teardrop, at R7 pad 2 on the track from TB2 pad 1, and its F.Cu
   export did not match the order [M]. The 19:53 save restores it: fills aside, it is the 19:27
   board line for line except TB2's Value and Description. Exported as saved, 15 of its 16
   Gerber layers match the uploaded set, F.Cu included, and F.Fab differs by the TB2 text; the
   drill file matches and the DRC findings are the same set [M]. `pcb/` now holds that board
   and the 19:48 BOM, with R8 marked DNP as before. The Gerber zip stays the 19:27 upload. The
   schematic (above) is still open.
6. **HDR-60-12 decay:** how long the output takes to fall after AC loss is unmeasured. It sets
   the delay before a shed takes effect. On section 1.8's bracket the shed comes 3 to 9.6 h into
   an outage [I], so a decay of seconds or minutes would not matter. It also sets the debounce
   on mains in section 8.
7. **GPIO5 through deep sleep:** if the pin is not held, the modem turns back on during survival
   sleep. Section 8 gives the ESP32-C3's hold calls and the timer-wake boot path to test.
   V4.0 makes both hold calls and counts a lost hold (section 8.1). The bench test is still
   open.
8. ~~**U4:** confirm the 0.1 in row pin order on the module in hand.~~ **RESOLVED 2026-11-10:**
   EN is next to VIN on the module's pin-header row (owner). The footprint has MODEM_EN on
   pad 1 and VIN on pad 2 [M].
   - Pololu's page says VIN, GND and VOUT are on both rows and EN on the small row only
     [S: Pololu #4984, read 2026-11-10]. Its top-view picture shows two square pads side by
     side at positions 3 and 4 of the 5-hole row, where the footprint has GND and GND [M].
   - That the square pads are the grounds is read from a picture with no labels [I: falsified
     by a meter between those pads and the module's GND]. The owner's answer settles which end
     is EN.
9. **Resistors:** the board's fields now name the RNMF14 parts, except R10's (section 6; item
   38); the BOM is still to be corrected (item 5). ~~**INA260 standoff:** check whether a
   breakout mounting hole lines up with H1.~~ **RESOLVED 2026-11-10:** neither does; H1's
   standoff is a rest under the breakout (section 6).
10. **The BUS terminal's net name:** BATT_RAW invited wiring it to Battery+. That would take the
    modem's ~1 A out of the INA260's view on battery (section 1.3).
    - The 15:22 board names the net BUS and marks the pole "+" [M]. The schematic still says
      BATT_RAW.
    - Draw the current enclosure wiring (replaced 2026-10-31 to 11-04, owner), with the
      unfused 16 AWG BUS lead and the modem's return on the GND test pad (section 1.3).
11. **HDR-60-12 OVP range on the installed unit:** 14.2 to 16.2 V on the 2026-10-09 datasheet,
    13.8 to 16.2 V in `docs/bom.md` and `docs/specifications.md`.
    - At 13.6 V the worst-case output is 13.898 V (section 1.5), so the 13.8 V floor would leave
      no margin. The OVP latches.
    - Find which applies from the unit's label or datasheet revision.
    - Re-read 2026-11-10: the 2026-10-09 sheet gives 14.2 to 16.2 V on p. 2 [S]. The
      repository's 13.8 V has no recorded source, so only the unit or an older sheet can
      settle it.
12. **Which pack:** is the new pack in service the "second, new" Cyclenbatt used on the top-off
    bench from 2026-10-28 (Top-Off §11.1)? If so, its label, its BMS cuts at 14.310 to 14.315 V
    and its bench history apply to it (section 1.6).
13. **U4's output** at its VOUT header joint (U4 pad 5's joint on the back; the 2026-11-12 board
    has no "+12V MODEM" silk) against pad 3 or 4 ("GND") at first power, against the XB7's lowest input on record,
    11.71 V (section 1.4).
14. **First discharge of this pack** to the 11.8 V shed, coulomb-counted by the INA260. It sets
    the runtime (section 1.8) and the firmware's phase thresholds (section 8).
15. **Shed logic** (section 8). **Written in V4.0, with placeholder values, and untested**
    (section 8.1; item 28):
    - the latch and its release on debounced mains;
    - LOW and then `gpio_hold_dis` at every mains poll;
    - the valid-reading rule, with N and the plausible range set;
    - GPIO5 out of the switch and output components, in a lambda above priority 800;
    - both ESPHome priorities confirmed on the version in use.
16. **GPIO5 readback:** the pin as input and output, alerting on a mismatch and on HIGH with
    mains present (section 8). Written in V4.0, untested.
17. **Commissioning test:** shed, sleep, restore mains, wait two wake periods, then cut mains.
    The modem must stay on (section 8).
18. **Plausibility alerts:** PSU running with the bus not fed, and the mirror case (section 8).
    Written in V4.0, with placeholder thresholds, untested.
19. **First recharge:** log its peak current into the pack against the 5.0 A label
    (section 1.5).
20. ~~**HDR-60 overload type:** confirm whether the datasheet says "constant-current limiting" or
    only hiccup below 50 % (section 1.5).~~ **RESOLVED 2026-11-10:** it says both. Constant
    current from 50 to 100 % of rated output voltage, hiccup below 50 % [S: HDR-60-SPEC,
    2026-10-09, p. 2].
21. ~~**F1's rating.** The owner gave 2 to 2.5 A on 2026-11-08, and revision 3 chose 2.5 A. The
    15:22 board's F1 field names a 3.15 A link (section 4.1). Confirm which is intended, and
    read that link's datasheet.~~ **RESOLVED 2026-11-10: 3.15 A** (owner), Schurter SPT
    0001.2509. Its datasheet and the holder's drawing were read and show no safety issue
    (section 4.1). One point stays on record: the link's maximum dissipation at 1.5 times its
    rated current, 4.0 W, is above the holder's 1.6 W rated power acceptance [S: both sheets,
    section 4.1].
    **Superseded on the board:** F1 is now a Littelfuse 0251005.MXL, 5 A very-fast, with no
    holder [M: board field, 2026-11-28 12:06; owner, 2026-11-25] (section 4.1, revision 11).
    The enclosure's fuses are recorded (owner, 2026-11-09):
    - 3 A on the modem lead, between the terminal's +12V_MODEM pole (pin 3 since 2026-11-20)
      and the barrel jack;
    - 7.5 A on PSU positive;
    - 10 A on the battery lead.

    The BUS lead pair is 16 AWG, about 6 in long, with no fuse of its own (owner, 2026-11-09).
    Revision 7, from the sheets the owner supplied on 2026-11-10 (section 4.1):
    - the BUS lead is UL 1569 hook-up wire, 105 °C and 300 V. Its sheet has no current rating,
      so the 10 A fuse upstream still rests on the US code's benchmark for 16 AWG, read from
      secondary sources only;
    - the enclosure fuses are Littelfuse MINI, 32 V. In a hard short F1 melts first on typical
      I²t; around 13 A the two fuses' gates overlap, so the order is not guaranteed.

    Still open:
    - the PSU fuse. The PSU's 7.20 A overload ceiling is over the 6.4 A that sheet allows a
      7.5 A link at 20 °C [S: Littelfuse, p. 3] (section 1.5). Decide after the first
      recharge's logged peak (item 19). A larger link there needs the PSU-positive wire's
      gauge, which is not recorded;
    - the part numbers on the wire and the fuses in hand, not yet read against those sheets.
22. **OEM adapter:** on hand (owner, 2026-11-09). Keep the XB7's NBC56B120460VU beside the UPS
    as a one-plug bypass (section 5).
23. **U4 at low input:** ~~Pololu's output-current-versus-input curve at 10.0 V and 11.8 V
    against the 1.49 A peak.~~ **Curve read 2026-11-10:** about 2.4 A and 2.65 A, both above
    1.49 A (section 4.3). ~~Its clearance to the floor.~~ **Closed 2026-11-11:** 2.8 mm on the
    owner's 15 mm standoffs and 2.5 mm header gap [D: 15 − 2.5 − 9.7] (section 4.3). On the
    2026-11-12 board U4 stands upright on the top side, so that clearance no longer applies;
    the current curve is for room temperature in still air [S] (section 4.3). Still open: at
    first power, check its temperature.
24. **DRC:** review each of the 2026-11-12 board's 13 errors, and give each deliberate one a
    commented exclusion (section 7). Nine go when the REF\*\* placeholders are deleted (item 4);
    one is U4's flat-mount courtyard over H2 (item 35); three are C8's courtyard against Q1's,
    Q2's and R7's. The 2026-11-11 board's thirty U4 pin errors are gone.
    - The thermal reliefs and GND islands were not re-measured on the 2026-11-11 or 2026-11-12
      board (a check that did not run for revision 8 or 9). Re-measure both before fabrication.
    - Two SDA track ends on the back at (28.85, 37.34) overlap 0.02 mm apart without sharing
      an end point [M]. They are connected (0 unconnected). Snap them when the layout is
      tidied. The 2026-11-11 board's three +12V_MODEM joins of this kind are gone [M].
    - **2026-12-01 16:25 board:** 20 errors, the same set as the 10:53 save's [M]. Nine go
      with the placeholders (item 4); the other eleven are listed in section 4.9, and include
      the four R9/R10 errors the owner accepted on 2026-11-28 (item 38). The 19:27 save has
      those eleven only [M].
25. **PSU_SENSE lead:** fuse it at the tap at 0.5 A (revision 4 said about 0.5 to 1 A). The
    board's sense copper (0.50 mm on the 2026-11-11 and 2026-11-12 boards, 0.30 mm before) has
    no other protection (sections 3 and 7). Record where it taps relative to the 7.5 A fuse,
    and move it to the bus side of that fuse if it is not already there (section 3). No PSU
    ground wire goes with the lead (owner, 2026-11-10). On the 2026-11-12 board PSU_SENSE is
    TB2 pad 4, beside GND on pad 3 [M]: a lead landed one pole over shorts the PSU through it
    until it is fused (section 3). On the 2026-11-11 board it was pad 1 of a 2-pole block whose
    pad 2 was NC.
    **From 2026-11-30** PSU_SENSE is TB2 pad 1, beside GND on pad 2 [M] (section 4.9): a lead
    landed one pole over shorts the PSU through it again until it is fused, and two poles
    over, on pad 3, it puts 13.6 V on the +3V3 rail [D].
    **Decided 2026-12-31 (owner):** the Rev 4 lead is 22 AWG and taps at the #5382's input, after
    the 7.5 A fuse (section 3). Not built yet.
26. ~~**Terminal block pitch:** the 3-pole footprint is 3.50 mm pitch, and its Value names
    Phoenix 5442769, which is listed at 3.81 mm (section 3). Measure the part in hand, then
    change the footprint or the part. **Do not order the board before this is settled.**~~
    **RESOLVED on the 16:06 board:** the owner changed the footprint to 3.81 mm, and it matches
    Phoenix's sheet for 5442769 in pitch and hole (section 3).
    **Part changed by 2026-11-22:** the board now uses Phoenix 1984620 (PT 1,5/3-3,5-H) at
    3.5 mm on KiCad's matching footprint, with 1.2 mm holes [M; S: Phoenix COMBICON compact
    catalogue, p. 2]. The pitch agrees; the pin against the hole is not checked (section 3).
27. ~~**Two 1-Wire pull-ups:** R8 on the board and the one in the sensor lead sit in parallel
    (section 4.6). Read the lead's value, and decide whether to fit R8.~~ **RESOLVED
    2026-11-10:** R8 is not fitted; the sensor in service has its pull-up in its head (owner).
    Marking R8 DNP on the board is under item 5.
28. **Firmware V4.0 before service** (section 8.1):
    - first flash, then the bench tests in items 7 and 17;
    - every placeholder in section 8.1's table replaced by its measurement;
    - the boot lambda seen to run before any other component touches GPIO5;
    - the comments that still describe the deployed board corrected.
29. **Clearances to check on the assembled board** (section 6):
    - ~~the gap between the board and U4 on its male header, with every tail under it trimmed
      flush and the module's hole row taped;~~ **Closed 2026-11-11:** the header gap is 2.5 mm
      and every tail is trimmed (owner). Moot on the 2026-11-12 board, where U4 stands upright
      and nothing under it needs tape (section 6);
    - ~~no metal screw in U4's M2 holes, which are unplated (owner). On the 2026-11-11 board TB2's
      pad 1 and F1's pad 2 sit under them in plan [M];~~ moot on the 2026-11-12 board: upright,
      those holes lie over no pad;
    - the seated height of Q1 and Q2 under the XIAO: their models' tops are at 7.30 mm, 3.70 mm
      under the module's 11 mm [M: 3D models, not a measurement of the parts]; revision 8 read
      about 8.1 mm from the render;
    - C4 standing upright: its can is 0.43 mm from U3's outline [D];
    - TB2's top under the INA260 breakout: 1.92 mm in the 3D models, about 2.5 mm on the owner's
      11.0 mm stack [M: 3D models; D] (no maker's drawing read, item 30);
    - F1, standing on the back with bare leads; its clearance to the enclosure floor is not
      measured (section 6);
    - U4's module over C6: 8.9 mm in the 2026-11-12 board's 3D models [M]. F1's pad 2 tail sat
      under it too on that board, at 2.42 mm.
    - Rev 4.1-MODEM: R9 and R10 under U4's lower edge, 0.72 mm below it if the owner's 2.5 mm
      header sets that edge [D] (section 4.8).
30. **The PSU_SENSE terminal** (a 2-pole block until 2026-11-11, pole 4 of TB2 since
    2026-11-12): ~~Phoenix 5442756: its own sheet was not read. Sheet
    read 2026-11-10 (supplied by the owner): 3.81 mm pitch, 2 positions, 13.5 A and 200 V,
    and the footprint's pitch matches it (section 3). The print has no dimensioned drawing, so
    the pin and hole are still taken from the 3-pole part of the same series [I: falsified by
    the part not seating in its footprint]. Try the part in the board before soldering.~~
    **Part changed 2026-11-11:** the board now uses TE 282834-2, 2.54 mm, on KiCad's
    TerminalBlock_TE_282834-2 footprint (section 3), so the 5442756 question is moot.
    **Part changed again 2026-11-12:** PSU_SENSE is now pole 4 of TB2, on KiCad's
    TerminalBlock_TE_282834-4 footprint, whose Value names VN04A1500000G (section 3).
    - No maker's sheet for TB2's part has been read. This document claims no current or voltage
      rating, body height or pin size for it. Read it before ordering, and check its height
      against the INA260 breakout above it.
    - ~~The footprint's second 3D model is linked by an absolute local path, so the 3D view
      will not find it on another machine.~~ On the 2026-11-12 board both of TB2's 3D models
      (TE 282834-4 and a Phoenix MPT 0,5-4-2.54) use library paths, not absolute ones [M].
31. **U4's module and header** (owner): the label read off the module in hand, to confirm it is
    the S13V25F12 that Pololu's sheets cover, and the right-angle header's part number. The
    header sets the module's height and spacing, which section 6 now takes from the 3D model
    [I] (section 4.3). The owner gives the header as 2.5 mm (2026-11-28); its part number is
    still open.
32. **U4's face:** add a silk mark on the board showing which way the module's component side
    faces, and before soldering check the module's EN pin against pad 1 with it fitted that
    way. Fitted the other way it shorts VIN to GND behind F1 (sections 4.3 and 5).
33. **U4's efficiency below 12 V in:** run the bench test in section 4.3 at 10.0, 11.0, 11.8,
    12.0 and 13.6 V. Until then section 1.7 budgets 85 % below 12 V.
34. ~~**F1's rating on the silk:** the back silk reads only "F1" [M: 2026-11-28 12:06 board].
    Add "5A 0251005" so a replacement link is not chosen from memory. (Revision 9 asked for
    "3.15 A T", for the link then named.)~~ **RESOLVED on the 2026-12-01 16:25 board:** the
    back silk reads "F1 - 0251005.MXL" [M]. It runs 0.11 mm past the board edge (section 4.9).
35. **U4's courtyard and fab outline:** they still draw the module lying flat, past the board
    edge (section 4.3), and cause the U4/H2 DRC error. Redraw them for the upright module.
36. ~~**BUS pad 3's silk:** it reads "+", as pad 1 does with "MODEM" [M]. Name pad 3 as the bus
    input so the two "+" labels cannot be swapped.~~ **RESOLVED on the 2026-11-28 12:06
    board:** "+BUS" labels pad 1, the bus input, and "+12V" and "MODEM" label pad 3 [M]
    (section 3).
37. **Gerbers:** the archive in the board folder was written 2026-11-28 09:31, before the
    10:32 and 12:06 saves [M: file times] (on 2026-11-12 it was 13:30, before the 14:25 save).
    Regenerate it, and the BOM (item 5), after the last board save and before ordering.
    **2026-12-01 16:25 board:** the archive matches that save, layer for layer, and the drill
    file in text [M] (section 4.9). Deleting the placeholders (item 4) changes the drill file
    and the BOM, so regenerate all three after that edit.
    **2026-12-01 19:27:** the Gerbers and drill file were exported again after item 4's
    deletion and match that save [M] (section 4.9). The BOM was not regenerated (item 5).
38. **The 12 V readback** (Rev 4.1-MODEM, section 4.8):
    - On the bench: in T1, read XIAO pad 11 against GND (2.73 to 3.24 V, about 0.248 x U4's
      output) and see "Modem 12V Present" ON. In T4, see it go OFF with EN low, which tests the
      [I] that U4's output falls to 0 V when disabled.
    - ~~Name R10's part; the board gives none. A 1 % RNMF14, like R8 and R9, narrows the pin's
      range to 2.82 to 3.14 V [D].~~ **Done on the 2026-12-01 16:25 board:** R10 is
      RNMF14FTC33K0 [M], so the pin sees 2.816 to 3.143 V [D] (section 4.9). Bench test T1
      now reads it against 2.81 to 3.15 V.
    - Give the four R9/R10 DRC errors commented exclusions (item 24).
39. **Reverse-polarity protection on VIN** (proposal, 2026-11-28; not adopted):
    - U3 has no reverse-voltage protection (section 4.2), and C4 is a polarised aluminium
      electrolytic (section 4.1). U4 is protected to 20 V reverse (section 4.3).
    - A P-channel MOSFET between F1 pad 2 and every VIN load (U4, U3, C4 and C5) would protect
      them all and keep C4 directly across U4.
    - Targets: 30 V or more; a gate rated ±20 V, since VGS reaches −16.2 V at the PSU's OVP
      maximum (section 1.5); 5 mΩ or less at −10 V. That dissipates about 5.5 mW at a 1.05 A
      average bus current and 23 mW at the 2.15 A peak [D: I² x 5 mΩ; section 1.7].
    - A reversed lead is a fault of an attended moment, installation, so this ranks below item
      38. Placement was not checked.
40. **A series resistor in DQ** (proposal, 2026-11-28; not adopted):
    - On Rev 4.1-MODEM PSU_SENSE (TB2 pad 4) sits beside DQ (pad 3), the only TB2 pole with
      nothing in series [M]. A sense lead landed one pole over puts 13.6 V on GPIO2.
    - 470 Ω between TB2 pad 3 and GPIO2 limits that to 22 mA [D: (13.6 − 3.3) ÷ 470].
      Espressif gives no injection-current limit; the chip's latch-up test is at 200 mA
      [S: ESP32-C3 datasheet v2.1, Table 5-10].
    - With the head's 4.7 kΩ pull-up, the bus's low level rises to 0.750 V, or 0.775 V with VDD
      4 % high and the head 5 % low [D: VOL + (VDD − VOL) x Rs ÷ (Rs + Rhead), with VOL at most
      0.495 V, D on S: v2.1, Table 5-4]. The DS18B20's VIL is 0.8 V at most [S: EVVO DS18B20Axx
      datasheet, p. 20; not confirmed to cover the probe in service].
    - 560 Ω gives 0.822 V in that corner and 1 kΩ 0.987 V nominal; both fail. So 470 Ω is the
      largest E12 value that passes [D].
    - **Premise gone 2026-11-30:** DQ is now TB2 pad 4, with only +3V3 beside it, and
      PSU_SENSE is pad 1 (section 4.9). A one-pole slip no longer reaches DQ. A sense lead
      landed on pad 4 by the old order still would, which is why the bench procedure now
      meters TB2 against its silk first.
41. **Sections still describing the 2026-11-12 board.** The 2026-11-28 evaluation of the Rev
    4.1-MODEM board found these [M: its 09:28 and 10:32 saves, unless tagged]. Bring them into
    line before ordering:
    - ~~**F1, the BUS terminal, track widths and the BOM.**~~ **Done in revision 11** for the
      12:06 save: sections 1.7, 3, 4.1, 4.2, 6 and 7 and items 5, 9, 21, 26, 34, 36 and 37.
    - **Still open from revision 11:**
      - F1's clearance to the enclosure floor, standing on the back: measure the fitted link
        (section 6).
      - Inrush through the very-fast F1 when the bus is plugged in: not measured (section 4.1).
      - R9's 0.25 mm feed has only U4's 5.1 A limit behind it (section 7). Proposal, not
        adopted: put R9's +12V end beside U4 pad 5, so the long run sits behind R9's
        100 kΩ and a short on it draws 0.12 mA [D: 12 V ÷ 100 kΩ]. Widening the feed is the
        other way out. **The 2026-12-01 16:25 board widens it:** 0.60 and 0.64 mm on the
        front, 1.65 A at a 10 °C rise [D]. Narrowed, not closed: 5.1 A is still past the
        charts (section 4.9).
      - The pack's prospective short-circuit current at the board, against F1's 300 A
        interrupting rating at 125 VDC: not measured or calculated (section 4.1).
      - 1984620's dimensioned drawing, for the pin against the 1.2 mm hole (section 3).
        **Superseded 2026-12-01:** the BUS terminal is now Amphenol Anytek YO0301500000G,
        whose drawing recommends a 1.30 mm hole against the footprint's 1.2 mm [S; M]. The
        owner's call (section 4.9).
    - **DRC:** section 7's DRC rows describe the 2026-11-12 board; section 4.8 has the 12:06
      save's, and section 4.9 the 2026-12-01 16:25 save's.
    - **The "12V_PSU" teardrop zone** (section 4.8).
    - The saves between 2026-11-12 and 2026-11-28 are not described here.
42. **Open GND lead (revision 14, section 1.3):**
    - Run bench test T1b on a dummy load before the XB7 is first connected.
    - Confirm that the 22 AWG return fits the GND test pad's 1.0 mm hole, and tie it down there.
    - The DS18B20's three wires are 28 AWG (owner, 2027-01-01), inside TB2's 18 to 30 AWG. Pull-test
      each one in TB2 pins 2 to 4.
    - Next board revision: give the modem's return its own pole beside +12V_MODEM.

## Sources

- [ESP32-C3 Series Datasheet v2.4 (Espressif)](https://www.espressif.com/sites/default/files/documentation/esp32-c3_datasheet_en.pdf): Table 2-1; §5.5, Tables 5-5 and 5-6, p. 56.
- [Seeed XIAO ESP32C3 wiki](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/): pin map.
- [Pololu #4984 S13V25F12](https://www.pololu.com/product/4984): output, EN pull-up and threshold, input range, reverse-voltage protection, quiescent current, size, efficiency range; read again 2026-11-10 for the 5.1 A output current limit, which row carries EN, the [maximum continuous output current graph](https://a.pololu-files.com/picture/0J12094.600.png?9e7667921971a0e351911e9fdbb6cf1f) and the top-view picture; read again 2026-11-12 for the [efficiency graph](https://a.pololu-files.com/picture/0J12092.1200.png?8b36cb01df38f97b26a3a5d633f62493) (curves at 5, 12 and 20 V in; none between 5 and 12 V), the included straight header, and the current graph's room-temperature, still-air condition.
- [Pololu #5592 D24V7F3](https://www.pololu.com/product/5592), read 2026-11-10: input range, 600 mA, protections.
- [Mean Well HDR-60 series datasheet](https://www.meanwell.com/Upload/PDF/HDR-60/HDR-60-SPEC.PDF), file dated 2026-10-09: the HDR-60-12 column; p. 2 read again 2026-11-10 for the overload and over-voltage wording.
- [ESP-IDF GPIO reference, ESP32-C3](https://docs.espressif.com/projects/esp-idf/en/v5.5.5/esp32c3/api-reference/peripherals/gpio.html), v5.5.5, read 2026-11-10: `gpio_hold_en`, `gpio_hold_dis`, `gpio_deep_sleep_hold_en`.
- [Pololu #5382 ideal diode](https://www.pololu.com/product/5382), read 2026-11-10: 4 to 60 V, 10 A, < 10 mΩ, LM74700-Q1.
- [ESPHome core configuration](https://esphome.io/components/esphome.html), read 2026-11-10: `on_boot` and its priority list.
- [Schurter SPT 5x20 datasheet](https://www.schurter.com/en/datasheet/typ_SPT_5x20.pdf), dated 2026-07-21, pp. 1 to 4: rows 0001.2509 (3.15 A) and 0001.2508 (2.5 A).
- Würth Elektronik drawing 696 108 003 002, rev D (2017-03-14): F1's holder. Held in the board folder, not in this repository.
- [Phoenix Contact 5442769, BC-381X9-3 GN, catalogue sheet](https://res.cloudinary.com/sonepar-fr/raw/upload/s--uF4eHqZQ--/v1/documents/126/phoenix-contact-5442769-fr.pdf), dated 2023-10-31, pp. 1 to 5, in French, from a distributor's mirror: Phoenix's own site refused the request.
- [OSH Park 2-layer service](https://docs.oshpark.com/services/two-layer/), read 2026-11-10: fabrication limits.
- [Adafruit INA260 breakout, downloads](https://learn.adafruit.com/adafruit-ina260-current-voltage-power-sensor-breakout/downloads), read 2026-11-10: fabrication print.
- NEC 240.4(D)(2), from secondary sources only, read 2026-11-10: [Mike Holt forum](https://forums.mikeholt.com/threads/10-amp-breaker-on-16-wire-is-it-legal.2567028) and [IAEI Magazine](https://iaeimagazine.org/electrical-fundamentals/the-evolution-of-the-10-ampere-branch-circuit/). The code text was not read.
- Peer review of revision 2 (2026-11-08, local time; not published): findings C1, C2, S1 to S6 and the minor items carried into revision 3.
- ESP32-C3 datasheet v1.2, in the repository: [`esp32-c3_datasheet.pdf`](../docs/datasheets/esp32-c3_datasheet.pdf), Table 14 (input-high level).
- XB7: [`docs/specifications.md`](../docs/specifications.md), [`docs/wiring.md`](../docs/wiring.md), [`docs/voltage-drop-analysis.md`](../docs/voltage-drop-analysis.md); reports [05-06](../reports/UPS_Report_2026-05-06.md), [08-31](../reports/UPS_Report_2026-08-31_Boost_Integration.md) and [09-15](../reports/UPS_Report_2026-09-15_Full_Discharge_Survival_Test.md); [survival-sleep design v12](../UPS-Monitor-Rev3/UPS_SurvivalSleep_Design_Summary_v12.md).
- PSU and battery history: [`docs/component-selection.md`](../docs/component-selection.md), [`docs/bom.md`](../docs/bom.md), [README](../README.md), [Top-Off design](../Top-Off-Charger/top-off-charger-design.md) §4.1, §9 to §11.
- [Stackpole RNF/RNMF datasheet](https://www.seielect.com/catalog/SEI-RNF_RNMF.pdf), rev 3/30/2023: pp. 1, 2, 7.
- [element14: K104K10X7RF53L2](https://nz.element14.com/vishay/k104k10x7rf53l2/cap-0-1-f-50v-10-x7r/dp/2860096): body height.
- Schematic notes in `UPS-Monitor-Rev 4.kicad_sch`. Its 2026-11-12 14:25 save is in [`pcb-rev4.0/`](pcb-rev4.0/); later saves are not in this repository.
- Rev 4 firmware: [`ups-monitor-rev4.yaml`](ups-monitor-rev4.yaml), V4.0 (section 8.1) and V4.4 (section 4.8). V4.1 to V4.3 are reviewed in [`ups-monitor-rev4-v4.1-review.md`](ups-monitor-rev4-v4.1-review.md), [`-v4.2-review.md`](ups-monitor-rev4-v4.2-review.md) and [`-v4.3-review.md`](ups-monitor-rev4-v4.3-review.md).
- ESPHome 2026.10.2 source: `esphome/core/component.h` (setup priorities) and `esphome/components/globals/globals_component.h`.
- Diotec 2N3904 datasheet, version 2026-03-10, p. 3: TO-92 outline. Held in the board folder, not in this repository.
- Digi-Key listings, read 2026-11-10: [Phoenix Contact 5442769](https://www.digikey.at/en/products/detail/phoenix-contact/5442769/4390288) (3 positions, 3.81 mm) and [5442756](https://www.digikey.com.au/en/products/detail/phoenix-contact/5442756/4390287) (2 positions, 3.81 mm). The 3-pole part's Phoenix sheet is listed above and the 2-pole part's below. The 2-pole part is no longer on the board from 2026-11-11.
- TE Connectivity 282834-2 (PSU_SENSE from 2026-11-11) and 282834-3 (TB2): no TE datasheet was read for this document. Only a 3D model of 282834-2 is in the board folder (item 30). From 2026-11-12 TB2 is on KiCad's 282834-4 footprint, with Value VN04A1500000G: no datasheet was read for that part either, and its 3D models are linked by library paths [M] (item 30).
- Supplied by the owner 2026-11-10, held in the board folder, not in this repository: Phoenix Contact, "PCB terminal block - BC-381X9- 2 GN - 5442756", catalogue print dated 11/10/2014, 2 pages; CnC Tech, "UL 1569 Hook-Up Wire", P/N 1569-XX-1-0500-0XX-1-TS, 2 pages; Littelfuse, "MINI Series Blade Fuses, Rated 32V" datasheet, revised 2024-09-27, 3 pages.
- Deployed firmware header: [`ups-monitor.yaml`](../UPS-Monitor-Rev3/ups-monitor.yaml).
- "The deployed board" in this document: [`UPS-Monitor-THT.kicad_pcb`](../UPS-Monitor-THT-Rev1/pcb/UPS-Monitor-THT.kicad_pcb), THT Rev 1. The board in service since 2026-11-04 is Rev 3, [`UPS-Monitor-Rev3/pcb/`](../UPS-Monitor-Rev3/pcb/); see "Deployed board" at the top.
- Rev 1's ALERT routing (section 4.7): a Pending item in [CHANGELOG.md](../CHANGELOG.md), closed there on 2026-12-02 because Rev 3 routes ALERT to D1 = GPIO3, the pin firmware V1.20 reads.
- ESP32-C3 Series Datasheet v2.1 (Espressif), held locally, not in this repository: Table 3-3, note 2 (GPIO2 strapping); Table 5-4 (VIH, VOL, maximum input level); Table 5-10 (latch-up). Read 2026-11-28 for section 4.8 and items 39 and 40.
- EVVO DS18B20Axx datasheet, p. 20 (VIL). Held by the owner, not in this repository; not confirmed to cover the probe in service (item 40).
- Littelfuse 251 series datasheet, revised 2024-09-26: the 0251005.MXL link's continuous derating (item 41).
- Phoenix Contact COMBICON compact catalogue, p. 2: PT 1,5/3-3,5-H, order number 1984620, ratings and wire range. Supplied by the owner 2026-11-28, not in this repository (item 41).
- Amphenol Anytek drawing 8YO0001, rev H: the YO series, whose part-number table covers YO03…, the 3-pole member; ratings, wire range, torque, strip length, pin section and recommended PCB hole. From the distributor listing for LCSC C2683167, read 2026-12-01; not in this repository (section 4.9).

## Revision history

| Rev | Date | Change |
|---|---|---|
| 1 | 2026-11-08 | First issue |
| 2 | 2026-11-09 | System scope (owner): a UPS dedicated to the XB7, with no host or boost and no BP-65, the HDR-60-12 at 13.6 V, and a new Cyclenbatt pack. Section 1 rewritten, with the topology, the modem, the PSU, the battery, the load budget and a runtime bracket. Sections 4.4 and 4.5 reworked at 13.6 V. Section 4.3 gains U4's ratings. Two failure modes, four firmware requirements and open items 10 to 14 added |
| 3 | 2026-11-09 | Peer review of revision 2. Section 1.2's third promise narrowed to a loss of function, with what hardware cannot close. Section 8 gains the shed latch, the hold release on every mains poll, the GPIO5 readback, the valid-reading rule, boot ownership of GPIO5 above priority 800, survival-sleep entry tied to the shed, plausibility alerts both ways, and a commissioning test. Six failure modes and open items 15 to 24 added. Recharge at 160 % (section 1.5), F1 at 2.5 A (section 4.1), U4 at low input (section 4.3), the x 0.88 floor (section 1.4), and a 128 Wh runtime anchor (section 1.8). Corrected: EN is an active-high enable, not active-low (section 4.3); 50 mV, not 23.3 mV (section 8); the BMS figures are [I] for this pack (section 1.6). Then the owner's fuse ratings and the OEM adapter on hand, with the PSU fuse's margin (sections 1.5, 4.1, 5 and 9) |
| 4 | 2026-11-09 | Owner's wiring answers. The battery lead lands on INA260 VIN− (as in section 1.3 and the firmware header). The 3 A fuse sits between the MODEM terminal and the barrel jack, downstream of U4. The PSU_SENSE lead is unfused. Added a recommended fuse at the PSU_SENSE tap and a tap on the bus side of the 7.5 A fuse (section 3), the BUS lead's fuse and sizing (section 4.1), one failure mode, and open item 25 |
| 5 | 2026-11-10 | Brought into line with the board saved 2026-11-10 15:22 and with firmware V4.0. Board: one 3-pole terminal replaces the BUS and MODEM blocks, and the modem's return lands on the enclosure GND bus (sections 1.3, 2 and 3); the net is named BUS; PSU_SENSE pad 1 has no net; R8 is a 1-Wire pull-up on the board (section 4.6); R1 to R8 lie flat on 5.08 mm footprints and the fields name the 1 % parts (sections 4.5 and 6); the outline is 38.00 x 53.25 mm [M]; track widths, track resistance and F1's 3.15 A field (sections 1.7 and 4.1); the BUS lead is 16 AWG and unfused (owner). Section 6 rewritten, with the clearances under U4 and under each module. Section 7 re-run on the 15:22 board. Firmware: new section 8.1 records what V4.0 implements, its placeholders, four departures from section 8 and its stale comments. Four failure modes added. Open items 3 resolved, 1, 4, 5, 7, 9, 10, 15, 16, 18, 21 and 24 updated, 26 to 29 added. Corrected: revisions 1 to 4 said the board had no 1-Wire pull-up, true of the saves they described |
| 6 | 2026-11-10 | Brought into line with the board saved 2026-11-10 16:06 and the owner's decisions of that day. The 3-pole terminal's footprint is 3.81 mm and matches the part (section 3; item 26 closed). F1 is 3.15 A, with the link's and holder's datasheets read and no safety issue found (section 4.1; item 21 closed). R8 is not fitted (section 4.6; item 27 closed). PSU_SENSE pad 1 stays unconnected by decision (section 3). Datasheets read: the PSU's overload wording (item 20 closed), U3, U4's current curve, the INA260 print, OSH Park's limits, and the ESP-IDF and ESPHome pages (sections 1.5, 4.2, 4.3, 6, 7 and 8). Section 7 re-run on the 16:06 board, with every track width and thermal relief checked against its load and its protection. PSU_SENSE fuse tightened to 0.5 A (item 25). Items 8, 9, 11 and 23 narrowed; item 30 added. Corrected: revision 5 said the board's GND lead carries the same current as its BUS lead; it carries the difference between input and output (section 1.3) |
| 7 | 2026-11-10 | The owner's answer on U4 and three datasheets the owner supplied. EN is next to VIN on U4's row, as on the footprint (sections 4.3 and 7; item 8 closed). The 2-pole terminal's catalogue print confirms its pitch and ratings but has no dimensioned drawing (section 3; item 30 narrowed). The BUS lead is UL 1569 hook-up wire, 105 °C and 300 V (section 4.1). The enclosure fuses are Littelfuse MINI 32 V: F1 melts first in a hard short on typical I²t, the two fuses' gates overlap around 13 A, and the 3 A modem link's figures are added (section 4.1). New finding: the PSU's 7.20 A overload ceiling is over the 6.4 A that sheet allows a 7.5 A link at 20 °C (section 1.5; item 21) |
| 8 | 2026-11-11 | Brought into line with the board saved 2026-11-11 16:18, a re-layout, and the owner's facts of that day. Board: outline 37.78 x 51.46 mm (section 6); PSU_SENSE is a TE 282834-2 with the signal on pad 1, and its copper is 0.50 mm (section 3); TB2 is reversed, pad 1 DQ to pad 3 +3V3, with each label at its own pad (section 3; item 1); only the VIN test point remains, and U4's output is measured at its VOUT header joint (sections 1 and 3; item 13); R8 is marked DNP (section 4.6). Sections 4.1 and 4.2 re-measured: track widths, lengths, resistance and the rise behind F1. Owner's facts: U4's header gap is 2.5 mm, its M2 holes are unplated, every tail is trimmed, the bottom standoffs are 15 mm, and the top modules sit 11 mm up on 8.5 mm female and 2.5 mm male headers. From those: U4 clears the floor by 2.8 mm (section 4.3; item 23's clearance closed). The hazard at U4's hole row is now C6 and F1, not Q2 (sections 5 and 6). C6 needs no move (section 4.1). Section 6 rewritten for the new holes, the parts under each module, and an assembly order. Section 7 re-run: 91 violations, 39 errors, 0 unconnected, 51 parity; thermal reliefs and GND islands not re-measured (item 24). Items 1, 3, 4, 5, 13, 24, 25 and 29 updated; item 30's part replaced, with TE's sheet not read. Revision 7's "about 10 mm" for the XIAO's height is replaced by the owner's 11 mm (section 4.7) |
| 9 | 2026-11-12 | Brought into line with the board saved 2026-11-12 14:25 and with Pololu's efficiency graph. Board: U4 stands upright on the top side on a right-angle 1x5 header, with its joints on the back, and F1's holder is on the bottom side with no cover (sections 4.3 and 6); outline 36.88 x 51.46 mm and holes H1 to H3 (section 6); PSU_SENSE is pole 4 of a 4-pole TB2, beside GND, and the 2-pole block is gone (section 3; item 25); C8, 10 nF, is new under the XIAO (section 4.4); the VIN test point is gone, so U4's output is measured at its pad 5 joint (item 13). Sections 4.1 and 4.2 re-measured. Section 4.3: the graph gives about 96 % [S] at the modem's 1.0 to 1.5 A with 12 V in, so 0.51 to 0.60 W [D], but it has no curve between 5 and 12 V in, so the budget keeps its 85 % floor below 12 V until a bench test (item 33). The upright mount ends the floor clearance and the hazards at U4's hole row; fitted facing the wrong way, U4 shorts VIN to GND (section 5; item 32). Section 7 re-run: 54 violations, 13 errors, 0 unconnected, 56 parity. An interim review of this board quoted 56 violations from a run without the project's library tables; that figure was the run's, not the board's (section 7). Items 1, 3, 4, 5, 13, 23, 24, 25, 29 and 30 updated; items 31 to 37 opened |
| 10 | 2026-11-28 | The Rev 4.1-MODEM board, saved 2026-11-28 12:06, in a new section 4.8, and firmware V4.4. DQ moves from GPIO10 to GPIO2, and TB2's pads 2 and 3 swap (pad 2 GND, pad 3 DQ). GPIO2 is a strapping pin; the probe head's 4.7 kΩ pull-up (owner) holds it, and R8 stays DNP. GPIO10 now reads U4's output through R9 100 kΩ and R10 33 kΩ, net MODEM_12V_SENSE: 2.73 to 3.24 V at the pin [D], digital only. R9 and R10 sit under U4's lower edge; the owner's 2.5 mm header clears them, and their 4 DRC errors are accepted. DRC on the 12:06 save: 111 violations, 20 errors, 0 unconnected; parity not checked. Pointers in sections 2, 3, 4.3, 4.6, 4.7, 7 and 8. Items 29 and 31 updated; 38 to 41 opened, with two proposals not adopted (a reverse-polarity P-FET on VIN, 470 Ω in DQ) and the sections that still describe the 2026-11-12 board |
| 11 | 2026-11-28 | F1, the BUS terminal, track widths and the BOM brought into line with the Rev 4.1-MODEM board saved 2026-11-28 12:06 (sections 1.3, 1.7, 2, 3, 4.1, 4.2, 6 and 7; items 5, 9, 21, 26, 34, 36, 37 and 41). F1 is a Littelfuse 0251005.MXL, 5 A very-fast, upright on the back with no holder: 3.75 A continuous after the sheet's 25 % derating, melting I²t 4.14 A²s [S]; section 1.7's 1.74 A is 46 % of that allowance [D]. The BUS terminal is Phoenix 1984620 at 3.5 mm, 17.5 A IEC and 10 A UL [S], with pad 1 BUS and pad 3 +12V_MODEM since 2026-11-20 (owner). Widths [M]: BUS 2.2 mm, VIN 1.5 mm and +12V_MODEM 1.1 mm, each on both layers; +3V3 trunk 1.0 mm. Resistance from a 2-D solve [D]. A parts list from the board's own fields (section 6); the 09:31 BOM.csv and Gerbers predate the 12:06 save. New open points: F1's floor clearance, inrush through a very-fast link, the pack's prospective short-circuit current against F1's 300 A interrupting rating, and R9's 0.25 mm feed behind only U4's 5.1 A limit. Corrections: TB2's holes are 1.30 mm, not 1.20; C4 is 63 V, not 50 V |
| 12 | 2026-12-01 | Pre-order evaluation of the Rev 4.1-MODEM board saved 2026-12-01 16:25, in a new section 4.9. Verdict: do not order until the three REF\*\* placeholders are deleted and the Gerbers, drill file and BOM regenerated. Owner's calls: the BUS terminal's 1.2 mm holes against YO0301500000G's recommended 1.30 mm [S], R8 in the BOM, TB2's Value, silk at the edges and "PSU_S" at 0.70 mm, the BUS 3D model. DRC: 116 violations, 20 errors, 0 unconnected, the same set as the 10:53 save's; parity not checked. Gerbers match the save; zone fills current; all seven pins match firmware V4.4. TB2 reordered 2026-11-30 (pad 1 PSU_SENSE, pad 4 DQ), with the new slip hazards in section 3; R10 named (RNMF14FTC33K0, 2.816 to 3.143 V at GPIO10 [D]); R9's feed 0.60 mm on the front. Status header, sections 3, 4.8 and 7, items 1, 4, 5, 24, 25, 34 (closed), 37, 38, 40 and 41, and Sources updated. The bench procedure's TB2 pads and T1 band, and the firmware's comments, were corrected to match; the firmware's code is unchanged. Follow-up the same evening: the 19:27 save deletes the placeholders and changes nothing else; DRC 104 violations, 11 errors, 0 unconnected; within OSH Park's limits; the new Gerbers and drill file match it; the BOM was not regenerated (section 4.9; item 4 closed). Later that evening: the board, its Gerbers and the owner's 19:32 BOM were committed in `pcb/`, with R8 marked DNP in the BOM (item 5). The 19:53 save, which sets TB2's Value and changes no copper, then replaced the board, with the 19:48 BOM (item 5) |
| 13 | 2026-12-02 | Corrections; no design change. Status header: the 19:53 board and 19:48 BOM in `pcb/` (item 5) replace "the BOM was not regenerated". "The deployed board" was THT Rev 1, not the board in service: Rev 3 had replaced it by 2026-11-04, before revision 1. A note at the top says so, and that the comparisons were not redone against Rev 3; Sources corrected. Section 4.7 and Sources: the CHANGELOG's ALERT Pending item is closed. Master file note and Sources: the board files now in this repository (`pcb-rev4.0/`). |
| 14 | 2026-12-28 | Wiring change, owner's decision; the board does not change. The modem's return moves from the enclosure GND bus to TB2 pin 2, because an open GND lead would otherwise raise the modem's 12 V rail to about 15 to 21 V on battery [I]. Sections 1.3 and 3 and item 10 updated, a row added to section 5, new item 42, and bench test T1b added to the bench procedure. |
| 15 | 2026-12-28 | Wiring change, owner's decision; the board does not change. The DS18B20's ground goes to the GND bus, leaving TB2 pin 2 to the modem's return. An open GND lead may then damage the sensor and the XIAO [I]; the modem stays protected. Section 1.3 and item 42 updated; T1b now runs with the sensor unplugged. |
| 16 | 2026-12-31 | Wiring decisions, owner's; the board does not change. Both TB2 leads, PSU_SENSE and the modem's return, are to be 22 AWG, because TB2 is listed for 18 to 30 AWG. PSU_SENSE taps at the #5382's input, after the 7.5 A fuse, as section 3 already advised. Sections 1.3 and 3 and items 25 and 42 updated. |
| 17 | 2026-12-31 | Wiring change, owner's decision; the board does not change. The DS18B20's ground is to be soldered to the board's GND test pad instead of running to the GND bus (revision 15), so an open GND lead no longer puts the BUS voltage across the sensor [I]. TB2 pin 2 keeps only the modem's return. Sections 1.3 and 4.6 and bench test T1b updated. |
| 18 | 2027-01-01 | Scope change, owner's decision; the board does not change. The separate Modem Monitor board is dropped from this UPS, with its 1 A fuse and its shunt in the modem's lead: it added complexity and another point of failure. A Kasa smart plug meters the wall draw instead. Sections 1.1 and 1.3 updated; the enclosure drawing and renders redone without it. |
| 19 | 2027-01-01 | Wiring change, owner's decision; the board does not change. The modem's return moves from TB2 pin 2 to the board's GND test pad, soldered, with an F2 quick disconnect to the modem cable. The DS18B20's ground moves from that pad to TB2 pin 2, so all three sensor wires land on TB2. Both points are the same GND copper, so an open GND lead behaves as in revision 14 [I]. Sections 1.3, 3, 4.6 and 5, items 10 and 42 and bench test T1b updated; the two wired renders redone, with the sensor shown. |
