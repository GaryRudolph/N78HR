# G3X Touch → AXIS (GDU 116BX) Upgrade Plan

**Reference:** Garmin AXIS Flight Displays Installation Manual, P/N 190-03123-20 Rev 1 (July 2026)
**Target display:** GDU 116BX (base, experimental) replacing GDU 460
**Scope:** Single-display system with GPS 175, GTX 345, GSU 25, GAD 29, G5 standby, GEA 24, GMU 11, GSA 28 servos, GMC 507

> ⚠️ Manual is Rev 1, days old. Two open questions below are unresolved by the manual — confirm with G3Xpert before crimping.

---

## 1. Pre-upgrade prerequisites (do these before the display arrives)

### 1.1 LRU software minimums (Table F-4)

AXIS will **not communicate** with LRUs below these versions. Update first.

| LRU | Minimum SW version |
|---|---|
| G5 | v8.70 |
| GPS 175 (GNC 355/GNX 375 family) | v3.30 |
| GTX 345 | v2.90 / v3.62 |
| GFC 500X | v3.30 / v5.70 |
| GI 275 (if ever added) | v3.50 |
| GDL 5X | v2.32 |

### 1.2 Record and export from the G3X (Section F.3.4)

- [ ] Screenshot/photograph **every** G3X configuration page — autopilot gains and EIS gauge config especially. There is no automatic config transfer; AXIS config is re-entered manually via the Devices Application.
- [ ] **Export fuel quantity calibration** to SD/USB. AXIS imports it directly ("Read Calibration File," §5.5.2.2.10.1) — no tank drain-and-fill needed.
- [ ] Record GPS 175 System ID, ARINC SDI settings, and port assignments.
- [ ] Record autopilot servo torque/gain values for the ground test comparison.

### 1.3 Verify hardware assumptions

- GSU 25 is **mounted to the back of the GDU 460** — it must be rotated/remounted onto the GDU 116BX, so a full ADAHRS + magnetometer recal per F.9 is required.
- [ ] GDU 116BX requires a **GPS antenna on PFD1** — its internal VFR receiver satisfies the GSU 25 ADAHRS-monitoring requirement (§3.1.3.1). **Reuse the existing GA 26C antenna/coax** (same VFR-GPS role, in-cabin/glareshield mount, BNC); verify the 116BX antenna connector type (GDU 4XX was BNC) and that the GA 26C appears in the AXIS manual's supported-antenna table.

---

## 2. Wiring changes ⭐ (the important part)

### 2.1 Disposition of every existing connection

| # | Existing connection | Function today | Disposition | Notes |
|---|---|---|---|---|
| 1 | GDU 460 RS-232 #5 ↔ GTX 345 RS-232 #2 | Connext (ADS-B wx/tfc to display) | ❌ **REMOVE** | Traffic/weather now arrives over GTX↔GDU HSDB |
| 2 | GDU 460 RS-232 #2 ↔ GPS 175 RS-232 #1 | MapMX (nav data to display) | ❌ **REMOVE** | All nav/FPL sync moves to HSDB. **Disable MapMX port on the 175** (App. F) |
| 3 | GDU 460 RS-232 #3 ↔ GPS 175 RS-232 #2 | Connext | ❌ **REMOVE** | **Disable Connext port on the 175** (App. F) |
| 4 | GSU 25 RS-232 #3 ↔ GTX 345 RS-232 #1 | Garmin Instrument Data (pressure alt) | ❌ **REMOVE** | Pressure altitude rides the HSDB control path. (GSU-serial requirement applies to GTX **45R** only, not 345) |
| 5·6 | GPS 175 HSDB ↔ GTX 345 HSDB (TX/RX pairs) | Position → XPDR / ADS-B In ← XPDR | 🔀 **RE-PIN** | GPS 175 has only **one** HSDB port and rule 8 (§3.2.1) mandates it connect to the AXIS display. Re-pin the 175 end to a GDU 116BX HSDB port (App. F calls out this exact case) |
| 7·8 | GPS 175 ARINC ↔ GAD 29 (both directions) | EFIS/air data in; GPS out | ✅ **RETAIN** | Now exists **solely** as the G5 backup nav path (deviations survive a display failure; G5 + GMC 507 can still fly the needles). Remove only if the G5 is ever replaced by a GI 275 |
| 10 | GPS 175 RS-232 TX → G5 RS-232 #1 (rx-only) | MapMX to G5 (CAN-failure backup) | ⚠️ **REMOVE*** | Not part of the documented AXIS architecture — manual names ARINC-via-GAD-29 as the *only* G5 nav path. *See open question Q2: this line was the only G5 nav feed that survived a CAN bus failure* |
| — | CAN bus backbone (GDU/GSU 25/GAD 29/GEA 24/G5/GMU 11/GSA 28) | System bus | ✅ **RETAIN** | Unchanged. G5 continues to communicate over CAN (§1.2.5) |
| — | GDU power / config module harness | — | 🔀 **MODIFY** | AXIS installs its own config module in every display backshell; same panel cutout and mounting holes as the GDU 460 |

