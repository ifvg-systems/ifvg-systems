<img width="1221" height="481" alt="image_bdf4d10f~2" src="https://github.com/user-attachments/assets/b4ec180f-c329-411d-8960-e80c2f3cf1d3" /> <br>

*<div align="center">Inline Flight Validation Gate (IFVG) — Deterministic Flight & GNSS Spoofing Validation & Autonomous Unmanned Aerial Systems (UAS)<br>by Christian Pohl</div>*

<div align="center">

*autopilot --> 🛡️IFVG🛡️ --> Hardware* · **23.9 KB Footprint** · **0 g Hardware Overhead** · **DPMA Patent Pending (`DE 10 2026 006 438.4`)**

**[💡 Master Validation Summary](/IFVG_Master_Validation_Summary_EN.pdf)** · **[🚨 Multi-Vector GNSS Spoofing, Blackout & Crosswind Test](v2/test_new.pdf)** · **[📊 Live Status & TRL 4 → TRL 6 Roadmap](roadmap/project_status.md)**

</div>

---

## 🚀 System Evolution & Direct Access (`v1.0 – v5.0`)

| Version | Focus & Direct Link | Key Capability |
| :--- | :--- | :--- |
| **v1.0** | ✅ **[IFVG v1.0 \| 3D-EW-Resilience](v1/ifvg_v1.md)** | Baseline stabilization against GNSS jamming, signal interference & impulse disruptions. |
| **v2.0** | ✅ **[IFVG v2.0 \| EW Resilience & EMCON](v2/ifvg_v2.md)** | Full 3D spoofing/jamming immunity, Level-3 evasive maneuvers & **EMCON** signature suppression. |
| **v3.0** | ✅ **[IFVG v3.0 \| SAR-Swarm](v3/ifvg_v3.md)** | Multi-drone swarm coordination, corridor integrity & prioritized `SAR_ALERT_TX` under EW. |
| **v4.0** | ✅ **[IFVG v4.0 \| Object Guard Swarm](v4/ifvg_v4.md)** | Autonomous 4-drone counter-UAS tetrahedron interception & perimeter defense under 3D EW. |
| **v5.0** | ✅ **[IFVG v5.0 \| Orbital GNC Governance](v5/ifvg_v5.md)** | 23.9 KB kernel on LEO 550 km satellites (`98.9 %` Delta-V preserved, `2,386.8 m` miss distance, `0.0 m` altitude error). |

<details>
<summary><b>🎬 Click to view Live Simulation Replays (v2.0 – v5.0 & Multi-Vector EW / Counter-UAS)</b></summary>
<br>
<div align="center">
  <table>
    <tr>
      <td align="center" width="25%">
        <img src="/media/ifvg_v2.gif" width="100%" alt="IFVG v2.0" /><br />
        <sub><b>🛡️ v2.0 3D-Governance</b></sub>
      </td>
      <td align="center" width="25%">
        <img src="/media/ifvg_v3.0.gif" width="100%" alt="IFVG v3.0 SAR" /><br />
        <sub><b>📡 v3.0 SAR-Swarm</b></sub>
      </td>
      <td align="center" width="25%">
        <img src="/media/ifvg_v4_3d.gif" width="100%" alt="IFVG v4.0 Guard" /><br />
        <sub><b>🎯 v4.0 Object Guard</b></sub>
      </td>
      <td align="center" width="25%">
        <img src="/media/ifvg_v5_leo_replay.gif" width="100%" alt="IFVG v5.0 LEO" /><br />
        <sub><b>🛰️ v5.0 LEO 550 km</b></sub>
      </td>
    </tr>
  </table>

  <p><b>🎯 Simultaneous 380-kV EMI, 50s GNSS Blackout, 17 m/s Crosswind & Active Pulse Jamming:</b><br>
  <i>Answer: Nothing. IFVG is simply carrying out its mission 🫡</i></p>
  <img src="/media/adt.gif" alt="replay" />

  <p><i>A Question: Why bolt 4 kg of extra hardware onto an airframe when 23.9 KB of deterministic software does the job? 🛠️⚖️</i></p>
  <img src="/media/GIF_20261216_135751_441.gif" alt="replay" /><br>
  <sub><i>Autonomous 12-Drone Counter-UAS Tetrahedron Interception</i></sub>
</div>
</details>

---

