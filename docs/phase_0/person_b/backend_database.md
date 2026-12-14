# Task B0.6 — Backend & Database: Water/Turbidity APIs, Sample Metadata & ER Model

> **Owner:** Person B | **Phase:** 0 (Research & Planning) | **Branch:** `feat/phase-0-person-b`
> **Scope Boundary:** Person B owns water/turbidity measurement APIs, physical sample metadata schemas, database ER relationships (`vehicle_event_id` $\rightarrow$ `measurement_id` $\rightarrow$ `sample_id`), validation rules, and alert retry logic. Person A owns the vehicle event ingestion API, pH-specific fields/endpoints, and consolidated evidence report generator.

---

## 1. Purpose

This document defines the RESTful JSON API contracts, relational database schema, entity-relationship (ER) model, input validation rules, and alert-delivery retry logic for **OutfallGuard**'s water-sensing and physical-sampling backend services.

---

## 2. Technical Requirements

| Requirement ID | Specification | Target |
| :--- | :--- | :--- |
| **TR-BE-01** | API style & stack | REST/JSON over HTTPS (FastAPI / Python or Node.js Express — proposed FastAPI) |
| **TR-BE-02** | Relational integrity | Strict foreign-key linkage: `vehicle_events` $\rightarrow$ `water_measurements` $\rightarrow$ `physical_samples` |
| **TR-BE-03** | ID consistency | `vehicle_event_id` must match `vision_research.md` (`evt_YYYYMMDD_HHMMSS_t<id>`) |
| **TR-BE-04** | Measurement auditability | Store both `turbidity_ntu` and `turbidity_raw_mv` plus `calibration_version` |
| **TR-BE-05** | Alert reliability | Exponential backoff retry queue for Telegram Bot API failures (network/429/5xx) |
| **TR-BE-06** | Evidence guardrail | Database/API statuses must represent *anomalies* and *sample custody*, never automated legal guilt |

---

## 3. Proposed Approach

### 3.1 Entity-Relationship (ER) Model `[DRAFT — PENDING JOINT APPROVAL]`

```text
+--------------------------+       1 : N       +-----------------------------+
|  vehicle_events (Pers A) |<------------------|  water_measurements (Pers B)|
+--------------------------+                   +-----------------------------+
| PK vehicle_event_id      |                   | PK measurement_id (UUID)    |
|    track_id              |                   | FK vehicle_event_id (NULL)* |
|    class_name            |                   |    node_id                  |
|    dwell_seconds         |                   |    measured_at_utc          |
|    snapshot_url          |                   |    turbidity_ntu            |
|    created_at_utc        |                   |    turbidity_raw_mv         |
+--------------------------+                   |    ph_value (Person A)      |
             |                                 |    turbidity_anomaly (bool) |
             | 1 : 0..1                        |    calibration_version      |
             v                                 +-----------------------------+
+--------------------------+                                 ^
| physical_samples (Pers B)|                                 | 0..1 : 1
+--------------------------+---------------------------------+
| PK sample_id (UUID)      |
| FK vehicle_event_id      |
| FK measurement_id        |
|    bottle_qr_code (UNQ)  |
|    target_volume_ml      |
|    actual_volume_ml      |
|    custody_status        |  (COLLECTED | IN_TRANSIT | LAB_RECEIVED | ARCHIVED)
|    seal_intact (bool)    |
|    sha256_evidence_hash  |
|    collected_at_utc      |
+--------------------------+
```
*\*Note: `vehicle_event_id` on `water_measurements` is nullable so periodic baseline/background readings (not tied to a truck dwell event) can be stored in the same time-series table.*

### 3.2 REST/JSON API Endpoints `[DRAFT — PENDING JOINT APPROVAL]`

#### 1. `POST /api/v1/measurements` (Ingest Water Measurement)
**Request Payload:**
```json
{
  "node_id": "water-node-01",
  "vehicle_event_id": "evt_20261214_042021_t12",
  "measured_at_utc": "2026-12-14T04:20:38Z",
  "turbidity_ntu": 142.5,
  "turbidity_raw_mv": 3410,
  "ph_value": 7.15,
  "turbidity_anomaly": true,
  "battery_mv": 11850,
  "calibration_version": "cal_2026_12_v1"
}
```
**Response (`201 Created`):**
```json
{
  "measurement_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "vehicle_event_id": "evt_20261214_042021_t12",
  "status": "stored"
}
```

#### 2. `GET /api/v1/measurements?node_id=...&from=...&to=...&limit=200`
Returns time-series turbidity/pH points for dashboard charts (`frontend_cloud.md`).

