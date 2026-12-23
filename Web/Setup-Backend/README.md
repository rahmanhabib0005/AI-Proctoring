# Smart Examination Platform — Development Progress

**Progress update:** 23 December 2026  
**Project phase:** Feasibility prototype and integration groundwork

This document records the work completed after the previous project README. It is a progress snapshot, not a claim that the platform is production-ready.

## 1. Technology Architecture

The selected architecture is:

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js, React, TypeScript | User interface and exam experience |
| Main backend | Laravel 13 | Business logic, users, exams, sessions, and application APIs |
| AI service | Python FastAPI | Frame ingestion and future AI/proctoring inference |
| Database | PostgreSQL 17 | Primary relational data store |

Redis and object storage may be considered later. Rust is optional and should only be considered if profiling identifies a performance need.

The intended ownership boundary is:
- Laravel owns application and examination business data and workflows.
- FastAPI owns AI processing and proctoring analysis.
- Next.js provides the browser interface.

## 2. Python AI and Proctoring Prototype

The following experimental components have been implemented and exercised:

- Face-presence tracking using MediaPipe FaceDetector.
- Head-pose/gaze-related monitoring using MediaPipe FaceLandmarker. The current prototype estimates head pose; it should not be described as precise eye-gaze tracking.
- Face identity comparison using DeepFace Facenet512 and RetinaFace.
- Risk scoring, event aggregation, and escalation logic.
- Evidence collection that stores representative JPEG stills and a manifest.
- Incident grouping for repeated events.
- Examiner review recording and review history.
- An integrated live proctoring prototype combining the above components.

These are prototype signals and review aids. They do not prove that cheating has occurred. False positives, environmental variation, camera quality, accessibility, and human review must be considered before any consequential decision.

## 3. FastAPI Frame-Ingestion Service

A FastAPI ingestion scaffold has been added under the project:

- `api/main.py`
- `api/services/frame_ingestion.py`
- `api/__init__.py`
- `api/services/__init__.py`
- `requirements-api.txt`

The scaffold provides:
- Session create, read, and end endpoints.
- A WebSocket endpoint for browser frame streaming.
- A message protocol in which JSON frame metadata is followed by a binary JPEG payload.
- JPEG validation and a 300 KiB maximum frame size.
- A per-session rate limit targeting 5 frames per second.
- A bounded queue using a latest-frame-wins policy.
- Placeholder worker processing and frame acknowledgements.

**Important limitations:** worker inference is still a placeholder, session state is in memory, and a server restart clears the session registry. The current design is intended to run with one Uvicorn worker. Authentication and production deployment hardening are not yet complete. The queue size and architecture have not been validated as a 100-student capacity claim.

## 4. Browser Webcam Streaming

The Next.js page at `apps/web/app/page.tsx` contains a working webcam-to-FastAPI streaming prototype.

Current configuration:
- Target frame rate: 5 FPS.
- Capture dimensions: 640 × 480.
- JPEG quality: 75%.
- Frame transport: JSON metadata plus binary JPEG.
- WebSocket endpoint: `ws://127.0.0.1:8000/api/v1/proctoring/sessions/{session_id}/stream`.

The page includes camera start/stop controls, connection status, frame counters, capture metrics, latest backend response, and capture configuration.

### Recorded single-session endurance result

A previous test produced the following measurements:

| Metric | Recorded result |
|---|---:|
| Frames received | 1,695 |
| Frames accepted | 1,695 |
| Frames processed by placeholder worker | 1,695 |
| Rate-limited frames | 0 |
| Invalid frames | 0 |
| Stale frames dropped | 0 |
| Frontend measured FPS | Approximately 4.39 |
| Average JPEG size | Approximately 23.00 KB |
| Average encoding time | Approximately 7.32 ms |
| Camera streams after stop | 0 |

This demonstrates successful frame transport for that one test session. “Processed” refers to the placeholder worker, not completed AI inference. This result does not establish multi-student capacity or production reliability.

## 5. Laravel Backend Setup

Laravel 13.49.0 has been installed at:

`backend/laravel`

The local PHP CLI is PHP 8.3.30, and Composer 2.9.2 is available.