## 📊 Validated Performance Benchmarks (3D-SITL)

| Metric | Validated Result | Operational Impact |
| :--- | :--- | :--- |
| **Trajectory Stability** | **0.1 m – 0.4 m** final XY-deviation | `-99.0 %` lateral drift vs. unprotected baseline crashes |
| **Altitude Governance** | **0.0 m** final altitude error | Strict adherence to minimum safe altitude (`Z_min_safe`) |
| **Stealth Operations (EMCON)** | **85.2 % – 86.7 %** radio silence | Maintained during active multi-vector EW interference |
| **Swarm Safety (SAR)** | **≥ 29.01 m** drone separation | Collision-free flight with reliable `SAR_ALERT_TX` reporting |
| **Object Guard (v4.0)** | **100 %** perimeter protection | `72.2 m` min. intruder distance (vs. `15.0 m` veto), lock at `t = 31.7 s` |

---

## ⚙️ Architecture & Core Principles

**IFVG** operates as a non-invasive, **100 % model-agnostic & retrofittable** deterministic middleware layer (`23.9 KB` footprint, `0 g` hardware overhead, deterministic 7-layer LCV pipeline, black-box verified on ArduPilot SITL/hardware) directly between flight command generation and physical actuators—zero black-box AI inside the safety gate, fully auditable for aviation certification.

<details>
<summary><b>📐 Click to expand: Architecture Diagram, 4 Core Principles & Problem Statement</b></summary>
<br>

### 1. The Challenge in Autonomous Flight Control
* **GNSS Loss, Jamming & Spoofing:** Manipulated or failing navigation signals lead to gradual drift or sudden positional jumps.
* **Control Loop Oscillations:** When exposed to conflicting sensor data, adaptive flight controllers frequently enter destructive auto-correction loops that destabilize the airframe.
* **Intervention Dilemma (Over-Intervention vs. System Failure):** Conventional safety wrappers either intervene too early (disrupting normal flight maneuvers during harmless sensor noise) or too late, once guidance failure has already become irreversible.

### 2. Inline Runtime Assurance Architecture & Four Core Principles

```text
┌────────────────────┐      ┌────────────────────┐      ┌────────────────────┐
│ Command Generation │ ───▶ │        IFVG        │ ───▶ │  Actuator Output   │
└────────────────────┘      └────────────────────┘      └────────────────────┘
```

<img width="895" height="1120" alt="1000176387" src="https://github.com/user-attachments/assets/853006ce-5970-442b-9b69-4b10f666dd83" />

* **🔒 Immutable Reference Anchoring:** At mission start, IFVG locks in the valid target coordinates as a protected reference anchor.
* **👁️ Stringent Observation Instead of Unnecessary Intervention:** Sensor deviations (such as brief noise or tolerable drift) that do not mathematically jeopardize target reachability are continuously observed without overriding the flight controller.
* **🛑 Deterministic Breaking of Oscillation Loops:** If corrupted sensor data forces the flight controller into a recurring auto-correction loop, IFVG detects the pattern, counts the correction attempts, and cleanly interrupts the loop once a defined threshold is reached.
* **🧭 Precision Intervention via Coordinate Reconstruction:** Exclusively when guidance failure becomes mathematically unavoidable without intervention, IFVG reconstructs valid guidance coordinates based on continuous sensor telemetry and the locked start-target reference, ensuring safe arrival at the target.

</details>

---

<div align="center">
<i>It's not the inner workings that are controlled – but rather the parameters of the interface that are defined.</i>
</div>

---

## 📄 Confidentiality & Further Documentation (NDA Notice)

> ⚠️ **Legal Notice & IP Protection**  
> This document is provided strictly for non-binding preliminary information. All concepts, methods, and system architectures described herein are the subject of pending patent applications at the **German Patent and Trade Mark Office DPMA Patent Pending (DE 10 2026 006 438.4)**.  
> In-depth technical insights—specifically the full layer architecture, mathematical metrics, threshold models, as well as runtime validation data and simulation results—are disclosed exclusively upon execution of a strict, mutual **Non-Disclosure Agreement (NDA)**.

<div align="center">

🔸📧 **cjp-software@gmx.de**

![Besucher](https://hits.sh/github.com/ifvg-systems/ifvg-systems.svg)

</div>

<!--
**IFVG-SYSTEMS** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.
-->
