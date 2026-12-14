# Task B0.1 — Vision Research: Multi-Object Tracking & Dwell-Time Trigger Logic

> **Owner:** Person B | **Phase:** 0 (Research & Planning) | **Branch:** `feat/phase-0-person-b`
> **Scope Boundary:** Person B owns object tracking (ByteTrack/alternatives) and dwell-time trigger logic. Person A owns YOLOv8n/YOLO11n object detection and OpenCV polygon geofencing.

---

## 1. Purpose

This document evaluates multi-object tracking (MOT) algorithms and defines the dwell-time state machine for **OutfallGuard**'s edge vision pipeline on the Raspberry Pi 4. The objective is to assign persistent track IDs to vehicles (e.g., tanker trucks, vans, utility vehicles) detected by Person A's YOLO model inside Person A's outfall-zone geofence, accumulate reliable dwell time over 30–45 seconds under nighttime infrared (IR) illumination, and emit a single debounced trigger event when a vehicle lingers suspiciously near the outfall.

---

## 2. Technical Requirements

| Requirement ID | Specification | Target |
| :--- | :--- | :--- |
| **TR-VIS-01** | Edge hardware target | Raspberry Pi 4 Model B (4 GB / 8 GB RAM, CPU-only inference alongside YOLO) |
| **TR-VIS-02** | Tracking throughput | Tracker overhead $\le 5\text{ ms/frame}$ at 5–15 FPS edge processing rate |
| **TR-VIS-03** | Persistent ID continuity | Maintain consistent `track_id` across brief occlusions (e.g., 2–5 s) and low-contrast IR frames |
| **TR-VIS-04** | Dwell-time trigger window | Configurable threshold $T_{\text{dwell}} \in [30\text{ s}, 45\text{ s}]$ (default: $35\text{ s}$) |
| **TR-VIS-05** | Grace / hysteresis window | Tolerate transient detection dropouts or brief geofence boundary jitter up to $T_{\text{grace}} = 5\text{ s}$ without resetting accumulated dwell time |
| **TR-VIS-06** | Single-trigger deduplication | Emit at most one trigger per `track_id` per dwell episode (with configurable cooldown $T_{\text{cooldown}} = 300\text{ s}$) |
| **TR-VIS-07** | Evaluation metrics | Track and benchmark using MOTA, IDF1, HOTA, ID-switch count (IDSW), and dwell-timer error ($\pm 2\text{ s}$) |

---

## 3. Proposed Approach

### 3.1 Tracker Selection: ByteTrack (Kalman Filter + Two-Stage IoU Association)

**ByteTrack** is proposed as the primary MOT algorithm for OutfallGuard's Raspberry Pi 4 edge node:
1. **Motion Model:** Constant-velocity 8-state Kalman filter $[x, y, a, h, \dot{x}, \dot{y}, \dot{a}, \dot{h}]$ predicting bounding-box position and aspect ratio across frames.
2. **Two-Stage Association:**
   - *Stage 1 (High-confidence):* Matches high-score YOLO detections ($\text{conf} \ge \tau_{\text{high}}$, e.g., `0.50`) to active tracklets via Hungarian algorithm on Intersection-over-Union (IoU) distance.
   - *Stage 2 (Low-confidence recovery):* Matches remaining unmatched tracklets against low-score detections ($\tau_{\text{low}} \le \text{conf} < \tau_{\text{high}}$, e.g., `0.15–0.50`). This is critical at night when IR glare, motion blur, or partial foliage occlusion temporarily drops YOLO confidence.
3. **Tracklet Lifecycle:**
   - `Tentative` $\rightarrow$ `Confirmed` after $N_{\text{init}} = 3$ consecutive matched frames (suppresses single-frame IR insect/noise false positives).
   - `Confirmed` $\rightarrow$ `Lost` when unmatched; retained in `track_buffer` for $B_{\text{lost}} = \text{FPS} \times 5\text{ s}$ frames before deletion.

### 3.2 Dwell-Time Mathematics & State Machine

Let $f_t$ be the frame timestamp (monotonic clock, seconds) and $G(b_i) \in \{\text{True}, \text{False}\}$ be Person A's geofence-membership flag for bounding box $b_i$ (e.g., bottom-center anchor point inside the outfall polygon).

For each confirmed `track_id` $k$:
- **States:** `OUTSIDE`, `DWELLING`, `GRACE_HOLD`, `TRIGGERED`, `COOLDOWN`.
- **Accumulated Dwell Time ($D_k$):**
  $$D_k(t) = \sum_{\text{matched } \Delta t \text{ where } G(b_k) = \text{True}} \Delta t$$
  Using monotonic wall-clock timestamps ($\Delta t = t_n - t_{n-1}$) rather than fixed frame counts ensures accuracy even when Raspberry Pi 4 FPS fluctuates (e.g., 6 FPS vs. 12 FPS under thermal load).
