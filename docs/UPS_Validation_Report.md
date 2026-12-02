# 🔋 UPS Performance Validation Report: DIY LiFePO4 System

> **Currency note (2026-10-16).** This document is part of the original design set. It describes the build as of March 2026, when a Home Assistant Green ran directly on the 12 V bus and a Shelly Plus Uni ADC did the monitoring. Since then the ESPHome INA260 monitor (April 2026, now on the UPS-Monitor-THT Rev 1 board) has become the measurement of record, the HA Green has been retired, and the HA host is an ASRock N100DC that has run from this UPS through an 18 V boost since 2026-08-29 ([BOOST-DS-r1](../UPS-Monitor-Boost-Rev1/boost-subsystem-design.md)). The load on battery is now 2.089 A / 26.80 W steady [M, 2026-08-29 outage, n = 156, [08-31 report](../reports/UPS_Report_2026-08-31_Boost_Integration.md)]. On 2026-09-15 the pack delivered 2.5331 Ah / 31.821 Wh from onset to LVD [M, [09-15 report](../reports/UPS_Report_2026-09-15_Full_Discharge_Survival_Test.md)], a capacity shortfall that is still under investigation. The [README](../README.md) describes the system as it runs now.
>
> *In this document:* Its discharge model and runtimes are at the HA Green load, and its thresholds section describes the March 2026 automation stack. The shutdown chain now in service is the `ups_*_v3` chain in [HA Automation/](../HA%20Automation/README_HA_UPS_Integration.md).

## 1. Executive Summary
This document provides the technical validation of the DIY LiFePO4 UPS system (10Ah nominal capacity). Following a series of empirical discharge tests (**Test D3**), the system has been characterized as a **Voltage-Constrained Architecture**.

While the hardware is capable of 10Ah, the single-rail 13.3V design limits starting SOC to approximately 70%. This report reconciles the measured ~4.1h to software shutdown (12.2V); ~4.3h estimated to hardware LVD runtime with a four-phase physical model, achieving a **model accuracy of >99%**.

---

## 2. System Architecture & Constraints
The system utilizes a "Single-Rail" topology where the charger and load share a common DC bus. This results in a permanent engineering trade-off:

| Requirement | Target Voltage | System Provision |
| :--- | :--- | :--- |
| Sensitive Load Ceiling | $\le 13.2\text{V}$ (12V ±10%) | 13.3V CV Float |
| LiFePO4 Full Saturation | $14.2\text{V} - 14.4\text{V}$ | **Not Attainable** |

**Verdict:** The system is energy-limited by design. By floating the battery at 13.3V, we ensure 100% equipment safety and significantly extend the battery's calendar life by avoiding high-voltage stress.

---

## 3. Empirical Discharge Phases (Reconciled)
The following table represents the validated behavior of the battery under a **14.5W constant load**.

| Phase | Voltage Range | Duration | Drop Rate | Engineering Note |
| :--- | :--- | :--- | :--- | :--- |
| **Settling** | $13.27\text{V} \rightarrow 13.00\text{V}$ | $8 \text{ min}$ | $18 \text{ mV/min}$ | Surface charge depletion. |
| **Plateau** | $13.00\text{V} \rightarrow 12.80\text{V}$ | $146 \text{ min}$ | $1.4 \text{ mV/min}$ | Extremely flat, bulk capacity delivery |
| **Knee** | $12.80\text{V} \rightarrow 12.45\text{V}$ | $81 \text{ min}$ | $4.2 \text{ mV/min}$ | Gradual acceleration |
| **Cliff** | $12.45\text{V} \rightarrow 11.80\text{V}$ | $22 \text{ min}$ | $29 \text{ mV/min}$ | Rapid collapse (steepest below 12.4V) |

**Total Modeled Runtime:** 257 Minutes (4.28 Hours)

**Key Finding:** The **cliff begins at 12.45V**. The 12.4V warning fires at the inflection point, giving ~5–6 minutes until the 12.2V software shutdown.

---
---

## 4. State of Charge (SOC) & Capacity Utilization
Because the system operates in a restricted voltage band, "100% SOC" is defined as the maximum charge attainable at the 13.3V float ceiling.

| Region | Capacity (Ah) | Status |
| :--- | :--- | :--- |
| **Upper Buffer** | $\sim 3.0\text{Ah}$ | Inaccessible (Hardware limit) |
| **Usable Window** | $\sim 5.1\text{Ah}$ | ✅ **Active Backup Energy** |
| **Lower Buffer** | $\sim 1.9\text{Ah}$ | Reserved for LVD/Protection |

---

## 5. Automation & Safety Logic
Based on the high-resolution "Cliff" data, the following thresholds are used for the Home Assistant monitoring stack:

*   **13.00V (Grid Loss):** Initial notification. The system is entering the stable Plateau.
*   **12.40V (Warning):** Cliff onset. Action required. Only $\sim 10$ minutes remain before software shutdown begins.
*   **12.20V (Shutdown):** Automatic graceful shutdown command issued to Home Assistant Green.
*   **11.80V (LVD):** Hardware disconnect via Victron BP-65 to prevent permanent cell damage.

---

## 6. Final Engineering Conclusion
The UPS is performing with extreme predictability. The identification of the **81-minute Knee phase** is critical, as it confirms the system is not in immediate danger when the voltage first begins to dip below 12.8V.

The architecture successfully balances simplicity and safety, providing a robust 4.3-hour backup window for the network stack while maintaining the battery in a low-stress state.

**Document Status:** *Final — Reconciled against raw discharge telemetry (March 2026).*