#### 3. `POST /api/v1/samples` (Register Physical Sample Collection)
**Request Payload:**
```json
{
  "vehicle_event_id": "evt_20261214_042021_t12",
  "measurement_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "bottle_qr_code": "OG-SITE01-B004",
  "target_volume_ml": 300,
  "actual_volume_ml": 295,
  "sample_status": "COLLECTED",
  "collected_at_utc": "2026-12-14T04:24:10Z"
}
```

#### 4. `PATCH /api/v1/samples/{sample_id}/custody` (Update Chain-of-Custody)
Allows an authenticated operator to update `custody_status` (`IN_TRANSIT`, `LAB_RECEIVED`, `ARCHIVED`), `seal_intact`, `operator_name`, and `notes`.

### 3.3 Validation Rules

- `turbidity_ntu`: float, bounded $[0.0, 3000.0]$; reject negative values (`422 Unprocessable Entity`).
- `turbidity_raw_mv`: integer, bounded $[0, 5000]$.
- `measured_at_utc`: ISO-8601 UTC timestamp; reject timestamps $> 5\text{ min}$ in the future.
- `vehicle_event_id`: if non-null, must match regex `^evt_\d{8}_\d{6}_t\d+$` and exist in `vehicle_events` (or return `404` / queue orphan if RPi upload is slightly delayed).
- `actual_volume_ml`: integer, bounded $[0, 550]$ (500 mL bottle max).

### 3.4 Alert Retry Logic (Telegram / Notification Worker)

1. When a `vehicle_event` + `turbidity_anomaly` or `sample_collected` occurs, enqueue an `alert_jobs` row (`status = PENDING`, `attempts = 0`).
2. Worker dispatches via Telegram Bot API.
3. **Retry Policy:** On HTTP `429` (rate limit) or `5xx`/network timeout, retry with exponential backoff: **$10\text{ s} \rightarrow 30\text{ s} \rightarrow 90\text{ s} \rightarrow 300\text{ s}$** (max 5 attempts).
4. After 5 failed attempts, mark `status = FAILED_PERMANENT` and surface a warning banner in the dashboard's Alert History (`frontend_cloud.md`).

---

## 4. Design Alternatives

| Aspect | Alternative | Trade-Off | Verdict |
| :--- | :--- | :--- | :--- |
| **Backend Framework** | FastAPI (Python) vs. Express (Node.js) | FastAPI gives automatic OpenAPI/Swagger docs, Pydantic validation, and shares Python ecosystem with RPi/ML | **Recommended: FastAPI** |
| **Database** | PostgreSQL (Supabase/Neon) vs. SQLite | SQLite is great for single-node local dev; PostgreSQL handles concurrent cloud writes & time-series indexing better | **PostgreSQL (cloud)**; SQLite for local unit tests |

---

## 5. Justification

Separating `water_measurements` (high-frequency time-series) from `physical_samples` (low-frequency chain-of-custody records) while linking both to `vehicle_event_id` keeps queries fast, prevents schema bloat, and preserves a clear audit trail from camera trigger to physical bottle.

---

## 6. Assumptions

- Person A's `vehicle_events` ingestion endpoint creates the `vehicle_event_id` record before (or within seconds of) the water node's `water_measurements` upload.
- All timestamps across RPi 4, ESP32 (via RPi epoch sync), and backend are normalized to **UTC**.

---

## 7. Dependencies

- **Person A (Backend):** `vehicle_events` table primary key (`vehicle_event_id`), authentication middleware, and consolidated evidence report generator.
- **Person B (`B0.5`):** `MSG_TELEMETRY` payload fields (`turbidity_ntu_x10`, `turbidity_raw_mv`, `sample_vol_ml`).
- **Person B (`B0.7`):** Dashboard views consuming `GET /api/v1/measurements`, `/samples`, and `/alerts`.

---

## 8. Risks and Limitations

- **Out-of-Order Uploads:** If the water node uploads `measurement` via RPi before the `vehicle_event` HTTP POST finishes, a strict SQL foreign key will fail; *mitigation:* RPi edge uploader posts `vehicle_event` first and awaits `201 Created`, or backend supports a 60 s deferred-link grace buffer.
- **Clock Drift:** ESP32 has no battery-backed RTC; timestamps are stamped by the RPi 4 gateway or backend `received_at_utc` if `timestamp_utc` is unsynced.

---

## 9. Acceptance Criteria

1. OpenAPI-style JSON request/response schemas for `/measurements` and `/samples` are documented and aligned with `vision_research.md` (`vehicle_event_id`).
2. ER diagram clearly shows `vehicle_event_id` $\rightarrow$ `measurement_id` $\rightarrow$ `sample_id` cardinality and nullable rules.
3. Validation bounds and 5-attempt exponential-backoff alert retry policy are specified.

---

## 10. References

1. Pydantic & FastAPI Documentation. *Data Validation and REST Schema Design*.
2. Telegram Bot API Documentation. *Rate Limits and Retry-After Handling*.
