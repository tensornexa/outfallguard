# Phase 0 Handoff Summary — Person B (`OutfallGuard`)

> **Owner:** Person B | **Phase:** 0 (Complete — Pending Joint Review) | **Branch:** `feat/phase-0-person-b`
> **Phase 0 Rule Compliance:** Strictly planning, research, and documentation. Zero production code written, zero models trained, `main` and Person A scopes untouched.

---

## 1. Purpose

This document serves as the formal **Phase 0 Handoff Checkpoint** for **Person B**, summarizing all 10 required handoff items, documenting the ~8-hour Phase 0 effort breakdown, and providing the joint-approval checklist required to unlock Phase 1.

---

## 2. Technical Requirements

| Requirement ID | Specification | Target |
| :--- | :--- | :--- |
| **TR-HO-01** | Complete deliverable set | All 12 markdown documents present under `docs/phase_0/person_b/` |
| **TR-HO-02** | Structural compliance | Every document contains all 10 mandatory sections |
| **TR-HO-03** | Git hygiene | All work on `feat/phase-0-person-b`; zero changes to `main` or Person A files |
| **TR-HO-04** | Effort accountability | Effort log aligns with the 8-hour Phase 0 budget |

---

## 3. Proposed Approach

### 3.1 Ten-Point Phase 0 Handoff Summary

1. **Vision Tracking & Dwell (`vision_research.md`):** Selected **ByteTrack** (Kalman + 2-stage IoU) for RPi 4 CPU efficiency and nighttime low-confidence recovery; defined monotonic-clock 30–45 s dwell state machine with 5 s grace window and `evt_YYYYMMDD_HHMMSS_t<id>` schema.
2. **Turbidity Sensing (`water_sensing.md`):** Documented attenuation vs. nephelometric physics, designed a $10\text{ k}\Omega / 20\text{ k}\Omega$ voltage divider ($0\text{–}4.5\text{ V} \rightarrow 0\text{–}3.00\text{ V}$) for ESP32 ADC1, and specified trimmed-median + EMA + relative-baseline anomaly logic.
3. **Peristaltic Sampling (`robotics_design.md`):** Designed 12 V peristaltic pump assembly, food-grade silicone tubing, weighted SS strainer, 500 mL HDPE bottle with overflow vent, 3-stage purge/sample/air-purge sequence, and QR chain-of-custody.
4. **Hardware, Power & Sleep (`hardware_requirements.md`):** Selected OV5647 NoIR + 850nm IR ($3.3\text{ cm/px}$ at 15 m), sized water-node power ($\approx 18.1\text{ Wh/day}$, 3S 18650 / LiFePO4), IP65/IP67 enclosure, and resolved the **ESP32 Deep-Sleep Wi-Fi-off limitation** (Always-Awake bench $\rightarrow$ Periodic Wake-and-Listen field).
5. **ESP-NOW Receiver (`wireless_receiver.md`):** Specified 56 B `CMD_TRIGGER`, 44 B `MSG_ACK`, and 64 B `MSG_TELEMETRY` packed structs (all well under 250 B v1.0 limit) with CRC-16/CCITT, `seq_num` deduplication, FreeRTOS queue, and 10–75 m PDR test plan.
6. **Backend & Database (`backend_database.md`):** Defined FastAPI/PostgreSQL REST schemas (`/measurements`, `/samples`) with strict `vehicle_event_id` $\rightarrow$ `measurement_id` $\rightarrow$ `sample_id` ER linkage and 5-attempt Telegram alert backoff.
7. **Frontend & Cloud (`frontend_cloud.md`):** Created wireframes for Event History, Turbidity Charts, Sampling Status (with RBAC + 2-step confirmation lock), Alert History, shared navigation, and ₹0/month Vercel + Render + Supabase hosting.
8. **Testing, Security & Ethics (`testing_risks_ethics.md`):** Established `TEST-B1`–`TEST-B5`, SHA-256 canonical manifest hashing, license-plate/privacy minimization, electrical/PPE safety, and strict regulatory/evidence guardrails.
9. **Budget & Sourcing (`component_budget.md`):** Grounded Person B BOM at **₹5,452–₹7,236** (mid: ₹6,300) using Indian vendor pricing, aligned with Person A's share inside the **₹10,000–₹15,000** project budget.
10. **Contracts & Phase 1 Readiness (`interface_proposals.md`, `phase_1_tasks.md`):** Consolidated all `[DRAFT — PENDING JOINT APPROVAL]` contracts and a 10-item Week 1–2 Phase 1 checklist.