### 2.2 New wire runs

| # | New connection | Function | Config |
|---|---|---|---|
| N1 | GDU 116BX HSDB ↔ GTX 345 HSDB | Transponder control, pressure alt, ADS-B In to display | Recommended per Table C-20 (optional per rule 12; legacy serial method remains supported as fallback, Table C-21) |
| N2 | GPS 175 RS-232 → GTX 345 RS-232 | **ADS-B Out position source** | ADS-B+ GPS Format 2 (38400 baud). Required because the 116**B** has no TSO-compliant internal GPS — the manual's HSDB position service is tied to GDU 116**C/NC**. Ports are free on both ends (175's MapMX/Connext ports; GTX's GSU-25/Connext ports). GTX 345 has no internal GPS — this line is required. *See open question Q1* |
| N3 | GPS antenna → GDU 116BX | Internal VFR GPS (ADAHRS monitoring + VFR backup nav) | Reuse existing GA 26C antenna + coax; antenna on PFD1; §3.1.3.1 — not a new run, just reconnect (verify connector type) |

**Net pin work:** 4 RS-232 pairs deleted, 1 HSDB re-pinned, 1 HSDB added, 1 RS-232 repurposed, ARINC untouched — consistent with Garmin's "~8 connector pin changes, about a day" claim.

### 2.3 Before

```mermaid
flowchart LR
  GDU460["GDU 460<br/>(G3X Touch)"]
  GPS175["GPS 175"]
  GTX345["GTX 345"]
  GSU25["GSU 25"]
  GAD29["GAD 29"]
  G5["G5 standby"]

  GDU460 -. "1 · RS-232 Connext" .- GTX345
  GDU460 -. "2 · RS-232 MapMX" .- GPS175
  GDU460 -. "3 · RS-232 Connext" .- GPS175
  GSU25 -. "4 · RS-232 instr data" .- GTX345
  GPS175 -. "5·6 · HSDB (pos / tfc·wx)" .- GTX345
  GPS175 -- "7·8 · ARINC 429 ×2" --- GAD29
  GPS175 -. "10 · MapMX (rx only)" .-> G5

  classDef removed stroke:#d33,color:#d33;
  class GDU460 removed;
```

*Dashed = removed or re-routed in the AXIS upgrade. Solid = retained. (CAN backbone omitted for clarity — unchanged.)*

### 2.4 After

```mermaid
flowchart LR
  GDU116["GDU 116BX (AXIS)<br/>internal VFR GPS + antenna"]
  GPS175["GPS 175<br/>System ID: GPS 1"]
  GTX345["GTX 345<br/>HSDB i/f: Display 1"]
  GSU25["GSU 25<br/>GPS monitoring via GDU"]
  GAD29["GAD 29<br/>(kept for G5 backup)"]
  G5["G5 standby<br/>A429 nav via GAD 29"]

  GDU116 == "HSDB (re-pinned from GTX)" === GPS175
  GDU116 == "HSDB (new run)" === GTX345
  GPS175 -- "N2 · RS-232 ADS-B+ Fmt 2 (position)" --> GTX345
  GPS175 -- "7·8 · ARINC 429 ×2 (retained)" --- GAD29

  GSU25 ~~~ GAD29
```

*Thick = HSDB (Ethernet). CAN backbone (GDU 116BX, GSU 25, GAD 29, GEA 24, GMU 11, G5, GSA 28 servos) unchanged and omitted.*

**Data-flow changes to internalize:** position to the transponder and ADS-B In back to the display no longer ride a direct 175↔GTX link — the GDU becomes the HSDB network hub. ADS-B In now needs only **one** connection per system (vs. G3X where every display needed its own RS-232 weather feed). Flight plan operations become fully bidirectional between display and navigator over HSDB — genuinely new; G3X Touch could only mirror the 175's plan, never edit it.

---

## 3. Configuration values

### 3.1 GPS 175 (Table C-2)

| Where | Setting | Value |
|---|---|---|
| AXIS · GPS 175 modification page | GPS System ID | **GPS 1** (must match 175) |
| AXIS · GPS 175 modification page | ARINC 429 GPS input / EFIS output ports | GAD 29 ports in use; EFIS output SDI: **LNAV 1** |
| GPS 175 · Main system config | System ID | **GPS 1**; External FPL: **Enabled** |
| GPS 175 · ARINC 429 config | TX Port 1: **GAMA Format 1, Low Speed** · RX port: **EFIS/ADC, Low Speed** · SDI: **LNAV 1** |
| GPS 175 · Interfaced equipment | GDU: **AXIS Display** · Selected Course: **Allowed** |
| GPS 175 · RS-232 | **Disable** former MapMX and Connext ports; enable **ADS-B+ Format 2** output on the port feeding the GTX (N2) |

### 3.2 GTX 345 (Table C-20, HSDB method)

