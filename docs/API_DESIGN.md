# TaskSaarthi AI — API Design

**Document Version:** 0.1.0 (Phase 0)
**Status:** Draft — Awaiting Approval
**Base Path:** `/api/v1`
**Auth:** `Authorization: Bearer <access_token>` (except `/auth/*` and `/health`)

---

## 1. API Conventions

- **JSON Envelope:** Clean REST resource payloads (FastAPI + Pydantic v2) with strict request/response schemas.
- **Error Format (Consistent Across All Endpoints):**
  ```json
  {
    "error": {
      "code": "APPROVAL_ALREADY_DECIDED",
      "message": "This approval request has already been approved.",
      "request_id": "req_01J...",
      "details": {}
    }
  }
  ```
- **Correlation Header:** Every response includes `X-Request-ID`.
- **Idempotency:** `POST /api/v1/approvals/{approval_id}/decision` accepts (and recommends) an `Idempotency-Key` header. If omitted, the server deterministically derives one from `approval_id` + decision so double-clicks never duplicate tasks.
- **Pagination:** List endpoints accept `?limit=20&offset=0` (max `limit=100`) and return `{ "items": [...], "total": 42, "limit": 20, "offset": 0 }`.
- **System Info:** Responses never leak stack traces, API keys, or internal file paths.

---

## 2. Endpoint Inventory

### 2.1 Health & Metadata
| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/health` | No | Liveness + DB connectivity + `ai_mode` (`live` \| `mock`). |

### 2.2 Authentication (`/api/v1/auth`)
| Method | Path | Auth | Rate Limit | Description |
|---|---|---|---|---|
| `POST` | `/auth/register` | No | 5/min/IP | Register new user; returns user + tokens. |
| `POST` | `/auth/login` | No | 10/min/IP | Verify email/password; returns access JWT (15m) + refresh token (7d, HttpOnly cookie or body). |
| `POST` | `/auth/refresh` | Refresh | 20/min/IP | Rotate refresh token and issue new access JWT. |
| `POST` | `/auth/logout` | Yes | — | Revoke current refresh token. |
| `GET` | `/auth/me` | Yes | — | Return current user profile & preferences. |
| `PATCH` | `/auth/me` | Yes | — | Update `full_name`, `preferred_language`, `timezone`, `tts_enabled`. |

### 2.3 Workflows (`/api/v1/workflows`)
| Method | Path | Auth | Rate Limit | Description |
|---|---|---|---|---|
| `POST` | `/workflows/voice` | Yes | 15/min/user | Upload voice clip (`multipart/form-data`, ≤30s, `.wav`/`.mp3`/`.webm`/`.m4a`, ≤5 MB). Runs STT → LLM → Plan → pauses at `awaiting_approval`. |
| `POST` | `/workflows/text` | Yes | 30/min/user | Submit text instruction (task or follow-up intent). Runs LLM → Plan → pauses at `awaiting_approval`. |
| `POST` | `/workflows/document` | Yes | 10/min/user | Trigger Document-to-Task workflow for an uploaded `document_id`. Returns `202` with workflow status. |
| `GET` | `/workflows` | Yes | — | List user's workflows (filter by `workflow_type`, `status`). |
| `GET` | `/workflows/{workflow_id}` | Yes | — | Full workflow state including `steps`, `approval_request`, and `tool_executions`. |
| `POST` | `/workflows/{workflow_id}/cancel` | Yes | — | Cancel a `running` or `awaiting_approval` workflow. |

### 2.4 Approvals (`/api/v1/approvals`)
| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/approvals` | Yes | List approvals (default `?status=pending`). |
| `GET` | `/approvals/{approval_id}` | Yes | Fetch approval details + proposed payload + source context/document link. |
| `POST` | `/approvals/{approval_id}/decision` | Yes | Body: `{ "decision": "approve" \| "reject", "edited_payload": { ... } \| null, "decision_note": "..." }`. Server validates `edited_payload` against the tool's Pydantic schema, enforces atomic state transition, resumes LangGraph, and executes approved tools idempotently. |

