# Task B0.5 — Wireless Receiver: ESP-NOW Water-Node Protocol & State Machine

> **Owner:** Person B | **Phase:** 0 (Research & Planning) | **Branch:** `feat/phase-0-person-b`
> **Scope Boundary:** Person B owns the ESP-NOW receiver architecture on the water node, packet decoding, state machine, ACK packets, sequence-number deduplication, CRC/validation, timeouts, sensor response payload, mock transmitter spec, and range/packet-loss tests. Person A owns the edge-side ESP-NOW transmitter bridge (Raspberry Pi $\rightarrow$ ESP32 TX) and retry logic.

---

## 1. Purpose

This document defines the wireless receiver protocol and firmware state machine running on the **OutfallGuard** ESP32 water node. It ensures reliable, deduplicated, and corruption-checked reception of vehicle-dwell trigger commands from Person A's ESP-NOW transmitter, safe coordination of sensor/pump execution, and timely ACK/telemetry responses—all strictly within the **ESP-NOW v1.0 250-byte maximum payload limit**.

---

## 2. Technical Requirements

| Requirement ID | Specification | Target |
| :--- | :--- | :--- |
| **TR-IOT-01** | Protocol & payload ceiling | ESP-NOW v1.0 (2.4 GHz); **all packets $\le 250\text{ bytes}$** (target $\le 180\text{ bytes}$ for margin) |
| **TR-IOT-02** | Integrity & validation | CRC-16/CCITT checksum + protocol version + magic header validation on every packet |
| **TR-IOT-03** | Deduplication | Reject duplicate `seq_num` or duplicate `vehicle_event_id` within a $300\text{ s}$ replay window |
| **TR-IOT-04** | Delivery & ACK latency | Receiver sends `ACK` within $\le 100\text{ ms}$ of valid trigger receipt |
| **TR-IOT-05** | Execution timeouts | Sensor stabilization timeout ($15\text{ s}$), pump/sampling timeout ($270\text{ s}$ max), TX-ACK wait timeout |
| **TR-IOT-06** | Event ID alignment | Carry/preserve `vehicle_event_id` matching `vision_research.md` (e.g., `evt_20261214_042021_t12`) |

---

## 3. Proposed Approach

### 3.1 Packet Format: Compact Binary Struct (`[DRAFT — PENDING JOINT APPROVAL]`)

While JSON is human-readable, a compact **packed C-struct** guarantees deterministic size well under the 250-byte ESP-NOW v1.0 ceiling, zero heap allocation on the ESP32, and fast CRC verification. (An optional compact-JSON representation under 180 bytes is also noted in *Design Alternatives*.)

#### A. Trigger Command Packet (`CMD_TRIGGER`, RPi/TX $\rightarrow$ Water-Node RX): **56 bytes**
| Offset | Field | Type | Size | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0` | `magic` | `uint16_t` | 2 B | Fixed `0x4F47` (`"OG"`) |
| `2` | `version` | `uint8_t` | 1 B | Protocol version (`0x01`) |
| `3` | `msg_type` | `uint8_t` | 1 B | `0x01 = TRIGGER_SAMPLE`, `0x02 = PING`, `0x03 = READ_SENSORS` |
| `4` | `seq_num` | `uint32_t` | 4 B | Monotonic sequence number for deduplication |
| `8` | `timestamp_utc` | `uint32_t` | 4 B | Unix epoch seconds |
| `12` | `vehicle_event_id` | `char[32]` | 32 B | Null-padded ID matching `vision_research.md` (e.g., `evt_20261214_042021_t12`) |
| `44` | `dwell_sec_x10` | `uint16_t` | 2 B | Dwell time $\times 10$ (e.g., `354` = `35.4 s`) |
| `46` | `flags` | `uint8_t` | 1 B | Bit 0: `force_sample`, Bit 1: `sensors_only` |
| `47` | `reserved` | `uint8_t[7]` | 7 B | Zero-padded for 4-byte alignment |
| `54` | `crc16` | `uint16_t` | 2 B | CRC-16/CCITT over bytes `0..53` |
| **Total** | | | **56 B** | **22.4% of 250-byte ESP-NOW v1.0 limit** |

#### B. Immediate ACK Packet (`MSG_ACK`, RX $\rightarrow$ TX): **44 bytes**
| Offset | Field | Type | Size | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0` | `magic` | `uint16_t` | 2 B | `0x4F47` |
| `2` | `version` | `uint8_t` | 1 B | `0x01` |
| `3` | `msg_type` | `uint8_t` | 1 B | `0x81 = ACK` |
| `4` | `ack_seq_num` | `uint32_t` | 4 B | Echoed `seq_num` from command |
| `8` | `vehicle_event_id` | `char[32]` | 32 B | Echoed `vehicle_event_id` |
| `40` | `status_code` | `uint8_t` | 1 B | `0=ACCEPTED`, `1=DUPLICATE`, `2=BUSY`, `3=SAMPLER_FULL`, `4=BAD_CRC` |
| `41` | `reserved` | `uint8_t` | 1 B | `0x00` |
| `42` | `crc16` | `uint16_t` | 2 B | CRC-16/CCITT over bytes `0..41` |
| **Total** | | | **44 B** | **17.6% of 250-byte ESP-NOW v1.0 limit** |

