# Task B0.8 — Testing, Risks & Ethics: QA Plan, Evidence Integrity & Safety

> **Owner:** Person B | **Phase:** 0 (Research & Planning) | **Branch:** `feat/phase-0-person-b`
> **Scope Boundary:** Person B owns tracking/dwell-time testing, turbidity calibration testing, wireless reliability testing, SHA-256 evidence hashing, privacy/license-plate ethics, and water/electrical safety. Person A owns YOLO detection testing, pH calibration testing, and API/auth security.

---

## 1. Purpose

This document establishes the **Phase 1–2 verification and acceptance test plan**, **cryptographic evidence integrity workflow (SHA-256)**, **data-privacy/ethical guardrails**, and **physical electrical/water safety protocols** for **OutfallGuard**.

---

## 2. Technical Requirements

| Requirement ID | Specification | Target |
| :--- | :--- | :--- |
| **TR-QA-01** | Vision tracking QA | Benchmark MOTA $\ge 70\%$, IDF1 $\ge 75\%$, dwell error $\le \pm 2\text{ s}$, 0 false triggers on $< 15\text{ s}$ passes |
| **TR-QA-02** | Turbidity QA | Multi-point calibration repeatability $\le \pm 10\%$ FS; bubble/noise spike rejection verified |
| **TR-QA-03** | Wireless QA | ESP-NOW PDR $\ge 95\%$ at $30\text{ m}$ with retries; 100% duplicate/corrupt-CRC rejection |
| **TR-QA-04** | Evidence integrity | Compute SHA-256 hash over event snapshot + measurement JSON + sample metadata |
| **TR-QA-05** | Privacy & ethics | Minimize bystander/license-plate exposure; no automated accusation of illegal discharge |
| **TR-QA-06** | Electrical & water safety | Fused 12 V battery, dry/wet isolation, PPE & safe handling of unknown outfall water |

---

## 3. Proposed Approach

### 3.1 Mock & Bench Test Plans (Person B Scope)

| Test ID | Subsystem | Test Method (Mock / Bench) | Pass Criteria |
| :--- | :--- | :--- | :--- |
| **TEST-B1** | ByteTrack + Dwell (`B0.1`) | Replay 3 mock detection JSON streams: (a) 8 s drive-by, (b) 35 s stop, (c) 35 s stop with 3 s occlusion | (a) 0 triggers; (b) 1 trigger at $35 \pm 2\text{ s}$; (c) 1 trigger, no ID reset |
| **TEST-B2** | SEN0189 Divider & Cal (`B0.2`) | Sweep 0–4.5 V bench voltage; test 5 reference suspensions (0–1000 NTU) in shrouded beaker | $V_{\text{ADC}} \le 3.05\text{ V}$; monotonic NTU curve within $\pm 10\%$ repeatability |
| **TEST-B3** | Plume & Bubble Rejection (`B0.2`) | Inject air bubbles for 5 s (must NOT trigger), then inject clay plume (MUST trigger) | 0 bubble false alarms; plume anomaly flagged within $\le 15\text{ s}$ |
| **TEST-B4** | Peristaltic Flow & Purge (`B0.3`) | Measure pumped volume over 60 s, 120 s, 180 s at $1.5\text{ m}$ vertical lift | Flow rate within $\pm 10\%$ of calibrated target; zero leaks at bulkhead |
| **TEST-B5** | ESP-NOW Receiver (`B0.5`) | Mock TX sends 200 packets at 10 m / 30 m + injects 10 bad-CRC & 10 duplicate `seq_num` | PDR $\ge 95\%$ at 30 m; 10/10 bad-CRC & 10/10 duplicates rejected |

### 3.2 Evidence Integrity: SHA-256 Hashing Workflow

To ensure college-project evidence cannot be silently altered after capture:
1. When a trigger event completes (`vehicle_event` + `measurement` + `sample`), the backend serializes a **canonical JSON manifest** (sorted keys, UTF-8, no whitespace) containing:
   - `vehicle_event_id`, `trigger_timestamp_utc`, `dwell_seconds`
   - `snapshot_sha256` (hash of the raw IR frame JPEG)
   - `measurement_id`, `turbidity_ntu`, `turbidity_raw_mv`, `ph_value`
   - `sample_id`, `bottle_qr_code`
