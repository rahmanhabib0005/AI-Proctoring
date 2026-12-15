# Hybrid Proctoring — Daily Work Log

**Date:** 15 December 2026  
**Project:** `hybrid-proctoring`  
**Work area:** Phase 4 — Incident Management, Evidence Collection, and Examiner Review

## 1. Work completed

Today's work connected live proctoring events to captured evidence, grouped events into incidents, and introduced an initial examiner review workflow.

### Phase 4.3 — Live Evidence Integration

Integrated `EvidenceCollector` into `tests/live_proctoring_system.py`.

The integrated live script now:

- Creates a unique session ID for a monitoring session.
- Assigns incident IDs to recorded events.
- Captures a representative webcam frame when a qualifying event is finalized.
- Saves the captured image and evidence manifest under the session and incident folders.
- Adds the saved evidence path to the event's `evidence_references`.
- Logs evidence-capture errors without intentionally stopping the monitoring session.

**Test performed:** Ran a live webcam session from the project root:

```bash
python tests/live_proctoring_system.py
```

**Observed session results:**

| Metric | Result |
|---|---:|
| Session ID | `SESSION-20261215-062833` |
| Session duration | 55.71 seconds |
| Events recorded | 4 |
| Total event score | 15 |
| Session risk | `CRITICAL_RISK` |
| Evidence images saved | 4 |

Recorded events:

| Event | Duration | Decision | Score | Incident ID |
|---|---:|---|---:|---|
| `LOOKING_RIGHT` | 7.17 s | WARNING | 1 | `INC-0001` |
| `LOOKING_LEFT` | 5.36 s | WARNING | 1 | `INC-0002` |
| `IDENTITY_MISMATCH` | 1.12 s | CRITICAL | 10 | `INC-0003` |
| `NO_FACE` | 4.82 s | WARNING | 3 | `INC-0004` |

Each event contained an `evidence_references` entry pointing to its saved JPEG image. The evidence files and manifests were found under:

```text
results/evidence/SESSION-20261215-062833/
├── INC-0001/
│   ├── evidence_0001.jpg
│   └── evidence_manifest.json
├── INC-0002/
│   ├── evidence_0001.jpg
│   └── evidence_manifest.json
├── INC-0003/
│   ├── evidence_0001.jpg
│   └── evidence_manifest.json
└── INC-0004/
    ├── evidence_0001.jpg
    └── evidence_manifest.json
```

The earlier synthetic evidence self-test remains under `results/evidence/SELF-TEST/`; it is separate from the live-session evidence.

### Incident Manager verification

Ran:

```bash
python tests/incident_manager.py
```

The Incident Manager processed all four live events and created four incidents. The generated `results/live_proctoring_incidents.json` preserved:

- Live incident IDs.
- Event types, durations, and severity.
- Original source event records.
- Identity distance for the identity-mismatch event.
- Evidence references for all four incidents.
- `PENDING_REVIEW` as the initial review status.

All four evidence references were preserved in the incident report. The identity-mismatch incident retained `CRITICAL` severity and identity distance `0.795662`.

### Phase 4.4 — Initial Examiner Review Workflow

Created `tests/examiner_review.py`.

The tool:

- Loads `results/live_proctoring_incidents.json`.
- Lists incidents with their event type, severity, and current status.
- Checks whether referenced evidence files exist.
- Displays evidence paths and identity distances when available.
- Requests an examiner ID/name.
- Supports three review outcomes:
  - `REVIEWED`
  - `DISMISSED`
  - `REFERRED_FOR_FURTHER_INVESTIGATION`
- Requires an examiner comment for a recorded outcome.
- Stores the latest review in `review`.
- Appends review actions to `review_history`.
- Updates the incident's top-level `status` for compatibility.
- Writes the updated JSON atomically.

**Syntax check:**

```bash
python -m py_compile tests/examiner_review.py
```

This completed without an error.

**Interactive test performed:** Reviewed `INC-0003` (`IDENTITY_MISMATCH`).