| Where | Setting | Value |
|---|---|---|
| AXIS · GTX 345 modification page | GTX Connection Type | **HSDB** |
| GTX 345 · HSDB interface config | HSDB Interface: **Display 1** · Present: **Yes** |
| GTX 345 · Sensors config | GPS 1 SRC | **Leave unset** (only configured when a GDU 116C/NC provides position) |
| GTX 345 · RS-232 port (N2 input) | Format | **ADS-B+ GPS Format 2** (38400) |
| GTX 345 · Transponder config | Position Integrity | **1E-7** (GPS 175 providing ADS-B Out+) |

### 3.3 System notes

- AXIS abandons G3X-style port-assignment menus: each LRU is added one-by-one in the **Devices Application** (F.8), using Appendix C per-device tables.
- GTX config module: do **not** install a configuration module in the GTX 3X5 when interfaced to AXIS (§1.2.12 note).
- If GTX were ever paired to a legacy GTN 6XX/7XX via HSDB, that pair must be isolated from the AXIS HSDB network entirely (§3.2.1 rule 12) — not applicable here, noted for completeness.

---

## 4. Calibration disposition

| System | Recal needed? | Detail |
|---|---|---|
| ADAHRS pitch/roll + magnetometer | **Yes** | GSU 25 is display-mounted and gets rotated/remounted, triggering F.9: orientation setting, pitch/roll cal, engine vibration test, mag swing — and all ADAHRS units cal'd together |
| Fuel quantity | **No** — import | Export from G3X, then "Read Calibration File" per sensor via USB-C (§5.5.2.2.10.1). ⚠️ Exception: GEA 24 → GEA 24B swap forces physical recal of resistive inputs (2.2 kΩ resistor / interface change) |
| AOA | **Yes** | In-flight AOA calibration is an unconditional upgrade step (F.13 / §6.13) |
| Autopilot | Re-enter gains, then test | Gains keyed in manually from recorded config; **mandatory on-ground autopilot test** (F.11 — verify servo direction and torque before first engagement); cautious first in-air engagement per F.12 |
| EIS gauges / K-factor / shunts | Re-enter manually | From recorded config; only fuel gets an import path |
| Trim / flap position | Re-run | Quick range sweeps as part of §5 configuration |
| Pitot/static | **Leak check required** | Lines get disturbed when the GSU 25 is remounted |

---

## 5. Open questions for G3Xpert (g3xpert@garmin.com) — resolve before ordering

1. **Q1 — Position over HSDB in a 116B system:** Can the GPS 175's position transit the AXIS HSDB network to a GTX 345 (making wire N2 unnecessary), or is the serial ADS-B+ line mandatory when no GDU 116C/NC exists? Manual §1.2.13.2 ties HSDB position delivery to "if a GDU 116C or 116NC exists in the system" and is silent on the 116B + external-navigator case.
2. **Q2 — MapMX-to-G5 in an AXIS system:** Is retaining the GPS 175 → G5 RS-232 MapMX (rx-only) feed supported alongside AXIS? It's the only G5 nav path that survives a **CAN bus failure** (the GAD 29 path depends on CAN). The manual names ARINC-via-GAD-29 as the only G5 nav path and App. F says to disable navigator MapMX ports — but this line never touched the GDU. Also: does G5 v8.70 handle simultaneous CAN nav data + serial MapMX without source-selection issues?

---

## 6. Upgrade sequence (Appendix F order)

1. **F.3** Record G3X config (photos/video); export fuel cal
2. **F.4** Update software on all external LRUs (Table F-4 above)
3. **F.4.1** Set GPS 175 System ID for HSDB position assignment
4. **F.2.5** Plan harness mods (this document, §2)
5. **F.5** Remove GDU 460; fit GDU 116BX (same cutout/mounting holes; verify J1012 harness reach + maintenance loop; rotate/remount the display-mounted GSU 25)
6. **F.6** Make wiring modifications
7. **F.7** Continuity + power/ground checks before first power-up
8. **F.8** Configure via Devices Application (§3 above)
9. **F.9** ADAHRS + magnetometer cal (required — GSU 25 was remounted)
10. **F.10** Update databases
11. **F.11** Autopilot on-ground test (mandatory — servo direction/torque)
12. **F.12** First in-air autopilot engagement (altitude, VA, disconnect at hand)
13. **F.13** In-flight AOA calibration

---

## Appendix: pricing context (July 2026 launch)

- Display-only upgrade from G3X Touch GDU 460, experimental: **$6,000** — order P/N **010-14469-10** (reuses the existing GDU 460 cutout/mounting holes; not the variant that includes a new panel cutout). No trade-in/core return announced
- New experimental VFR system w/ sensors: $8,000 · 11.6" w/ IFR GPS/NAV/COM/audio: $28,000
- 11.6" AXIS replaces 10" G3X cutout (narrower bezel); 8" replaces 7" (8" displays ship early 2027)
- Used GDU 460s have healthy resale (VAF classifieds / Barnstormers) to offset upgrade cost
