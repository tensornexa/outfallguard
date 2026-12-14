# Task B0.7 — Frontend & Cloud: Dashboard Wireframes, Hosting & Storage

> **Owner:** Person B | **Phase:** 0 (Research & Planning) | **Branch:** `feat/phase-0-person-b`
> **Scope Boundary:** Person B owns Event History, Turbidity Charts, Sampling Status (with RBAC/confirmation safety locks), Alert History, shared navigation shell, cloud hosting, and sensor time-series storage. Person A owns Live Camera View, pH Charts, Polygon Geofence UI, and Evidence Report UI.

---

## 1. Purpose

This document defines the user-interface wireframes, interactive safety controls, cloud hosting architecture, and time-series storage plan for **OutfallGuard**'s web dashboard, ensuring Person A's and Person B's views integrate into a cohesive monitoring console within the ₹10,000–₹15,000 project budget (using free/student cloud tiers).

---

## 2. Technical Requirements

| Requirement ID | Specification | Target |
| :--- | :--- | :--- |
| **TR-FE-01** | Navigation integration | Unified sidebar/topbar linking Person A's views (Live, pH, Geofence, Reports) & Person B's views |
| **TR-FE-02** | Event History table | Filterable by date range, vehicle class, dwell duration, and anomaly/sample status |
| **TR-FE-03** | Turbidity Charts | Interactive time-series plot (1 h / 6 h / 24 h / 7 d) showing NTU, rolling baseline, and anomaly markers |
| **TR-FE-04** | Sampling Status & Safety | Display bottle fill/custody state; **RBAC + 2-step confirmation modal** for any manual pump trigger |
| **TR-FE-05** | Alert History | Log of dispatched Telegram alerts with delivery status (`SENT`, `RETRYING`, `FAILED_PERMANENT`) |
| **TR-FE-06** | Cloud hosting budget | ₹0/month (free/student tiers) for frontend, backend, and database during 8–10 week project |

---

## 3. Proposed Approach

### 3.1 Shared Navigation Architecture

```text
+-----------------------------------------------------------------------+
|  OutfallGuard  [Site: Outfall-01]   [Node: ONLINE]   [Role: Operator] |
+----------------+------------------------------------------------------+
| NAVIGATION     |  MAIN CONTENT AREA                                   |
| - Live View (A)|                                                      |
| - Event Hist(B)|  (Active Route Renders Here)                         |
| - Turbidity (B)|                                                      |
| - pH Monitor(A)|                                                      |
| - Sampling  (B)|                                                      |
| - Geofence  (A)|                                                      |
| - Alerts    (B)|                                                      |
| - Reports   (A)|                                                      |
+----------------+------------------------------------------------------+
```

### 3.2 Wireframes (Person B Views)

#### A. Vehicle Event History (`/events`)
```text
+-----------------------------------------------------------------------+
| Vehicle Event History        [Date: Last 24h v] [Status: All v]       |
+--------------------+--------+-------+----------+-----------+----------+
| Event ID           | Time   | Class | Dwell(s) | Turbidity | Sample   |
+--------------------+--------+-------+----------+-----------+----------+
| evt_20261214_0420..| 04:20  | truck | 35.4 s   | 142.5 NTU | COLLECTED|
| evt_20261214_0112..| 01:12  | van   | 31.0 s   |  18.2 NTU | SKIPPED  |
+--------------------+--------+-------+----------+-----------+----------+
```

#### B. Turbidity Charts (`/turbidity`)
```text
+-----------------------------------------------------------------------+
| Turbidity Monitoring (SEN0189)      [1h] [6h] [24h*] [7d]  [Raw mV:Off]|
|  NTU                                                                  |
|  200 |                         * (142.5 NTU - Anomaly Flag)           |
|  100 |                        / \                                     |
|   20 |_______________________/   \____... (Rolling Baseline ~18 NTU)  |
|      +------------------------------------------------------------> t |
|  Note: Elevated turbidity indicates physical plume; not proof of toxin|
+-----------------------------------------------------------------------+
```

