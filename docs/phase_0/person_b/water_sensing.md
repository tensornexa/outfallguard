# Task B0.2 — Water Sensing: Turbidity Sensor Research & Calibration Plan

> **Owner:** Person B | **Phase:** 0 (Research & Planning) | **Branch:** `feat/phase-0-person-b`
> **Scope Boundary:** Person B owns turbidity sensor research, signal conditioning, calibration, and anomaly detection. Person A owns the pH sensor and shared ESP32/ADC PCB wiring.
> **Guardrail:** Elevated turbidity (or pH shift) alone does **not** prove illegal industrial discharge; it serves only as a physical water-column anomaly indicator that triggers physical sampling and human review.

---

## 1. Purpose

This document defines the sensing physics, analog signal-conditioning hardware requirements, calibration methodology, noise-filtering pipeline, and anomaly-detection logic for the **OutfallGuard** water-node turbidity subsystem using the **DFRobot SEN0189** (or compatible optical turbidity sensor) interfaced with an ESP32.

---

## 2. Technical Requirements

| Requirement ID | Specification | Target |
| :--- | :--- | :--- |
| **TR-WAT-01** | Sensor supply voltage | $5.0\text{ V DC}$ regulated (DFRobot SEN0189 specification) |
| **TR-WAT-02** | Analog output range | $0\text{–}4.5\text{ V}$ (at $5\text{ V}$ supply); must be stepped down to $\le 3.3\text{ V}$ for ESP32 ADC |
| **TR-WAT-03** | Measurement range | $0\text{–}1000\text{ NTU}$ qualitative/semi-quantitative screening range (sensor nominal $0\text{–}3000\text{ NTU}$ non-linear) |
| **TR-WAT-04** | Sampling cadence | 1 Hz raw ADC burst (e.g., 10–20 samples averaged) during active monitoring; 0.1 Hz or event-triggered |
| **TR-WAT-05** | Noise & spike rejection | Reject transient bubble/debris spikes via median + moving-average filtering |
| **TR-WAT-06** | Anomaly detection | Detect significant relative turbidity rise ($\Delta\text{NTU}$ / Z-score above rolling baseline) without relying on unverified regulatory limits |

---

## 3. Proposed Approach

### 3.1 Optical Sensing Principles: Nephelometric vs. Attenuation

- **Nephelometric (90° Side-Scatter, ISO 7027 / EPA 180.1):** Measures light scattered at $90^\circ$ to the incident beam. High sensitivity at low turbidity ($0\text{–}40\text{ NTU}$), standard for laboratory/regulatory instruments.
- **Optical Attenuation / Transmission (180° Straight-Through):** Measures reduction in transmitted light across a small optical gap between an IR/LED emitter and phototransistor. **DFRobot SEN0189** uses this principle: as suspended solids increase, transmitted light drops and output voltage $V_{\text{out}}$ decreases.
- **Implication:** Attenuation sensors are low-cost and rugged for college prototypes, but are less linear at very low ($< 10\text{ NTU}$) and very high ($> 1000\text{ NTU}$) turbidity, and are sensitive to ambient light and biofouling.

### 3.2 Electrical Interface: SEN0189 ($0\text{–}4.5\text{ V}$) to ESP32 ($3.3\text{ V}$ ADC)

The ESP32 ADC1 pins (GPIO 32–39; **do not use ADC2** when Wi-Fi/ESP-NOW is active) have a maximum safe input of **$3.3\text{ V}$** (and best linearity between $0.15\text{ V}$ and $2.45\text{ V}$ at 11 dB attenuation). Connecting SEN0189's $4.5\text{ V}$ clear-water output directly to an ESP32 GPIO will damage the pin or clip readings.

