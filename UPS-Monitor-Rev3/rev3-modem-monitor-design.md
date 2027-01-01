# UPS-Monitor Rev 3 re-purposed as the XB7 modem monitor

**Superseded (owner, 2026-12-08):** a small purpose-built board meters the XB7's lead instead, and a second
one meters the HA host's. See [Modem / HA PC Monitor](../Modem-HA-PC-Monitor/README.md). The XB7's board was
itself dropped on 2027-01-01 (owner): that UPS gets no meter on the modem's lead. This note is kept
for its reasoning; its pin numbers and fuse value are for Rev 3 only.

**Status (2026-12-06):** design note. Nothing below is built, wired or flashed.
**Decision (owner, 2026-12-06):** in the 12 V UPS that will serve the XB7, the Rev 4 board monitors the
battery, and a Rev 3 board monitors the modem. This replaces the 2026-12-02 plan to retire Rev 3 after
the split.

Figures carry the repository's provenance tags: **[M]** measured, **[S]** specification or prior
document, **[D]** derived by the arithmetic shown, **[I]** inferred and not yet tested.

## 1. Scope

- **What Rev 3 measures:** the voltage, current and power on the XB7's lead, downstream of Rev 4's
  12 V regulator (U4). Rev 4 keeps the battery branch, the shed and the mains readback
  ([Rev 4 design](../UPS-Monitor-Rev4/ups-monitor-rev4-design.md) §1.3).
- **Modules:** a new XIAO ESP32-C3 and a new Adafruit INA260 (owner, 2026-12-06). No firmware
  in service today comes with them.
- **F1:** a 1 A fuse in the existing holder, in place of today's 2 A (owner, 2026-12-06).
- **What it does not do:** control anything. Rev 3 has no output that can switch the modem.

## 2. The unattended moment

A long overnight outage with nobody home, after the split. "Working" at that moment means:
- Rev 3 reports the XB7's voltage, current and power while the modem is up.
- No failure of Rev 3 can turn the modem off, other than an open in the metered lead itself.
- Nothing Rev 3 publishes can shut down the HA host (section 5).

## 3. Wiring

```
Wago 12 V bus ─► Rev 4 BUS pad 1 ─► (Rev 4: F1 ─► U4) ─► Rev 4 BUS pad 3 "+12V MODEM"
                                                            │
                                                            └─► 3 A modem fuse ─► Rev 3 INA260 VIN+ ═ shunt ═ VIN− ─► XB7 barrel, centre (+)
Wago 12 V bus ─► tap lead, no fuse ─► Rev 3 TB1 pin 1 (+) ─► U4 jumper ─► F1 1 A ─► D24V7F3 3.3 V
GND bus ────────────────────────────► Rev 3 TB1 pin 2 (GND)
XB7 barrel, sleeve (−) ─► GND bus
```

| Lead | From | To | Note |
|---|---|---|---|
| Metered + | the 3 A modem fuse | INA260 VIN+ | On the breakout's own terminals, not PCB copper [S: README, Rev 3] |
| Metered + | INA260 VIN− | XB7 barrel centre | VIN+ toward the source, so the XB7's current reads positive |
| Board supply | the Wago bus | TB1 pin 1 | Pin 1 is +, the reverse of THT Rev 1 [S: README, Rev 3]. Meter it |
| Board return | the GND bus | TB1 pin 2 | The INA260 measures voltage against this ground |

- **The 3 A fuse stays upstream of the INA260.** It is the only protection on the metered lead. It is the
  existing modem-lead fuse between Rev 4's terminal pin 3 and the barrel jack (owner, 2026-11-09;
  Rev 4 §4.1).
- **Tap the Wago bus, never Battery+.** Then, on battery, Rev 4's INA260 counts Rev 3's draw. Tapped on
  Battery+, Rev 4 would miss it (the trap described in Rev 4 §1.3).
- **A bare PCB needs the U4 jumper.** U4's footprint (Pololu 5382 ideal diode) sits in series between
  TB1 and F1. The board in service has a jumper across U4's positive pads (owner, 2026-12-02). Without
  the jumper or the module, nothing reaches F1.

## 4. Why the board is fed from the bus, not the modem rail

- **On the modem rail, a short on Rev 3's supply would take the XB7 down with it.**
  - U4's output current limit is 5.1 A [S: Pololu #4984, via Rev 4 §4.3]. That is enough to open a
    1 A F1.
  - Until F1 opens, though, U4 sits at that limit with its output pulled down. The XB7 loses power and
    then takes 3 to 5 min to restart [S: Rev 4 §1.4].
- **On the bus, a fault downstream of F1 is fed by the pack and the PSU.**
  - The PSU alone delivers 4.73 to 7.20 A into an overload [D: Rev 4 §3]. That is several times F1's
    rating, so F1 should open.
  - U4 regulates from 2.8 to 22 V in [S: Rev 4 §1.4], so the modem rides through the bus dip if the bus
    stays above 2.8 V.
  - Not checked [I]: how deep the dip goes, F1's clearing time at these currents, and whether the
    pack's BMS acts on a hard short before F1 does. The falsifiers are F1's resistance and
    time-current curve, and the BMS's short-circuit delay.
