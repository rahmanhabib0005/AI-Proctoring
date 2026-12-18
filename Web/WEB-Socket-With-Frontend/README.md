# Smart Examination Platform — Development Log
## 18 December 2026

## 1. Work completed today

Today's work focused on validating the first browser-to-backend frame-ingestion pipeline for the Smart Examination Platform.

### Frontend
- Used the existing Next.js application in `apps/web`.
- Preserved a single webcam stream using `navigator.mediaDevices.getUserMedia()`.
- Captured frames at 640 × 480.
- Encoded frames as JPEG `Blob` objects at 75% quality.
- Sent frame metadata as JSON followed by the binary JPEG payload over one WebSocket connection.
- Replaced the interval-based capture loop with a sequential scheduler.
- Set a 220 ms minimum interval between frame submissions (approximately 4.55 FPS maximum by schedule).
- Added frontend metrics for captured frames, actual FPS, JPEG size, encoding time, accepted frames, rejected frames, and processed frames.
- Added display of the latest backend response.
- Added cleanup for the WebSocket and camera tracks when transmission or the camera is stopped.

### Backend
- Ran the FastAPI frame-ingestion scaffold locally.
- Created and tested proctoring sessions through the REST API.
- Verified the WebSocket protocol:
  1. Send JSON metadata containing `type`, `sequence`, `captured_at`, and `mime_type`.
  2. Send the JPEG bytes as the next binary WebSocket message.
- Verified backend JPEG validation, per-session rate limiting, latest-frame-wins scheduling, worker processing, and session statistics.
- Confirmed that AI inference is still a placeholder and no AI model adapter is connected to this API yet.

## 2. Latest successful single-session test

Test session:

`SESSION-4d68177076fa4ad2a4207c8a83341395`

Frontend measurements:

| Metric | Result |
|---|---:|
| Target FPS | 5 |
| Actual FPS | 4.41 |
| Captured frames | 124 |
| Accepted frames | 124 |
| Rejected frames | 0 |
| Processed frames | 124 |
| Average JPEG size | 18.36 KB |
| Minimum JPEG size | 15.62 KB |
| Maximum JPEG size | 20.23 KB |
| Average JPEG encoding time | 8.10 ms |

Backend statistics for the same session:

| Metric | Result |
|---|---:|
| Received | 124 |
| Accepted | 124 |
| Rate limited | 0 |
| Invalid | 0 |
| Processed | 124 |
| Dropped stale | 0 |
| Queue policy | `latest_frame_wins` |

The frontend and backend results matched for this test. All 124 received frames were accepted and processed.

**Interpretation:** This validates a successful single-browser, single-session frame-ingestion test under the tested local conditions. It does not establish five-minute endurance, 100-concurrent-student capacity, production readiness, or AI proctoring accuracy.

## 3. Current technical configuration

| Component | Configuration |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Backend | FastAPI |
| Browser camera | One `getUserMedia()` stream |
| Frame dimensions | 640 × 480 canvas output |
| Frame format | JPEG |
| JPEG quality | 75% |
| Frontend scheduler interval | 220 ms |
| WebSocket payload | JSON metadata + binary JPEG |
| Backend target rate limit | 5 FPS per session |
| Backend maximum frame size | 300 KiB |
| Backend workers | 2 placeholder workers |
| Queue policy | Latest-frame-wins |
| Session storage | In-memory development storage |
| AI inference | Placeholder; not connected |
| Persistence | In-memory only |

The 220 ms frontend interval is a conservative development setting. The measured 4.41 FPS is below the 5 FPS target. Further scheduler tuning should be based on measured backend arrival intervals and repeated tests, not assumptions.

## 4. How to run the project

Open two terminals in VS Code. Keep both processes running while testing.

### Terminal 1 — Start the FastAPI backend

From the project root:

```bash
cd ~/auto-oep-test/hybrid-proctoring
source ../.venv/bin/activate
uvicorn api.main:app --reload --host 127.0.0.1 --port 8000
```

Backend health check:

```bash
curl http://127.0.0.1:8000/api/v1/health
```

Expected local API address:

`http://127.0.0.1:8000`

Interactive API documentation:

`http://127.0.0.1:8000/docs`

