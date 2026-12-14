# Phase 1 Tasks — Person B Week 1–2 Implementation Checklist

> **Owner:** Person B | **Phase:** 0 $\rightarrow$ 1 Transition Plan | **Branch:** `feat/phase-0-person-b`
> **Gate:** Do **not** begin these tasks until Phase 0 (`HANDOFF.md` + `interface_proposals.md`) is jointly approved with Person A.

---

## 1. Purpose

This document translates Person B's Phase 0 research (`B0.1`–`B0.8`) into a concrete, dependency-ordered **Week 1–2 Phase 1 execution checklist** so implementation can start immediately upon Phase 0 sign-off.

---

## 2. Technical Requirements

| Requirement ID | Specification | Target |
| :--- | :--- | :--- |
| **TR-P1-01** | Incremental verification | Every Week 1–2 deliverable must be unit-tested with mock inputs before Person A integration |
| **TR-P1-02** | Budget discipline | All hardware orders placed in Week 1 within `component_budget.md` limits |
| **TR-P1-03** | Contract adherence | Implement against approved schemas in `interface_proposals.md` |

---

## 3. Proposed Approach

### Week 1 Checklist (Procurement, Mock Harnesses & Core Modules)

- [ ] **P1-B1 (Procurement):** Jointly finalize BOM with Person A and order Person B hardware (`OV5647 IR-Cut`, `850nm IR`, `SEN0189`, `12V peristaltic pump`, `tubing/strainer/bottle`, `12V battery`, `IP65/67 enclosure`, `ESP32`).
- [ ] **P1-B2 (Vision — `B0.1`):** Implement Python ByteTrack wrapper + monotonic-clock dwell-time state machine (`OUTSIDE`/`DWELLING`/`GRACE_HOLD`/`TRIGGERED`/`COOLDOWN`).
- [ ] **P1-B3 (Vision Mock Test):** Run `TEST-B1` against 3 mock detection JSON streams (8 s pass, 35 s dwell, 35 s dwell + 3 s occlusion) and log MOTA/IDF1/dwell error.
- [ ] **P1-B4 (IoT — `B0.5`):** Implement ESP32 ESP-NOW receiver firmware (`CMD_TRIGGER`, `MSG_ACK`, `MSG_TELEMETRY`, CRC-16/CCITT, `seq_num` deduplication ring buffer, FreeRTOS queue) + mock TX sketch on a second ESP32.
- [ ] **P1-B5 (Backend — `B0.6`):** Stand up Supabase PostgreSQL tables (`water_measurements`, `physical_samples`) and FastAPI endpoints (`POST/GET /measurements`, `POST /samples`, `PATCH /samples/{id}/custody`) with Pydantic validation.

### Week 2 Checklist (Hardware Bench Tests, Robotics & Dashboard MVP)

- [ ] **P1-B6 (Water Sensing — `B0.2`):** Build $10\text{ k}\Omega / 20\text{ k}\Omega$ voltage divider + $0.1\ \mu\text{F}$ cap on breadboard; execute `TEST-B2` (voltage sweep) and 5-point turbidity calibration with opaque shroud; implement trimmed-median + EMA + baseline anomaly logic.
- [ ] **P1-B7 (Robotics — `B0.3`):** Assemble 12 V peristaltic pump, silicone tubing, SS strainer, and 500 mL HDPE bottle with overflow vent; run `TEST-B4` flow-rate calibration at $1.5\text{ m}$ head.
- [ ] **P1-B8 (Enclosure — `B0.4`):** Fit PG7/PG9 cable glands and dry/wet bulkhead divider into IP65/67 ABS box; verify 5 A fuse and star-grounding with Person A.
- [ ] **P1-B9 (Wireless Range — `B0.5`):** Execute `TEST-B5` (200-packet PDR test at 10 m and 30 m) with mock TX.
- [ ] **P1-B10 (Frontend — `B0.7`):** Scaffold React + Vite views for Event History (`/events`), Turbidity Charts (`/turbidity`), Sampling Status (`/sampling` with 2-step modal), and Alert History (`/alerts`) using mock/seeded API data.

---

## 4. Design Alternatives

- **Parallel vs. Sequential Hardware/Software:** Starting software modules (`P1-B2`–`P1-B5`) with mock data in Week 1 decouples Person B from Indian courier delivery times (3–6 days) for hardware.

---

## 5. Justification

Front-loading procurement and mock-driven software/firmware in Week 1 ensures that as soon as physical sensors and pumps arrive in Week 2, Person B can focus on physical calibration, fluidic testing, and Person A integration.

---

## 6. Assumptions

- Joint Phase 0 approval meeting with Person A completes before Week 1 Day 1.
- Hardware shipping to campus/home takes $\le 5\text{–}7$ days.

---

## 7. Dependencies

- **Person A:** Approves `interface_proposals.md`, provides shared repo folder structure, and coordinates 12 V pump driver wiring in Week 2.

---

## 8. Risks and Limitations

- **Shipping Delays:** If SEN0189 or pump delivery slips into Week 2, prioritize `P1-B2`, `P1-B4`, `P1-B5`, and `P1-B10` so schedule impact is zero.

---

## 9. Acceptance Criteria

1. All 10 Week 1–2 tasks map directly to `B0.1`–`B0.8` deliverables and `TEST-B1`–`TEST-B5`.
2. Clear dependency separation allows Person B to work independently during Week 1 using mock inputs.

---

## 10. References

1. OutfallGuard Phase 0 Deliverables (`B0.1`–`B0.8`, `component_budget.md`, `interface_proposals.md`).