Laravel Sanctum API scaffolding has been installed. The PostgreSQL connection is configured in the Laravel `.env` file using local database credentials. **Do not commit `.env` or share database passwords.**

PostgreSQL 17 is installed and running locally. The development database is:

- Database: `smart_exam_db`
- Database user: `smart_exam_user`

The standard Laravel migrations and Sanctum personal access token migration have run successfully.

### Laravel health endpoint

A public health endpoint has been added:

`GET http://127.0.0.1:8001/api/health`

The endpoint has been tested and returned a successful JSON response identifying the application as Smart Examination Platform and the backend as Laravel.

The Laravel API route is in:

`backend/laravel/routes/api.php`

The default authenticated `/api/user` route remains protected by `auth:sanctum`.

## 6. Next.js Environment Configuration

The Next.js application is located at:

`apps/web`

A local environment file has been configured:

`apps/web/.env.local`

It should contain exactly:

```dotenv
NEXT_PUBLIC_LARAVEL_API_URL=http://127.0.0.1:8001
```

This is a local development URL. Because the variable uses the `NEXT_PUBLIC_` prefix, it is exposed to browser-side code and must never contain secrets.

After changing `.env.local`, restart the Next.js development server so the updated environment variable is loaded.

## 7. Current Integration Status

| Integration item | Status |
|---|---|
| Next.js webcam capture | Implemented in prototype |
| Next.js → FastAPI WebSocket frame transport | Previously tested successfully |
| FastAPI session and ingestion scaffold | Implemented with placeholder workers |
| Laravel installation | Complete |
| PostgreSQL connection and migrations | Successful |
| Laravel `/api/health` endpoint | Tested successfully |
| Next.js Laravel API URL environment variable | Configured |
| Laravel health status displayed in Next.js UI | **Not implemented yet** |
| Laravel authentication and authorization | Not implemented as a complete application flow |
| Full exam lifecycle APIs | Not implemented |
| Production deployment and security hardening | Not implemented |

## 8. Local Development Services

Start each service in its own terminal.

### PostgreSQL

PostgreSQL 17 was installed using Homebrew. If the service is stopped:

```bash
brew services start postgresql@17
```

### Laravel API

```bash
cd ~/auto-oep-test/hybrid-proctoring/backend/laravel
php artisan serve --host=127.0.0.1 --port=8001
```

Health check:

```bash
curl http://127.0.0.1:8001/api/health
```

### FastAPI

Activate the existing Python environment from the project root:

```bash
cd ~/auto-oep-test/hybrid-proctoring
source ../.venv/bin/activate
```

Start FastAPI using the project's existing API startup instructions. The health endpoint previously used is:

`http://127.0.0.1:8000/api/v1/health`

Use one Uvicorn worker while session state and queues remain in memory.

### Next.js

```bash
cd ~/auto-oep-test/hybrid-proctoring/apps/web
npm run dev
```

Open:

`http://localhost:3000`

## 9. Next Steps

The next planned task is to add Laravel health monitoring to the existing Next.js dashboard without replacing or disrupting the webcam and FastAPI streaming code.

Suggested sequence:

1. Add a Laravel health response type and React state.
2. Fetch `/api/health` when the page loads.
3. Refresh the health check periodically, with a request timeout and cleanup.
4. Display Laravel connection status, application name, and version in the existing Backend Connection area or a separate clearly labelled section.
5. Verify the browser request and resolve CORS configuration if the browser blocks it.
6. Confirm that webcam capture and FastAPI WebSocket streaming still work after the UI change.

After that, continue with small, testable integration steps: Laravel authentication and roles, core examination APIs, and then the connection between Laravel-managed sessions and the Python AI service.

## 10. Development and Safety Notes

- Keep the existing Python AI experiments and webcam streaming implementation intact while adding integrations.
- Do not commit `.env`, `.env.local`, passwords, tokens, or other secrets.
- Do not expose the local development APIs publicly without authentication, authorization, TLS, and appropriate deployment hardening.
- Do not treat risk scores or automated proctoring events as definitive proof of misconduct.
- Do not claim a target concurrency level until controlled load tests have been run and documented.
- Keep a record of test conditions, duration, number of sessions, observed throughput, errors, and resource usage.
