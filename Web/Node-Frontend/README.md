# Smart Examination Platform --- Development Log

**Date:** 16 December 2026\
**Focus:** Next.js frontend setup and browser webcam/frame-capture
feasibility experiment

## 1. Objective

Begin the web frontend from scratch while preserving the existing Python
AI-proctoring work. The first technical risk selected for investigation
was browser webcam capture and controlled frame production for future
server-side AI processing.

The mobile target was clarified: the platform is intended to support
**Android and iOS**, but development will start with the **web
application**.

## 2. Architecture decisions

  -----------------------------------------------------------------------
  Area                                Decision
  ----------------------------------- -----------------------------------
  Web frontend                        Next.js with TypeScript

  Web development approach            Build and validate the web client
                                      first

  Mobile frontend (later)             React Native with Expo; Android and
                                      iOS targets

  Backend direction                   FastAPI

  AI execution                        Server-side Python services

  Real-time transport direction       WebSocket

  Initial frame target                5 FPS

  Target frame dimensions             640 × 480

  Initial concurrency target          100 students, to be benchmarked
                                      rather than assumed
  -----------------------------------------------------------------------

The web and mobile clients are expected to use the same backend APIs and
AI services. Camera capture and lifecycle handling will remain
platform-specific.

## 3. Environment and project setup

### Node.js

Node.js and npm were installed and verified:

-   Node.js: `v26.15.0`
-   npm: `11.21.3`

### Next.js

A new Next.js application was created successfully at:

``` text
hybrid-proctoring/
└── apps/
    └── web/
```

The application was created with the recommended Next.js defaults,
including:

-   Next.js 16.5.2
-   React
-   TypeScript
-   Tailwind CSS
-   ESLint
-   App Router

The generated project uses the `app/` directory directly; it does
**not** use a `src/` directory.

The development server was started successfully and the application
opened at `http://localhost:3000`.

### Existing Python work

The existing Python proctoring experiments and results were left in
place. At the time of inspection, the project root did not contain the
previously discussed `api/` directory or a `requirements*.txt` file. The
FastAPI ingestion scaffold has therefore **not yet been installed in the
local project**.

## 4. Webcam prototype

The default Next.js page was replaced with a client-side webcam
experiment in:

``` text
apps/web/app/page.tsx
```

The first version implemented:

-   Browser camera permission request using
    `navigator.mediaDevices.getUserMedia()`.
-   Live video preview using an HTML video element.
-   Video constraints requesting 640 × 480 and front-facing camera.
-   Audio capture disabled.
-   Start Camera and Stop Camera controls.
-   Camera track cleanup when stopping the camera or unmounting the
    component.

The webcam preview started and stopped successfully in the browser.

**Important:** `ideal: 640 × 480` is a requested camera setting. The
browser may negotiate a different resolution, so the actual track
settings were inspected in the experiment.

## 5. Frame-capture experiment

The webcam prototype was extended to capture frames from the **existing
video stream**. It did not open a second camera stream.

Initial capture settings:

  Setting                          Value
  -------------------------- -----------
  Target capture rate              5 FPS
  Capture interval                200 ms
  Output canvas dimensions     640 × 480
  JPEG quality                       75%

The browser displayed the target FPS, measured FPS, captured-frame count
and JPEG size.

### First capture run

Observed in the screenshot:

  Metric                             Result
  ----------------------------- -----------
  Target FPS                              5
  Actual FPS                           5.02
  Captured frames                       261
  Displayed JPEG size               12.4 KB
  Requested output dimensions     640 × 480

The camera resolution was not preserved in the first screenshot because
the camera had already been stopped when the configuration was viewed.
The UI was then updated to retain the last known resolution and show the
active stream count using React state.

## 6. Binary JPEG encoding experiment

The Base64 `canvas.toDataURL()` encoding path was replaced with
asynchronous `canvas.toBlob()` encoding, producing a binary JPEG `Blob`.

The Blob was measured and discarded locally. **No frames were
transmitted to a server during this experiment.**

The updated page measured:

-   Actual capture FPS
-   Captured-frame count
-   Average JPEG size
-   Minimum JPEG size
-   Maximum JPEG size
-   Average frame capture/encoding duration
-   Actual camera resolution
-   Active camera stream count