- **The cost:** after Rev 4 sheds the modem, Rev 3 stays powered and draws about 35 mA [S: firmware
  header, via Rev 4 §1.7], with no network to report to. Mains return still brings the modem back,
  whatever either board is doing (Rev 4 §1.2).

## 5. F1 at 1 A, and the tap lead with no fuse

- **F1 1 A covers the board's own supply.** THT Rev 1 ran the same D24V7F3 regulator and XIAO from a
  1 A slow-blow F1 until 2026-10-31 [S: README]. A time-lag link of the same rating has that record behind
  it; a fast-acting one does not.
- **F1 does not protect what is upstream of it.** That is the tap lead, TB1, the U4 jumper and the copper
  between them. A fault there is fed from the bus, and its only protection is the enclosure's 10 A
  battery-lead fuse and 7.5 A PSU fuse (owner, 2026-11-09). A short there takes the whole bus, and so
  the modem, with it.
  - This is the same exposure the owner accepted for Rev 4's unfused BUS lead pair: 16 AWG, about
    6 in long, behind the same two fuses (owner, 2026-11-09; Rev 4 §4.1).
  - So size the tap lead like that BUS lead, not like a 35 mA signal wire, and keep it short.
  - TB1 is a Phoenix 5442756 [S: Rev 3 BOM]. Its sheet has not been read for wire range, so check that it
    takes the chosen gauge.

## 6. Firmware requirements

There is no firmware for this role yet. The new XIAO arrives without V1.20, and it must stay that way.

- **Never flash `ups-monitor.yaml` (V1.20) to it, and never give it the device name `ups-monitor`.**
  - V1.20 sets On Battery from voltage alone: V below 13.15 V for 10 s [M: `ups-monitor.yaml`,
    the `on_battery` binary sensor]. U4 holds the modem lead at 11.52 to 12.48 V [S: Rev 4 §1.4], so
    V1.20 there would report an outage within 10 s and never clear it.
  - With the INA260 leads reversed, the current reads negative. Voltage Critical (V below 12.20 V and
    I below −0.10 A for 10 s) then fires at U4's nominal 12.0 V [M: same file].
  - The `ups_critical_shutdown_v3` automation in home-assistant-config then calls
    `hassio.host_shutdown` with no delay [M: `automations.yaml`].
- **What the new firmware needs:**
  - its own device name, for example `modem-monitor`, and its own API key;
  - INA260 voltage, current and power, positive toward the XB7. The pins are unchanged: I²C on
    GPIO6/GPIO7, ALERT on GPIO3 (unused), 1-Wire on GPIO10 [S: README, Rev 3];
  - a DS18B20 only if a probe is fitted on TB2;
  - no outage, shed, survival-sleep or voltage-threshold logic, and no entity that a shutdown
    automation reads.
- **Gate:** compile-validated before it is flashed, as for every ESPHome change in this project.

## 7. Order of work

1. The Rev 3 board in service, on V1.20, keeps its battery job. Its `ups_monitor_*` entities are today
   the only input to Home Assistant's host-shutdown automations. That job ends only when the HA host's
   own UPS (the Boost Rev 1 board) runs them.
2. Write and validate the modem-monitor firmware. Flash it to the new XIAO on the bench.
3. Fit the 1 A F1 and the new modules. On a bare PCB, fit the U4 jumper.
4. Wire it as in section 3, with the XB7 unplugged. Meter TB1 before the board goes on.
5. Commission it (section 8).

## 8. Commissioning checks

- **Before the XB7 is plugged in:**
  - Rev 3 reads the modem lead at U4's output, 11.52 to 12.48 V [S: Rev 4 §1.4].
  - Its current reads about 0 A.
- **With the XB7 running:**
  - The current reads +1.02 to +1.20 A typical [D: 12.2 to 14.4 W ÷ 12.0 V, Rev 4 §1.4], and up to
    +1.49 A at the peak [D: Rev 4 §1.7].
  - A negative reading means the INA260 leads are reversed.
- **On battery:** Rev 4's discharge current includes Rev 3's draw of about 35 mA [S].
  - Rev 4's runtime budget (§1.7) does not include it yet: about 0.45 W more at the bus [D: 35 mA x
    12.8 V].

## 9. What this does not measure

- **The XB7's start surge.** ESPHome samples far slower than an inrush lasts, so this cannot settle
  the start-surge question in the Rev 4 design. A scope can.
- **Rev 3's own draw.** It is taken upstream of the shunt, so Rev 3 reads the XB7 alone.
- **U4's loss.** Rev 4's battery power on battery, less this reading, includes both boards' own draw,
  which neither board meters. So any loss figure for U4 is approximate.

## 10. Open items

1. The modem-monitor firmware is not written.
2. Whether a DS18B20 probe goes on TB2.
3. Where Rev 3 mounts, and so how long the tap lead and the metered lead are.
4. TB1's wire range against the tap lead's gauge (section 5).
5. F1's link type and part number. Time-lag is recommended (section 5).
6. Rev 4's runtime budget, to include Rev 3's draw (section 8).