#### C. Sensor & Sampling Result Packet (`MSG_TELEMETRY`, RX $\rightarrow$ TX): **64 bytes**
| Offset | Field | Type | Size | Description |
| :--- | :--- | :--- | :--- | :--- |
| `0` | `magic` + `ver` + `type` | `uint16+u8+u8` | 4 B | `0x4F47`, `0x01`, `0x82 = TELEMETRY` |
| `4` | `seq_num` | `uint32_t` | 4 B | RX-originated telemetry sequence |
| `8` | `vehicle_event_id` | `char[32]` | 32 B | Linked `vehicle_event_id` (or `"periodic"` if scheduled) |
| `40` | `turbidity_ntu_x10` | `uint16_t` | 2 B | Calibrated NTU $\times 10$ (e.g., `1425` = `142.5 NTU`) |
| `42` | `turbidity_raw_mv` | `uint16_t` | 2 B | Raw SEN0189 voltage in mV (e.g., `3410`) |
| `44` | `ph_x100` | `uint16_t` | 2 B | Person A's pH $\times 100$ (e.g., `715` = `7.15`) |
| `46` | `battery_mv` | `uint16_t` | 2 B | Water-node battery voltage in mV |
| `48` | `sample_status` | `uint8_t` | 1 B | `0=NONE`, `1=COLLECTED`, `2=SKIPPED_FULL`, `3=PUMP_FAULT` |
| `49` | `sample_vol_ml` | `uint16_t` | 2 B | Estimated collected volume (mL) |
| `51` | `anomaly_flags` | `uint8_t` | 1 B | Bit 0: `turbidity_anomaly`, Bit 1: `ph_anomaly` |
| `52` | `reserved` | `uint8_t[10]` | 10 B | Future expansion |
| `62` | `crc16` | `uint16_t` | 2 B | CRC-16/CCITT over bytes `0..61` |
| **Total** | | | **64 B** | **25.6% of 250-byte ESP-NOW v1.0 limit** |

### 3.2 Receiver State Machine

```text
  [IDLE_LISTEN] --(valid TRIGGER, new seq/event)--> [SEND_ACK (ACCEPTED)]
        ^                                                    |
        |                                                    v
        |                                            [READ_SENSORS (15s)]
        |                                                    |
        +---(sensors_only OR SAMPLER_FULL)-------------------+
        |                                                    | (sample needed)
        |                                                    v
  [SEND_TELEMETRY] <---(timeout 270s / done)--- [RUN_SAMPLER_SEQUENCE]
```

- **ISR-Safe Queuing:** ESP-NOW `esp_now_register_recv_cb()` executes in Wi-Fi task context; it must only validate length/magic/CRC and push the raw 56-byte struct into a FreeRTOS `xQueue` (`depth = 4`), letting the main loop handle state transitions, sensor reads, and pump control.
- **Deduplication Ring Buffer:** Store the last 16 `(seq_num, vehicle_event_id)` pairs with timestamps. If a retry packet arrives while `BUSY` or within $300\text{ s}$, respond with `ACK (DUPLICATE)` or `ACK (BUSY)` without re-triggering the pump.
- **Timeouts:**
  - `READ_SENSORS`: max $15\text{ s}$ (if ADC stalls, report fault flag).
  - `RUN_SAMPLER_SEQUENCE`: hard watchdog cutoff at $270\text{ s}$ (4.5 min) to prevent battery drain or bottle overflow.

### 3.3 Mock Transmitter Spec (for Person B Independent Testing)

