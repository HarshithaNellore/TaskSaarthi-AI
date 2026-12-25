# TaskSaarthi AI — System Architecture

**Document Version:** 0.1.0 (Phase 0)
**Status:** Draft — Awaiting Approval
**Last Updated:** 2026-12-25

---

## 1. Architectural Style & Guiding Principles

**[PROPOSED]** **Modular Monolith with Stateful Agent Orchestration**

For a hackathon-ready, production-disciplined product, TaskSaarthi AI uses a clean modular monolith:
- **Single React SPA** (Vite + TypeScript + Tailwind CSS) communicating exclusively with the backend REST API.
- **Single FastAPI backend** organized into clear domain modules (`auth`, `tasks`, `documents`, `workflows`, `approvals`, `followups`, `notifications`, `ai`).
- **PostgreSQL** as the single source of truth for domain data, workflow state, LangGraph checkpoints, audit logs, and idempotency records.
- **Local volume-backed file storage** abstracted behind a `StorageService` interface (swappable to S3/GCS later with zero domain changes).
- **Provider Abstraction Layer** (`SarvamClient` / `MockAIProvider`) so the entire system runs reliably with or without live Sarvam API credentials.

**Why NOT microservices / Celery / Redis / Kafka for MVP?**
- They add operational overhead without helping the three core workflows.
- Short voice/text requests run synchronously in-request (2–6s); document OCR runs via FastAPI `BackgroundTasks` (or async job polling persisted in DB) with status endpoints so the UI never hangs.
- Re-introducing a dedicated task queue (e.g., ARQ/Celery + Redis) is explicitly deferred until post-hackathon scale requires it.

---

## 2. High-Level System Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["Frontend (React + TypeScript + Vite)"]
        UI["Pages: Dashboard, AI Assistant, Tasks,\nDocuments, Approvals, History, Settings"]
        API_Client["Axios Client\n(JWT + Refresh + Idempotency-Key)"]
        UI --> API_Client
    end

    subgraph Backend["Backend (FastAPI Modular Monolith)"]
        MW["Middleware:\nCORS, Request-ID, Rate Limit, Error Handler"]
        Auth["Auth Module\n(JWT HS256 / Argon2id)"]
        Routers["Domain Routers\n(/auth, /tasks, /documents, /workflows,\n/approvals, /followups, /notifications, /history)"]
        Services["Application Services\n(Business Logic + User Isolation)"]
        Agent["LangGraph Workflow Engine\n(StateGraph + Checkpointer + Tool Registry)"]
        AIAdapter["AI Provider Layer\n(Adapter Pattern)"]
        Storage["Storage Service\n(Local Volume / S3-ready Interface)"]

        MW --> Auth --> Routers --> Services
        Services --> Agent
        Agent --> AIAdapter
        Services --> Storage
    end

    subgraph Providers["External AI (Live or Mock)"]
        Mock["MockAIProvider\n(Deterministic Dev Mode)"]
        SarvamSTT["Sarvam Saaras v4\nPOST /speech-to-text"]
        SarvamLLM["Sarvam 105B\nPOST /v2/chat/completions"]
        SarvamDoc["Sarvam Vision Doc AI\nPOST /doc-ai/v1/job/*"]
        SarvamTTS["Sarvam Bulbul v4 Flash (P2)\nPOST /text-to-speech"]
    end

    subgraph Data["Persistence Layer"]
        PG[("PostgreSQL\nDomain Tables + Audit Logs\n+ LangGraph Checkpoints")]
        FS[("Encrypted/Isolated\nFile Storage Volume")]
    end

    API_Client -->|HTTPS / JSON & Multipart| MW
    AIAdapter -.->|AI_MODE=mock| Mock
    AIAdapter -->|AI_MODE=live| SarvamSTT
    AIAdapter -->|AI_MODE=live| SarvamLLM
    AIAdapter -->|AI_MODE=live| SarvamDoc
    AIAdapter -.->|Optional P2| SarvamTTS
    Services --> PG
    Agent --> PG
    Storage --> FS