- **Grace Timer ($R_k$):**
  If a `DWELLING` tracklet is temporarily unmatched (`Lost`) or jitters outside the polygon boundary ($G = \text{False}$), $D_k$ pauses (does not increment, does not reset) while $R_k$ counts up.
  - If re-detected inside $G$ before $R_k > T_{\text{grace}}$ ($5\text{ s}$): resume `DWELLING`.
  - If $R_k > T_{\text{grace}}$: reset $D_k \leftarrow 0$ and transition to `OUTSIDE`.
- **Trigger Condition:**
  When $D_k(t) \ge T_{\text{dwell}}$ (default $35\text{ s}$), transition `DWELLING` $\rightarrow$ `TRIGGERED`, emit one `DwellTriggerEvent` to Person A's ESP-NOW transmitter module and backend queue, and enter `COOLDOWN` for that `track_id`.

### 3.3 Nighttime & Occlusion Challenges

| Challenge | Failure Mode | Mitigation in Tracking / Dwell Logic |
| :--- | :--- | :--- |
| **Headlight / IR bloom** | Bounding box expands/shifts suddenly as headlights saturate IR sensor | Use bottom-center anchor point for geofence check; relax IoU threshold slightly (`0.25`) in Stage 2 |
| **Partial occlusion (trees/posts)** | Confidence drops below `0.50` or box splits | ByteTrack Stage 2 low-confidence association + $5\text{ s}$ `GRACE_HOLD` |
| **Stationary vehicle flicker** | YOLO drops detection for 1–2 s on parked dark vehicle | `track_buffer` retains Kalman state; zero-velocity damping prevents box drift |
| **Insects / rain streaks near IR LEDs** | Transient 1–2 frame false detections inside geofence | Require $N_{\text{init}} = 3$ frames to confirm tracklet; $35\text{ s}$ dwell filters all transient noise |

### 3.4 False-Trigger Scenarios & Mitigations

1. **Passing traffic on adjacent road:** Road edge clipped by Person A's geofence polygon $\rightarrow$ vehicle crosses in 3–8 s ($< 30\text{ s}$), never reaches $T_{\text{dwell}}$.
2. **ID switch on overlapping vehicles:** Two vehicles pass each other $\rightarrow$ if IDs swap, one track could inherit dwell time. *Mitigation:* Only accumulate $D_k$ when vehicle speed $\|\mathbf{v}_k\|$ is below a quasi-stationary threshold (e.g., $< 1.5\text{ m/s}$ proxy in normalized image coordinates).
3. **Parked municipal/maintenance vehicle:** Legitimate vehicle parks > 45 s $\rightarrow$ system flags *suspicious dwell event* for human review and water-node correlation, **not** an automated determination of illegal discharge.

### 3.5 Footage Sources for Phase 1 Evaluation

- **Public Datasets:** UA-DETRAC (day/night traffic), BDD100K (nighttime vehicle sequences), NightOwls / LLVIP (low-light/IR pedestrian & vehicle benchmarks).
- **Synthetic / Controlled Nighttime Clips:** Campus parking/driveway recordings using the selected IR camera (850nm/940nm) simulating 30–45 s vehicle stops, drive-throughs, and partial occlusions.

### 3.6 Draft Input/Output Schemas `[DRAFT — PENDING JOINT APPROVAL]`

