# Task B0.4 — Hardware Requirements: IR Night-Vision Camera & Water-Node Power/Enclosure

> **Owner:** Person B | **Phase:** 0 (Research & Planning) | **Branch:** `feat/phase-0-person-b`
> **Scope Boundary:** Person B owns IR night-vision camera specifications and water-node power, battery sizing, waterproofing, and ESP-NOW sleep/power trade-offs. Person A owns Raspberry Pi 4 compute setup and sensor/pump electronics.

---

## 1. Purpose

This document defines the optical specifications for **OutfallGuard**'s nighttime infrared (IR) camera on the Raspberry Pi 4 edge node, and establishes the power budget, battery sizing, IP65/IP67 waterproofing, electrical isolation, and **ESP32 ESP-NOW sleep-mode trade-offs** for the remote battery-powered water node.

---

## 2. Technical Requirements

| Requirement ID | Specification | Target |
| :--- | :--- | :--- |
| **TR-HW-01** | Edge camera compatibility | Native Raspberry Pi 4 CSI-2 interface (`libcamera` / Picamera2) or UVC USB |
| **TR-HW-02** | Nighttime visibility | Clear vehicle silhouette & motion detection at $10\text{–}20\text{ m}$ in 0 lux ambient light |
| **TR-HW-03** | Water-node voltage rails | 12 V DC (peristaltic pump) + regulated 5 V DC (SEN0189/pH) + 3.3 V DC (ESP32) |
| **TR-HW-04** | Water-node autonomy | $\ge 24\text{–}48\text{ hours}$ bench/field runtime per charge (depending on sleep strategy) |
| **TR-HW-05** | Environmental ingress | IP65/IP67 rated enclosure with waterproof cable glands and dry/wet bay separation |
| **TR-HW-06** | Electrical safety | Isolation/separation between 12 V inductive pump loads and sensitive 3.3 V / 5 V water-probe electronics |

---

## 3. Proposed Approach

### 3.1 IR Night-Vision Camera Selection (Edge Node)

**Recommended Module:** **Raspberry Pi Camera Module (OV5647 5MP or IMX219 8MP NoIR)** with integrated **auto-IR-cut filter** and **dual 850nm IR LED illuminator boards** (commonly sold as "RPi Night Vision Camera 5MP OV5647 with 2x IR LEDs").

| Parameter | OV5647 NoIR + Dual 850nm IR | IMX219 NoIR + External 850nm Flood |
| :--- | :--- | :--- |
| **Sensor Resolution** | $2592 \times 1944$ (5 MP); run YOLO at $640 \times 480$ | $3280 \times 2464$ (8 MP); superior low-light SNR |
| **IR Wavelength** | **850 nm** (higher sensitivity on CMOS; faint red glow) | **940 nm** (covert, zero visible glow, ~30–40% lower CMOS sensitivity) |
| **Cost (India)** | ₹850–₹1,200 (incl. 2× IR LEDs) | ₹2,200–₹3,000 + external IR flood |
| **Verdict** | **Primary Choice** (best budget fit, 850nm reaches 10–15 m) | Upgrade if budget permits |

- **FOV & Resolution Math:**
  With a standard $65^\circ\text{–}72^\circ$ horizontal FOV lens at $D = 15\text{ m}$ distance:
  $$\text{Horizontal Scene Width} = 2 \times D \times \tan(\text{HFOV}/2) \approx 2 \times 15 \times \tan(35^\circ) \approx 21.0\text{ m}$$
  At $640\text{ px}$ inference width, spatial resolution is $\frac{21.0\text{ m}}{640\text{ px}} \approx 3.3\text{ cm/px}$. A $6\text{ m}$ tanker truck spans $\approx 180\text{ px}$ wide—ample for YOLOv8n/YOLO11n detection and ByteTrack tracking.
- **850 nm vs. 940 nm Trade-off:** Choose **850 nm** for prototype reliability (standard silicon CMOS quantum efficiency is roughly $2\times$ higher at 850 nm than 940 nm), accepting a faint visible red LED glow; supplement with an external 12 V 850nm IR floodlight if field range exceeds 12 m.