#### C. Sampling Status & Safety-Locked Manual Control (`/sampling`)
```text
+-----------------------------------------------------------------------+
| Water Node Sampler Status: [READY / BOTTLE EMPTY]   Battery: 11.85 V  |
| Active Bottle QR: OG-SITE01-B004   |  Custody: COLLECTED (295 / 500mL)|
|                                                                       |
| [!] Manual Override (Admin/Operator Only):                            |
|     [ Trigger Manual Sample ] --> Opens 2-Step Confirmation Modal:    |
|     "Confirm Pump Run (300 mL)? Type 'SAMPLE' to unlock."            |
|     [ Reset Bottle Replaced ] --> Marks old bottle IN_TRANSIT         |
+-----------------------------------------------------------------------+
```
- **Safety Locks:**
  1. **RBAC:** `Viewer` role has read-only access; only `Operator` or `Admin` roles can trigger manual sampling or reset bottle state.
  2. **2-Step Confirmation:** Prevents accidental mobile taps from running the 12 V pump dry or overflowing a full bottle.
  3. **Cooldown & Full-Bottle Lockout:** Backend rejects manual trigger if `bottle_status == FULL` or `pump_cooldown_active == true`.

#### D. Alert History (`/alerts`)
Displays timestamp, channel (`Telegram`), linked `vehicle_event_id`, attempt count (e.g., `1/5`), and delivery status (`SENT`, `RETRYING`, `FAILED_PERMANENT`) with a manual `[Retry Now]` button for failed alerts.

### 3.3 Cloud Hosting & Time-Series Storage Plan

| Layer | Proposed Free-Tier Service | Justification |
| :--- | :--- | :--- |
| **Frontend Hosting** | **Vercel** or **Cloudflare Pages** (React / Next.js or Vite) | Zero-cost HTTPS, automatic GitHub CI/CD previews, global CDN |
| **Backend API** | **Render** (Free Web Service) or **Railway** (Student tier) | Easy Python FastAPI deployment; note Render free-tier cold-start (~30 s) |
| **Database & Time-Series** | **Supabase (PostgreSQL 500 MB free)** or **Neon** | Relational ER integrity + `BRIN`/B-tree index on `measured_at_utc` handles > 500k rows easily within 500 MB |

---

## 4. Design Alternatives

| Choice | Alternative | Trade-Off | Verdict |
| :--- | :--- | :--- | :--- |
| **React + Vite + Recharts** | Plain HTML/JS or Grafana | Grafana is fast for charts but poor for custom RBAC sampling workflows & QR custody forms | **React + Vite** (clean integration with Person A) |
| **PostgreSQL (Supabase)** | InfluxDB Cloud | InfluxDB excels at pure metrics but lacks foreign-key joins to `vehicle_events` and `physical_samples` | **PostgreSQL** (single unified DB) |

---

## 5. Justification

Using a single PostgreSQL database (Supabase/Neon) for both relational metadata and indexed time-series readings avoids maintaining two separate cloud databases, while Vercel/Render keep recurring cloud costs at **₹0** so the entire ₹10,000–₹15,000 budget goes to hardware.

---

## 6. Assumptions

- Person A and Person B agree on a shared frontend framework (e.g., React + Vite) and REST API base URL in `interface_proposals.md`.
- Internet connectivity at the RPi 4 edge node (4G/Wi-Fi hotspot) is available to push events to the cloud backend.

---

## 7. Dependencies

- **Person A (Frontend):** Shared auth/session context and navigation layout; Live Camera, pH, Geofence, and Report routes.
- **Person B (`B0.6`):** `/measurements`, `/samples`, and `/alerts` REST endpoints.

---

## 8. Risks and Limitations

- **Free-Tier Cold Starts:** Render free tier sleeps after 15 min inactivity, causing ~30 s delay on the first API request; *mitigation:* RPi uploader uses a 45 s HTTP timeout and local retry queue.
- **No Unverified Threshold Lines:** Turbidity charts plot the *rolling baseline* and *relative anomaly markers*, **not** unverified "legal pollution limit" horizontal lines.

---

## 9. Acceptance Criteria

1. Wireframes for all 4 Person B views (Event History, Turbidity Charts, Sampling Status, Alert History) and shared navigation are documented.
2. RBAC + 2-step confirmation safety lock for manual pump control is specified.
3. Free-tier cloud hosting and PostgreSQL time-series storage plan fits ₹0 recurring cost.

---

## 10. References

1. Supabase Documentation. *Free Plan Limits & PostgreSQL Time-Series Indexing*.
2. OWASP. *Broken Access Control (RBAC) & Critical Action Confirmation Guidelines*.
