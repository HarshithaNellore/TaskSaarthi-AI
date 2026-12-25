# TaskSaarthi AI — Product Requirements Document (PRD)

**Document Version:** 0.1.0 (Phase 0 — Architecture & Planning)
**Status:** Draft — Awaiting Stakeholder Approval
**Track:** Stop Procrastinating — Sarvam AI Year End Hackathon
**Last Updated:** 2026-12-25

---

## 1. Executive Summary

**TaskSaarthi AI** is a multilingual, voice-first AI productivity assistant built for working professionals who juggle deadlines, bills/invoices, documents, and follow-ups. Unlike a generic conversational chatbot, TaskSaarthi AI operates as a **controlled, stateful AI agent**: it understands spoken or written instructions (English, Telugu, and English-Telugu code-mixed speech), extracts structured entities, plans multi-step actions, **pauses for explicit human approval**, executes validated internal tools, and records a full auditable execution history.

> **Decision Tagging Convention**
> Throughout this document set:
> - **[CONFIRMED]** — Explicitly specified in the project brief or verified against official documentation.
> - **[PROPOSED]** — Recommended architectural/product decision awaiting stakeholder sign-off before Phase 1.
> - **[UNVERIFIED]** — External API detail requiring live sandbox verification with a Sarvam API key in Phase 1.

---

## 2. Problem Statement & Vision

### 2.1 The Problem
Working professionals procrastinate on small but high-friction administrative tasks:
- Turning a fleeting spoken thought ("Call Ravi next Tuesday about the Q1 budget deck") into a scheduled task with clear context.
- Reading bills, invoices, and notices (including regional-language or mixed-language documents) and converting due dates and amounts into actionable reminders.
- Remembering to follow up with colleagues, vendors, or clients and drafting polite, context-aware messages.

Existing task apps require too much manual typing and categorization. Existing chatbots talk back well, but do not reliably plan, gate actions behind human approval, persist state, or maintain an audit trail.

### 2.2 Product Vision
> *Turn any voice note, document, or follow-up intent into an approved, tracked, and auditable action in under 30 seconds — in English, Telugu, or natural code-mixed speech.*

---

## 3. Target Users & Personas

### Primary Persona — Busy Multilingual Professional **[CONFIRMED]**
- Manages multiple projects, personal bills, team deliverables, and vendor/client follow-ups.
- Comfortable speaking in English, Telugu, or switching mid-sentence (code-mixing / *Tenglish*).
- Wants fast capture (voice or document drop) without losing control over what the AI actually creates or saves.
- Cares about clarity, reliability, and knowing *why* the assistant proposed an action.

### Secondary Personas (Out of MVP Scope)
- Small business teams needing shared workspaces and role-based permissions.
- Automated enterprise procurement pipelines.

---

## 4. Language Support Strategy

| Capability | English (`en-IN`) | Telugu (`te-IN`) | Code-Mixed (`en-IN` + `te-IN`) | Status |
|---|---|---|---|---|
| Voice input (STT via Saaras `saaras:v4`) | Supported | Supported | Supported (`mode: "codemix"`) | **[CONFIRMED]** |
| Text input | Supported | Supported | Supported (Telugu script or Romanized) | **[CONFIRMED]** |
| Structured extraction & reasoning (`sarvam-105b`) | Supported | Supported | Supported (validate JSON fidelity in Phase 1) | **[PROPOSED]** / **[UNVERIFIED]** |
| Document OCR (Sarvam Vision `/doc-ai/v1`) | Supported | Supported | Supported (mixed layouts) | **[CONFIRMED]** |
| Voice output (TTS via Bulbul `bulbul:v4-flash`) | Optional | Optional | Optional | **[PROPOSED — P2]** |

**UI Language:** **[PROPOSED]** English UI chrome for MVP, while user inputs, transcripts, extracted entities, task titles, and drafted follow-up messages faithfully preserve the user's preferred language (English or Telugu).

