# Smart Examination Platform — Local Startup and WebSocket Session Guide

**Updated:** 27 December 2026  
**Purpose:** Quick reference for opening development tools, starting local services, and updating the FastAPI WebSocket session ID in Next.js.

## 1. Project location

Project root:

```bash
~/auto-oep-test/hybrid-proctoring
```

Main locations:

- Next.js frontend: `apps/web`
- Laravel backend: `backend/laravel`
- FastAPI application: `api/main.py`
- Next.js page: `apps/web/app/page.tsx`

## 2. Open development applications

### Open the project in VS Code

```bash
code ~/auto-oep-test/hybrid-proctoring
```

### Open the frontend in Chrome

```bash
open -a "Google Chrome" http://localhost:3000
```

### Open MAMP

```bash
open -a MAMP
```

### Open another Terminal window

```bash
open -a Terminal
```

## 3. Start the services

Use separate Terminal windows or tabs. Keep each server terminal open while using the application.

### Terminal 1 — PostgreSQL 17

```bash
brew services start postgresql@17
```

### Terminal 2 — Laravel API

```bash
cd ~/auto-oep-test/hybrid-proctoring/backend/laravel
php artisan serve --host=127.0.0.1 --port=8001
```

Health endpoint:

```bash
curl http://127.0.0.1:8001/api/health
```

### Terminal 3 — FastAPI

```bash
cd ~/auto-oep-test/hybrid-proctoring
source ../.venv/bin/activate
uvicorn api.main:app --host 127.0.0.1 --port 8000
```

Health endpoint:

```bash
curl http://127.0.0.1:8000/api/v1/health
```

### Terminal 4 — Next.js

```bash
cd ~/auto-oep-test/hybrid-proctoring/apps/web
npm run dev
```

Open:

```text
http://localhost:3000
```

## 4. Service URLs

| Service | URL |
|---|---|
| Next.js | `http://localhost:3000` |
| Laravel health | `http://127.0.0.1:8001/api/health` |
| FastAPI health | `http://127.0.0.1:8000/api/v1/health` |
| FastAPI WebSocket | `ws://127.0.0.1:8000/api/v1/proctoring/sessions/{SESSION_ID}/stream` |

The file `apps/web/.env.local` should contain:

```dotenv
NEXT_PUBLIC_LARAVEL_API_URL=http://127.0.0.1:8001
```

Restart Next.js after changing `.env.local`.

## 5. Current FastAPI WebSocket session ID

The latest session created and tested on 27 December 2026:

```text
SESSION-493c2a2e389e4889ace72fc7500441e9
```

Development identifiers used when creating it:

- Student ID: `STUDENT-001`
- Exam ID: `EXAM-001`

Corresponding WebSocket URL:

```text
ws://127.0.0.1:8000/api/v1/proctoring/sessions/SESSION-493c2a2e389e4889ace72fc7500441e9/stream
```

## 6. Where to update the session ID in Next.js

Open:

```text
apps/web/app/page.tsx
```

Find the `SESSION_ID` constant near the top of the file. It should currently be:

```tsx
const SESSION_ID =
  "SESSION-493c2a2e389e4889ace72fc7500441e9";
```

The WebSocket URL is built from this constant:

```tsx
const WS_URL = `ws://127.0.0.1:8000/api/v1/proctoring/sessions/${SESSION_ID}/stream`;
```

When a new FastAPI session is created, replace only the string value in `SESSION_ID` with the new `session_id` returned by FastAPI. Save the file. Next.js should refresh automatically; if it does not, refresh the browser.

Do not change the WebSocket URL pattern unless the FastAPI route changes.

## 7. Create a new FastAPI session

**Important:** FastAPI session records are currently stored in memory. Restarting FastAPI clears the session registry. After a FastAPI restart, create a new session before starting webcam transmission.

Create a session:

```bash
curl -X POST http://127.0.0.1:8000/api/v1/proctoring/sessions -H "Content-Type: application/json" -d '{"student_id":"STUDENT-001","exam_id":"EXAM-001"}'
```

Copy the `session_id` from the JSON response.

Verify it exists and is active, replacing the example ID with the returned ID:

```bash
curl http://127.0.0.1:8000/api/v1/proctoring/sessions/SESSION-REPLACE-WITH-NEW-ID
```

Then update `SESSION_ID` in `apps/web/app/page.tsx` as described above.

## 8. Previous verified webcam transport result

The latest reported browser dashboard test showed:

| Metric | Result |
|---|---:|
| Target FPS | 5 |
| Actual FPS | 4.36 |
| Captured frames | 303 |
| Accepted frames | 303 |
| Rejected frames | 0 |
| Processed frames | 303 |
| Average JPEG size | 14.98 KB |
| Average encoding time | 9.38 ms |

This was a successful single-session frame-transport test. FastAPI still reported `inference_status: not_connected`; frames were handled by the placeholder worker, not the real AI models. This result does not establish multi-student capacity.

## 9. Troubleshooting

### WebSocket closes with code 1006 or FastAPI logs HTTP 403

A common cause in this development setup is an unknown session ID. Check that:

1. FastAPI is running on port `8000`.
2. The session exists in the current FastAPI process.
3. The `SESSION_ID` in `apps/web/app/page.tsx` matches the active session.
4. You created a new session after the most recent FastAPI restart.

### Laravel API shows Disconnected

Check Laravel is running on port `8001`, then test:

```bash
curl http://127.0.0.1:8001/api/health
```

### FastAPI health endpoint returns 404

Use:

```text
http://127.0.0.1:8000/api/v1/health
```

The root path `/` and `/api/health` are not the FastAPI health route in this project.

## 10. Current implementation boundaries

- Laravel is the main business backend.
- FastAPI is the AI/proctoring microservice.
- Next.js is the frontend.
- PostgreSQL 17 is the primary database.
- FastAPI session state is currently in memory and is cleared on restart.
- The FastAPI AI inference adapter is not connected yet.
- Authentication, production hardening, persistent session coordination, and multi-student load validation remain future work.

Do not commit `.env` or `.env.local`, and do not put passwords, tokens, or other secrets in this README.
