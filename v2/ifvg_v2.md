<div align="center">🛡️ IFVG v2.0 – Inline Flight Validation Gate</div>

<img width="1221" height="481" alt="image_bdf4d10f~2" src="https://github.com/user-attachments/assets/b4ec180f-c329-411d-8960-e80c2f3cf1d3" />

---

> **Validated Test Environment:** 3D Simulation (ArduPilot SITL / MAVLink / Mission Planner)  
> **Mission Duration:** 210.1 s (1,915 Ticks) under combined 3D EW multi-vector interference (W1–W6)  
> **IP Protection Status:** Black-Box Telemetry Documentation (DPMA Patent Application Pending)

--- 
<div align="center"> 

<img width="1408" height="768" alt="1000171615" src="https://github.com/user-attachments/assets/aba13540-4852-45e4-9d79-b77ea9328b2b" />
  
[Mission Balance & Telemetry Data](https://github.com/ifvg-systems/ifvg-systems/blob/78e2b878a286c6e62b11efc15e81f86584f273b8/v2/IFVG_v2.0_A_B_Validierung_Technischer_Pruefbericht.pdf) 

![IFVG v2.0 3D Telemetry Replay](media/ifvg_v2.gif)

[Back to Main Overview](https://github.com/ifvg-systems) 
</div>

---

## Validated Performance Data (A/B Comparison)

Under heavy electronic warfare interference (vertical altitude spoofing, 6 Hz oscillations, GNSS jamming, and coupled blitz impulses), unprotected reference systems lose control. With **IFVG v2.0** active, the flight system completes the entire mission stably within the target corridor.

| Operational Metric | Unprotected (Baseline 1 & 2) | With IFVG v2.0 | Verified Effect |
| :--- | :--- | :--- | :--- |
| **Flight Status / Survival** | CRASH at `t = 103.6 s` & `79.8 s` | **100 % Stable Transit (210.1 s)** | Total loss prevented |
| **Horizontal Deviation (XY)** | Max. 41.4 m / 14.5 m (pre-crash) | **Max. 1.4 m (Hook) \| Final: 0.4 m** | **-99.0 % lateral drift** |
| **Vertical Altitude Deviation (dH)** | 33.1 m / 33.0 m (ground impact) | **Max. 3.3 m (Min. H: 31.7 m)** | Altitude spoofing neutralized |
| **Distance Covered** | Aborted (615 m / 475 m short) | **1,276.7 m (Remaining: 1,223.3 m)** | Continuous tactical advance |
| **Gate Switching Balance (1,915 Ticks)** | 0 Interventions (Blind Execution) | **1,586 Intervene \| 329 Pass** | LCV: 676 \| Resets: 44 \| Sensor-LCV: 3 |
| **Stealth & Evasive Balance** | Continuous TX / No Evasion | **86.7 % EMCON \| 2 Evasive Maneuvers** | Signature & interception defense active |

---

## Core Capabilities of Expansion Stage v2.0

* **Kinematic Evasive Governance (Level 3):** Pursuer approaches deterministically trigger a 1.5 s evasive maneuver (lateral hook + controlled dive while strictly maintaining `Z_min_safe = 24.0 m`) and guide the system precisely back onto the nominal trajectory.
* **Sensor-LCV Jump Filter:** Injected, physically impossible sensor distance jumps are reliably rejected as spoofing without triggering false evasive maneuvers.
* **Adaptive Signature Control:** Continuous reduction of electromagnetic emissions (**86.7 % EMCON radio silence**).
* **Non-Invasive Integration:** Operates model- and hardware-agnostically directly within the MAVLink data stream without modifying the flight control core.

---