```

---

## 3. Technology Stack Evaluation

| Layer | Choice | Status | Rationale |
|---|---|---|---|
| **Frontend** | React + TypeScript + Vite | **[CONFIRMED]** | Fast HMR, strict typing, mature ecosystem, small production bundle. |
| **Styling** | Tailwind CSS | **[CONFIRMED]** | Rapid, consistent design system without CSS bloat. |
| **Routing** | React Router | **[CONFIRMED]** | Standard SPA routing with protected route wrappers. |
| **HTTP Client** | Axios | **[CONFIRMED]** | Interceptors for JWT attach, 401 refresh, request IDs, and multipart uploads. |
| **Backend** | Python + FastAPI | **[CONFIRMED]** | Native async, Pydantic v2 validation, OpenAPI docs, best fit for AI/LangGraph. |
| **Validation** | Pydantic v2 | **[CONFIRMED]** | Strict schema validation for APIs, LLM structured outputs, and tool inputs. |
| **ORM** | SQLAlchemy 2.x | **[CONFIRMED]** | Async/sync mature ORM with strict parameterized queries (no raw SQL injection). |
| **Migrations** | Alembic | **[CONFIRMED]** | Versioned, repeatable schema migrations. |
| **Database** | PostgreSQL 16 | **[CONFIRMED]** | ACID transactions, `JSONB` for flexible tool payloads/audit logs, UUID keys, row constraints. |
| **Orchestration** | LangGraph | **[CONFIRMED]** | Explicit state machine with human-in-the-loop `interrupt()` / checkpoint resume. |
| **AI APIs** | Sarvam AI (`saaras:v4`, `sarvam-105b`, Document AI `/doc-ai/v1`) | **[CONFIRMED]** | First-class Indic/Telugu + English code-mixed support. |
| **TTS (Optional)** | Sarvam Bulbul (`bulbul:v4-flash`) | **[PROPOSED — P2]** | Optional spoken task confirmations. |
| **Containers** | Docker + Docker Compose | **[CONFIRMED]** | Single-command reproducible local dev (`db`, `backend`, `frontend`). |
| **Logging** | Structured JSON logging (`structlog` or stdlib JSON formatter) | **[PROPOSED]** | Correlates `request_id`, `user_id`, `workflow_id`, and `step_name`. |
| **Auth Crypto** | `pwdlib[argon2]` or `passlib[bcrypt]` + `PyJWT` | **[PROPOSED]** | Industry-standard password hashing and minimal JWT footprint. |
| **Rate Limiting** | `slowapi` (in-memory for single-instance MVP) | **[PROPOSED]** | Simple per-IP / per-user throttling with zero extra infrastructure. |

> **Stack Discipline:** No Redis, Celery, Elasticsearch, vector database, or message broker is introduced in Phase 0/MVP. Vector RAG is unnecessary for the three core workflows and can be added later only if multi-document Q&A is requested.

---

## 4. Sarvam AI Integration Verification Matrix

Based on current official Sarvam AI documentation (verified 2026-12-25):

| Capability | Product / Model | Endpoint | Auth Header | Verified Constraints & Notes | Pricing (PAYG, excl. GST) |
|---|---|---|---|---|---|
| **Speech-to-Text** | Saaras `saaras:v4` **[CONFIRMED]** | `POST https://api.sarvam.ai/speech-to-text` | `api-subscription-key` (or `Bearer`) | `multipart/form-data`. **Max 30s per request.** Supports 22 Indian languages (`te-IN`) + English. Modes: `transcribe`, `translate`, `verbatim`, `translit`, `codemix`. | ₹0.49 / min (billed per second) |
| **LLM Reasoning & Extraction** | `sarvam-105b` **[CONFIRMED]** | `POST https://api.sarvam.ai/v2/chat/completions` | `api-subscription-key` (OpenAI-compatible gateway accepts `Bearer`) | Up to 128K context. Use `/v2` (not `/v1`). Legacy `sarvam-m` / `sarvam-30b` are deprecated. **[UNVERIFIED]** Confirm exact JSON schema / `response_format` and tool-calling behavior with live API key. | ₹10.00 / 1M input tokens; ₹0.25 / 1M cached; ₹25.00 / 1M output |
| **Document Intelligence** | Sarvam Vision / Document AI **[CONFIRMED]** | `POST https://api.sarvam.ai/doc-ai/v1/job/parse` and `/extract` | `api-subscription-key` | Supports `.pdf`, `.png`, `.jpg`, `.jpeg`, `.zip`. English + 22 Indian languages (`te-IN`). Avoid legacy `/doc-digitization/job/v1`. **[UNVERIFIED]** Confirm exact async job create/poll/download payload structure in SDK `sarvamai`. | Parse: ₹0.50 / page; Extract: ₹1.00 / page |
| **Text-to-Speech (Optional P2)** | Bulbul `bulbul:v4-flash` (or `bulbul:v3`) **[CONFIRMED]** | `POST https://api.sarvam.ai/text-to-speech` | `api-subscription-key` | REST returns base64 audio; max 2,500 chars. `v4-flash` targets <250ms TTFB. Supports `te-IN`, `en-IN`. | ₹2.00 / 1,000 chars (`v4-flash`); ₹3.00 / 1,000 chars (`v3`) |

