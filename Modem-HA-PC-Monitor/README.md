# Modem / HA PC Monitor

A small board that meters the lead feeding **one device**. One is planned, for the HA host.

> [!NOTE]
> **The modem unit is not being built** (owner, 2027-01-01). It would add complexity and another point of failure to the modem's UPS, and a Kasa smart plug already meters that UPS's wall draw. Its firmware file and the modem notes below are kept for reference only. Do not wire one into the modem's UPS: the [Rev 4 design](../UPS-Monitor-Rev4/ups-monitor-rev4-design.md) no longer allows for it.

| Unit | Meters | Firmware | Plan |
| :--- | :--- | :--- | :--- |
| HA PC Monitor | the ASRock N100DC-ITX's 18 V lead | [`ha-pc-monitor.yaml`](ha-pc-monitor.yaml) | planned (owner, 2026-12-08) |
| Modem Monitor | the Xfinity XB7's 12 V lead | [`modem-monitor.yaml`](modem-monitor.yaml) | dropped (owner, 2027-01-01) |

**Status (2026-12-28):** the firmware is V0.2. It compiles on ESPHome 2026.12.2, and its logic passed a simulated test on a PC. It has not been flashed or run on a board.

The board only reports. It has no output that can switch the device, and no shutdown automation may use its readings: the UPS monitor board in each system does that job.

Figures carry the repository's provenance tags: **[M]** measured, **[S]** specification or prior document, **[D]** derived, **[I]** inferred and not yet tested.

## Board

- KiCad 10, 2-layer, 22 × 38 mm [M, board file]. There is no schematic.
- **U1** XIAO ESP32-C3, **U2** socket for an Adafruit INA260 breakout, **U3** Pololu D24V7F3 3.3 V regulator, **F1** 2 A axial fuse (0251002.MXL).
- I²C is on GPIO6 (SDA) and GPIO7 (SCL). ALERT reaches GPIO3, but the firmware reads the alert over I²C instead. GPIO2 has only a pull-up (R2) and no connector.

Files, in [`pcb/`](pcb/): the board, its project file, the BOM and the Gerber zip.

- DRC gives 30 violations and 0 unconnected items: 2 errors and 28 warnings [M, KiCad 10.0.8]. Both errors are courtyard overlaps (U2 with mounting hole H1, and R1 with R2).
- **The Gerber zip differs from the board file by one GND via**, which sits 0.23 mm away [M, both plotted and compared]. DRC gives the same result with the via in either place.

## Wiring

> [!WARNING]
> **TB1 pin 1 is GND and pin 2 is +.** UPS-Monitor Rev 3 is the other way round. This board has no reverse-polarity protection, so check the lead with a meter before plugging it in.
>
> **HA PC unit: do not run a straight pin-to-pin lead from the [boost board](../UPS-Monitor-Boost-Rev1/).** Its TB2 is the same 2-pole block, but pin 1 is the 18 V output and pin 2 is BP+, the 12 V battery feed [M, board file]. Run TB2 pin 1 to this board's TB1 **pin 2**. TB2 has no ground, so take TB1 pin 1 from the PC's 18 V return wire, which lands on the boost board's TB1 pin 2, not on the common GND bus ([why](../UPS-Monitor-Boost-Rev1/boost-subsystem-design.md), §8 path 5 and §12.1).

| Connection | Modem Monitor | HA PC Monitor |
| :--- | :--- | :--- |
| TB1 pin 1 (GND) | the modem's return wire, which lands on Rev 4's TB2 pin 2 (GND). Not the GND bus (changed 2026-12-28) | the PC's 18 V return wire, which lands on the boost board's TB1 pin 2 (GND). Not the GND bus (changed 2026-12-28) |
| TB1 pin 2 (+) | the modem's 12 V rail (Rev 4 terminal pin 3), through its own inline fuse, tapped ahead of the 3 A modem fuse (owner, 2026-12-28) | the 18 V output: pin 1 of the boost board's TB2 |
| INA260 VIN+ | the supply side of the 12 V modem lead | the supply side of the 18 V lead |
| INA260 VIN− | the XB7 | the N100DC-ITX |

- **Ground (2026-12-28):** the device's return must land on the board that makes its supply, on a different pole from that board's wire to the GND bus. If the return is on the GND bus and the supply board's own ground wire opens, the supply rises above its set voltage: about 20 to 27 V on the 18 V lead [I, boost design §8 path 5; falsified by its test V6].
  - **Modem unit:** Rev 4 has the same fault, about 15 to 21 V on the 12 V lead on battery [I, [Rev 4 design](../UPS-Monitor-Rev4/ups-monitor-rev4-design.md) §1.3; falsified by its bench test T1b]. The modem's return therefore lands on Rev 4's TB2 pin 2 (owner, 2026-12-28).
