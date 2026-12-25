# TaskSaarthi AI — Implementation Roadmap

**Document Version:** 0.1.0 (Phase 0)
**Status:** Draft — Awaiting Stakeholder Approval
**Target:** Stop Procrastinating — Sarvam AI Year End Hackathon
**Last Updated:** 2026-12-25

---

## 1. Phase-by-Phase Execution Plan

Each phase ends with a runnable, testable milestone so we always have a working demo.

```mermaid
flowchart LR
    P0["Phase 0\nArchitecture & Docs\n(CURRENT)"] --> P1["Phase 1\nFoundation & Auth\nDocker + DB + Mock AI"]
    P1 --> P2["Phase 2\nCore Workflows\nVoice + Doc + Follow-up"]
    P2 --> P3["Phase 3\nSarvam Live Integration\n& Prompt Tuning"]
    P3 --> P4["Phase 4\nSaaS UI Polish &\nDemo Hardening"]
```

### Phase 0 — Product Requirements & Architecture (Current Phase)
- Deliverables: All 7 docs in `docs/`.
- Exit Criteria: Stakeholder sign-off on scope, stack, DB schema, and open questions.

### Phase 1 — Foundation, Auth & Database (Scaffold + Vertical Slice)
- Monorepo scaffold (`backend/`, `frontend/`, `docker-compose.yml`, `.env.example`).
- FastAPI app skeleton, Pydantic settings, structured JSON logging, global error handler, `slowapi` rate limiting.
- PostgreSQL + SQLAlchemy 2.x models + initial Alembic migration covering all 9 core tables + `refresh_tokens`.
- Auth endpoints (`register`, `login`, `refresh`, `logout`, `me`) + Argon2id + JWT.
- `StorageService` (local volume) + secure file validation helpers.
- `AIProvider` interface + deterministic `MockAIProvider`.
- Frontend scaffold (React + TS + Vite + Tailwind + React Router + Axios), auth context, Login/Register pages, app shell layout & sidebar.
- **Milestone:** Docker Compose boots cleanly; user can register, log in, see empty Dashboard with `Mock AI Mode` badge.

### Phase 2 — LangGraph Agent Engine & Core MVP Workflows (Mock Mode First)
- Controlled `StateGraph` + PostgreSQL checkpointer + Tool Registry (`create_task`, `create_reminder`, `save_followup_draft`, `no_action`).
- Approval enforcement (atomic DB transition, `edited_payload` validation, idempotency keys).
- End-to-end APIs for:
  - Workflow A (`POST /api/v1/workflows/voice`)
  - Workflow B (`POST /api/v1/documents/upload` + `POST /api/v1/workflows/document`)
  - Workflow C (`POST /api/v1/workflows/text` for follow-ups & tasks)
  - Tasks, Approvals, Follow-ups, Notifications, Dashboard summary, Execution History.
- Frontend pages: Dashboard (with voice recorder widget), AI Assistant, Tasks, Documents, Approvals, Execution History, Settings.
- **Milestone:** All 3 workflows work end-to-end with approvals, audit history, and idempotency in `mock` mode.

### Phase 3 — Live Sarvam AI Integration & Verification
- Implement `SarvamAIProvider` using `sarvamai` SDK / `httpx`:
  - **First task:** Smoke-test live API credentials against:
    1. Saaras `saaras:v4` (`mode=codemix`, `te-IN` + `en-IN` audio clips)
    2. `sarvam-105b` on `/v2/chat/completions` (verify JSON/structured output & code-mix accuracy)
    3. Document AI `/doc-ai/v1/job/parse` and `/extract` (verify async job lifecycle & output schema)
- Tune extraction prompts with curated EN, TE, and code-mixed test cases (including relative dates like *repu*, *ellundi*, *next Friday*).
- Tune prompt-injection test cases against sample invoices.
- Implement retries, timeouts, and error mapping.
- *(Optional P2 if ahead of schedule)* Add Bulbul `bulbul:v4-flash` TTS playback button.
- **Milestone:** All 3 workflows succeed with real Sarvam APIs on demo audio & sample bills.

### Phase 4 — UI Polish, Testing & Hackathon Demo Readiness
- Responsive design review, empty states, loading skeletons, clear status badges (`live` vs `mock`, `awaiting_approval`, `completed`, `failed`).
- Automated pytest suite: auth isolation (IDOR tests), approval enforcement, idempotency, prompt-injection delimiter tests, upload validation.
- End-to-end manual QA across English, Telugu, and code-mixed prompts.
- Seed script (optional dev-only) for realistic demo screenshots.
- Final `README.md` with setup, architecture overview, and demo script.

---

## 2. Proposed Repository Folder Structure