### 2.5 Tasks (`/api/v1/tasks`)
| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/tasks` | Yes | Filter by `status`, `priority`, `source_type`, `search`, `due_before`, `due_after`. |
| `POST` | `/tasks` | Yes | Create a manual task directly. |
| `GET` | `/tasks/{task_id}` | Yes | Get single task with linked document/workflow metadata. |
| `PATCH` | `/tasks/{task_id}` | Yes | Update title, description, status, priority, due date. |
| `DELETE` | `/tasks/{task_id}` | Yes | Delete a task owned by the user. |

### 2.6 Documents (`/api/v1/documents`)
| Method | Path | Auth | Rate Limit | Description |
|---|---|---|---|---|
| `POST` | `/documents/upload` | Yes | 10/min/user | Upload bill/invoice/image (`multipart/form-data`, ≤10 MB). Validates magic bytes, saves securely, triggers OCR background task, returns `202` with `document_id`. |
| `GET` | `/documents` | Yes | — | List user's documents + OCR status + linked task count. |
| `GET` | `/documents/{document_id}` | Yes | — | Document metadata, extracted text/fields, linked tasks. |
| `GET` | `/documents/{document_id}/download` | Yes | — | Stream original file with `Content-Disposition: attachment` and strict ownership check. |
| `DELETE` | `/documents/{document_id}` | Yes | — | Delete metadata and stored file. |

### 2.7 Follow-up Drafts (`/api/v1/followups`)
| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/followups` | Yes | List user's follow-up drafts (filter by `status`). |
| `GET` | `/followups/{draft_id}` | Yes | Retrieve draft details. |
| `PATCH` | `/followups/{draft_id}` | Yes | Edit subject/body or mark `copied` / `archived`. |

### 2.8 Notifications / Reminders (`/api/v1/notifications`)
| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/notifications` | Yes | List due/upcoming/unread reminders (`?status=`, `?unread_only=true`). |
| `POST` | `/notifications/{id}/read` | Yes | Mark reminder read. |
| `POST` | `/notifications/{id}/dismiss` | Yes | Dismiss reminder. |

### 2.9 Dashboard Summary & Execution History
| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/dashboard/summary` | Yes | Aggregated counts: pending approvals, tasks due today, overdue, upcoming follow-ups, recent workflows, `ai_mode`. |
| `GET` | `/history/executions` | Yes | Filterable audit log of workflows & tool executions. |

### 2.10 Optional P2 — TTS Playback
| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/ai/tts` | Yes | **[P2]** Convert short confirmation text (≤500 chars) to speech via Bulbul `bulbul:v4-flash`. |

---

## 3. Sample Key Payloads

### `POST /api/v1/workflows/voice` (Response `200 OK`)
```json
{
  "id": "b7c2d09a-5b47-4a7e-9df2-8f8b2d5f1120",
  "workflow_type": "voice_to_task",
  "status": "awaiting_approval",
  "ai_provider_mode": "live",
  "input_language": "codemix",
  "raw_input_text": "Repu morning 10 ki electricity bill pay cheyali ani reminder pettu",
  "detected_intent": "create_task",
  "approval_request": {
    "id": "5c1d6c1e-3a41-4c28-9211-94e4c72b881a",
    "action_type": "create_task_and_reminder",
    "status": "pending",
    "title": "Pay electricity bill",
    "rationale": "User requested a reminder for tomorrow at 10:00 AM IST.",
    "confidence_score": 0.93,
    "proposed_payload": {
      "title": "Pay electricity bill",
      "description": "Created from voice note (EN-TE code-mixed).",
      "category": "bill",
      "priority": "high",
      "due_at": "2026-12-26T04:30:00Z",
      "reminder_at": "2026-12-26T04:30:00Z"
    }
  }
}
```

### `POST /api/v1/approvals/{approval_id}/decision` (Request)
```json
{
  "decision": "approve",
  "edited_payload": {
    "title": "Pay TSSPDCL electricity bill",
    "category": "bill",
    "priority": "high",
    "due_at": "2026-12-26T04:30:00Z",
    "reminder_at": "2026-12-26T04:00:00Z"
  },
  "decision_note": "Updated biller name."
}
```