### Terminal 2 — Start the Next.js development server

```bash
cd ~/auto-oep-test/hybrid-proctoring/apps/web
npm run dev
```

Frontend address:

`http://localhost:3000`

Stop either development server with `Ctrl + C` in its terminal.

## 5. Create a new test session

Create a new session whenever a fresh isolated test is needed:

```bash
curl -X POST http://127.0.0.1:8000/api/v1/proctoring/sessions \
  -H "Content-Type: application/json" \
  -d '{"student_id":"STUDENT-TEST-001","exam_id":"EXAM-TEST-001"}'
```

Copy the returned `session_id` into the `SESSION_ID` constant in:

`apps/web/app/page.tsx`

Save the file and refresh the browser page before starting a new transmission.

The current frontend has a session ID configured in source code for development. It does not create sessions automatically.

## 6. Check session status and statistics

Replace `<SESSION_ID>` with the actual session ID.

Get session details:

```bash
curl http://127.0.0.1:8000/api/v1/proctoring/sessions/<SESSION_ID>
```

Get frame-ingestion statistics:

```bash
curl http://127.0.0.1:8000/api/v1/proctoring/sessions/<SESSION_ID>/stats
```

End a session:

```bash
curl -X POST http://127.0.0.1:8000/api/v1/proctoring/sessions/<SESSION_ID>/end
```

## 7. WebSocket endpoint and message protocol

WebSocket URL pattern:

```text
ws://127.0.0.1:8000/api/v1/proctoring/sessions/<SESSION_ID>/stream
```

For each frame, the client sends two consecutive WebSocket messages:

First, a JSON text message:

```json
{
  "type": "frame",
  "sequence": 1,
  "captured_at": "2026-12-18T06:42:49.376Z",
  "mime_type": "image/jpeg"
}
```

Second, the binary JPEG bytes.

The backend responds with a `frame_ack`. When the worker completes its placeholder processing, it sends an `analysis_result`.

Example acknowledgement:

```json
{
  "type": "frame_ack",
  "accepted": true,
  "sequence": 1,
  "queue_policy": "latest_frame_wins"
}
```

Example analysis response:

```json
{
  "type": "analysis_result",
  "session_id": "<SESSION_ID>",
  "sequence": 1,
  "inference_status": "not_connected",
  "message": "Frame accepted and scheduled; AI model adapter is not connected yet."
}
```

## 8. Important development limitations

- Session and ingestion state are stored in memory. Restarting FastAPI clears them; create a new session after a restart.
- The scaffold is intended for local development and must not be exposed publicly as-is.
- Authentication and authorization are not implemented in this frame-ingestion scaffold.
- The AI inference function is a placeholder. MediaPipe, DeepFace, OpenCV proctoring logic, and the existing Python experiments are not connected to this API.
- The configured 100 concurrent sessions is a design target, not a demonstrated capacity result.
- The two workers and latest-frame-wins queue have not been validated under multi-user load.
- Use a single Uvicorn worker with this in-memory implementation. Multiple server processes would not share the in-memory session and queue state.
- The current frontend uses a fixed development session ID. Production code should obtain a session ID from an authenticated session-creation workflow.
- Browser-side `WebSocket.send()` means data was queued by the browser; backend acknowledgement and statistics are needed to verify server receipt.
- The 124-frame test was a short local test, not a five-minute endurance test.

## 9. Recommended next steps

1. Run a five-minute single-student endurance test and record frontend and backend metrics from the same session.
2. Measure backend frame-arrival intervals to understand rate-limit behaviour.
3. Monitor CPU, memory, network throughput, and WebSocket stability during sustained streaming.
4. Improve acknowledgement-based backpressure and reconnect/session handling.
5. Connect the existing AI pipeline through a controlled server-side model adapter.
6. Add authentication, persistent session storage, and appropriate evidence handling before broader testing.
7. Conduct staged concurrency tests (for example, 2, 5, 10, and then higher session counts) before making any 100-student capacity claim.

---

**Development status:** Local single-session binary JPEG frame ingestion has passed a 124-frame test with 124 accepted, 124 processed, and zero rate-limited or invalid frames. AI inference and multi-student capacity remain unvalidated.
