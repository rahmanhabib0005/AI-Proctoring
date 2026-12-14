# Hybrid Examination & Smart Proctoring Platform

## Development and Test Record

This README documents the components implemented and tested so far in
the hybrid proctoring project. It reflects the test runs and outputs
recorded during development; it is not a claim of production readiness
or formal validation.

## 1. Project Environment

-   **Project directory:** `~/auto-oep-test/hybrid-proctoring`
-   **Python environment:** `~/auto-oep-test/.venv`
-   **Python version:** 3.11.15
-   **Core libraries used:** MediaPipe, OpenCV (`opencv-python`), NumPy,
    and DeepFace
-   **Face recognition model:** DeepFace `Facenet512`
-   **Face recognition detector backend:** `retinaface`

Activate the environment before running project scripts:

``` bash
cd ~/auto-oep-test/hybrid-proctoring
source ../.venv/bin/activate
```

## 2. Components Tested

### 2.1 Face Presence Tracker

**Script:** `tests/face_presence_tracker.py`

Tested behavior:

-   Runs MediaPipe FaceDetector in video mode.
-   Uses camera index `0` with a 640 × 480 capture configuration.
-   Detects transitions between `NO_FACE` and `NORMAL`.
-   The test completed without terminal errors.
-   Observed frame rate was approximately 16.7--17.4 FPS.

The basic tracker test did not establish that event JSON logging or
face-box drawing is implemented. A multiple-person scenario was not
conclusively recorded in the test results available for this README.

### 2.2 Live Gaze / Head-Pose Proctoring

**Script:** `tests/live_gaze_proctoring.py`

Tested behavior:

-   Uses MediaPipe FaceLandmarker in VIDEO mode.
-   Configures detection for up to two faces.
-   Uses facial transformation matrices for head-pose estimation.
-   Uses a 15-degree pose threshold.
-   Applies a 2-second sustained-behavior threshold for
    looking-direction and pose events.
-   Writes recorded events to
    `results/live_gaze_proctoring_events.json`.

Decision behavior recorded in the implementation:

  Condition                                             Decision behavior
  ----------------------------------------------------- -------------------
  Looking / gaze direction sustained beyond threshold   WARNING
  No face for less than 2 seconds                       IGNORE
  No face for 2--5 seconds                              WARNING
  No face for more than 5 seconds                       VIOLATION
  Multiple faces for less than 1 second                 IGNORE
  Multiple faces for at least 1 second                  HIGH

Event scores recorded:

  Event type                   Score
  -------------------------- -------
  Looking-direction events         1
  `NO_FACE`                        3
  `MULTIPLE_FACES`                 5

A 60.48-second run completed with 5 recorded events, a total score of 7,
and `MEDIUM_RISK`. A separate short run produced no events because
observed behaviors did not exceed the configured duration thresholds.

**Terminology note:** The integrated system currently estimates looking
direction from head pose. This is not equivalent to precise eye-gaze
tracking.

### 2.3 Live Identity Proctoring

**Script:** `tests/live_identity_proctoring.py`

Tested configuration:

-   Face detector model: `tests/models/blaze_face_short_range.tflite`
-   Face landmark model: `tests/models/face_landmarker.task`
-   Reference image: `test_data/database/student_1/student_1.jpg`
-   DeepFace model: `Facenet512`
-   Detector backend: `retinaface`
-   Verification interval: 3 seconds
-   Identity distance threshold: `0.300`
-   Pose threshold: 15 degrees

A recorded run lasted 24.23 seconds and generated four identity-mismatch
events. Its total identity event score was 40 and its session risk was
`CRITICAL_RISK`.

The integrated replacement described below uses a
two-consecutive-failure policy; that is a separate, later test and
should not be confused with the earlier standalone run.

### 2.4 Proctoring Decision Engine

**Script:** `tests/proctoring_decision_engine.py`

The decision engine was syntax-checked and functionally tested using
`results/proctoring_events.json`.

Test input included:

-   Three `LOOKING_RIGHT` events lasting 2.5, 3.0, and 4.0 seconds.
-   Two `NO_FACE` events lasting 2.5 and 6.0 seconds.
-   One `MULTIPLE_FACES` event lasting 1.5 seconds.

Observed decisions:

  Event                Duration Decision      Score
  ------------------ ---------- ----------- -------
  `LOOKING_RIGHT`       2.5 sec WARNING           1
  `LOOKING_RIGHT`       3.0 sec WARNING           1
  `LOOKING_RIGHT`       4.0 sec WARNING           1
  `NO_FACE`             2.5 sec WARNING           3
  `NO_FACE`             6.0 sec VIOLATION         3
  `MULTIPLE_FACES`      1.5 sec HIGH              5

**Test result:** 6 events, total score 14, `CRITICAL_RISK`.

Output: `results/proctoring_decisions.json`

### 2.5 Proctoring Event Aggregator

