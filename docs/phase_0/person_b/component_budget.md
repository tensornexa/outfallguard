# Component Budget & Sourcing Plan (Person B & Total Project Alignment)

> **Owner:** Person B | **Phase:** 0 (Research & Planning) | **Branch:** `feat/phase-0-person-b`
> **Budget Constraint:** Total OutfallGuard project budget **₹10,000–₹15,000** (INR).

---

## 1. Purpose

This document provides a grounded Indian-market Bill of Materials (BOM) for **Person B's assigned hardware subsystems** (IR night-vision camera, turbidity sensing, peristaltic sampling mechanics, water-node power/battery, and IP65/IP67 waterproofing), alongside **Person A's estimated hardware share**, to verify that the complete OutfallGuard prototype fits comfortably within the **₹10,000–₹15,000** ceiling.

---

## 2. Technical Requirements

| Requirement ID | Specification | Target |
| :--- | :--- | :--- |
| **TR-BUD-01** | Total project hardware spend | $\le ₹15,000$ (target sweet spot: ₹11,500–₹13,500) |
| **TR-BUD-02** | Grounded Indian sourcing | Prices benchmarked against Robu.in, ElectronicsComp, QuartzComponents, and local markets |
| **TR-BUD-03** | Cloud / software spend | ₹0/month (free/student tiers per `frontend_cloud.md`) |
| **TR-BUD-04** | Spare & contingency buffer | $\ge 10\%$ contingency for shipping, blown fuses, extra tubing, or replacement resistors |

---

## 3. Proposed Approach

### 3.1 Person B's Assigned Hardware BOM (Grounded Indian Estimates)

| Item # | Subsystem | Component Description | Qty | Unit Est. (INR) | Total Est. (INR) | Likely Source |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **B-01** | Vision (`B0.4`) | RPi OV5647 5MP IR-Cut Camera Module (excl. add-on IR LEDs) | 1 | ₹943–₹1,057 | ₹1,000 | Robu.in / ElectronicsComp |
| **B-02** | Vision (`B0.4`) | External 850 nm IR Illuminator / Add-on IR LED Pair (12 V or CSI-mount) | 1 | ₹350–₹600 | ₹450 | Robu.in / Amazon.in |
| **B-03** | Water (`B0.2`) | DFRobot Gravity Analog Turbidity Sensor (SEN0189) | 1 | ₹1,120–₹1,410 | ₹1,265 | Robu.in / Evelta |
| **B-04** | Water (`B0.2`) | $10\text{ k}\Omega / 20\text{ k}\Omega$ 1% metal-film resistors + $0.1\ \mu\text{F}$ caps + light-shroud PVC | 1 lot | ₹80–₹150 | ₹100 | Local / Robu.in |
| **B-05** | Robotics (`B0.3`) | 12 V DC Peristaltic Pump with silicone tubing | 1 | ₹639–₹699 | ₹670 | Robu.in |
| **B-06** | Robotics (`B0.3`) | Extra food-grade silicone tubing (3 m) + SS mesh strainer + 500 mL HDPE bottle + bulkhead fittings | 1 set | ₹350–₹500 | ₹420 | Amazon.in / Local hardware |
| **B-07** | Power (`B0.4`) | 3S 18650 Li-ion Battery Pack (11.1 V ~5000 mAh with 20 A BMS) **or** 12 V 7 Ah SLA + charger | 1 | ₹1,100–₹1,600 | ₹1,350 | Robu.in / Local battery shop |
| **B-08** | Enclosure (`B0.4`) | IP65/IP67 ABS Junction Box ($250\times200\times120\text{ mm}$) + PG7/PG9 cable glands + silica gel + 5 A fuse holder | 1 set | ₹550–₹800 | ₹675 | Amazon.in / Local electrical |
| **B-09** | IoT Test (`B0.5`) | ESP32 DevKit V1 (Receiver node; note: Person A budgets TX ESP32) | 1 | ₹320–₹420 | ₹370 | Robu.in / QuartzComponents |
| | | **Person B Subtotal** | | | **₹6,300** *(Range: ₹5,452–₹7,236)* | |

### 3.2 Full Project Budget Alignment (Person A + Person B)

