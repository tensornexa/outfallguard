# Task B0.3 — Robotics Design: Peristaltic Sampling Mechanism & Chain-of-Custody

> **Owner:** Person B | **Phase:** 0 (Research & Planning) | **Branch:** `feat/phase-0-person-b`
> **Scope Boundary:** Person B owns the peristaltic pump mechanical assembly, tubing, strainer, sample bottles, purge/anti-contamination sequence, waterproofing, and chain-of-custody metadata. Person A owns the MOSFET/relay pump driver circuit and firmware PWM/GPIO control.

---

## 1. Purpose

This document specifies the mechanical and fluidic design of **OutfallGuard**'s automated water-sampling subsystem. When triggered by a vehicle dwell event (and/or water anomaly), the subsystem must collect a physically uncontaminated, traceable **250–500 mL** water sample from the outfall stream and preserve sample integrity for laboratory or manual inspection.

---

## 2. Technical Requirements

| Requirement ID | Specification | Target |
| :--- | :--- | :--- |
| **TR-ROB-01** | Pump type & drive | 12 V DC peristaltic pump (self-priming, fluid contacts only internal silicone tubing) |
| **TR-ROB-02** | Sample volume | 250 mL to 500 mL per trigger event (configurable by pump run duration) |
| **TR-ROB-03** | Lift & flow rate | Self-prime up to $1.5\text{–}2.0\text{ m}$ vertical head; flow rate $\approx 80\text{–}150\text{ mL/min}$ (sample fill in $\sim 2\text{–}4\text{ min}$) |
| **TR-ROB-04** | Cross-contamination | Zero fluid contact with pump gears/housing; mandatory pre-sample line purge |
| **TR-ROB-05** | Sample containment | Food-grade/chemical-resistant HDPE or borosilicate bottle (500 mL) with overflow protection |
| **TR-ROB-06** | Chain-of-custody | Unique `sample_id` linking physical bottle QR/label to UTC timestamp, GPS/site ID, and `vehicle_event_id` |

---

## 3. Proposed Approach

### 3.1 Mechanical Assembly & Fluidic Path

1. **Peristaltic Pump Selection:**
   - 12 V DC high-flow peristaltic dosing pump (e.g., Kamoer / generic 12 V 3-roller peristaltic head with $4\text{ mm ID} \times 6\text{ mm OD}$ or $6.4\text{ mm ID} \times 9.6\text{ mm OD}$ tubing).
   - **Why Peristaltic:** Fluid never touches metallic impellers, seals, or lubricants—eliminating pump-induced contamination and allowing dry-running during line purging.
2. **Tubing:**
   - **Food-grade platinum-cured silicone tubing** (inert to dilute acids/bases, flexible for roller compression).
   - Keep suction line length $\le 2.5\text{ m}$ and discharge line $\le 0.5\text{ m}$ to minimize dead volume ($\approx 12\text{ mL/m}$ for 4 mm ID) and head loss.
3. **Intake Strainer Placement:**
   - Stainless-steel (SS304/316) or nylon mesh strainer ($1\text{–}2\text{ mm}$ aperture) weighted with a non-reactive sleeve so it remains submerged $5\text{–}15\text{ cm}$ below the water surface, clear of bottom silt/sludge and surface scum.
   - Mounted adjacent to the turbidity/pH sensor shroud so sampled water matches sensor readings.
4. **Sample Bottle Design (Single-Bottle MVP + Optional Multi-Bottle Upgrade):**
   - **Phase 1 MVP:** Single **500 mL wide-mouth HDPE bottle** housed inside a latched, shaded compartment of the water-node enclosure.
   - **Overflow / Venting:** Dual-port cap—one bulkhead fitting for sample inlet, one filtered air-vent / overflow return tube routed outside the enclosure so electronics stay dry if overfilled.

### 3.2 Anti-Contamination Sampling Sequence

To prevent stagnant water from the previous event from contaminating a new sample, Person A's pump firmware will execute the following 3-stage sequence (`[DRAFT — PENDING JOINT APPROVAL]`):

1. **Stage 1 — Line Purge (Pre-Flush, ~15–20 s):**
   - Pump runs forward to flush $3\times$ the suction-line dead volume ($\sim 40\text{–}60\text{ mL}$) through a **3-way diverter/bypass** (or manual-reset waste port in MVP; if using a 2-way direct-to-bottle MVP, see *Risks*—a simple 12 V 3-way pinch/solenoid valve or T-diverter to waste is strongly recommended for true pre-purge).
2. **Stage 2 — Sample Collection (~150–240 s for 300 mL):**
   - Pump fills the 500 mL bottle to target volume (calibrated via timed flow rate $\text{mL/s}$, verified by optional float/level switch or overflow tube).
3. **Stage 3 — Air Purge (Post-Flush, ~15 s):**
   - Lift/clear or reverse-run pump briefly (if intake is above water or via air-bleed) to evacuate standing water from the tubing, preventing biofilm growth and freezing/stagnation between events.

### 3.3 Conceptual Fluidic & Mechanical Diagram

