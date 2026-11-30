# -DRIVER-DROWSINESS-DETECTION-SYSTEM-EAR-ALARM-

A real-time driver monitor. The webcam tracks your eyes, the program
computes the Eye Aspect Ratio (EAR), and if your eyes stay closed for
more than 1 second an ALARM goes off. Normal blinks are counted but
never trigger the alarm.

SHORT VERSION: do the one-time setup (PART 1), then run
               python main.py   (PART 2).
Parts 3-5 are only needed to redo the dataset analysis or the report.


WHAT YOU NEED
-------------
- Windows 10/11 laptop with a webcam
- Python 3.12 or newer   (check with:  python --version)
- VS Code (or any terminal)
- Internet the first time (to install libraries and the face model)


=====================================================================
PART 1 - ONE-TIME SETUP (about 5 minutes)
=====================================================================

1) Unzip the project. In VS Code: File > Open Folder, and select the
   folder that directly contains main.py.

   WARNING: "Extract All" often creates a folder inside a folder
   (drowsiness_project\drowsiness_project). Open the INNER one.

2) Open a terminal: Terminal > New Terminal.
   The end of the prompt must be the project folder, for example:
       PS C:\...\drowsiness_project>

3) Allow scripts (once per Windows user). Without this, step 5 fails
   with "running scripts is disabled on this system":

       Set-ExecutionPolicy -Scope CurrentUser RemoteSigned

   Type Y if it asks.

4) Create a virtual environment:

       python -m venv venv

5) Activate it:

       .\venv\Scripts\Activate.ps1

   You must now see (venv) at the start of the line.
   EVERY TIME you open a new terminal, run this activate command again.

6) Install the libraries:

       pip install -r requirements.txt

7) Check everything works:

       python -m pytest -q

   Expected result:  8 passed


=====================================================================
PART 2 - RUN THE LIVE DETECTOR   *** MAIN PROGRAM ***
=====================================================================

       python main.py

1) The first run downloads the face model (a few seconds).
2) A yellow CALIBRATING message appears: keep your eyes OPEN and look
   at the camera for 5 seconds. This measures YOUR normal eye opening.
3) Green outlines appear around your eyes, with the EAR value on top.
4) Try it:
   - Blink normally          -> "Blinks" counter goes up, no alarm
   - Close eyes for 2 sec    -> red DROWSINESS ALERT! banner + beeping
   - Open your eyes          -> the alarm stops

KEYS (click on the video window first):
   q  = quit
   m  = mark a test trial (press it, THEN close your eyes)
   s  = sound on/off

OPTIONS:
   python main.py --seconds 1.5     alarm after 1.5 s instead of 1 s
   python main.py --no-calibrate    skip calibration, use dataset
                                    threshold (0.219)
   python main.py --no-sound        visual alert only
   python main.py --source 1        use a second / external webcam


=====================================================================
PART 3 - DATASET ANALYSIS (OPTIONAL - results already included)
=====================================================================

The "results" folder already contains the analysis of the full Kaggle
dataset (ear_values.csv, threshold.json, charts). SKIP this part unless
you want to redo it.

1) Download the "Driver Drowsiness Dataset (DDD)" from Kaggle (free
   account) and unzip it.

2) Find the right folder path (usually inside an "archive" folder):

       Get-ChildItem -Path $HOME\Downloads -Directory -Recurse -Filter "Non Drowsy" | Select-Object FullName

   Use the printed path WITHOUT the final  \Non Drowsy

3) Quick test (1,000 images, about 20 seconds):

       python extract_ear.py --data "C:\Users\YOU\Downloads\archive\Driver Drowsiness Dataset (DDD)" --limit 500

4) Full run (about 41,000 images, about 15 minutes):

       python extract_ear.py --data "C:\Users\YOU\Downloads\archive\Driver Drowsiness Dataset (DDD)"

5) Choose the threshold:

       python tune_threshold.py