- The device's current runs through the screw terminals on the INA260 breakout, not through this board.
- Voltage is measured at VIN+, through the breakout's VB jumper. Leave that jumper intact.
- Keep the device lead's own fuse, upstream of the INA260. F1 protects only this board's supply.
- **Modem unit, TB1 +:** use the modem's 12 V rail, not the UPS's 12 V bus. The board then turns off when Rev 4 sheds the modem. On the bus it would stay on with no network to report to, and take about 35 mA [S, Rev 3 design note §4] from a pack that is already low.
- **Modem unit, inline fuse:** put it at the tap, so it also protects the lead to TB1. Proposed size: 1 A time-lag, to be confirmed. The modem regulator limits at 5.1 A [S, Pololu #4984, via Rev 4 design §4.3], well above that. A short on this board still pulls the rail down until the fuse opens, so the modem restarts, which takes 3 to 5 minutes [S, Rev 4 design §1.4]. The fuse keeps that from being a lasting outage. The [Rev 3 design note](../UPS-Monitor-Rev3/rev3-modem-monitor-design.md), section 4, gives the case for the bus, which this decision replaces.
- **Modem unit, supply:** a shed shows as the board going offline, then a power-on Reset Reason. It is not normally counted as a supply dip.
- **HA PC unit, supply:** this board loses power whenever the boost turns off, so a boost shutoff is not counted as a supply dip. It shows as the board going offline, then a power-on Reset Reason.
- **HA PC unit, startup:** C4 (47 µF) adds to the 110 µF already on the boost's 18 V output. That is about 1.5 A more battery current during a 1 ms soft-start [D, 3.2 A per 100 µF × 0.47, boost design §5.3]. Run that document's §10 tests V1 and V2 with this board connected.
- **Never connect USB while TB1 is powered.** Both would drive the 3.3 V rail.

## Firmware

Everything is in [`lead-monitor-common.yaml`](lead-monitor-common.yaml). The two device files set the name, the limits and the API key.

| Setting | Modem Monitor | HA PC Monitor |
| :--- | :--- | :--- |
| Supply Low below | 10.8 V [I] | 17.1 V [S, ASRock manual, 19 V −10 %] |
| Supply High above | 13.2 V [I] | 20.9 V [S, ASRock manual, 19 V +10 %] |
| Load Running above | 0.50 A, starting point | 0.20 A, placeholder |

The XB7's limits are 12 V ±10 %, the UPS's own design window. No input range from its maker was found.

What it reports to Home Assistant:

- **Voltage, Current, Power:** 10-second averages of 1-second readings.
- **Energy:** kWh. It keeps counting while Home Assistant is down.
- **Supply Dips, Last Supply Dip, Supply Low:** the INA260 checks every conversion against the limit and holds the result, so a dip that falls between two 1-second readings still counts. Switching the lead off counts as one dip.
- **Lowest Voltage, Highest Current:** from the 1-second readings only, so a short inrush peak will not show. Lowest Voltage ignores readings below 5 V: the lead is off, not sagging. The Reset Extremes button clears both.
- **Load Running, Supply High, INA260 Data Fresh**, and the usual diagnostics.

How it behaves in an outage:

- It never reboots because Home Assistant is unreachable. With no Wi-Fi it reboots once an hour, in case the Wi-Fi driver is stuck.
- Energy, dips and extremes survive a reboot. A power cut to the board can lose about the last minute.
- Home Assistant records no history while it is down. When it returns, it sees the totals, not when each thing happened. A dip has no time if the board has restarted and Home Assistant has not yet set its clock.
- If the INA260 stops answering, the readings go to unknown after about 15 seconds. The board then reboots every 10 minutes, at most three times, to try to recover it.

## First flash and commissioning

1. Add `wifi_ssid`, `wifi_password`, `fallback_ap_password`, `api_key_modem_monitor` and `api_key_ha_pc_monitor` to ESPHome's `secrets.yaml`. Each API key must be its own new 32-byte base64 key. Make `fallback_ap_password` a new password, not a copy of the older boards' `ap_password`.
2. Put all three YAML files in the ESPHome folder. Build `modem-monitor.yaml` or `ha-pc-monitor.yaml`, never the common file.
3. Flash over USB with TB1 **unplugged**. Later updates go over Wi-Fi.
4. Unplug USB, check TB1's polarity with a meter, then plug it in.
5. With no device connected, Current should read about 0 A. Compare Voltage with a meter at VIN+.
6. Connect the device. Current must read positive; a negative value means VIN+ and VIN− are swapped. Expect about 1.02 to 1.20 A for the XB7 [D, Rev 4 design] and 0.44 A on average for the PC [M, boost design].
7. Switch the device's lead off and on once. Supply Dips must go up by one, and Supply Low must turn on, then off. If it does not, the dip detection is not working.
   - Modem unit: pull the 3 A modem fuse. It is after the TB1 tap, so this board stays powered. The modem goes off, so Wi-Fi from it goes too; read the count when it returns.
   - HA PC unit: shut the PC down first. Then open its lead between the TB1 tap and VIN+, so this board stays powered. Home Assistant is down with the PC, so watch from another computer (step 8) or read the count when it returns.
8. Shut the PC down and note its current, then set `load_on_a` between that value and its idle current.
   - HA PC unit: do this with AC on; no outage is needed. Home Assistant is down with the PC, so run `esphome logs ha-pc-monitor.yaml` on another computer that has these files and `secrets.yaml`. It prints the readings as they change [S, ESPHome 2026.12.2 source]. Not yet tried on this board.
   - This current does not set the boost firmware's `host_off_discharge_a`. That needs the battery current, read on battery with this board connected, because it includes the boost's losses and this board's own draw.
9. Modem unit: with the modem connected, have Rev 4 turn the modem rail off and on. The rail must come back cleanly with this board's C4 (47 µF) on it, and the modem and this board must both restart. Not yet tested.