### 3.2 ESP32 ESP-NOW Deep-Sleep Limitation & Architecture Trade-Off

> [!IMPORTANT]
> **Critical Hardware Constraint:** A conventional ESP32 **cannot receive ESP-NOW packets while in Deep Sleep** because Deep Sleep powers down the 2.4 GHz Wi-Fi/RF radio, CPU, and SRAM. Only ULP/RTC peripherals remain active.

Therefore, the water node **cannot** sleep indefinitely and wake up on an incoming ESP-NOW packet from the Raspberry Pi edge node. Three practical architectures are evaluated:

| Mode | Avg. ESP32 Current | Trigger Latency | Battery Life (12V 7Ah / 3S 5Ah) | Suitability |
| :--- | :--- | :--- | :--- | :--- |
| **1. Always-Awake (Modem-Sleep off / Light-Listen)** | $\sim 80\text{–}100\text{ mA}$ @ 3.3 V (with 5 V sensors idle) | Instant ($< 20\text{ ms}$) | $\sim 35\text{–}50\text{ hours}$ on 12V 7Ah (with buck converter) | **Selected for Phase 1 Bench & Demo** |
| **2. Periodic Wake-and-Listen Windows** (e.g., wake 2 s every 10 s; RPi retries) | $\sim 18\text{–}25\text{ mA}$ avg | Up to $10\text{ s}$ | $\sim 5\text{–}7\text{ days}$ | **Recommended Field-Optimization Mode** |
| **3. External Wake-Up Circuit** (e.g., 433 MHz LoRa/ASK wake receiver or RTC schedule) | $< 2\text{ mA}$ sleep | $< 1\text{ s}$ (RF wake) | $> 2\text{ weeks}$ | Out of scope for MVP (adds RF hardware) |

**Proposed Strategy:** Implement **Mode 1 (Always-Awake)** for Phase 1–2 bench validation and live demo reliability, and design the `wireless_receiver.md` protocol with sequence numbers and RPi retry bursts so **Mode 2 (Periodic Wake-and-Listen)** can be enabled in firmware without hardware changes.

### 3.3 Water-Node Power Budget & Battery Sizing

Assuming a **12 V nominal battery** (either **3S LiFePO4 / 3S 18650 Li-ion with BMS** or **12 V 7 Ah Sealed Lead-Acid / LiFePO4**):

| Subsystem | Voltage | Active Current | Duty Cycle (24 h, 2 events/day) | Daily Energy (Wh) |
| :--- | :--- | :--- | :--- | :--- |
| **ESP32 (Always-Awake ESP-NOW)** | 3.3 V (via buck, 85% eff.) | 95 mA | 100% | $0.31\text{ W} / 0.85 \times 24\text{ h} = 8.85\text{ Wh}$ |
| **SEN0189 Turbidity + pH Probe** | 5.0 V (via buck, 85% eff.) | 45 mA | 100% (or gated 10%) | $0.23\text{ W} / 0.85 \times 24\text{ h} = 6.35\text{ Wh}$ |
| **12 V Peristaltic Pump** | 12.0 V | 1.8 A | $2 \times 4\text{ min} = 8\text{ min/day}$ | $21.6\text{ W} \times 0.133\text{ h} = 2.88\text{ Wh}$ |
| **Total Daily Energy** | — | — | — | **$\approx 18.1\text{ Wh/day}$** |

- **Battery Sizing:**
  - A **12 V 4.5 Ah–7 Ah LiFePO4** (or 3S2P 18650 5.2 Ah pack, $\approx 57\text{–}84\text{ Wh}$ usable) provides **3 to 4.5 days** of Always-Awake runtime, or **> 10 days** if sensors are MOSFET-gated and ESP32 uses Periodic Wake-and-Listen.
  - **Recommendation:** Use a **3S 18650 Li-ion pack (5000 mAh, 11.1 V nominal with 20 A BMS)** or **12 V 5 Ah LiFePO4** (safer chemistry, flat 12.8 V curve).

### 3.4 Waterproofing & Electrical Isolation