=====================================================================
PART 4 - LIVE TEST TRIALS (for the verification report)
=====================================================================

1) In the "results" folder, delete old practice logs (session_....csv
   files that were not proper test runs). Otherwise their alarms are
   counted as "unmarked alarms".

2) Run:  python main.py
   After calibration, do 10 trials:
       press m  ->  close your eyes ~2 seconds  ->  open them
   Blink normally between trials. Press q when done.

3) If possible, repeat as separate runs in other conditions:
       Run 1 - normal light, no glasses
       Run 2 - dim light
       Run 3 - with glasses
       Run 4 - head slightly turned

   Each run saves its own file: results\session_<date>_<time>.csv


=====================================================================
PART 5 - GENERATE THE VERIFICATION REPORT
=====================================================================

       python verify.py

This creates results\verification_report.md plus the charts.
(Open the .md file in VS Code and press Ctrl+Shift+V for the
formatted view.) Run it again any time after new trials - the report
and charts are rebuilt from all data in "results".

The report has three levels:
   1. Dataset test      - EAR accuracy on the 30% test split of DDD
   2. Timing-logic test - 300 simulated drowsy episodes and
                          2.5 hours of simulated normal blinking
   3. Live test         - trials detected vs. missed from your
                          webcam sessions


=====================================================================
TROUBLESHOOTING
=====================================================================

"running scripts is disabled on this system"
    -> Part 1, step 3

"No module named cv2" or "No module named mediapipe"
    -> You forgot to activate:  .\venv\Scripts\Activate.ps1

Terminal is in the wrong folder
    -> cd into the folder that contains main.py

"Could not open video source '0'"
    -> Close Zoom / Teams / Camera app, or try:  --source 1

"No images found" (extract_ear.py)
    -> --data must point to the folder CONTAINING the "Drowsy" and
       "Non Drowsy" folders (see Part 3, step 2)

"no face" shown on screen
    -> Face the camera, improve the lighting, move closer

Alarm goes off while eyes are open
    -> Restart and keep your eyes fully open during calibration

"pip install mediapipe" fails
    -> Install Python 3.12 and use:  py -3.12 -m venv venv

WARNING / INFO lines when starting
    -> Normal MediaPipe start-up messages, ignore them


=====================================================================
HOW IT WORKS (SHORT)
=====================================================================

  Webcam -> MediaPipe face landmarks (478 points, 6 per eye) -> EAR
         -> smoothing -> EAR < threshold? -> closed-frame counter
         -> closure shorter than 1 s = BLINK
         -> closure of 1 s or more   = DROWSY -> ALARM

  EAR = ( |p2-p6| + |p3-p5| ) / ( 2 x |p1-p4| )

             p2    p3
        p1              p4         open eye   ~ 0.25 - 0.35
             p6    p5              closed eye ~ 0.05 - 0.15

- Threshold 0.219, chosen from about 41,000 dataset images (ROC curve,
  Youden's J). At start-up it is replaced by a personal threshold
  from the 5-second calibration.
- Temporal counter: frames needed = 1 second x camera FPS
  (FPS is measured at start-up).
- Safety features: short landmark glitches don't reset the counter;
  losing the face (head dropping) counts as eyes closed.


=====================================================================
PROJECT FILES
=====================================================================

  main.py               Live webcam detector with alarm
  extract_ear.py        Computes EAR for every dataset image
  tune_threshold.py     Picks the EAR threshold + charts
  verify.py             Runs all tests -> verification report
  src\ear.py            EAR formula and eye landmark indices
  src\landmarks.py      MediaPipe face landmark wrapper
  src\detector.py       Blink / drowsiness counter logic
  src\alarm.py          Alarm sound
  src\data_utils.py     Train/test split, ROC, metrics
  tests\test_logic.py   Unit tests

Reference: T. Soukupova and J. Cech, "Real-Time Eye Blink Detection
using Facial Landmarks", CVWW 2016.