**Script:** `tests/proctoring_event_aggregator.py`

The aggregator was syntax-checked and functionally tested against the
decision report.

Observed aggregation:

  ----------------------------------------------------------------------------------------
  Event type           Occurrences      Total    Average    Maximum      Total Highest
                                     duration   duration   duration      score severity
  ------------------ ------------- ---------- ---------- ---------- ---------- -----------
  `LOOKING_RIGHT`                3    9.5 sec   3.17 sec    4.0 sec          3 WARNING

  `NO_FACE`                      2    8.5 sec   4.25 sec    6.0 sec          6 VIOLATION

  `MULTIPLE_FACES`               1    1.5 sec    1.5 sec    1.5 sec          5 HIGH
  ----------------------------------------------------------------------------------------

Session result: 6 events, 3 event types, score 14, `CRITICAL_RISK`.

Output: `results/proctoring_aggregation.json`

### 2.6 Proctoring Escalation

**Script:** `tests/proctoring_escalation.py`

The escalation module was syntax-checked and functionally tested.

Rules recorded in the implementation:

-   Looking-direction events: 3 occurrences produce `REPEATED_WARNING`;
    5 produce `ESCALATED`.
-   `NO_FACE` and `MULTIPLE_FACES`: 2 occurrences produce
    `REPEATED_WARNING`; 3 produce `ESCALATED`.
-   `IDENTITY_MISMATCH`: one or more occurrences produce `CRITICAL`.

In the recorded test, `LOOKING_RIGHT` (3 occurrences) and `NO_FACE` (2
occurrences) were classified as `REPEATED_WARNING`; `MULTIPLE_FACES` (1
occurrence) remained `NORMAL`.

Output: `results/proctoring_escalation.json`

### 2.7 Proctoring Session Summary

**Script:** `tests/proctoring_session_summary.py`

The session summary module was syntax-checked and functionally tested.

For the six-event test data, it reported:

-   6 total events.
-   Total score 14.
-   `CRITICAL_RISK`.
-   3 unique event types.
-   2 repeated event types.
-   0 escalated events.

Output: `results/proctoring_session_summary.json`

### 2.8 Live Session Post-Processing Pipeline

**Script:** `tests/live_session_pipeline.py`

This script is a post-processing pipeline. It reads the event JSON
produced by the live system and generates downstream decisions,
aggregation, escalation, and a session summary. It is not itself the
webcam capture loop.

Generated reports:

-   `results/live_proctoring_decisions.json`
-   `results/live_proctoring_aggregation.json`
-   `results/live_proctoring_escalation.json`
-   `results/live_proctoring_session_summary.json`

The pipeline was run successfully against two recorded input cases:

1.  A six-event sample containing `NO_FACE` and looking-direction
    events. It produced 6 events, score 8, and `HIGH_RISK`.
2.  The integrated identity-mismatch test described in Section 3. It
    preserved the identity event as `CRITICAL` and listed it as
    escalated.

## 3. Integrated Live Proctoring System

**Script:** `tests/live_proctoring_system.py`

The replacement version was installed after backing up the previous
file:

``` bash
cp tests/live_proctoring_system.py tests/live_proctoring_system.py.backup
cp ~/Downloads/live_proctoring_system.py tests/live_proctoring_system.py
python -m py_compile tests/live_proctoring_system.py
```

The syntax check completed without reporting an error.

### 3.1 Integrated capabilities exercised

The integrated test run exercised:

-   MediaPipe face detection and face landmark processing.
-   Head-pose / looking-direction event detection.
-   No-face event detection.
-   DeepFace identity verification against the registered reference
    image.
-   Two-consecutive-failed-verification confirmation.
-   Event scoring and session risk calculation.
-   JSON event report generation.

### 3.2 Two-consecutive-failure identity policy

Configuration recorded in the output:

-   Required consecutive mismatches: `2`
-   Verification interval: `3.0` seconds
-   Distance threshold observed in console output: `0.300000`

The test sequence was:

    Attempt Verification result     Distance Expected handling
  --------- --------------------- ---------- ----------------------------------------
          1 Failed                  1.040607 First failure; do not confirm mismatch
          2 Passed                  0.181660 Reset failure streak
          3 Passed                  0.246756 Verified
          4 Failed                  1.146457 First consecutive failure
          5 Failed                  0.710031 Confirm identity mismatch
          6 Passed                  0.256796 Successful verification after mismatch

The console output showed one `IDENTITY_MISMATCH` event after the second
consecutive failed attempt. This supports the intended two-failure
confirmation behavior in this test run.

### 3.3 Integrated test result

The run lasted 20.61 seconds and produced:

  Metric                             Result
  ------------------- ---------------------
  Total events                            1
  Event type            `IDENTITY_MISMATCH`
  Event duration               1.86 seconds
  Identity distance                0.710031
  Decision                         CRITICAL
  Event score                            10
  Session score                          10
  Session risk                  `HIGH_RISK`