The examiner selected `REFERRED_FOR_FURTHER_INVESTIGATION`. The evidence check reported `1/1` files available. The incident retained its identity distance and evidence reference.

The same incident was submitted a second time during testing. Both actions were retained in `review_history`; the second action became the current `review` value.

The saved data was verified by reading `results/live_proctoring_incidents.json`. It contained:

- Current status: `REFERRED_FOR_FURTHER_INVESTIGATION`
- Two review-history entries
- Reviewer name and timestamps for both entries
- Both examiner comments

## 2. Files changed or created

| File | Work |
|---|---|
| `tests/live_proctoring_system.py` | Replaced with the evidence-integrated version |
| `tests/live_proctoring_system.py.phase4_backup` | Backup of the prior live script |
| `tests/incident_manager.py.phase4_backup` | Backup created before continuing Phase 4 |
| `tests/evidence_collector.py.phase4_backup` | Backup created before continuing Phase 4 |
| `tests/examiner_review.py` | New interactive examiner review tool |
| `results/live_proctoring_events.json` | Live session event output |
| `results/live_proctoring_incidents.json` | Incident report, updated with examiner review data |
| `results/evidence/SESSION-20261215-062833/` | Live-session evidence images and manifests |

The project also contains the original evidence self-test artifacts under `results/evidence/SELF-TEST/`.

## 3. Commands used

Run commands from the project root:

```bash
cd ~/auto-oep-test/hybrid-proctoring
source ../.venv/bin/activate
```

Compile the scripts:

```bash
python -m py_compile tests/live_proctoring_system.py
python -m py_compile tests/incident_manager.py
python -m py_compile tests/evidence_collector.py
python -m py_compile tests/examiner_review.py
```

Run live monitoring:

```bash
python tests/live_proctoring_system.py
```

Build/update the incident report:

```bash
python tests/incident_manager.py
```

Run examiner review:

```bash
python tests/examiner_review.py
```

Inspect reports:

```bash
python -m json.tool results/live_proctoring_events.json
python -m json.tool results/live_proctoring_incidents.json
```

List evidence files:

```bash
find results/evidence -type f
```

## 4. Current status

**Verified in today's tests:**

- Live webcam events were recorded.
- Four representative webcam evidence images were saved.
- Event records included evidence references and incident IDs.
- The Incident Manager retained the live incident IDs and evidence references.
- The examiner review tool loaded incidents and detected available evidence.
- An examiner outcome and comments were saved.
- Two review actions for the same incident were preserved in review history.

**Not yet implemented or verified:**

- A graphical examiner dashboard.
- In-application image preview.
- Explicit confirmation before amending an already-reviewed incident.
- A formal review-amendment/supersession workflow.
- Exportable examiner reports (PDF/HTML).
- Multi-examiner permissions and authentication.
- Long-term evidence retention, access control, encryption, and audit-log hardening.
- End-to-end testing across multiple sessions and concurrent examiners.

## 5. Important design and interpretation notes

- A proctoring event or risk score is an automated alert, not proof of academic misconduct.
- `PENDING_REVIEW` indicates that an examiner has not yet completed review.
- `REFERRED_FOR_FURTHER_INVESTIGATION` records a workflow decision; it is not a misconduct finding.
- The evidence collector currently saves a representative JPEG snapshot when an event is finalized. It does not provide continuous video recording.
- The identity distance is a model output and should be interpreted within the limitations of the selected face-recognition model and operating conditions.
- Evidence images and biometric-related information require appropriate consent, access controls, secure storage, and retention policies before real examination deployment.

## 6. Recommended next steps

1. Add duplicate-review protection and an explicit amendment workflow.
2. Build an examiner interface with incident details and evidence-image preview.
3. Add session-level review summaries and report export.
4. Add authentication, role-based access, and stronger audit logging.
5. Test evidence integrity, missing-file handling, multiple sessions, and failure recovery.

---

**Daily outcome:** Phase 4.3 live evidence integration and Incident Manager preservation checks passed for the recorded test session. Phase 4.4's initial command-line examiner review and JSON persistence test also passed.