**Input Schema (from Person A's Detector + Geofence Module):**
```json
{
  "frame_id": 1042,
  "timestamp_monotonic_s": 1734150021.412,
  "timestamp_utc": "2026-12-14T04:20:21Z",
  "image_width": 640,
  "image_height": 480,
  "detections": [
    {
      "det_idx": 0,
      "class_id": 7,
      "class_name": "truck",
      "confidence": 0.78,
      "bbox_xyxy": [140.5, 210.0, 390.2, 415.8],
      "in_geofence": true
    }
  ]
}
```

**Output Schema (from Person B's Tracker + Dwell Module):**
```json
{
  "frame_id": 1042,
  "timestamp_utc": "2026-12-14T04:20:21Z",
  "active_tracks": [
    {
      "track_id": 12,
      "class_name": "truck",
      "bbox_xyxy": [141.0, 210.5, 389.8, 415.2],
      "in_geofence": true,
      "dwell_state": "DWELLING",
      "dwell_seconds": 35.4,
      "grace_seconds": 0.0
    }
  ],
  "trigger_events": [
    {
      "event_id": "evt_20261214_042021_t12",
      "track_id": 12,
      "class_name": "truck",
      "dwell_seconds": 35.4,
      "trigger_timestamp_utc": "2026-12-14T04:20:21Z",
      "snapshot_ref": "frames/evt_20261214_042021_t12.jpg"
    }
  ]
}
```

---

## 4. Design Alternatives

| Algorithm | Motion / Appearance | RPi 4 Speed | Occlusion / Night Suitability | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **SORT** | Kalman + single-stage IoU | Very fast (~1 ms) | Poor: drops tracks whenever YOLO confidence dips below single threshold | Rejected (high IDSW at night) |
| **ByteTrack** | Kalman + two-stage IoU (high + low conf) | Very fast (~2–3 ms) | Strong: recovers low-confidence IR detections without ReID CNN overhead | **Selected** |
| **OC-SORT** | Observation-centric Kalman + momentum | Fast (~3–4 ms) | Good for non-linear motion; slightly more tuning parameters; viable fallback | Backup option |
| **BoT-SORT** | Kalman + Camera Motion Comp + ReID CNN | Slow (~15–40+ ms with ReID) | Overkill for static camera; ReID CNN hurts RPi 4 FPS and fails in monochrome IR | Rejected |

---

## 5. Justification

1. **Static Camera Advantage:** OutfallGuard uses a fixed-mount camera, eliminating ego-motion and making BoT-SORT's camera motion compensation unnecessary.
2. **Monochrome IR Reality:** At night under 850nm/940nm IR illumination, color features disappear, rendering appearance-based ReID embeddings (DeepSORT/BoT-SORT) unreliable while adding heavy CPU load to the Raspberry Pi 4.
3. **Two-Stage Recovery:** ByteTrack directly addresses the primary nighttime failure mode (YOLO confidence fluctuations) with negligible CPU cost (~2–3 ms/frame in Python/NumPy).

---

## 6. Assumptions

- Person A's YOLOv8n/YOLO11n pipeline delivers at least **5 FPS** consistently on the Raspberry Pi 4 at $640 \times 480$ or $640 \times 384$ resolution.
- The camera is rigidly mounted (no significant wind shake or pan-tilt movement).
- Person A's geofence check returns a deterministic boolean `in_geofence` per detection using a consistent anchor point (bottom-center of `bbox_xyxy`).

---

## 7. Dependencies

- **Person A (Vision):** Detection bounding boxes, class labels, confidence scores, and polygon `in_geofence` boolean per frame.
- **Person B (Hardware — `B0.4`):** IR camera resolution, FOV, and nighttime image quality.
- **Person A (IoT):** Consumes `trigger_events` to initiate the ESP-NOW wireless bridge transmission.

---

## 8. Risks and Limitations

- **Thermal Throttling on RPi 4:** Sustained YOLO + tracking can reduce FPS, stretching frame intervals; mitigated by monotonic-clock dwell math rather than frame-count timers.
- **Severe IR Glare / Fog:** Dense fog or direct high-beam headlights can blind the detector completely for $> 5\text{ s}$, causing a dwell reset.
- **Evidentiary Scope:** Vision dwell detection only establishes *vehicle presence* in a geofenced zone for 30–45 s; it does **not** by itself prove illegal discharge.

---

## 9. Acceptance Criteria

1. ByteTrack + dwell-time module processes mock detection JSON streams at $\le 5\text{ ms/frame}$ on RPi 4 (or equivalent benchmark).
2. On a 3-clip nighttime/low-light test suite (passing vehicle, 35 s lingering vehicle, occluded vehicle), achieve **IDF1 $\ge 75\%$**, **MOTA $\ge 70\%$**, zero false triggers on passing vehicles ($< 15\text{ s}$), and dwell-timer accuracy within **$\pm 2\text{ s}$** of ground truth.
3. Draft input/output JSON schemas are reviewed and signed off by Person A in `interface_proposals.md`.

---

## 10. References

1. Zhang, Y., et al. (2022). *ByteTrack: Multi-Object Tracking by Associating Every Detection Box*. ECCV 2022.
2. Cao, J., et al. (2023). *Observation-Centric SORT: Rethinking SORT for Robust Multi-Object Tracking (OC-SORT)*. CVPR 2023.
3. Bewley, A., et al. (2016). *Simple Online and Realtime Tracking (SORT)*. ICIP 2016.
4. Luiten, J., et al. (2021). *HOTA: A Higher Order Metric for Evaluating Multi-Object Tracking*. IJCV.