### 3.2 Phase 0 Effort Log (~8.0 Hours)

| Task / Deliverable | Effort (Hours) | Notes |
| :--- | :---: | :--- |
| `B0.1` Vision Research (`vision_research.md`) | 1.25 h | ByteTrack vs. OC-SORT/BoT-SORT, dwell math, JSON schemas |
| `B0.2` Water Sensing (`water_sensing.md`) | 1.00 h | SEN0189 divider math, calibration limits, anomaly logic |
| `B0.3` Robotics Design (`robotics_design.md`) | 0.90 h | Pump/tubing/bottle mechanics, purge sequence, ASCII diagram |
| `B0.4` Hardware & Sleep (`hardware_requirements.md`) | 1.15 h | OV5647 FOV math, power budget, ESP32 deep-sleep analysis |
| `B0.5` Wireless Receiver (`wireless_receiver.md`) | 0.90 h | Packed 44–64 B structs, state machine, mock TX spec |
| `B0.6` Backend & DB (`backend_database.md`) | 0.75 h | ER model, REST endpoints, Telegram backoff policy |
| `B0.7` Frontend & Cloud (`frontend_cloud.md`) | 0.65 h | 4 wireframes, RBAC safety lock, ₹0 cloud stack |
| `B0.8` Testing & Ethics (`testing_risks_ethics.md`) | 0.60 h | `TEST-B1`–`TEST-B5`, SHA-256, privacy & PPE safety |
| Budget, Interfaces, Phase 1 Plan & Handoff | 0.80 h | Indian BOM, consolidated contracts, Week 1–2 checklist |
| **Total Phase 0 Effort** | **8.00 h** | Matches 8-hour Phase 0 budget |

### 3.3 Joint-Approval Checklist (Person A + Person B Sync)

- [ ] Approve `vehicle_event_id` format (`evt_YYYYMMDD_HHMMSS_t<track_id>`) and bottom-center geofence anchor (`B0.1`).
- [ ] Approve ESP32 ADC1 GPIO assignment (GPIO 34) and 5 V rail sharing for SEN0189 (`B0.2`, `B0.4`).
- [ ] Approve packed binary ESP-NOW structs (`CMD_TRIGGER` 56 B, `MSG_ACK` 44 B, `MSG_TELEMETRY` 64 B) and Channel 1 (`B0.5`).
- [ ] Approve FastAPI + Supabase PostgreSQL + React/Vite shared stack (`B0.6`, `B0.7`).
- [ ] Confirm combined BOM (RPi 4 ownership & pH sensor cost) within ₹10,000–₹15,000 (`component_budget.md`).

---

## 4. Design Alternatives

- **Async PR Review vs. Live Sync:** Recommend a 30-minute live sync between Person A and Person B to close the 5 checklist items above in one pass before merging to `main`.

---

## 5. Justification

A structured 10-point handoff with explicit effort tracking and a 5-item joint-approval gate ensures clean horizontal integration and prevents premature coding before interfaces are locked.

---

## 6. Assumptions

- `git status` on `feat/phase-0-person-b` shows only the 12 files under `docs/phase_0/person_b/` and zero modifications to `main` or Person A files (verified via CLI check at handoff).

---

## 7. Dependencies

- **Person A:** Completes counterpart Phase 0 docs and reviews `interface_proposals.md`.

---

## 8. Risks and Limitations

- **Scope Creep:** Do not start Phase 1 coding until Person A signs off on the 5 joint-approval items above.

---

## 9. Acceptance Criteria

1. All 12 files exist under `docs/phase_0/person_b/` on `feat/phase-0-person-b`.
2. Every file contains all 10 mandatory sections.
3. `git status` confirms zero Person A files or `main` branch changes.

---

## 10. References

1. OutfallGuard Phase 0 Project Brief & Horizontal Split Specification (Person B 50% Ownership).
