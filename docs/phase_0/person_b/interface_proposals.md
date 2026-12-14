# Interface Proposals & Shared Architecture Decisions

> **Owner:** Person B | **Phase:** 0 (Research & Planning) | **Branch:** `feat/phase-0-person-b`
> **Status:** All contracts below are **`[DRAFT — PENDING JOINT APPROVAL]`** between Person A and Person B before Phase 1 implementation begins.

---

## 1. Purpose

This document consolidates every cross-boundary data, hardware, wireless, API, and UI contract proposed by **Person B** across Tasks `B0.1`–`B0.7`, alongside a **Shared Architecture Decisions Table** for joint sign-off with **Person A**.

---

## 2. Technical Requirements

| Requirement ID | Specification | Target |
| :--- | :--- | :--- |
| **TR-INT-01** | Single source of truth | All Person A $\leftrightarrow$ Person B interfaces explicitly versioned (`v1`) and labeled `[DRAFT — PENDING JOINT APPROVAL]` |
| **TR-INT-02** | Cross-layer ID consistency | `vehicle_event_id` (`evt_YYYYMMDD_HHMMSS_t<track_id>`) preserved end-to-end from Vision $\rightarrow$ ESP-NOW $\rightarrow$ Backend $\rightarrow$ UI |
| **TR-INT-03** | Hardware pin & rail safety | Explicit 5 V / 3.3 V separation and ESP32 ADC1 assignment agreed before wiring |
| **TR-INT-04** | ESP-NOW payload compliance | All binary RF structs strictly $\le 250\text{ bytes}$ (max 64 B) |

---

## 3. Proposed Approach

### 3.1 Consolidated Draft Contracts `[DRAFT — PENDING JOINT APPROVAL]`

#### Contract 1: Vision Detection $\rightarrow$ Tracking & Dwell (`B0.1`)
- **Producer:** Person A (YOLO + OpenCV Geofence) $\rightarrow$ **Consumer:** Person B (ByteTrack + Dwell State Machine).
- **Input JSON:** `frame_id`, `timestamp_monotonic_s`, `timestamp_utc`, `image_width`, `image_height`, `detections[]` (`det_idx`, `class_id`, `class_name`, `confidence`, `bbox_xyxy`, `in_geofence` using bottom-center anchor).
- **Output JSON (`trigger_events[]`):** `event_id` (`evt_YYYYMMDD_HHMMSS_t<track_id>`), `track_id`, `class_name`, `dwell_seconds`, `trigger_timestamp_utc`, `snapshot_ref`.

#### Contract 2: SEN0189 Turbidity $\leftrightarrow$ Water-Node Electronics (`B0.2`, `B0.4`)
- **Power Rail:** Person A supplies regulated **$5.0\text{ V} \pm 0.1\text{ V}$** to SEN0189.
- **Signal Conditioning:** $10\text{ k}\Omega$ (top) / $20\text{ k}\Omega$ (bottom) divider + $0.1\ \mu\text{F}$ cap scales $0\text{–}4.5\text{ V}$ to **$0\text{–}3.00\text{ V}$** into an **ESP32 ADC1 pin** (proposed **GPIO 34**, input-only, Wi-Fi-safe).
- **Pump Control Boundary:** Person A's MOSFET driver executes Person B's 3-stage timing sequence (15–20 s line purge $\rightarrow$ timed sample fill $\rightarrow$ 15 s air purge) with a 270 s hard watchdog.

#### Contract 3: ESP-NOW Wireless Bridge (`B0.5`)
- **Producer:** Person A (ESP32 TX) $\leftrightarrow$ **Consumer:** Person B (ESP32 RX).
- **RF Settings:** Fixed Wi-Fi Channel (proposed **Channel 1**), paired unicast MACs, packed little-endian structs (`__attribute__((packed))`), CRC-16/CCITT.
- **Packets:**
  - `CMD_TRIGGER` (TX $\rightarrow$ RX): **56 bytes** (`magic=0x4F47`, `version=1`, `msg_type`, `seq_num`, `timestamp_utc`, `vehicle_event_id[32]`, `dwell_sec_x10`, `flags`, `crc16`).
  - `MSG_ACK` (RX $\rightarrow$ TX): **44 bytes** (`ack_seq_num`, `vehicle_event_id[32]`, `status_code`: `0=ACCEPTED, 1=DUPLICATE, 2=BUSY, 3=SAMPLER_FULL, 4=BAD_CRC`, `crc16`).
  - `MSG_TELEMETRY` (RX $\rightarrow$ TX): **64 bytes** (`vehicle_event_id[32]`, `turbidity_ntu_x10`, `turbidity_raw_mv`, `ph_x100`, `battery_mv`, `sample_status`, `sample_vol_ml`, `anomaly_flags`, `crc16`).