2. Compute `sha256_evidence_hash = SHA256(canonical_manifest)` and store it on `physical_samples` and in the downloadable report.
3. Any tampering with the snapshot, NTU reading, or timestamp invalidates the SHA-256 verification check.

### 3.3 Privacy, License-Plate & Regulatory Ethics

- **Data Minimization:** OutfallGuard monitors *public/industrial outfall access zones* for vehicle dwell behavior, not personal identities.
- **License-Plate & Bystander Privacy:**
  - Operating at $640 \times 480$ monochrome IR from $10\text{–}20\text{ m}$ naturally limits facial/plate legibility; additionally, **do not run ANPR/OCR** on plates, and apply optional Gaussian blur to non-ROI regions or pedestrians if captured.
  - Enforce retention limits (e.g., auto-purge non-event raw frames immediately; retain event snapshots only for authorized review).
- **Evidentiary & Regulatory Guardrail:**
  - Dashboard, Telegram alerts, and reports must label events as **"Suspicious Vehicle Dwell + Water Anomaly Detected — Requires Human/Lab Verification"**.
  - **Never** claim that turbidity or pH alone proves illegal industrial discharge, and **never** hardcode unverified statutory limits as confirmed legal thresholds.

### 3.4 Electrical & Water Handling Safety

- **Electrical:**
  - Install an inline **3 A or 5 A blade fuse** on the 12 V battery positive lead before any buck converter or pump driver.
  - Disconnect battery before modifying wiring; verify polarity with a multimeter before powering ESP32/SEN0189.
  - Use waterproof enclosures (IP65/IP67) and keep all AC mains (if used on RPi pole) behind an RCD/GFCI-protected adapter.
- **Water / Chemical:**
  - Treat unknown outfall water as potentially hazardous: wear **nitrile gloves and safety glasses** during field installation, strainer cleaning, and bottle retrieval.
  - Perform all Phase 1 bench calibration using **safe, non-toxic proxies** (clean tap water, food-grade clay/kaolin, dilute vinegar/baking soda)—never actual industrial effluent in a college lab without EHS approval.

---

## 4. Design Alternatives

| Aspect | Alternative | Trade-Off | Verdict |
| :--- | :--- | :--- | :--- |
| **Integrity** | SHA-256 manifest hash vs. Blockchain/anchoring | Blockchain adds unnecessary complexity and cost for a 10-week college project | **SHA-256 canonical manifest** |
| **Privacy** | Edge frame retention vs. Trigger-only snapshot | Continuous video recording creates massive storage & privacy liability | **Trigger-only snapshot + 0 s non-event retention** |

---

## 5. Justification

Combining objective quantitative test criteria (`TEST-B1`–`TEST-B5`), lightweight SHA-256 hashing, strict privacy minimization, and safe bench proxies ensures the project is technically rigorous, ethically responsible, and safe for two students to build and demonstrate.

---

## 6. Assumptions

- Bench testing in Phase 1 uses simulated/safe water suspensions and recorded/synthetic nighttime video before any field deployment.
- Field deployment (if performed) is conducted with faculty/campus permission and appropriate PPE.

---

## 7. Dependencies

- **Person A (QA & Security):** Integrates YOLO detection tests, pH calibration tests, and HTTPS/JWT API security alongside Person B's test suite.
- **Person B (`B0.1`–`B0.7`):** All subsystem designs feed directly into `TEST-B1`–`TEST-B5`.

---

## 8. Risks and Limitations

- **Simulation vs. Field Gap:** Bucket tests and recorded clips cannot replicate every real-world variable (heavy rain, wind-blown debris, extreme biofouling); Phase 2 field dry-runs must be budgeted.
- **SHA-256 Scope:** Hashing proves integrity *from the moment the backend/edge creates the manifest*, not physical chain-of-custody before the bottle is sealed (which relies on physical tamper-evident bottle seals).

---

## 9. Acceptance Criteria

1. All 5 Person B test cases (`TEST-B1`–`TEST-B5`) have explicit inputs, procedures, and quantitative pass/fail thresholds.
2. SHA-256 canonical manifest fields are defined and linked to `backend_database.md`.
3. Privacy/regulatory guardrails and electrical/water PPE safety rules are documented.

---

## 10. References

1. NIST FIPS 180-4. *Secure Hash Standard (SHS — SHA-256)*.
2. ACM Code of Ethics and Professional Conduct (Privacy, Data Minimization, and Public Safety).