### AI Provider Dual-Mode Strategy **[CONFIRMED]**
Configured via environment variable:
- `AI_MODE=mock` (default when `SARVAM_API_KEY` is empty): Uses deterministic `MockAIProvider` returning realistic, schema-valid transcripts, OCR markdown/JSON, intent extractions, and follow-up drafts in English and Telugu.
- `AI_MODE=live`: Uses `SarvamAIProvider` backed by the official `sarvamai` SDK / `httpx` async client with explicit timeouts, retries with exponential backoff, and circuit-breaker-style error mapping.
- `AI_MODE=auto`: **[PROPOSED]** Uses `live` if `SARVAM_API_KEY` is set, otherwise safely falls back to `mock` **only in non-production environments** (in `APP_ENV=production`, missing key fails fast or returns explicit 503 — never silently mocks).

---

## 5. End-to-End Request & Workflow Data Flows

### 5.1 Voice-to-Task Sequence
```mermaid
sequenceDiagram
    actor User
    participant FE as React UI
    participant API as FastAPI
    participant LG as LangGraph Engine
    participant STT as Sarvam Saaras v4
    participant LLM as Sarvam 105B
    participant DB as PostgreSQL

    User->>FE: Records voice clip (<=30s)
    FE->>API: POST /api/v1/workflows/voice (multipart audio)
    API->>DB: Create agent_workflow (status=running)
    API->>LG: Start voice_to_task graph
    LG->>STT: Transcribe (mode=codemix)
    STT-->>LG: Transcript + detected language
    LG->>DB: Log step: stt_transcribe
    LG->>LLM: Extract intent, entities, dates (strict JSON)
    LLM-->>LG: Structured extraction
    LG->>LG: Validate schema & build task plan
    LG->>DB: Persist approval_request (status=pending)
    LG-->>API: Interrupt at human_approval node
    API->>DB: Update workflow (status=awaiting_approval)
    API-->>FE: Return workflow + pending approval + proposed plan
    User->>FE: Reviews / edits & clicks Approve
    FE->>API: POST /api/v1/approvals/{id}/decision (Idempotency-Key)
    API->>DB: Mark approval approved (atomic)
    API->>LG: Resume graph
    LG->>DB: Execute tool: create_task / create_reminder
    LG->>DB: Log tool_execution_record & workflow=completed
    API-->>FE: Return created task + updated workflow status
```

### 5.2 Document-to-Task Processing Model
Because Document AI (`/doc-ai/v1/job/*`) is job-based and can take several seconds:
1. `POST /api/v1/documents/upload` validates, saves the file, creates `documents` row (`status=uploaded`), and returns `202 Accepted` (or `201 Created`) with `document_id`.
2. Background task invokes `DocumentAIProvider` (parse/extract) and stores raw OCR markdown + structured extraction in `documents`.
3. LangGraph `document_to_task` graph wraps extracted text in strict untrusted-data delimiters, asks `sarvam-105b` for normalized obligations/dates/amounts, and creates a `pending` `approval_request` referencing `document_id`.
4. Frontend polls `GET /api/v1/workflows/{id}` (every 2s while `running`) until `awaiting_approval` or `failed`. (No WebSockets required for MVP.)

---

## 6. Deployment Topology (Docker Compose)

**[PROPOSED]** Local and demo deployment via `docker-compose.yml`:
- `db`: `postgres:16-alpine` with named volume `pgdata` and healthcheck.
- `backend`: Python 3.12-slim + FastAPI + Uvicorn, mounts named volume `uploads_data`, depends on `db` healthy.
- `frontend`: Build-time Vite bundle served by Nginx (production-like) or Vite dev server (dev override), proxies `/api` to `backend`.

---

## 7. Architectural Risks & Tradeoffs

| Decision | Tradeoff | Mitigation |
|---|---|---|
| FastAPI `BackgroundTasks` instead of Celery | In-flight jobs lost on container restart | Persist `document.status` and `workflow.status` in PostgreSQL; add a startup recovery check to mark stuck `running` jobs as `failed` with a retry button. |
| Local volume file storage | Not horizontally scalable across multiple nodes | Abstract behind `StorageService`; swap implementation to S3-compatible storage post-hackathon. |
| Polling instead of WebSockets | Slightly higher request volume during OCR | Poll every 2s only while `status == "running"` and stop immediately on terminal/approval state. |
| Single-instance `slowapi` rate limiter | Per-process counters only | Acceptable for single-container hackathon demo; move to Redis backend in multi-replica prod. |
