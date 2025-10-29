Drowsiness Detector
A simple README for drowsiness_detector.py — step-by-step setup, how it works, how to run it, troubleshooting, and extras so you can get it running quickly.

File: drowsiness_detector.py
Run with:
python drowsiness_detector.py                 # use webcam
python drowsiness_detector.py --video file.mp4   # use a video file



1. Project overview
drowsiness_detector.py watches eye/face landmarks (via MediaPipe) and flags long eye closures (drowsiness). The script can use a webcam or a video file. It typically performs:


Capture frame (webcam or video).


Run MediaPipe Face Mesh (or Face Detection + Face Mesh).


Extract eye landmarks.


Compute an "eye openness" metric (e.g., Eye Aspect Ratio or relative distances).


If metric stays below a threshold for N consecutive frames → trigger warning/alert.


Display annotated frames and optional audio alarm (if implemented).



Note: The README describes the standard, common approach. If your script uses a different drowsiness logic (e.g., head pose only), adapt thresholds/landmarks accordingly.


2. Requirements
Minimum tested environment suggestions:


Python 3.8+ (Python 3.10 or 3.11 recommended)


OpenCV (opencv-python)


MediaPipe (mediapipe)


NumPy (numpy)


(Optional) playsound or simpleaudio for alarm sound


Example requirements.txt:
opencv-python>=4.6
mediapipe>=0.10
numpy>=1.21
playsound>=1.2.2    # optional, for simple alarm playback