```text
TaskSaarthi AI/
├── docs/
│   ├── PRD.md
│   ├── SYSTEM_ARCHITECTURE.md
│   ├── DATABASE_DESIGN.md
│   ├── API_DESIGN.md
│   ├── AI_AGENT_DESIGN.md
│   ├── IMPLEMENTATION_ROADMAP.md
│   └── SECURITY_AND_RELIABILITY.md
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── core/               # config, security, logging, rate_limit, exceptions
│   │   ├── db/                 # session, base, models/
│   │   ├── schemas/            # Pydantic request/response & tool schemas
│   │   ├── api/v1/             # routers: auth, tasks, documents, workflows, approvals, followups, notifications, history, dashboard
│   │   ├── services/           # business logic, storage, approval_service, idempotency
│   │   ├── agent/              # graph.py, state.py, nodes/, tools/, prompts/
│   │   └── ai/                 # base.py, mock_provider.py, sarvam_provider.py
│   ├── alembic/
│   ├── tests/
│   ├── Dockerfile
│   ├── pyproject.toml / requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── api/                # axios client + typed endpoint modules
│   │   ├── components/         # layout, voice recorder, approval card, badges, ui
│   │   ├── context/            # AuthContext
│   │   ├── pages/              # Dashboard, Assistant, Tasks, Documents, Approvals, History, Settings, Login, Register
│   │   ├── types/
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── Dockerfile
│   ├── package.json
│   └── .env.example
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

---

## 3. Critical Technical Risks & Mitigations

| Risk | Severity | Likelihood | Mitigation |
|---|---|---|---|
| **Sarvam Document AI async schema differences** (`/doc-ai/v1/job/parse` vs `/extract`) | High | Medium | Verify exact SDK/OpenAPI payload in Phase 3 Day 1; keep provider isolated behind `AIProvider` interface. |
| **JSON fidelity of `sarvam-105b` on code-mixed Telugu-English** | High | Medium | Enforce Pydantic validation + 2 repair retries; test early with 10+ real Tenglish prompts; optionally instruct concise English keys + preserved EN/TE values. |
| **Relative date hallucinations** (*repu*, *ellundi*, *next week*) | Medium | Medium | Always pass `current_datetime_local` and `user_timezone` into prompt; display human-readable IST date on Approval card so user catches any error before approving. |
| **Audio format/length mismatch from browser `MediaRecorder`** | Medium | Medium | Browser records `webm/opus` — confirm Saaras `saaras:v4` accepts `webm`, or transcode to WAV only if needed; enforce 30s hard timer in UI. |
| **Prompt injection inside uploaded invoices** | High | Low-Medium | Delimiter isolation + closed tool registry + mandatory human approval + suspicious-content warning banner. |
| **Sarvam credit exhaustion during testing** | Low | Medium | Default local dev & automated tests to `AI_MODE=mock`; reserve `live` mode for integration checks and demos. |
| **Hackathon scope creep** | High | High | Freeze P0 scope; treat Bulbul TTS, WebSocket streaming, and external calendar/email integrations as P2/post-MVP. |

---

## 4. Dependencies & External API Requirements

- **Sarvam AI Account & API Key:** Required for `AI_MODE=live`. New accounts include ₹100 free credits (PAYG ₹0/month, excl. GST).
- **Pricing Summary (PAYG, excl. GST):**
  - Saaras `saaras:v4` STT: ₹0.49 / min (per-second billing)
  - `sarvam-105b` LLM: ₹10.00 / 1M input, ₹0.25 / 1M cached, ₹25.00 / 1M output tokens
  - Document AI Parse: ₹0.50 / page | Extract: ₹1.00 / page
  - Bulbul `bulbul:v4-flash` TTS (optional P2): ₹2.00 / 1,000 chars
- **Local Tooling:** Docker & Docker Compose (or local Python 3.12 + Node.js 20 + PostgreSQL 16).

---

## 5. Scope Limitations (Intentionally Deferred)

- Real payments / UPI / bank transfers.
- Sending emails, WhatsApp, or SMS on user's behalf.
- Multi-user teams, org roles, shared workspaces.
- Google Calendar / Outlook sync.
- Multi-document RAG chat / vector database.
- Native mobile app (responsive web app covers desktop & mobile browser).

---

## 6. Recommended Build Order Within Phase 1–2

1. `docker-compose.yml` + PostgreSQL + FastAPI `/health`
2. SQLAlchemy models + Alembic initial migration
3. Auth (`register`, `login`, `refresh`, `logout`, `me`) + `StorageService`
4. `AIProvider` interface + `MockAIProvider`
5. Tool Registry + LangGraph `StateGraph` + PostgreSQL Checkpointer
6. Approvals + Idempotency + Workflows A/B/C endpoints
7. Tasks, Documents, Follow-ups, Notifications, Dashboard, History endpoints
8. React SPA auth + layout + all 8 pages wired to backend
9. Live `SarvamAIProvider` + prompt tuning + automated tests

---

## 7. Questions Requiring Approval Before Phase 1

1. **Refresh Token Transport:** Should we store the refresh token in an `HttpOnly; SameSite=Lax` cookie (recommended for web security) or return it in JSON body for simplicity?
2. **TTS (Bulbul `bulbul:v4-flash`):** Keep as **P2 optional** (only after core workflows work live), or prioritize it as P1 for hackathon demo impact?
3. **UI Language Scope:** Confirm English UI chrome with multilingual EN/TE/code-mixed inputs and generated task/draft content (vs full Telugu UI translation toggle).
4. **Raw Audio Retention:** Confirm deleting uploaded/recorded voice clips immediately after transcription (storing only the transcript) for privacy and storage simplicity.
5. **Default AI Mode in Local Dev:** Confirm `AI_MODE=auto` (uses live Sarvam when `SARVAM_API_KEY` is present in non-prod, otherwise mock) or explicit `AI_MODE=mock` by default.
6. **Git Initialization:** Confirm whether you want to initialize Git and commit Phase 0 docs yourself using the provided commands (we did not run `git init` / `commit` / `push`).