```text
  [ Outfall Stream ]
          |
   (SS Mesh Strainer)  <-- Weighted, 5-15 cm below surface, next to SEN0189
          |
          |  Food-grade Silicone Suction Line (<= 2.5 m)
          v
  +-----------------------+
  |  12V Peristaltic Pump |  <-- Controlled by Person A's MOSFET driver
  +-----------------------+
          |
          v
  [ Optional 3-Way Valve ] ---> (Waste / Pre-Purge Drain)
          |
          |  Sample Inlet
          v
  +-----------------------+
  |  500 mL HDPE Bottle   |  <-- QR Label + Tamper-evident cap
  |  (Overflow Vent Port) |---> (External Drain)
  +-----------------------+
```

### 3.4 Waterproofing & Field Hygiene

- Pump head mounted on a splash-proof bulkhead **physically separated** from the upper dry electronics bay (gasketed divider + drip loop on all wires).
- Tubing replaced or flushed with distilled water + dilute detergent after every field deployment.

### 3.5 Chain-of-Custody & Sample Identification

Each sample bottle is pre-labeled with a **waterproof QR code** encoding a human-readable `sample_label` (e.g., `OG-SITE01-B004`). When a sampling cycle completes:
1. Backend generates a `sample_id` (UUID) linked to `vehicle_event_id` and `measurement_id`.
2. Operator scans/enters the bottle's QR code in the dashboard when retrieving the bottle, recording `collected_by`, `retrieval_timestamp_utc`, `seal_intact` (boolean), and `sha256_evidence_hash` of the associated event package.

---

## 4. Design Alternatives

| Design Choice | Pros | Cons | Verdict |
| :--- | :--- | :--- | :--- |
| **Single-Bottle 500 mL + 12 V Peristaltic Pump** | Simple, low cost (~₹1,200 total), fits budget and 8–10 week timeline | Captures 1 event per field visit before manual bottle swap | **Selected for MVP** |
| **Multi-Bottle Rotary Carousel (4–8 bottles)** | Captures multiple events unattended | High mechanical complexity, stepper + indexing sensors, exceeds budget | Deferred to future work |
| **Submersible Bilge/Centrifugal Pump** | High flow rate | Fluid contacts impeller/lubricants (contamination), cannot dry-run, poor lift | Rejected |

---

## 5. Justification

A 12 V peristaltic pump with food-grade silicone tubing is the industry-standard principle for environmental autosamplers (e.g., ISCO-style samplers) because it isolates the sample from mechanical parts and is self-priming. Limiting the MVP to a single 500 mL bottle keeps mechanics reliable within the 8–10 week schedule and ₹10,000–₹15,000 budget.

---

## 6. Assumptions

- Water node is mounted within **1.5 m vertical lift** of the outfall water surface.
- Person A's 12 V pump driver supports continuous run durations of up to 4 minutes without overheating (adequate MOSFET $R_{\text{DS(on)}}$ and flyback diode).
- A field operator retrieves and replaces the sample bottle after an alert-confirmed sampling event.

---

## 7. Dependencies

- **Person A (Electronics/Firmware):** 12 V MOSFET/relay driver, pump run-time firmware state machine, and optional float-switch input.
- **Person B (Hardware — `B0.4`):** 12 V battery sizing capable of supplying pump surge/run current ($\sim 1.5\text{–}3\text{ A}$ for 3–4 min).
- **Person B (Backend — `B0.6`):** Sample metadata schema (`sample_id`, `bottle_qr_code`, `custody_status`).

---

## 8. Risks and Limitations

- **Intake Clogging:** Heavy industrial/stormwater debris can block the strainer; mitigated by a $1\text{–}2\text{ mm}$ mesh strainer and monitoring pump runtime/flow.
- **No Pre-Purge Bypass in Minimal MVP:** Without a 3-way diverter valve, initial stagnant line water ($\sim 30\text{ mL}$) enters the sample bottle; *recommendation:* include a low-cost 12 V 3-way solenoid/pinch valve (~₹350–₹500) if budget allows, or document the $30\text{ mL}$ dead-volume dilution ratio.
- **Single-Event Capacity:** Once the 500 mL bottle is full, subsequent triggers must be locked out (`SAMPLER_FULL`) until operator reset.

---

## 9. Acceptance Criteria

1. Complete mechanical BOM (pump, tubing, strainer, bottle, fittings) fits within `component_budget.md`.
2. Pump flow-rate calibration procedure (mL/s at 12 V and $1.5\text{ m}$ head) is defined for Phase 1 testing.
3. Chain-of-custody metadata workflow (`sample_id` $\leftrightarrow$ QR label $\leftrightarrow$ `vehicle_event_id`) is documented and aligned with `backend_database.md`.

---

## 10. References

1. US EPA. *NPDES Compliance Inspection Manual — Chapter 5: Sampling* (Peristaltic & composite/grab sampling principles).
2. Cole-Parmer. *Chemical Compatibility & Tubing Selection Guide for Silicone Peristaltic Tubing*.
