# TaskSaarthi AI — Security and Reliability

**Document Version:** 0.1.0 (Phase 0)
**Status:** Draft — Awaiting Approval
**Last Updated:** 2026-12-25

---

## 1. Threat Model & Trust Boundaries

1. **Client Browser (Untrusted):** Can tamper with payloads, replay requests, double-click approve buttons, or send invalid IDs.
2. **Uploaded Documents & Audio (Untrusted):** May contain malformed binary files, oversized payloads, or adversarial **prompt injection** text.
3. **LLM Output (Semi-Trusted):** May hallucinate fields, emit malformed JSON, or follow embedded document instructions — must always be schema-validated and human-approved.
4. **External AI APIs (Sarvam AI):** Subject to latency spikes, rate limits, `4xx`/`5xx` errors, or temporary unavailability.
5. **Backend & PostgreSQL (Trusted Core):** Enforces auth, ownership, approval state machine, idempotency, and audit logging.

---

## 2. Authentication & Authorization

- **Password Hashing:** Argon2id (`pwdlib[argon2]` or equivalent) with per-user salt. Minimum password length: 8 characters. **[PROPOSED]**
- **JWT Access Tokens:** Signed with HS256 (minimum 32-byte random `JWT_SECRET_KEY` from env), **15-minute expiry**, claims limited to `sub` (user UUID), `iat`, `exp`, `type: "access"`.
- **Refresh Tokens:** Opaque cryptographically random tokens (7-day expiry) stored **SHA-256 hashed** in `refresh_tokens` table (or HttpOnly `SameSite=Lax` cookie), rotated on every refresh and revoked on logout. **[PROPOSED]**
- **User-Level Data Isolation (Strict IDOR Prevention):**
  - Every service/repository method querying user-owned records MUST filter by `user_id == current_user.id`.
  - Returning `404 Not Found` (rather than `403 Forbidden`) for another user's resource prevents UUID enumeration.
  - Cross-entity links (e.g., `source_document_id` when creating a task) verify that the linked document belongs to the same `user_id`.

---

## 3. Approval Enforcement (Human-in-the-Loop Guarantee)

- Side-effecting tools (`create_task`, `create_reminder`, `save_followup_draft`) are **only invoked by the approval resume path**, never directly by an LLM response.
- **Database-level integrity:** `tool_execution_records.approval_id` is `NOT NULL` FK referencing `approval_requests(id)`.
- **Atomic state transition:** Approving executes inside a single SQL transaction:
  ```sql
  UPDATE approval_requests
     SET status = 'approved', decided_at = NOW(), edited_payload = :edited
   WHERE id = :approval_id AND user_id = :user_id AND status = 'pending'
  ```
  If `rowcount == 0`, return `409 Conflict` (`APPROVAL_ALREADY_DECIDED`) or `404` — preventing race conditions and double execution.
- User-edited payloads (`edited_payload`) are re-validated through the exact same Pydantic tool input schema before execution.

---

## 4. Idempotency & Duplicate Prevention

- `POST /api/v1/approvals/{id}/decision` checks the `Idempotency-Key` header (fallback deterministic key: `f"approval:{approval_id}:{tool_name}:approve"`).
- `tool_execution_records.idempotency_key` has a `UNIQUE` constraint.
- If a retry hits an already-executed key, the endpoint returns the existing recorded result (`200 OK`) without creating a duplicate task, draft, or reminder.

---

## 5. Input Validation & Secure File Upload Handling

### API & Request Validation
- All request bodies parsed by Pydantic v2 with explicit field length limits, enums, and numeric bounds (`amount_due >= 0`).
- SQLAlchemy parameterized queries everywhere (zero string-interpolated SQL).
- React escapes rendered text by default (never use `dangerouslySetInnerHTML` on transcripts, OCR text, or drafts).