---

## 5. Core MVP Workflows

### 5.1 Workflow A: Voice-to-Task **[CONFIRMED]**
1. User records or uploads a short voice instruction (up to 30s for REST STT).
2. Sarvam Saaras (`saaras:v4`) converts speech into text (`mode="codemix"` by default for bilingual users, configurable in Settings).
3. LLM (`sarvam-105b`) classifies intent, extracts structured task fields (title, description, due date/time, priority, category), and flags ambiguities.
4. Agent generates a structured task execution plan and creates a persistent `agent_workflow` record.
5. **Approval Gate:** User reviews, optionally edits, and approves or rejects the proposed action on the Approvals page or inline card.
6. Upon approval, the backend executes the `create_task` and/or `create_reminder` tool idempotently.
7. Execution status, tool output, and audit steps are persisted and displayed in Tasks and Execution History.

### 5.2 Workflow B: Document-to-Task **[CONFIRMED]**
1. User uploads a bill, invoice, receipt, or notice (`.pdf`, `.png`, `.jpg`, `.jpeg`).
2. File passes validation (MIME type, magic bytes, size limit, user-scoped storage path).
3. Sarvam Document AI (`/doc-ai/v1/job/parse` and/or `/doc-ai/v1/job/extract`) extracts text, tables, and key fields.
4. LLM normalizes amounts, currency, vendor/issuer, invoice/reference number, due date, and determines whether a payment-reminder task, review task, or no action should be proposed — **treating all document text strictly as untrusted data**.
5. **Approval Gate:** User reviews extracted fields alongside the source document reference, edits if needed, and approves/rejects.
6. Upon approval, the backend creates the task and reminder linked to the source `document_id`.

### 5.3 Workflow C: Follow-up Assistant **[CONFIRMED]**
1. User provides a voice or text follow-up instruction (e.g., *"Remind me to follow up with Kiran on Friday about the signed contract"*).
2. Agent identifies the recipient (`person`), `purpose`, `channel` (e.g., email/message/call — draft only), `tone`, and `deadline`.
3. Agent drafts an appropriate follow-up message in the requested language (defaulting to the input language).
4. **Approval Gate:** User reviews, edits, and approves the draft message and proposed reminder.
5. Upon approval, the backend saves the approved `followup_draft` (marked ready-to-send/copy) and creates a `notification`/reminder + linked task.

### 5.4 Explicit Non-Goals (Hard Boundaries) **[CONFIRMED]**
- **No actual payments or financial transfers.**
- **No unauthorized external actions** (no sending emails, WhatsApp messages, SMS, or calendar invites to third parties in MVP).
- **No arbitrary code execution** or unrestricted filesystem/network access by the LLM.
- **No unrestricted multi-agent swarms** — strictly controlled, deterministic stateful graphs.

---

## 6. MVP Feature List & Prioritization

| Priority | Feature | Description |
|---|---|---|
| **P0 (Must Have)** | Auth & User Isolation | Email/password registration, JWT login/refresh, user-scoped data everywhere. |
| **P0 (Must Have)** | Mock AI Provider Mode | Full end-to-end usable flows with deterministic mocked Sarvam responses when `SARVAM_API_KEY` is absent. |
| **P0 (Must Have)** | Workflow A: Voice-to-Task | Audio upload/recording (≤30s), Saaras STT, intent/entity extraction, plan, approval, task creation. |
| **P0 (Must Have)** | Workflow B: Document-to-Task | Secure upload, Sarvam Vision OCR/parse, amount/date extraction, prompt-injection hardening, approval, linked task. |
| **P0 (Must Have)** | Workflow C: Follow-up Assistant | Voice/text input, person/purpose/deadline extraction, draft generation, approval, saved draft + reminder. |
| **P0 (Must Have)** | Human-in-the-Loop Approvals | Approve / Edit & Approve / Reject workflow with server-side enforcement and idempotency keys. |
| **P0 (Must Have)** | Core SaaS UI | Dashboard (with immediate voice trigger), AI Assistant, Tasks, Documents, Approvals, Execution History, Settings, Login/Register. |
| **P1 (Should Have)** | Inline Plan Editing | Edit proposed task title, due date, priority, or draft body directly before approving. |
| **P1 (Should Have)** | In-App Reminders Feed | Due/upcoming/overdue reminders panel backed by `notifications` table. |
| **P1 (Should Have)** | Execution Step Timeline | Visual step-by-step trace of every LangGraph node, latency, retry count, and tool payload. |
| **P2 (Nice to Have)** | Bulbul TTS Playback | Optional spoken confirmation/summary of approved tasks using `bulbul:v4-flash`. |
| **P2 (Nice to Have)** | Live Streaming STT | Real-time partial transcripts via Sarvam WebSocket API. |

