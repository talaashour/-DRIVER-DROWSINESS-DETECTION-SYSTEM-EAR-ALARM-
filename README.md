# Automated Eye-Blink and Drowsiness Detection System

A real-time driver monitor. It tracks the eyes with facial landmarks, computes the
**Eye Aspect Ratio (EAR)**, counts how long the eyes stay closed, and sounds an
**audio alarm** when a closure lasts longer than a normal blink (1 second by default).

---

## 1. How it works

```
Webcam frame
   │
   ▼
MediaPipe Face Landmarker ── 478 face points (we use 6 per eye)
   │
   ▼
EAR = (|p2-p6| + |p3-p5|) / (2·|p1-p4|)       open ≈ 0.25-0.35, closed ≈ 0.05-0.15
   │
   ▼
Smoothing (median of last 3 frames)
   │
   ▼
EAR < threshold ?  ──► closed-frame counter (temporal threshold)
   │
   ├─ closure shorter than 1 s  → BLINK (counted, no alarm)
   └─ closure reaches 1 s       → DROWSY EVENT → alarm ON until eyes reopen
```

Eye landmarks (MediaPipe indices, order p1…p6):

```
        p2   p3                 right eye: 33, 160, 158, 133, 153, 144
    p1          p4              left eye : 362, 385, 387, 263, 373, 380
        p6   p5
```

**Why a counter?** A blink lasts about 0.1–0.4 s. Only a closure lasting
`drowsy_frames = ceil(seconds × FPS)` frames in a row (30 frames at 30 FPS) raises the alarm.

**Safety choices that support "zero missed drowsy events":**
- *Gap tolerance:* a closure is not reset by up to ~0.1 s of "open" frames (landmark glitches).
- *No face = closed:* if the head drops forward and the face is lost, the counter keeps running.
- *Personal calibration:* at start-up, 5 s of open eyes sets a threshold for the specific driver
  (70 % of their normal open-eye EAR).

### What the Kaggle dataset is used for
EAR needs **no training**. The DDD dataset (face images in *Drowsy* / *Non Drowsy* folders) is used to:
1. **Choose the EAR threshold with evidence** (ROC curve on the training split), and
2. **Test** frame-level accuracy on a held-out test split.

The images are stills, so they cannot test durations. Durations are tested by simulation
(Level 2) and by the live webcam test (Level 3).

---

## 2. Project files

| File | What it does |
|---|---|
| `main.py` | **Real-time app**: webcam, EAR overlay, alarm, event log |
| `extract_ear.py` | Step 1: computes the EAR of every dataset image → `results/ear_values.csv` |
| `tune_threshold.py` | Step 2: picks the threshold → `results/threshold.json` + plots |
| `verify.py` | Step 4: runs all tests → `results/verification_report.md` |
| `src/ear.py` | EAR formula and eye landmark indices |
| `src/landmarks.py` | MediaPipe Face Landmarker wrapper (downloads the model on first run) |
| `src/detector.py` | Temporal counter / blink / drowsiness logic |
| `src/alarm.py` | Looping beep (Windows `winsound`, no extra install) |
| `src/data_utils.py` | Train/test split, ROC, metrics |
| `tests/test_logic.py` | Unit tests for EAR and the counter |

---

## 3. Setup (Windows, VS Code terminal)

Open the project folder in VS Code, then in the terminal:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m pytest -q
```

You should see `8 passed`.

> If `Activate.ps1` is blocked, run once:
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, then try again.
>
> If `pip install mediapipe` fails on Python 3.14, install Python 3.12 from python.org and create
> the venv with it: `py -3.12 -m venv venv`.

The first run downloads the face model (~4 MB) into `models/`, so you need internet the first time.

---

## 4. Run it, step by step

### Step 0 - Try the live demo right away (no dataset needed)
```powershell
python main.py
```
Keep your eyes open for the 5-second calibration, then try blinking (no alarm) and
closing your eyes for 2 seconds (alarm). Press **q** to quit.

### Step 1 - Download the dataset and compute EAR
Download from Kaggle: *Driver Drowsiness Dataset (DDD)*, then unzip it. Point `--data` at the
folder that **contains** the `Drowsy` and `Non Drowsy` folders.

```powershell
# quick check first (500 images per class, ~1 minute)
python extract_ear.py --data "C:\Users\YOU\Downloads\Driver Drowsiness Dataset (DDD)" --limit 500

