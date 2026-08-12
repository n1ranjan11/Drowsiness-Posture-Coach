# Drowsiness-Aware Posture Coach

Real-time fatigue and posture monitoring using your webcam. Detects drowsiness signals and posture degradation, fuses them into a single alert score, and warns you with audio beeps and on-screen overlays before things get serious.

---

## How it works

The system runs two MediaPipe models on every frame:

- **Face Mesh** — tracks 468 facial landmarks to compute eye aspect ratio (EAR), mouth aspect ratio (MAR), blink rate, head nod, and yawn detection
- **Pose** — tracks 33 body landmarks to compute neck angle, spine angle, and shoulder asymmetry

These feed into two independent scores that are fused into a single alert score:

| Score | Formula |
|---|---|
| **Drowsiness** | 0.40 × EAR + 0.20 × sustained closure + 0.20 × yawn + 0.10 × low blink rate + 0.10 × nod |
| **Posture** | 0.50 × neck deviation + 0.30 × spine deviation + 0.20 × shoulder asymmetry |
| **Alert score** | 0.60 × Drowsiness + 0.40 × Posture |

### Alert levels

| Level | Score | Message |
|---|---|---|
| 1 | ≥ 30 | Mild drowsiness or slouch detected |
| 2 | ≥ 55 | Drowsiness or posture degradation — sit up and take a breath |
| 3 | ≥ 75 | Critical — immediate attention needed |

Each level triggers a distinct audio beep (generated as pure sine waves — no external audio files needed) and a HUD overlay on the video feed. Beeps play in a background thread so they never block the frame loop.

### Calibration

On startup the system runs a 2-second calibration pass to set your personal baseline for neck angle, spine angle, and EAR. Press **C** at any time to recalibrate (e.g. after adjusting your chair). A drift warning is shown if you haven't recalibrated in over 5 minutes.

---

## Requirements

- Python 3.11
- Webcam

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Usage

Open `drowsiness_posture_coach.ipynb` in VS Code or Jupyter and run all cells. The session starts automatically.

**Controls while running:**

| Key | Action |
|---|---|
| `C` | Recalibrate baseline |
| `S` | Snooze alerts for 5 minutes |
| `Q` / `ESC` | Quit |

---

## Session logging

Every session is saved as a CSV in the `session_logs/` folder, named by timestamp (e.g. `session_logs/20260812_152129.csv`). Each row captures:

`timestamp`, `frame`, `ear_left`, `ear_right`, `ear_avg`, `mar`, `blink_count`, `yawn_count`, `neck_angle`, `spine_angle`, `shoulder_asym`, `drowsy_score`, `posture_score`, `alert_score`, `alert_level`

---

## Project structure

```
drowsiness-posture-coach/
├── drowsiness_posture_coach.ipynb   # main notebook
├── requirements.txt
├── README.md
└── session_logs/                    # auto-created at runtime
```

---

## Configuration

All thresholds are defined at the top of the notebook under the **Configuration** section and can be tuned without touching any logic code. Key parameters:

| Parameter | Default | Description |
|---|---|---|
| `EAR_THRESHOLD` | 0.25 | Eye closure threshold |
| `MAR_YAWN_THRESHOLD` | 0.60 | Yawn detection threshold |
| `NECK_WARN_DEG` | 15° | Neck angle warning |
| `SPINE_WARN_DEG` | 20° | Spine angle warning |
| `SNOOZE_DURATION` | 300s | Alert snooze duration |
| `TARGET_FPS` | 15 | Camera capture rate |

---

## Dependencies

| Package | Purpose |
|---|---|
| `mediapipe` | Face Mesh and Pose landmark detection |
| `opencv-python` | Camera capture and frame display |
| `numpy` | Numerical operations and smoothing |