Output: `results/live_proctoring_events.json`

The event JSON recorded the policy, event timestamp, elapsed session
time, face count, decision, score, and identity distance.

### 3.4 Downstream pipeline result for identity mismatch

After the integrated run, `python tests/live_session_pipeline.py`
completed successfully.

The final session summary reported:

  Metric                                  Result
  ------------------------ ---------------------
  Session duration                 20.61 seconds
  Total events                                 1
  Total score                                 10
  Session risk                       `HIGH_RISK`
  Unique event types                           1
  Highest severity event     `IDENTITY_MISMATCH`
  Highest severity level                       4
  Repeated event count                         0
  Escalated event count                        1
  Escalated events           `IDENTITY_MISMATCH`

The aggregation report recorded one identity mismatch, 1.86 seconds
total duration, score 10, and highest severity `CRITICAL`.

## 4. Current Output Files

The following output files have been generated in the recorded tests.
Files are created by the corresponding scripts when those scripts run;
not every file is necessarily present after every test.

  ------------------------------------------------------------------------------------
  File                                             Purpose
  ------------------------------------------------ -----------------------------------
  `results/live_gaze_proctoring_events.json`       Events from the standalone live
                                                   gaze / head-pose test

  `results/live_identity_proctoring_events.json`   Events from the standalone identity
                                                   test

  `results/proctoring_events.json`                 Sample input used to test the
                                                   decision engine

  `results/proctoring_decisions.json`              Decisions and scores for sample
                                                   events

  `results/proctoring_aggregation.json`            Event-type aggregation

  `results/proctoring_escalation.json`             Escalation results

  `results/proctoring_session_summary.json`        Sample session summary

  `results/live_proctoring_events.json`            Events from the integrated live
                                                   system

  `results/live_proctoring_decisions.json`         Decisions generated by the live
                                                   pipeline

  `results/live_proctoring_aggregation.json`       Aggregation generated by the live
                                                   pipeline

  `results/live_proctoring_escalation.json`        Escalation generated by the live
                                                   pipeline

  `results/live_proctoring_session_summary.json`   Final live session summary
  ------------------------------------------------------------------------------------

## 5. Commands Used for Validation

Activate the virtual environment first, then run the relevant checks.

Syntax-check the integrated script:

``` bash
python -m py_compile tests/live_proctoring_system.py
```

Run the integrated webcam system:

``` bash
python tests/live_proctoring_system.py
```

Inspect the integrated event report:

``` bash
python -m json.tool results/live_proctoring_events.json
```

Run downstream processing:

``` bash
python tests/live_session_pipeline.py
```

Inspect the final session summary:

``` bash
python -m json.tool results/live_proctoring_session_summary.json
```

## 6. Known Limitations and Items Not Yet Established

The tests recorded so far demonstrate successful execution of the listed
scripts and the specific scenarios described above. They do not
establish production readiness.

Items to address or validate in later development:

1.  **Incident management:** The current reports aggregate by event
    type; they do not yet establish robust incident identity,
    continuity, or merging of repeated detections into one incident.
2.  **Risk-score duplication:** Repeated detections may accumulate
    scores independently. A future incident layer should define when
    detections belong to the same incident and how scoring is applied.
3.  **Escalation semantics:** The occurrence-count rules should be
    reviewed alongside event severity and timing. A high-severity event
    should not be misleadingly represented by a lower-severity
    repeated-warning label.
4.  **Eye-gaze precision:** The integrated system uses head-pose
    estimation for looking direction. Precise eye-gaze tracking has not
    been established by these tests.
5.  **Multiple-face integrated test:** The recorded integrated identity
    run does not demonstrate a dedicated two-person test scenario.
6.  **Long-duration and stress testing:** The recorded webcam sessions
    are short. Longer sessions, resource stability, and sustained
    performance still need testing.
7.  **Identity robustness:** The recorded identity test covers one
    reference image and one student scenario. Performance across
    lighting, camera quality, pose, and different students has not been
    established.
8.  **Session/report consistency:** Future work should validate session
    identifiers and ensure all generated reports belong to the same
    session.
9.  **Human review and privacy:** Automated flags should be treated as
    evidence for review, not as a standalone determination of academic
    misconduct. Secure handling, retention, access control, and consent
    for face data need to be designed before deployment.

## 7. Current Development Status

The following components have been executed and tested in the
development environment:

-   Face presence tracking.
-   Live face / head-pose event detection.
-   Standalone identity verification.
-   Decision engine.
-   Event-type aggregation.
-   Escalation rules.
-   Session summary generation.
-   Integrated live proctoring with two-consecutive-failure identity
    confirmation.
-   Downstream pipeline processing of a confirmed identity mismatch.

**Recommended next phase:** implement incident management and evidence
collection while preserving the currently tested detection and
identity-verification behavior.