| Owner | Scope Summary | Estimated Share (INR) |
| :--- | :--- | :---: |
| **Person B (Detailed Above)** | OV5647 IR-Cut + IR LEDs, SEN0189, 12 V peristaltic pump + tubing/bottle, 12 V battery/charger, IP65/67 box + glands, RX ESP32 | **₹5,452 – ₹7,236** (Mid: ₹6,300) |
| **Person A (Estimated Reference)** | Raspberry Pi 4 (4 GB) + SD card/PSU (~₹5,200–₹6,000), pH sensor module + buffer (~₹1,100–₹1,500), TX ESP32 (~₹370), MOSFET/buck/perfboard/wires (~₹450–₹650) | **₹7,120 – ₹8,520** (Mid: ₹7,820) |
| **Contingency & Shipping (10%)** | Shipping, spare tubing, connectors, calibration proxy materials | **₹800 – ₹1,000** |
| **Total Project Estimate** | **Combined OutfallGuard Prototype** | **₹13,372 – ₹16,756** *(Mid: ~₹14,900)* |

> [!TIP]
> **Keeping Strictly Under ₹15,000:** If Person A already has access to a college-lab/personal Raspberry Pi 4 (saving ~₹5,500) or uses a 12 V 7 Ah SLA battery (~₹800 instead of Li-ion + charger), total cash outlay drops to **₹8,500–₹12,500**, comfortably inside the ₹10,000–₹15,000 target.

---

## 4. Design Alternatives

| Cost-Reduction Option | Savings | Trade-Off | Recommendation |
| :--- | :--- | :--- | :--- |
| **Generic Analog Turbidity Module** instead of DFRobot SEN0189 | ~₹500–₹700 | Poor unit-to-unit repeatability, weak documentation | **Keep SEN0189** (worth the reliability) |
| **12 V 7 Ah SLA Battery** instead of 3S 18650 + BMS + Charger | ~₹400–₹600 | Heavier (~2.2 kg), bulkier | Good fallback if budget tightens |
| **IMX219 8MP NoIR** instead of OV5647 | -₹1,400 (costs more) | Better low-light SNR | Stick to **OV5647** for budget compliance |

---

## 5. Justification

This BOM prioritizes reliability on the highest-risk physical components (genuine DFRobot SEN0189 for repeatable turbidity calibration and a proper IP65/IP67 enclosure to protect electronics near water) while using cost-effective RPi OV5647 optics and standard 12 V peristaltic dosing hardware.

---

## 6. Assumptions

- Person A's estimated share assumes purchasing a Raspberry Pi 4 new; if a lab/team RPi 4 is reused, budget headroom increases significantly.
- Cloud services (Vercel, Render, Supabase) remain on ₹0 free tiers throughout the 8–10 week project.
- Basic soldering iron, multimeter, and hand tools are available in the college lab.

---

## 7. Dependencies

- **Person A:** Confirm exact Raspberry Pi 4 availability (owned vs. new purchase) and pH sensor pricing to lock the combined BOM before Phase 1 procurement.
- **Person B (`B0.2`–`B0.5`):** Hardware specs must be approved in `interface_proposals.md` prior to ordering.

---

## 8. Risks and Limitations

- **Price Fluctuations & Stockouts:** Indian hobbyist vendors (Robu.in, Evelta, ElectronicsComp) frequently fluctuate by 10–15% or go out of stock on DFRobot modules; place orders in Week 1 of Phase 1.
- **Hidden Shipping Costs:** Consolidate orders across 1–2 vendors to avoid multiple ₹100–₹150 courier charges.

---

## 9. Acceptance Criteria

1. All Person B hardware items have grounded INR ranges and identified Indian suppliers.
2. Combined Person A + Person B estimate is reconciled against the ₹10,000–₹15,000 total budget with clear cost-control levers.

---

## 10. References

1. Robu.in Product Listings (2026 reference ranges: Raspberry Pi OV5647 IR-Cut Camera, 12V Peristaltic Liquid Pump, DFRobot SEN0189 Gravity Turbidity Sensor).
2. Evelta / ElectronicsComp / QuartzComponents India catalog pricing.
