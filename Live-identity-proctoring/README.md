# Hybrid Proctoring --- Identity Verification Module

## Overview

This work implemented and tested a live identity-proctoring component
for the `hybrid-proctoring` project. The component compares the person
visible to the webcam with a registered student's reference photograph,
monitors face presence and head pose, records proctoring events, and
produces a JSON session report.

The main script is:

``` text
tests/live_identity_proctoring.py
```

## Work completed

### 1. Python environment setup

The project uses a Python virtual environment located at:

``` text
~/auto-oep-test/.venv
```

From the `hybrid-proctoring` directory, activate it with:

``` bash
source ../.venv/bin/activate
```

The environment initially did not have `pip`, so `ensurepip` was used to
restore it. The required packages were then installed, including:

-   MediaPipe
-   OpenCV (`opencv-python`)
-   NumPy
-   DeepFace

The environment was checked by importing MediaPipe, OpenCV, and NumPy.
DeepFace was subsequently installed when the identity script reported
that the module was missing.

### 2. Live face detection and landmark processing

The script uses MediaPipe Tasks in video mode:

-   BlazeFace short-range model for face detection.
-   Face Landmarker model for facial landmarks and facial transformation
    matrices.
-   A face confidence setting of `0.5`.
-   The webcam is opened through OpenCV at a requested resolution of 640
    × 480.

The script distinguishes these face-count conditions:

-   `NO_FACE`: no face detected.
-   `MULTIPLE_FACES`: more than one face detected.
-   A single detected face: continue with pose analysis and identity
    verification.

### 3. Head-pose monitoring

The script derives yaw and pitch from the facial transformation matrix
and classifies head direction using a configured threshold of 15
degrees.

The pose history is smoothed using a deque of up to seven frames. The
monitored directions are:

-   `LOOKING_LEFT`
-   `LOOKING_RIGHT`
-   `LOOKING_UP`
-   `LOOKING_DOWN`

A forward-facing person is treated as `NORMAL` for the pose check.

### 4. Identity verification with DeepFace

The script compares each eligible webcam frame with the registered
reference image:

``` text
test_data/database/student_1/student_1.jpg
```

The configured verification settings are:

-   Model: `Facenet512`
-   Detector backend: `retinaface`
-   `enforce_detection=False`
-   Verification interval: 3 seconds

DeepFace returns a verification result and a distance. The script uses
the verification result to set the identity state:

-   `VERIFIED` when DeepFace reports a match.
-   `IDENTITY_MISMATCH` when DeepFace reports no match.
-   `VERIFICATION_ERROR` if verification raises an exception.

The distance is displayed and included in an identity-mismatch event
when available. The threshold is read from the DeepFace verification
result; the script does not hard-code a `0.300` threshold.

### 5. Event decisions and risk scoring

The current event score configuration is:

  Event                   Score
  --------------------- -------
  `LOOKING_LEFT`              1
  `LOOKING_RIGHT`             1
  `LOOKING_UP`                1
  `LOOKING_DOWN`              1
  `NO_FACE`                   3
  `MULTIPLE_FACES`            5
  `IDENTITY_MISMATCH`        10

The current decision rules are:

  Event                 Duration / condition     Decision
  --------------------- ------------------------ -------------
  Looking direction     Less than 2 seconds      `IGNORE`
  Looking direction     2 seconds or more        `WARNING`
  `NO_FACE`             Less than 2 seconds      `IGNORE`
  `NO_FACE`             2--5 seconds inclusive   `WARNING`
  `NO_FACE`             More than 5 seconds      `VIOLATION`
  `MULTIPLE_FACES`      Less than 1 second       `IGNORE`
  `MULTIPLE_FACES`      1 second or more         `HIGH`
  `IDENTITY_MISMATCH`   Any recorded duration    `CRITICAL`

Risk is calculated from the accumulated session score:

  Session score   Risk
  --------------- -----------------
  0               `NORMAL`
  1--3            `LOW_RISK`
  4--7            `MEDIUM_RISK`
  8--12           `HIGH_RISK`
  More than 12    `CRITICAL_RISK`

These are the script's current configured rules. They are project logic,
not a validated academic or institutional cheating policy.

### 6. Event-distance tracking correction

During testing, the console showed a successful verification followed by
an `IDENTITY_MISMATCH` event that displayed the successful
verification's distance. This happened because the event was finalized
after the state changed, while the code passed the latest global
identity distance to the previous event.

The updated script keeps a separate `previous_identity_distance` for the
state currently being timed. When a state ends, its event is finalized
using the distance associated with that state. A new mismatch state
captures its own distance, and a successful verification does not
overwrite the distance attached to the preceding mismatch event.

This corrects the event's distance association. It does not mean that a
previous mismatch event was necessarily false: it can represent a
mismatch period that ended when a later verification succeeded.

### 7. Session report and cleanup

At the end of a session, the script writes a JSON report to:

``` text
results/live_identity_proctoring_events.json
```

The report contains:

-   Session duration
-   Total event count
-   Total score
-   Overall session risk
-   Event counts by event type
-   Individual event records, including timestamp, duration, face count,
    decision, score, and identity distance when available

The script also releases the webcam, closes OpenCV windows, and closes
the MediaPipe task objects during cleanup.

## Test execution history

The identity-proctoring script was run successfully after the missing
DeepFace dependency was installed. A test session reported:

-   Session duration: 24.23 seconds
-   Total events: 4
-   Total score: 40
-   Session risk: `CRITICAL_RISK`
-   Output: `results/live_identity_proctoring_events.json`

The console included both successful and unsuccessful
identity-verification results. The event-distance association issue was
then identified and addressed in the updated script.

**Important:** The recorded run above was from before the event-distance
correction. The updated script must be run again to verify the
correction. Successful script execution and syntax compilation do not,
by themselves, establish that identity matching is accurate under all
lighting, camera, appearance, or spoofing conditions.

## How to run

From the project directory:

``` bash
cd ~/auto-oep-test/hybrid-proctoring
source ../.venv/bin/activate
```

Check syntax:

``` bash
python -m py_compile tests/live_identity_proctoring.py
```

Run the live test:

``` bash
python tests/live_identity_proctoring.py
```

Press **Q** in the webcam window to end the session. The JSON report is
written to `results/live_identity_proctoring_events.json`.

## Required project files

The script expects these files to exist relative to the project root:

``` text
tests/models/blaze_face_short_range.tflite
tests/models/face_landmarker.task
test_data/database/student_1/student_1.jpg
```

It also expects the Python dependencies listed above to be installed in
the active virtual environment and a working webcam to be available.

## Current status and next steps

The live identity-proctoring script has been executed, and the initial
dependency and event-distance issues have been addressed in the updated
version. The updated version still needs a fresh run and review of its
generated JSON report.

Recommended next validation tasks:

1.  Run the updated script and confirm it compiles and starts.
2.  Test with the registered student in stable lighting and camera
    positioning.
3.  Test with a different person and confirm that mismatches are
    recorded.
4.  Confirm that a successful verification ends a mismatch state and
    that the previous event retains the failed verification's distance.
5.  Inspect the JSON report and compare event timestamps, durations,
    decisions, scores, and distances with the console output.
6.  Test no-face and multiple-face conditions separately.
7.  Review thresholds and scoring against the project's examination
    policy before using the risk score for real exam decisions.

## Scope note

This README documents the identity-proctoring work and the behavior
configured in the current script. It does not claim that the complete
examination platform, database integration, blockchain certificate
verification, or digital-twin analytics have been implemented by this
work.
