# 🎥 IFVG – Mission Planner A/B-Flugvideos & 3D-Simulationen

<p align="center">
  <img width="1221" height="481" alt="image_bdf4d10f~2" src="https://github.com/user-attachments/assets/b4ec180f-c329-411d-8960-e80c2f3cf1d3" />
  <br><br>
  <b>Visueller A/B-Validierungsnachweis im Mission Planner (ArduPilot SITL, 3D-Simulation)</b><br>
  Direkter Echtzeit-Vergleich ungeschützter Referenzläufe (<i>Baseline</i>) gegen die deterministische Inline-Validierung (<i>IFVG</i>).<br><br>
  <img src="https://shields.io" alt="ArduPilot SITL">
  <img src="https://shields.io" alt="Dauer">
  <img src="https://shields.io" alt="A/B-Vergleich"><br><br>
  <a href="README.md"><b>⬅️ Zurück zur Hauptübersicht</b></a>
</p>

---

### ⚡ Direkt-Navigation zu den Flugtests

<p align="center">
  <a href="#ifvg-v10"><b>🛡️ v1.0 Basis-Resilienz</b></a> &nbsp;|&nbsp;
  <a href="#ifvg-v20"><b>🥷 v2.0 EW-Immunität &amp; EMCON</b></a> &nbsp;|&nbsp;
  <a href="#ifvg-v30"><b>🚁 v3.0 SAR-Schwarm (3 UAS)</b></a> &nbsp;|&nbsp;
  <a href="#ifvg-v40"><b>🎯 v4.0 Objektschutz (4 UAS)</b></a>
</p>

---

<a name="ifvg-v10"></a>
## 🛡️ IFVG v1.0 – Basis-Resilienz & Laufzeit-Stabilisierung

> **Szenario:** Einzel-UAS unter GNSS-Spoofing, Jamming und hochfrequenten Regelkreis-Oszillationen.

| ❌ Ohne IFVG (Ungeschützte Baseline) | ✅ Mit IFVG v1.0 (Inline-Validierung) |
| :---: | :---: |
| [![v1 Ohne](https://youtube.com)](https://youtube.com) | [![v1 Mit](https://youtube.com)](https://youtube.com) |
| **▶️ Video ansehen: Drift & Oszillationsverlust** | **▶️ Video ansehen: Deterministische Stabilisierung** |

<p align="center">
  <a href="v1/ifvg_v1.md"><b>📄 Technisches Briefing (v1.0)</b></a> &nbsp;|&nbsp;
  <a href="#top">⬆️ Nach oben</a>
</p>

---

<a name="ifvg-v20"></a>
## 🥷 IFVG v2.0 – 3D-EW-Resilienz, EMCON & Evasive Governance

> **Szenario:** 210,1 s Mischbeschuss (`W1–W6`) mit vertikalem Höhen-Spoofing und Verfolger-Annäherungen.

| ❌ Ohne IFVG (Crash bei t = 79,8 s & 103,6 s) | ✅ Mit IFVG v2.0 (210,1 s Stabil + Haken) |
| :---: | :---: |
| [![v2 Ohne](https://youtube.com)](https://youtube.com) | [![v2 Mit](https://youtube.com)](https://youtube.com) |
| **▶️ Video ansehen: Kontrollverlust & Bodenkontakt** | **▶️ Video ansehen: 86,7 % EMCON & Stufe-3-Haken** |

<p align="center">
  <a href="v2/ifvg_v2.md"><b>📄 Technisches Briefing &amp; Prüfbericht (v2.0)</b></a> &nbsp;|&nbsp;
  <a href="#top">⬆️ Nach oben</a>
</p>

---

<a name="ifvg-v30"></a>
## 🚁 IFVG v3.0 – 3-Drohnen SAR-Schwarm unter Störbeschuss

> **Szenario:** Koordinierter Search-and-Rescue-Verband (`3 UAS`) unter kontinuierlichen EW-Störphasen (`W1–W6`).

| ❌ Ohne IFVG (Schwarm-Auflösung / Abdrift) | ✅ Mit IFVG v3.0 (0,1 m Ablage & SAR-Fund) |
| :---: | :---: |
| [![v3 Ohne](https://youtube.com)](https://youtube.com) | [![v3 Mit](https://youtube.com)](https://youtube.com) |
| **▶️ Video ansehen: Formationsverlust ohne Gate** | **▶️ Video ansehen: 85,2 % EMCON & SAR-Alarmierung** |

<p align="center">
  <a href="v3/ifvg_v3.md"><b>📄 Technisches Briefing &amp; Missionsbilanz (v3.0)</b></a> &nbsp;|&nbsp;
  <a href="#top">⬆️ Nach oben</a>
</p>

---

<a name="ifvg-v40"></a>
## 🎯 IFVG v4.0 – 4-Drohnen Objektschutz & Kaskaden-Abfang

> **Szenario:** Perimeterschutz (`4 UAS`) mit Doppler-Zielerfassung, optimalem Abfangwinkel und 4er-Staffelübergabe.

| ❌ Ohne IFVG (Perimeter-Durchbruch) | ✅ Mit IFVG v4.0 (Kaskaden-Abfang) |
| :---: | :---: |
| [![v4 Ohne](https://youtube.com)](https://youtube.com) | [![v4 Mit](https://youtube.com)](https://youtube.com) |
| **▶️ Video ansehen: Ungehinderten Eindringling** | **▶️ Video ansehen: Winkel-Abfang & 4er-Kaskade** |

<p align="center">
  <a href="v4/ifvg_v4.md"><b>📄 Technisches Briefing (v4.0)</b></a> &nbsp;|&nbsp;
  <a href="#top">⬆️ Nach oben</a>
</p>

---

<p align="center">
  <sub>Vertrauliche Demonstrationsdokumentation (Black-Box-Visualisierung ohne Offenlegung interner Schwellenwert-Algorithmen; DPMA-Anmeldung anhängig) | Erfinder: Christian Pohl (<code>ifvg-systems</code>)</sub>
</p>