### Document Uploads (`/api/v1/documents/upload`)
1. **Allow-listed extensions & MIME types:** `.pdf` (`application/pdf`), `.png` (`image/png`), `.jpg`/`.jpeg` (`image/jpeg`).
2. **Magic-byte inspection:** Verify file signature bytes match declared MIME type (reject disguised executables/HTML/SVG).
3. **File size cap:** Max **10 MB** per document (enforced during streaming read).
4. **Safe storage paths:** Never use `original_filename` on disk. Store as `<storage_root>/<user_id>/<uuid>.<safe_ext>` and strip path traversal characters from the display name.
5. **Safe downloads:** Serve with `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff`.
6. **No server-side rendering/execution:** Never execute macros, scripts, or untrusted PDF rendering tools with shell arguments.

### Audio Uploads (`/api/v1/workflows/voice`)
1. Allow-listed audio formats: `.wav`, `.mp3`, `.webm`, `.m4a`, `.ogg`.
2. Max size: **5 MB** and max duration check (≤30s for Saaras REST API).
3. Temp audio buffers deleted immediately after transcription (MVP does not retain raw voice recordings by default for privacy **[PROPOSED]**).

---

## 6. Prompt Injection Defense

- **Untrusted Data Isolation:** All OCR text from uploaded documents and user transcripts are wrapped in explicit structural tags (`<UNTRUSTED_DOCUMENT_CONTENT>`) with literal tag occurrences stripped/escaped.
- **No Dangerous Tools:** Financial transfers, external messaging, code execution, and outbound network requests are absent from the tool registry.
- **Output Validation:** LLM output must pass strict Pydantic schemas (`extra="forbid"`).
- **Suspicious Content Surfacing:** The extraction schema includes `suspicious_content_detected` and `warning_note`, rendered as an amber warning banner on the Approvals UI.

---

## 7. API Rate Limiting & CORS

- **Rate Limits (`slowapi`, per-IP / per-user):** **[PROPOSED]**
  - `/auth/register`: 5/min/IP
  - `/auth/login`: 10/min/IP
  - `/workflows/voice`: 15/min/user (protects Sarvam STT credits)
  - `/workflows/text`: 30/min/user (protects Sarvam LLM credits)
  - `/documents/upload` & `/workflows/document`: 10/min/user (protects Doc AI credits)
- **CORS:** Strict allow-list from `ALLOWED_ORIGINS` env var (no `*` with credentials).
- **Security Headers:** `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`.

---

## 8. Secret Management

- All secrets loaded strictly from environment variables via Pydantic `BaseSettings`:
  - `DATABASE_URL`
  - `JWT_SECRET_KEY`
  - `SARVAM_API_KEY` (never exposed to frontend!)
  - `AI_MODE` (`mock` | `live` | `auto`)
- Commit only `.env.example` with empty/placeholder values; `.env` is strictly in `.gitignore`.
- **Zero frontend exposure:** All Sarvam API calls go exclusively through the FastAPI backend.

---

## 9. Structured Logging & Privacy

- JSON-formatted structured logs containing: `timestamp`, `level`, `request_id`, `user_id` (UUID only, no email), `workflow_id`, `node_name`, `ai_provider_mode`, `latency_ms`, `status`.
- **Redaction rules:** Never log `Authorization` headers, `api-subscription-key`, passwords, JWTs, or full document OCR text/raw audio bytes at `INFO` level.
- **Error Handling:** Global FastAPI exception handler catches unhandled errors, logs the stack trace internally with `request_id`, and returns a sanitized `500` JSON response with the same `request_id`.

---

## 10. Reliability & External API Failure Strategy

| Failure Scenario | Behavior |
|---|---|
| Sarvam `429` / `5xx` / timeout | Retry up to 2x with exponential backoff; then mark workflow `failed` with user-friendly message & Retry option. |
| Sarvam `401` / invalid API key | Fail immediately with `AI_PROVIDER_AUTH_ERROR` (no retries); admin sees config issue in logs. |
| Invalid LLM JSON output | Up to 2 schema-guided repair attempts; then fail cleanly without saving corrupt state. |
| Backend restart while workflow paused at approval | Safe — checkpoint & `approval_request` live in PostgreSQL; resumes cleanly on approval. |
| Backend restart while workflow in `running` | Startup sweep marks stale `running` workflows (>5 min) as `failed` so UI never spins forever. |
| Missing `SARVAM_API_KEY` in dev | Cleanly operates in `mock` mode with explicit UI badge; in `production`, refuses silent mock fallback. |