---

## 7. Frontend Page Inventory **[CONFIRMED]**

1. **Login & Registration** — Clean split-layout auth pages with validation and demo-mode banner (when mock AI is active).
2. **Dashboard** — Command center with immediate push-to-talk / upload-voice widget, pending approvals counter, today's tasks, upcoming follow-ups, and recent agent runs.
3. **AI Assistant** — Unified voice/text/document composer with live workflow progress, structured plan preview cards, and direct approve/reject actions.
4. **Tasks** — Filterable list/board (status, priority, source: voice/document/follow-up/manual) with quick complete/edit and source document links.
5. **Documents** — Drag-and-drop upload, OCR status, extracted metadata preview, linked tasks, and secure download/view.
6. **Approvals** — Dedicated inbox of `pending` approval requests with diff/edit controls, confidence badges, risk indicators, and approve/reject actions.
7. **Execution History** — Filterable audit log of all agent workflows, step timeline drawer, tool executions, retries, errors, and provider mode (`live` vs `mock`).
8. **Settings** — Preferred input/output language (`en-IN`, `te-IN`, `codemix`), timezone (default `Asia/Kolkata`), optional TTS toggle, AI provider status badge (read-only).

---

## 8. Success Metrics (Hackathon & Product Readiness)

- **End-to-End Reliability:** 100% of MVP workflows complete cleanly in both `mock` mode and `live` Sarvam mode.
- **Approval Integrity:** 0 side-effecting tool executions occur without an `approved` database record.
- **Idempotency:** Repeated approval clicks or retried requests produce exactly 1 task/draft/reminder.
- **Voice-to-Approval Latency (Live):** Target ≤6 seconds for a 10-second audio clip (STT + LLM extraction + DB persist).
- **Document-to-Approval Latency (Live):** Target ≤15 seconds for a 1-page PDF/image bill.
- **Code-Mix Usability:** Accurate intent and date extraction on curated English, Telugu, and English-Telugu test prompts.

---

## 9. Assumptions, Constraints & Dependencies

- **Hackathon Timeline:** Fixed deadline favors a clean modular monolith over microservices, background workers over Kafka, and local Docker volumes over cloud object storage for MVP.
- **Sarvam API Credits:** New accounts receive ₹100 universal free credits (Pay-as-you-go ₹0/month, excluding GST) — sufficient for hackathon dev and demo, especially with mock mode for routine UI testing.
- **Audio Duration Constraint:** Saaras REST API enforces a 30-second max clip length; frontend recorder will display a countdown timer and enforce ≤30s.
- **Timezone:** **[PROPOSED]** Default user timezone `Asia/Kolkata` (IST, UTC+5:30) for resolving relative dates like "tomorrow", "this Friday", or "repu" (Telugu: రేపు).
- **Database Migrations:** Managed via Alembic in Phase 1+.

---

## 10. Open Questions Requiring Approval

See final summary response and `docs/IMPLEMENTATION_ROADMAP.md` Section 7 for the consolidated decision checklist prior to Phase 1 kickoff.