**Proposed Voltage Divider (`[DRAFT — PENDING JOINT APPROVAL]` with Person A):**
- Top resistor $R_1 = 10\text{ k}\Omega$ (1% metal film), bottom resistor $R_2 = 20\text{ k}\Omega$ (1% metal film), plus a $0.1\ \mu\text{F}$ ceramic decoupling capacitor across $R_2$ to ground for high-frequency noise filtering.
- Scaling factor:
  $$V_{\text{ADC}} = V_{\text{SEN0189}} \times \frac{R_2}{R_1 + R_2} = V_{\text{SEN0189}} \times \frac{20}{30} = 0.667 \times V_{\text{SEN0189}}$$
- At $V_{\text{SEN0189}} = 4.5\text{ V}$ (clear water), $V_{\text{ADC}} = 3.00\text{ V}$ (safely below $3.3\text{ V}$).
- Note: ESP32's internal ADC is non-linear near $0\text{ V}$ and $> 2.5\text{ V}$; software will use `esp_adc_cal` (eFuse calibration) or a piecewise lookup table.

### 3.3 Calibration & NTU Limitations

- **DFRobot Polynomial Caveat:** The datasheet's empirical equation ($\text{NTU} = -1120.4 V^2 + 5742.3 V - 4352.9$) is valid only for a narrow reference range ($2.5\text{–}4.2\text{ V}$), assumes exact $5.00\text{ V}$ supply, and varies unit-to-unit.
- **Proposed Multi-Point Bench Calibration:**
  1. Prepare 5 reference suspensions using **Formazin standard** (or repeatable kaolin/starch-clay proxy suspensions cross-checked if a lab turbidimeter is available; if unavailable, report *calibrated relative turbidity units* alongside raw $V_{\text{SEN0189}}$).
  2. Measure at 0 NTU (distilled water), ~50 NTU, ~200 NTU, ~500 NTU, and ~1000 NTU at controlled ambient light (opaque shroud over probe).
  3. Fit a bounded 2nd-order polynomial or piecewise linear curve in firmware/backend, clamping outputs to $[0, 1000]\text{ NTU}$ and always logging raw `voltage_mv` alongside `turbidity_ntu` for auditability.

### 3.4 Signal Filtering, Baseline Drift & Anomaly Detection

1. **Burst Median + Moving Average:**
   - Every measurement cycle, read 15 ADC samples at 20 ms intervals (300 ms burst).
   - Discard top 3 and bottom 3 samples (trimmed median) to reject air bubbles and floating debris.
   - Feed the trimmed mean into an Exponential Moving Average (EMA, $\alpha = 0.25$) for smooth trending.
2. **Baseline Drift Compensation:**
   - Natural outfalls experience slow diurnal/tidal/rainwater turbidity shifts and gradual lens fouling.
   - Maintain a rolling baseline $\mu_{\text{base}}$ and $\sigma_{\text{base}}$ over the preceding 30–60 minutes (excluding active event windows).
3. **Anomaly Detection Logic (Relative Change, Not Regulatory Claim):**
   - Flag `turbidity_anomaly = true` when **both**:
     - $\text{NTU}_{\text{filtered}} - \mu_{\text{base}} \ge \Delta_{\text{thresh}}$ (e.g., $+50\text{ NTU}$ configurable), **AND**
     - $\text{NTU}_{\text{filtered}} > \mu_{\text{base}} + 3\sigma_{\text{base}}$ sustained for $\ge 10\text{ s}$.
   - **Guardrail:** This flag indicates a *rapid physical turbidity plume* warranting sample collection and human inspection; it does not diagnose chemical toxicity or illegal discharge.

### 3.5 Controlled Testing Plan (Phase 1 Preview)

- **Bench Test 1 (Voltage Divider & Linearity):** Sweep $0\text{–}5\text{ V}$ bench supply into divider; verify $V_{\text{ADC}} \le 3.3\text{ V}$ and ESP32 ADC error $< \pm 30\text{ mV}$.
- **Bench Test 2 (Ambient Light & Shroud):** Compare readings in dark room vs. direct sunlight/flashlight with and without an opaque PVC/3D-printed light-baffle shroud.
- **Bench Test 3 (Step-Change Plume):** Inject clay/milk suspension into a 5 L bucket to simulate a sudden plume; verify anomaly detection triggers within $15\text{ s}$ and bubble agitation does not cause false triggers.