### Observed results

  Metric                                        Result
  ---------------------------------------- -----------
  Target FPS                                         5
  Actual FPS                                      5.02
  Captured frames                                  199
  Average JPEG size                           12.31 KB
  Minimum JPEG size                            6.67 KB
  Maximum JPEG size                           13.17 KB
  Average measured capture/encoding time       9.08 ms
  Actual camera resolution                   640 × 480
  Camera streams after stopping                      0
  Backend transmission                        Disabled

The measured 9.08 ms is the duration measured around drawing the video
frame and completing `toBlob()` encoding in this browser experiment. It
is not a measurement of server inference latency.

## 7. Preliminary bandwidth estimate

Using the observed average JPEG size of 12.31 KB and the target of 5
frames per second:

``` text
Per student:
12.31 KB × 5 FPS = 61.55 KB/s

For 100 students:
61.55 KB/s × 100 = 6,155 KB/s
                  ≈ 6.16 MB/s
```

Approximate payload volume at this rate:

  Scenario                     Estimated JPEG payload
  -------------------------- ------------------------
  One student, one minute                     3.69 MB
  100 students, one minute                   369.3 MB
  100 students, one hour                     22.16 GB

These are rough estimates based on one observed average frame size.
Actual frame sizes vary with image content. The estimates exclude
WebSocket/network protocol overhead, retransmissions, and any additional
traffic. They are not measured network usage or server capacity results.

## 8. What has been demonstrated

The experiments performed today provide preliminary evidence that:

1.  The Next.js application can run locally.
2.  The browser can request camera permission and show a live preview.
3.  The camera can be stopped and its media tracks released.
4.  A single existing camera stream can supply frames to a capture loop.
5.  The browser capture loop reached approximately 5 FPS in the observed
    runs.
6.  The output canvas was configured to 640 × 480, and the actual camera
    track reported 640 × 480 in the later run.
7.  Binary JPEG Blob encoding completed in the browser, with an observed
    average measured capture/encoding duration of 9.08 ms.

These are local prototype results, not proof of production readiness.

## 9. What has not yet been demonstrated

The following remain untested:

-   Sending binary JPEG frames through a WebSocket.
-   FastAPI frame ingestion and acknowledgement behavior.
-   End-to-end frame delivery latency and dropped-frame rate.
-   Server-side AI inference using frames received from the browser.
-   Multiple simultaneous student sessions.
-   100 concurrent students or 500 incoming frames per second.
-   CPU, GPU, memory, and network utilization under load.
-   Mobile camera capture on Android and iOS.
-   Authentication, exam-session authorization, and production security.

The 100-student concurrency figure remains a benchmark target, not a
guaranteed capacity.

## 10. Next steps

Recommended sequence:

1.  Install and run the FastAPI frame-ingestion scaffold locally; verify
    its health endpoint.
2.  Test the backend WebSocket independently of the browser.
3.  Connect the Next.js client to one WebSocket per exam session.
4.  Send frame metadata followed by the binary JPEG payload.
5.  Add sequence numbers, acknowledgements, connection-state handling,
    and backpressure.
6.  Verify that slow processing does not create an unbounded frame
    backlog; retain the latest-frame-wins approach for the prototype.
7.  Measure end-to-end FPS, latency, payload volume, and dropped frames.
8.  Integrate AI inference only after transport is reliable.
9.  Later, implement and test the mobile camera client against the same
    backend contracts.

## 11. Current project locations

``` text
hybrid-proctoring/
├── apps/
│   └── web/                 # New Next.js frontend
│       └── app/
│           └── page.tsx     # Webcam and frame-capture experiment
├── tests/                   # Existing Python AI/proctoring experiments
├── results/                 # Existing experiment outputs
└── test_data/               # Existing test data
```

## 12. Feasibility conclusion for today

The browser-side webcam and frame-generation part of the proposed
architecture is **feasible in the local prototype under the tested
conditions**. The observed browser capture rate met the 5 FPS target,
and binary JPEG encoding completed with a measured average duration of
9.08 ms.

The next critical feasibility question is whether the network and
backend can reliably ingest frames from multiple simultaneous students
while maintaining acceptable latency and resource use. That question
requires WebSocket integration and controlled load testing; today's
browser-only experiment does not answer it.