- **Enclosure:** **IP65/IP67 ABS Junction Box** (approx. $250 \times 200 \times 120\text{ mm}$) with silicone lid gasket.
- **Cable Glands:** **PG7 / PG9 nylon waterproof cable glands** for sensor probes, 12 V pump wires, and external 2.4 GHz antenna pigtail (if metal box is used, ABS is RF-transparent).
- **Electrical Isolation:**
  - Separate 12 V pump high-current ground return from sensitive analog sensor ground (star-ground at battery/buck input) to prevent ADC voltage spikes when the pump switches on.
  - Place a **flyback diode (1N5819 / 1N4007)** across pump terminals and a **$1000\ \mu\text{F}$ electrolytic + $0.1\ \mu\text{F}$ ceramic** capacitor on the 12 V rail.
  - Keep the sample bottle and pump head in a lower/isolated compartment so any tubing leak cannot reach the ESP32 or battery.

---

## 4. Design Alternatives

| Component | Alternative | Trade-Off | Verdict |
| :--- | :--- | :--- | :--- |
| **Camera** | USB IR Webcam | Easy plug-and-play, but higher CPU overhead (MJPEG decode) and bulkier cable | Rejected; CSI-2 OV5647 NoIR selected |
| **Battery** | 12 V 7 Ah SLA (Lead-Acid) | Very cheap (~₹800), heavy (~2.2 kg), bulky | Viable budget fallback if LiFePO4/3S18650 exceeds cost |
| **Sleep** | ESP-NOW always-on vs. Wi-Fi polling | Always-on ESP-NOW is simpler & faster than re-associating to a Wi-Fi AP | Selected (with Periodic Listen path) |

---

## 5. Justification

The OV5647 NoIR + 850nm LEDs keeps camera cost under ₹1,200 while meeting the 10–15 m nighttime detection requirement. Explicitly documenting the ESP32 Deep-Sleep radio-off constraint prevents a common embedded-systems design flaw early in Phase 0 and gives Person A/B a clean path from Always-Awake bench testing to Periodic Wake-and-Listen field operation.

---

## 6. Assumptions

- Edge node (Raspberry Pi 4) has mains or dedicated solar/UPS power at the outfall observation pole; only the water node is battery-constrained.
- An ABS (non-metallic) enclosure is used for the water node so the ESP32 PCB/chip antenna can receive ESP-NOW without Faraday-cage attenuation.

---

## 7. Dependencies

- **Person A (Vision):** Confirms $640 \times 480$ CSI-2 camera feed compatibility with `libcamera`/OpenCV on Raspberry Pi OS.
- **Person A (Electronics):** Implements star-grounding, buck converter ($12\text{ V} \rightarrow 5\text{ V}$), and pump flyback protection on the water-node PCB/perfboard.
- **Person B (`B0.5`):** Implements sequence-numbered retry logic if Periodic Wake-and-Listen mode is activated.

---

## 8. Risks and Limitations

- **IR Reflection off Rain/Fog/Spiderwebs:** Integrated 850nm LEDs mounted right next to the lens cause backscatter in fog/rain; *mitigation:* mount external IR floodlight $\ge 30\text{ cm}$ away from the lens if budget allows.
- **Water-Node Condensation:** Sealed IP67 boxes trap humidity; include **silica gel desiccant packs** inside the dry electronics bay.
- **3S Li-ion Cold/Heat Sensitivity:** Use a BMS with over-discharge cutoff ($\sim 9.0\text{ V}$) and avoid direct sun exposure (shaded mounting).

---

## 9. Acceptance Criteria

1. Camera FOV and pixel-per-meter calculation verified for the planned 10–15 m outfall mounting distance.
2. Water-node power budget sums all active/idle loads with $\ge 24\text{ h}$ autonomy verified on paper.
3. ESP32 Deep-Sleep ESP-NOW limitation is explicitly addressed with a concrete Always-Awake / Periodic-Listen strategy agreed upon by Person A.

---

## 10. References

1. Raspberry Pi Ltd. *Raspberry Pi Camera Module Documentation (OV5647 / IMX219 & libcamera)*.
2. Espressif Systems. *ESP32 Sleep Modes & ESP-NOW User Guide*.
3. IEC 60529. *Degrees of Protection Provided by Enclosures (IP Code — IP65/IP67)*.