3. Step-by-step setup (every step)
Follow these exact steps to prepare an environment and run the script.
3.1 Install Python (if you don't have it)


macOS: install Homebrew then brew install python
or download from https://python.org.


Linux: use your package manager (apt, dnf, etc.) or install from python.org.


Windows: download installer from https://python.org and check “Add to PATH”.


3.2 Fix pip not found (common mac zsh issue)
If pip command is not found (shell says zsh: command not found: pip), use:
python3 -m pip --version         # confirm pip exists
python3 -m pip install --upgrade pip setuptools wheel

Then use python3 -m pip install ... to install packages, or pip3 if available.
3.3 Create a virtual environment (recommended)
# create
python3 -m venv venv

# activate
# macOS / Linux
source venv/bin/activate

# Windows (PowerShell)
venv\Scripts\Activate.ps1

3.4 Install dependencies
From the project root (with venv activated):
python3 -m pip install -r requirements.txt
# or install manually:
python3 -m pip install opencv-python mediapipe numpy
# optional
python3 -m pip install playsound

3.5 (Optional) If MediaPipe install fails


Ensure you have a supported Python version (MediaPipe often supports 3.8–3.11).


On some platforms you may need to upgrade pip (see step 3.2).


For mac with M1/M2 chips: use a compatible wheel or run under Rosetta if necessary.



4. Usage
4.1 Webcam (default)
python drowsiness_detector.py

This opens your default webcam (usually device 0). Press q (or the key the script uses) to quit.
4.2 Process a video file
python drowsiness_detector.py --video path/to/your/video.mp4

4.3 Typical CLI options (example)
If your script uses argparse, it might accept:
--video      path to video file (optional)
--threshold  eye-closure threshold (optional)
--frames     consecutive frames before alarm (optional)
--camera     camera index (default 0)

Example:
python drowsiness_detector.py --video demo.mp4 --threshold 0.25 --frames 30


5. How it works — algorithm details (concise)


Face & landmarks detection: MediaPipe Face Mesh outputs many landmarks on face (including eye boundary points).


Eye openness metric: Compute a metric (common: Eye Aspect Ratio — EAR) that uses vertical vs horizontal eye landmark distances:


When the eye is open, EAR is larger; when closed, EAR drops.




Drowsiness decision: If EAR remains below a threshold for N consecutive frames, trigger alarm.


Display / Alarm: Draw texts/boxes on frames, optionally play an alarm sound or log.



Example EAR formula (conceptual):
EAR = (dist(p2,p6) + dist(p3,p5)) / (2 * dist(p1,p4))

where p1..p6 are specific eye landmark points. You can adapt to MediaPipe landmark indices.


6. Recommended constants and tuning


EAR threshold: 0.20–0.28 (depends on camera, face distance, person)


consecutive frames: 20–40 (at 30 FPS this is ~0.66–1.33 seconds)


Always test/tune thresholds with real video or webcam feed.



7. Example code snippet (run loop skeleton)
import cv2
# media pipe imports, numpy, etc.

cap = cv2.VideoCapture(0)  # or file
while True:
    ok, frame = cap.read()
    if not ok:
        break

    # run mediapipe face mesh
    # extract eye landmarks
    # compute eye metric (EAR)
    # update consecutive low-eye counter
    # if counter > threshold_frames: trigger alarm

    cv2.imshow("DrowsinessDetector", frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()


8. Troubleshooting


zsh: command not found: pip — use python3 -m pip install ... or install pip per step 3.2.


ModuleNotFoundError: No module named 'mediapipe' — ensure you installed mediapipe inside the active venv and are running the script with the same python.


MediaPipe import fails on install — upgrade pip, use supported Python version, or try a different wheel.


Camera not opening — check other apps aren’t using the camera; try VideoCapture(1) or a different index. On macOS, allow Camera access in System Preferences.


False positives / negatives — tune EAR threshold and consecutive frame count; improve lighting; move camera closer.


Performance slow — reduce frame size (cv2.resize) or run detection at lower frequency (process every 2nd/3rd frame).



9. Testing tips


Test with short videos showing clear blinks and long closures.


Print the computed EAR (or other metric) to console and plot it to choose thresholds.


Test across different people and distances from camera.



10. Optional additions & improvements


Add a GUI with threshold sliders (OpenCV trackbars) to tune threshold and frames in real time.


Save video with annotations using cv2.VideoWriter.


Use a lightweight classifier (if needed) for more robust detection.


Add head pose checks (if head tilting is a drowsiness cue).


Log events with timestamps.



11. Minimal README.md you can copy/paste
(Here’s a ready-made README.md you can use in your repo)
# Drowsiness Detector

Simple drowsiness detection using MediaPipe and OpenCV. Detects eye closure and raises a warning when eyes remain closed for a configurable number of frames.

## Requirements

- Python 3.8+
- opencv-python
- mediapipe
- numpy
- (optional) playsound or simpleaudio for alarm sound

## Installation

```bash
# create + activate venv (recommended)
python3 -m venv venv
source venv/bin/activate       # macOS / Linux
# Windows PowerShell: venv\Scripts\Activate.ps1

# install dependencies
python3 -m pip install -r requirements.txt
# or:
python3 -m pip install opencv-python mediapipe numpy playsound

If pip is not found, run:
python3 -m pip install --upgrade pip

Usage
From project folder:
# webcam
python drowsiness_detector.py

# or test a video file
python drowsiness_detector.py --video path/to/video.mp4

Press q to quit (or the key your script uses).
How it works


Capture frames from webcam or video.


Detect face landmarks with MediaPipe Face Mesh.


Compute eye openness (e.g., EAR).


If eye openness below a threshold for N frames → trigger alarm.


Tuning


EAR threshold: try 0.20–0.28


consecutive frames: try 20–40


Troubleshooting


Use python3 -m pip if pip fails.


Ensure camera permissions are allowed.


Install correct MediaPipe wheel for your Python version.


License
MIT

---

# 12. Final notes

- I created above assuming the common MediaPipe + EAR approach. If your `drowsiness_detector.py` uses a different metric or face-detection module, tell me which exact method or paste the full script and I’ll tailor the README to match exactly (I can update the thresholds, landmarks, exact CLI options and code comments).
- If you want, I can also produce:
  - a `requirements.txt` file,
  - a sample `config` section in the script, or
  - a small `README` badge and short project description for your GitHub repo.

Want me to generate a `requirements.txt` and a one-file `README.md` ready to paste into your repo now?
