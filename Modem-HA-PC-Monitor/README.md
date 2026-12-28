# Modem / HA PC Monitor

A small board that meters the lead feeding **one device**. Two are planned, one per UPS (owner, 2026-12-08):

| Unit | Meters | Firmware |
| :--- | :--- | :--- |
| Modem Monitor | the Xfinity XB7's 12 V lead | [`modem-monitor.yaml`](modem-monitor.yaml) |
| HA PC Monitor | the ASRock N100DC-ITX's 18 V lead | [`ha-pc-monitor.yaml`](ha-pc-monitor.yaml) |

**Status (2026-12-28):** the firmware is V0.1. It compiles on ESPHome 2026.12.2, and its logic passed a simulated test on a PC. It has not been flashed or run on a board.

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

| Connection | Modem Monitor | HA PC Monitor |
| :--- | :--- | :--- |
| TB1 pin 1 (GND) | the UPS's common GND bus | the UPS's common GND bus |
| TB1 pin 2 (+) | the UPS's 12 V bus (owner, 2026-12-28) | the 18 V output |
| INA260 VIN+ | the supply side of the 12 V modem lead | the supply side of the 18 V lead |
| INA260 VIN− | the XB7 | the N100DC-ITX |

- The device's current runs through the screw terminals on the INA260 breakout, not through this board.
- Voltage is measured at VIN+, through the breakout's VB jumper. Leave that jumper intact.
- Keep the device lead's own fuse, upstream of the INA260. F1 protects only this board's supply.
- **Modem unit, TB1 +:** use the bus, not the modem's 12 V rail. The board then stays up when the modem rail is off, and a short on it cannot pull that rail down. The [Rev 3 design note](../UPS-Monitor-Rev3/rev3-modem-monitor-design.md), section 4, gives the reasoning.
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
- **Lowest Voltage, Highest Current:** from the 1-second readings only, so a short inrush peak will not show. The Reset Extremes button clears both.
- **Load Running, Supply High, INA260 Data Fresh**, and the usual diagnostics.

How it behaves in an outage:

- It never reboots because Home Assistant is unreachable. With no Wi-Fi it reboots once an hour, in case the Wi-Fi driver is stuck.
- Energy, dips and extremes survive a reboot. A power cut to the board can lose about the last minute.
- Home Assistant records no history while it is down. When it returns, it sees the totals, not when each thing happened. A dip has no time if the board has restarted and Home Assistant has not yet set its clock.
- If the INA260 stops answering, the readings go to unknown after about 15 seconds. The board then reboots every 10 minutes, at most three times, to try to recover it.

## First flash and commissioning

1. Add `wifi_ssid`, `wifi_password`, `ap_password`, `api_key_modem_monitor` and `api_key_ha_pc_monitor` to ESPHome's `secrets.yaml`. Each API key must be its own new 32-byte base64 key.
2. Put all three YAML files in the ESPHome folder. Build `modem-monitor.yaml` or `ha-pc-monitor.yaml`, never the common file.
3. Flash over USB with TB1 **unplugged**. Later updates go over Wi-Fi.
4. Unplug USB, check TB1's polarity with a meter, then plug it in.
5. With no device connected, Current should read about 0 A. Compare Voltage with a meter at VIN+.
6. Connect the device. Current must read positive; a negative value means VIN+ and VIN− are swapped. Expect about 1.02 to 1.20 A for the XB7 [D, Rev 4 design] and 0.44 A on average for the PC [M, boost design].
7. Switch the device's lead off and on once. Supply Dips must go up by one, and Supply Low must turn on, then off. If it does not, the dip detection is not working.
8. Shut the PC down and note its current, then set `load_on_a` between that value and its idle current.