During Phase 1 unit testing before Person A's RPi-ESP32 bridge is integrated, Person B will test the receiver using a second ESP32 running a **mock transmitter** that:
- Sends `CMD_TRIGGER` packets with incrementing `seq_num` and mock `vehicle_event_id` (`evt_20261214_042021_t12`).
- Injects intentional faults: corrupted `crc16`, duplicate `seq_num` bursts (simulating 3x TX retries), and `PING` heartbeats.

### 3.4 Range & Packet-Loss Testing Plan

- Test at **10 m, 25 m, 50 m, and 75 m** line-of-sight and **20 m** through concrete/foliage obstruction (typical outfall bank to pole).
- Transmit 200 `PING` packets at 5 Hz at each distance; record **Packet Delivery Ratio (PDR)**, RSSI, and round-trip ACK latency. Target: $\text{PDR} \ge 95\%$ at $30\text{ m}$ (with 3x TX retries).

---

## 4. Design Alternatives

| Format | Size | Pros | Cons | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **Packed Binary Struct (56 B / 64 B)** | 44–64 B | Well under 250 B limit, deterministic, fast CRC-16, zero JSON parsing overhead | Requires shared C header between TX and RX | **Selected** |
| **Compact JSON** (`{"id":"evt_...","seq":1}`) | ~140–210 B | Human-readable in serial logs | Risks exceeding 250 B if fields grow; `ArduinoJson` heap fragmentation | Rejected for RF link (used on HTTP API instead) |
| **LoRa (433/868 MHz)** | — | Longer range (km) | Adds external SX1278 modules + antennas; ESP-NOW is built into ESP32 at zero cost | Deferred unless site range $> 80\text{ m}$ |

---

## 5. Justification

A 56–64 byte packed binary struct leaves $> 185\text{ bytes}$ of headroom under ESP-NOW v1.0's 250-byte limit, eliminates string-parsing bugs on the microcontroller, and allows Person A's ESP32 TX bridge to translate cleanly between RPi JSON and ESP-NOW binary.

---

## 6. Assumptions

- Distance between the Raspberry Pi 4 edge node (with ESP32 TX dongle) and the ESP32 water node is $\le 50\text{ m}$ line-of-sight (or $\le 25\text{ m}$ obstructed).
- Both ESP32s are pinned to the **same Wi-Fi channel** (e.g., Channel 1 or Channel 6) and paired by MAC address.
- If Periodic Wake-and-Listen mode (`B0.4`) is used later, Person A's TX will retry for up to $12\text{ s}$ to catch a wake window.

---

## 7. Dependencies

- **Person A (IoT):** Implements matching `CMD_TRIGGER` TX struct, MAC pairing, and 3x retry logic.
- **Person A (Firmware):** Exposes pump-control start/abort hooks and pH reading for `MSG_TELEMETRY`.
- **Person B (`B0.4`):** Power mode (Always-Awake vs. Periodic Listen) determines TX retry window.

---

## 8. Risks and Limitations

- **Struct Packing Mismatch:** Compiler padding differences between ESP32/host; mitigated by `__attribute__((packed))` and explicit fixed-width `uint8_t`/`uint16_t`/`uint32_t` little-endian fields.
- **2.4 GHz Interference / Antenna Placement:** Placing ESP32 inside a wet concrete culvert attenuates 2.4 GHz; mitigated by mounting the ABS box above waterline and/or using an external IPEX 2.4 GHz stub antenna.
- **Unencrypted ESP-NOW Broadcasts:** Peer-to-peer ESP-NOW supports PMK/LMK AES-128 encryption for paired unicast peers; enable LMK encryption in Phase 1 if nearby 2.4 GHz spoofing is a concern.

---

## 9. Acceptance Criteria

1. Binary packet definitions (`CMD_TRIGGER`, `MSG_ACK`, `MSG_TELEMETRY`) are all $\le 64\text{ bytes}$ ($< 250\text{ B}$ ESP-NOW v1.0 limit) and signed off in `interface_proposals.md`.
2. Receiver state machine handles duplicate `seq_num`, `BAD_CRC`, `BUSY`, and `SAMPLER_FULL` without re-triggering the pump.
3. Mock TX/RX range test plan defines PDR $\ge 95\%$ at $30\text{ m}$ with retries.

---

## 10. References

1. Espressif Systems. *ESP-NOW User Guide (ESP-IDF Programming Guide — 250-byte Payload Limit & Encryption)*.
2. Koopman, P. *CRC-16/CCITT Polynomial Selection for Embedded Telemetry*.
