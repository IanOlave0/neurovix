# NeuroVix

> Facial asymmetry measurement from an ordinary camera, processed locally,
> to study whether it is reliable enough to follow facial recovery after
> stroke. Research prototype, not a medical device.

**Status:** Phase 1 — Geometric MVP (complete) · Direction updated Nov 2026 ([why](#why-the-direction-changed-nov-2026))

## Problem

- Cerebrovascular disease caused 34,784 deaths in Mexico in 2024, the 7th national cause of death (INEGI, EDR 2024).
- Facial palsy is common after stroke: 43% of 5,987 patients in the first week, and 63% of them still had symptoms at day 7 (Lu et al., *Clin Rehabil* 2025, doi:10.1177/02692155251391672).
- How facial recovery is assessed varies: clinical observation is the most common method among UK professionals, and there is no agreed core outcome set (Eroğlu et al. 2025, doi:10.1111/1460-6984.70127; 2026, doi:10.1186/s13063-026-09556-z).
- **Open question:** is a camera-based index stable enough between sessions to detect week-to-week change in home-like conditions? We did not find this reported ([literature](docs/literature.md)).

## Why the direction changed (Nov 2026)

The first version (V1) aimed at stroke triage in ambulances. Three findings changed it:

1. Smartphone stroke screening already exists, including offline apps ([literature](docs/literature.md), F10–F14).
2. An interview with a health professional with prehospital and rehabilitation experience (one person; preliminary evidence): phone use is not allowed during emergency care because gloves must stay sterile, and they did not report hesitation when facing facial asymmetry.
3. The same interview: facial recovery is followed weekly by nurses and monthly by physicians with varying scales, and families do daily exercises at home between sessions.

V2 is **"measure before monitoring"**: first show whether the measurement is reliable enough for follow-up, then consider patients.

## Solution

Turn an ordinary camera into a measurement that knows its own limits:

1. **Capture** of a short face video (rest and simple gestures)
2. **3D landmarking** with MediaPipe Face Landmarker (478-pt topology), on CPU, offline
3. **Interpretable asymmetry index**, static and kinematic, reported by region (eyes, mouth, forehead; region-wise reporting planned)
4. **Quality check and abstention**: say when a capture cannot be measured (planned, learned model)
5. **Session summary** for the clinician; never a diagnosis

## Design principles (non-negotiable)

| Principle | Implication |
|---|---|
| **Support, not diagnosis** | Never outputs a diagnosis. Complements, never replaces, in-person assessment. |
| **100% local** | Video never leaves the device. Privacy by design. |
| **Interpretable core first** | Defensible geometric index before any classifier. ML enters where it earns its place (capture quality). |
| **Region-wise, not rule-based** | Upper-face weakness is common in central palsy (Wongwandee & Hongdusit 2025, doi:10.3390/neurolint17010012), so forehead sparing is not used as a rule. |

## Scope & claims

NeuroVix validates **measurement**, not diagnosis. Its contribution is how
rigorously the measurement is evaluated.

| This project aims to show | This project does **not** claim |
|---|---|
| Between-session reliability (ICC, SEM, minimal detectable change) per region, in home-like conditions (sitting, reclined, lying), with healthy volunteers | That it detects stroke, or any sensitivity/specificity for stroke |
| Sensitivity to changes of known size (controlled synthetic asymmetry) | That it improves recovery or replaces clinical scales |
| A learned quality model that rejects unreliable captures | That reliability in healthy volunteers holds for patients |
| Landmark error and the peripheral → central gap on public clinical data, if access is obtained | That results on chronic or peripheral data hold for acute stroke |

No patient will be recorded without ethics committee approval. Why the line
is drawn here: [protocol §1.1](docs/protocol.md) · available data and its
limits: [datasets](docs/datasets.md).

## Stack

- **Capture / landmarks:** Python · OpenCV · MediaPipe FaceMesh
- **Features:** NumPy / SciPy (3D vector geometry, scale and pose normalization)
- **ML (Phase 2):** Scikit-learn / XGBoost
- **Deployment (Phase 3+):** ONNX / TFLite

## Repo structure

```
neurovix/
├── README.md
├── requirements.txt     # Pinned environment (see Setup below)
├── src/
│   ├── capture.py       # Camera loop: real timestamps + rest baseline
│   ├── mesh.py          # FaceLandmarker VIDEO mode -> pixel-space mesh
│   ├── landmarks.py     # Documented index constants + validation (R7 net)
│   ├── normalize.py     # Scale + rest-referenced pose gates (R4)
│   ├── pose.py          # Rest-referenced 2D alignment backend
│   ├── index.py         # Interpretable static + proportional dynamic index
│   ├── warp.py          # Controlled pixel deformation (R7 experiment)
│   └── demo.py          # Live demo: overlay + metrics + per-frame CSV logs
├── scripts/
│   └── r7_validate.py   # R7 follow-through experiment
├── tests/               # pytest suite (36 tests)
└── docs/
    ├── roadmap.md       # Phases, deliverables, acceptance criteria
    ├── protocol.md      # Experimental design: question, features, evaluation
    ├── risks.md         # Risk analysis with evidence
    ├── literature.md    # Literature survey (18 notes) + confirmed gaps
    ├── datasets.md      # Candidate datasets, access status, claim limits
    └── experiments/     # Reproducible experiment reports (no face images)
```

## Setup (reproducible)

Requirements: Python 3.11 (via `uv`), a webcam, ~100 MB disk.

```bash
git clone https://github.com/IanOlave0/neurovix.git
cd neurovix
uv venv --python 3.11
uv pip install --python .venv/bin/python -r requirements.txt
mkdir -p models
curl -sL -o models/face_landmarker.task \
  https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task
.venv/bin/python -m pytest tests/   # expect: all passing
.venv/bin/python -m src.demo        # live window (q=quit, r=rest baseline)
```

Notes:

- `models/` is git-ignored by design (regenerable artifact; biometric data
  is never versioned). The model URL also lives in `src/mesh.py`.
- `runs/` (per-frame CSV logs) and `data/` (experiment captures) are local
  only and never committed.
- See `docs/roadmap.md` for phases and acceptance criteria.

## Demo

[![NeuroVix live demo](https://img.youtube.com/vi/-PTMb1_zJOQ/0.jpg)](https://youtu.be/-PTMb1_zJOQ)

Live asymmetric-smile measurement with real-time mesh overlay and pose-aware
validity display. Research prototype — not a medical device.

## Medical disclaimer

This project is research and education. **It is not a medical device, does
not diagnose, and does not replace professional care.** At any sign of
stroke, call emergency services immediately.