#### Contract 4: Backend REST API & Database (`B0.6`)
- **FK Chain:** `vehicle_events.vehicle_event_id` (Person A) $\leftarrow$ `water_measurements.vehicle_event_id` (Person B) $\leftarrow$ `physical_samples` (Person B).
- **Endpoints (Person B):**
  - `POST /api/v1/measurements` & `GET /api/v1/measurements`
  - `POST /api/v1/samples` & `PATCH /api/v1/samples/{sample_id}/custody`
- **Timestamps:** All timestamps stored and exchanged in **ISO-8601 UTC**.

#### Contract 5: Frontend Navigation & RBAC (`B0.7`)
- **Shared Shell:** Unified sidebar hosting Person A routes (`/live`, `/ph`, `/geofence`, `/reports`) and Person B routes (`/events`, `/turbidity`, `/sampling`, `/alerts`).
- **Safety Lock:** Manual sampling button requires `Operator`/`Admin` role + 2-step confirmation modal.

### 3.2 Shared Architecture & Tech-Stack Recommendations (Joint Decisions Table)

| Decision Area | Person B Proposal | Alternative | Status |
| :--- | :--- | :--- | :--- |
| **Edge Tracker** | ByteTrack (Kalman + 2-stage IoU) | OC-SORT | `[DRAFT — PENDING JOINT APPROVAL]` |
| **Geofence Anchor** | Bottom-center of `bbox_xyxy` | Bbox centroid | `[DRAFT — PENDING JOINT APPROVAL]` |
| **ESP-NOW Payload** | Packed binary structs (44–64 B) | Compact JSON | `[DRAFT — PENDING JOINT APPROVAL]` |
| **Water-Node Power Mode** | Always-Awake (Phase 1) $\rightarrow$ Periodic Listen (Phase 2) | External RF wake | `[DRAFT — PENDING JOINT APPROVAL]` |
| **Backend Framework** | Python **FastAPI** + Pydantic | Node.js Express | `[DRAFT — PENDING JOINT APPROVAL]` |
| **Cloud Database** | **Supabase PostgreSQL** (500 MB free) | Neon / SQLite | `[DRAFT — PENDING JOINT APPROVAL]` |
| **Frontend Framework** | **React + Vite** + Recharts (Vercel) | Next.js | `[DRAFT — PENDING JOINT APPROVAL]` |

---

## 4. Design Alternatives

- **Monorepo vs. Multi-Repo:** Keep a single Git monorepo (`edge/`, `firmware/`, `backend/`, `frontend/`) with clear Person A / Person B module folders rather than separate repositories, simplifying shared schema headers and CI.

---

## 5. Justification

Consolidating every cross-team contract into one reviewable document prevents integration surprises in Week 3–4 (such as mismatched `vehicle_event_id` formats, ADC2 Wi-Fi conflicts, or struct-padding bugs).

---

## 6. Assumptions

- Both Person A and Person B will review and sign off on this document before writing Phase 1 production code.
- Any post-approval schema change requires updating this file via PR and notifying the other team member.

---

## 7. Dependencies

- **Person A:** Review and approve/counter-propose each item in Section 3.1 and Section 3.2.
- **Person B (`B0.1`–`B0.7`):** Source specifications for all contracts listed above.

---

## 8. Risks and Limitations

- **Implicit Assumptions:** If either partner changes a field name (e.g., `event_id` vs. `vehicle_event_id`) without updating this contract, end-to-end integration will break.

---

## 9. Acceptance Criteria

1. Every draft contract from `B0.1`–`B0.7` is represented and labeled `[DRAFT — PENDING JOINT APPROVAL]`.
2. Person A and Person B hold a 30-minute Phase 0 sync to mark all rows in Section 3.2 `APPROVED` before starting Phase 1.

---

## 10. References

1. Internal Phase 0 Docs: `vision_research.md`, `water_sensing.md`, `robotics_design.md`, `hardware_requirements.md`, `wireless_receiver.md`, `backend_database.md`, `frontend_cloud.md`.