# full run (can take 15-40 minutes; leave it running)
python extract_ear.py --data "C:\Users\YOU\Downloads\Driver Drowsiness Dataset (DDD)"
```

### Step 2 - Choose the threshold
```powershell
python tune_threshold.py
```
This creates `results/threshold.json`, `ear_histogram.png` and `roc_curve.png`.

### Step 3 - Live test (the "zero missed events" proof)
```powershell
python main.py
```
For each trial: **press `m`, then close your eyes for ~2 s**, then open them.
Between trials, look normally and blink. Do about 10 trials per condition, for example:

| Session | Condition |
|---|---|
| 1 | normal light, no glasses |
| 2 | dim light |
| 3 | with glasses |
| 4 | head slightly turned / tilted |

Each run saves `results/session_<date>_<time>.csv`.

Useful options:
```powershell
python main.py --seconds 1.5        # alarm after 1.5 s instead of 1.0 s
python main.py --no-calibrate       # use the dataset threshold only
python main.py --threshold 0.22     # force a threshold
python main.py --no-sound           # visual alert only
python main.py --log-frames         # log EAR of every frame (for plots)
python main.py --source video.mp4   # run on a recorded video
```

### Step 4 - Generate the verification report
```powershell
python verify.py
```
Open `results/verification_report.md` (in VS Code: right-click → *Open Preview*). It contains:

- **Level 1 - Dataset test:** accuracy, recall, precision, F1, AUC, and a confusion matrix on the DDD test split
- **Level 2 - Timing-logic test:** 300 simulated drowsy episodes, 300 × 30 s of normal blinking,
  boundary tests (0.5 / 0.8 / 1.2 / 1.5 s closures), and detection latency
- **Level 3 - Live test:** detected / missed trials per session, unmarked alarms, and latency
- **Conclusion** against the requirement "zero missed drowsy events"

---

## 5. Troubleshooting

| Problem | Fix |
|---|---|
| `Could not open video source '0'` | Close Zoom/Teams/Camera app; try `--source 1` |
| "no face" all the time | Face the camera, improve lighting, move closer |
| Alarm while eyes are open | Recalibrate with eyes fully open, or pass a lower `--threshold` |
| Alarm too slow / never | Check the EAR on screen when eyes are closed: it must drop below the threshold |
| `No images found` | `--data` must be the folder that contains `Drowsy` and `Non Drowsy` |
| No sound | Check the volume; press **s** to toggle sound on |

---

## 6. Key points for the defense

- **EAR is scale-invariant:** it is a ratio, so it does not depend on how far the driver is from the camera.
- **Threshold choice:** Youden's J (max TPR − FPR) on the training split; tested on a separate test split.
- **The temporal counter separates blinks from drowsiness:** frames = seconds × FPS, and FPS is measured at start-up.
- **Trade-off:** a lower closure time or higher threshold means fewer misses but more false alarms.
  The design favours never missing an event.
- **Limitations:** sunglasses hide the eyes; very dark scenes break landmark detection (an IR camera would help);
  DDD labels describe overall drowsiness (yawning, head pose), not only closed eyes.
- **Possible extensions:** yawning detection with Mouth Aspect Ratio (MAR), head-pose/nodding detection,
  PERCLOS (percentage of eye closure over a minute).

Reference: T. Soukupová and J. Čech, "Real-Time Eye Blink Detection using Facial Landmarks," CVWW 2016.