---

## 4. Design Alternatives

| Option | Pros | Cons | Verdict |
| :--- | :--- | :--- | :--- |
| **DFRobot SEN0189 + Voltage Divider on ESP32 ADC1** | Low cost (~₹650–₹900), simple analog interface, wide community support | Non-linear ESP32 ADC, ambient light sensitivity, attenuation-only | **Selected** (fits ₹10k–₹15k budget) |
| **SEN0189 + External I2C ADC (ADS1115)** | 16-bit resolution, 5V-tolerant input (at 5V VDD), eliminates ESP32 ADC non-linearity | Adds ~₹250–₹400 + I2C wiring complexity | Recommended upgrade if budget permits |
| **Industrial RS-485 Nephelometric Probe** | True ISO 7027 90° scatter, wiper-cleaned, factory calibrated | Costs ₹15,000–₹40,000+ (exceeds entire project budget) | Rejected |

---

## 5. Justification

The DFRobot SEN0189 with a $10\text{ k}\Omega / 20\text{ k}\Omega$ resistive divider and opaque light shroud provides the best cost-to-capability balance for a college prototype. Logging both raw millivolts and calibrated NTU ensures scientific transparency and avoids overclaiming precision on a non-laboratory sensor.

---

## 6. Assumptions

- Person A's water-node power rail provides a stable **$5.0\text{ V} \pm 0.1\text{ V}$** supply to the SEN0189 (voltage drift directly shifts sensor output).
- The SEN0189 probe is mounted inside a perforated, light-blocking shroud submerged below the water surface to prevent ambient sunlight/moonlight interference.
- ESP32 ADC1 (not ADC2) is reserved for analog sensors so Wi-Fi/ESP-NOW operation does not conflict with ADC reads.

---

## 7. Dependencies

- **Person A (Hardware/Electronics):** $5\text{ V}$ regulator stability and shared ADC1 pin assignment on the ESP32 water node.
- **Person B (Robotics — `B0.3`):** Probe mounting bracket alongside the peristaltic intake strainer to ensure turbidity is measured in the same flow zone being sampled.
- **Person B (Backend — `B0.6`):** Schema support for storing both `raw_voltage_mv` and `turbidity_ntu` plus `calibration_version`.

---

## 8. Risks and Limitations

- **Biofouling & Sediment Coating:** Optical windows foul over days in real drains, causing upward drift; requires periodic manual cleaning and relative-baseline anomaly logic.
- **Non-Waterproof Top Cap:** On standard SEN0189 probes, only the tip is waterproof—the top cable entry must be potted/sealed (e.g., marine silicone + heat-shrink) before field deployment.
- **Regulatory Disclaimer:** An optical attenuation sensor cannot identify chemical composition, toxicity, or legal compliance; no unverified regulatory NTU thresholds are claimed as pollution limits.

---

## 9. Acceptance Criteria

1. Voltage-divider schematic and ESP32 ADC1 pin assignment are documented and agreed upon with Person A.
2. Multi-point bench calibration protocol (distilled water + 4 known suspensions) is defined with repeatable error bounds ($\le \pm 10\%$ full-scale repeatability).
3. Signal-filtering and relative-baseline anomaly algorithm is specified without hardcoding unverified regulatory limits.

---

## 10. References

1. DFRobot. *Gravity: Analog Turbidity Sensor For Arduino (SEN0189) Wiki & Datasheet*.
2. ISO 7027-1:2016. *Water quality — Determination of turbidity — Part 1: Quantitative methods*.
3. Espressif Systems. *ESP32 Technical Reference Manual — Analog-to-Digital Converter (ADC1 vs ADC2)*.
