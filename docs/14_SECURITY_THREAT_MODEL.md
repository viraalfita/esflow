# Security Threat Model

## 1. Scope

This threat model covers all components of the ESFlows AI runtime:

- Browser client (Next.js)
- Vercel API routes (tRPC + run dispatch + run poll)
- Supabase managed (Postgres, Auth, Realtime, Storage)
- VPS (Phase 2 Hocuspocus, Phase 3 worker + Redis)
- External AI providers (Google AI Studio, Alibaba Model Studio, BytePlus ModelArk, Replicate)

The dominant risk is the security of **user-owned API keys** (BYOK). Most controls in this document exist to keep those keys safe end-to-end.

## 2. Assets

| Asset | Why it matters |
| --- | --- |
| User BYOK provider keys | Direct cost exposure if leaked; gives attacker access to the user's provider account |
| Master encryption key | Compromise of master key + database compromise = all user keys exposed |
| Supabase service role key | Bypasses RLS; can read any user's data |
| Vercel deployment env | Holds master key, service role, Sentry/PostHog keys |
| User-generated artifacts | May contain client-confidential content |
| Canvas state | May contain client briefs, references, prompts |
| Run records | May contain provider task ids, params, cost data |
| Stripe webhook secret (Phase 4) | Compromise allows fake billing events |
| Hocuspocus server (Phase 2) | Holds in-memory canvas state; compromise reads all live canvas content |
| Worker VPS (Phase 3) | Has master key in env; processes ffmpeg jobs |

## 3. Trust Boundaries

```text
User browser
  -> HTTPS to Vercel
    -> tRPC handler (server-side, env-bound)
      -> Supabase (anon for user-scoped reads, service-role for key decrypt)
      -> Provider HTTPS endpoint (using decrypted user key)

User browser
  -> WSS to Hocuspocus (Phase 2, JWT auth)
    -> Postgres (snapshot persistence via service role)

Vercel API route
  -> Redis (Phase 3, BullMQ, internal network only)
    -> Worker (Phase 3, on same VPS)
      -> Supabase Storage upload
      -> Provider HTTPS endpoint
```

Important boundaries:

- The browser is **never trusted** to hold a decrypted provider key.
- Provider responses are **untrusted** until validated against the adapter contract.
- The Hocuspocus connection is **authenticated** with a Supabase JWT before any document state is sent.
- The Redis instance is **bound to localhost only** on the VPS.

## 4. Threats

| ID | Threat | Mitigation |
| --- | --- | --- |
| T-001 | API key leaks via server log statement | Lint rule + grep guard; redaction layer in error formatter |
| T-002 | API key leaks via Sentry breadcrumb | Sentry beforeSend redacts known key shapes; provider errors are normalized before send |
| T-003 | API key leaks via PostHog event | PostHog only captures structural events (no payload bodies that could carry keys) |
| T-004 | API key returned to browser via tRPC response | `keys.list` returns only fingerprint and timestamps; `keys.upsert` returns success only |
| T-005 | Browser-side error captures key from form state | Settings form clears the key field on submit before any error handler runs |
| T-006 | Database compromise reads keys | Keys stored as ciphertext under DEK; DEK wrapped by master key not in DB |
| T-007 | Both DB and master key compromised | Defense-in-depth: master key on Vercel + worker only; rotation procedure documented |
| T-008 | Service role key compromised via Vercel env leak | Vercel env scope, no commit to repo, rotation runbook |
| T-009 | RLS bypass via crafted query | All public tables RLS-enabled; integration tests verify cross-user isolation |
| T-010 | XSS in node param fields exfiltrates session | CSP, sanitized input, React's default escaping; no `dangerouslySetInnerHTML` |
| T-011 | CSRF on key save endpoint | tRPC requires Supabase JWT; same-site cookies; no GET mutations |
| T-012 | Replay of run-dispatch request charges user twice | Idempotency token on dispatch; rate limit per user |
| T-013 | Provider response contains malicious payload (e.g., XSS in alt text) | Render artifacts as binary blobs only; no rendering of provider-supplied HTML/SVG |
| T-014 | Hocuspocus accepts unauthenticated connection | JWT validated on connection; reject without valid auth |
| T-015 | Yjs document corruption from malicious client | CRDT correctness; periodic snapshot to Postgres allows recovery |
| T-016 | Worker VPS compromise reads master key | OS hardening; SSH key auth only; firewall; no exposed services besides 443 |
| T-017 | ffmpeg processes attacker-supplied arguments | Argument allow-list; never pass user-controlled strings into argv |
| T-018 | Supabase Storage URL leaked via referer header | Signed URLs with short expiry (≤24h); strict referer policy on links |
| T-019 | Stripe webhook spoofed | Signature verification with webhook secret; idempotent event handling |
| T-020 | Cross-tenant data leak after Phase 4 | Penetration test before launch; tightened RLS; audit log per workspace |
| T-021 | Decryption oracle: attacker probes server for valid vs invalid ciphertexts | Constant-time auth-tag check; uniform error path |
| T-022 | Master key not rotated, stolen long ago, still in use | Documented rotation cadence; audit log of rotations |
| T-023 | Provider-side key abuse (user key used by attacker outside ESFlows AI) | Out of ESFlows AI's control; document this risk for users |
| T-024 | A compromised dependency in `node_modules` exfiltrates env | Lockfile pinned; `pnpm audit` in CI; minimal dependency surface |

## 5. Security Requirements

### Key Vault

- Provider keys are encrypted at rest with AES-256-GCM using a per-key DEK.
- The DEK is wrapped by the master encryption key. The master key never touches the database.
- Decryption happens only inside the Vercel API route or worker process that immediately calls the provider. The decrypted key is held in a request-scoped variable and never persisted in memory beyond the request.
- The decrypted key is never returned to the browser.
- The decrypted key is never logged. Lint rule prohibits any log statement that takes a `key` parameter.
- Errors thrown by the provider adapter must be redacted by a centralized error formatter before being thrown to upstream code or logged.
- Failed decryption (auth tag mismatch, wrong master key, missing fields) fails closed with the error code `key_decrypt_failed` and never returns partial data.

### Master Key

- Generated as 32 random bytes, stored as base64 in `MASTER_ENCRYPTION_KEY` env var.
- Lives only on Vercel deployment env and (Phase 3+) the worker VPS.
- Never committed to the repo.
- Never sent to Sentry, PostHog, or any third-party telemetry.
- Rotation procedure:
  1. Generate `MASTER_ENCRYPTION_KEY_NEXT` and add to env.
  2. Run `pnpm rotate-keys` script: server iterates `provider_keys` rows, unwraps DEK with old master key, wraps with new master key, writes back atomically.
  3. After all rows rotated, swap env vars: new becomes current, old removed.
  4. Audit log record entered for the rotation.

### Auth

- Supabase Auth handles all session management.
- JWT validated on every tRPC call by the server.
- Sign-out invalidates the session on Supabase.
- Auth-protected routes enforced by Next.js middleware before page render.

### RLS

- All public tables have RLS enabled.
- Browser uses anon key with user JWT; service role is server-only.
- A failing RLS policy is treated as a critical bug; release blocker.

### Storage

- Artifacts stored under `artifacts/{owner_user_id}/{run_id}/`.
- Supabase Storage policy mirrors the `artifacts` table RLS policy.
- Download URLs are signed and expire in 24 hours.
- Phase 4 R2 backend uses presigned URLs with the same expiry.

### Provider Calls

- Every adapter receives the decrypted key as a parameter; no global key store.
- Every adapter must redact its own errors before throwing.
- Every adapter must enforce a per-call timeout to avoid hanging the run engine.
- Every adapter passes the conformance suite which includes redaction tests.

### Hocuspocus (Phase 2)

- Connection rejected without a valid Supabase JWT.
- After auth, the server checks the user is a workspace member and the canvas belongs to that workspace.
- Document state is persisted to Postgres via service role; never via the user's anon JWT.

### Worker (Phase 3)

- Worker VPS hardened: SSH key auth, no password login, firewall closed except 22 + 443.
- Master key in env file owned by `worker` user, mode `600`.
- Worker logs redact provider keys.
- ffmpeg invocations use a fixed argument template; user-controlled values are validated by allow-list.

### Multi-Tenant (Phase 4)

- Penetration test before opening external invites.
- Audit log per workspace records: key save/delete, canvas create/share, run dispatch.
- Cross-workspace reads forbidden by RLS.

## 6. Pre-v0.1 Security Gates

Phase 1 demo cannot ship without:

- [ ] Crypto round-trip + tamper-detection unit tests pass.
- [ ] Cross-user RLS read of `provider_keys` is blocked (manual + automated test).
- [ ] Sentry beforeSend redactor unit-tested.
- [ ] No `console.log` or `console.error` accepts a parameter typed as a provider key (lint rule + grep).
- [ ] `MASTER_ENCRYPTION_KEY` is set in production Vercel env.
- [ ] Service role key is set in production Vercel env, not in repo.

## 7. Pre-v0.2 (Phase 1 Complete) Security Gates

- [ ] All four provider adapters pass the redaction conformance test.
- [ ] One e2e test confirms a provider error never echoes the key in the response surfaced to the user.
- [ ] Threat model reviewed and any new threats added.

## 8. Pre-Phase 2 Security Gates

- [ ] Hocuspocus auth: JWT validation tested with valid, expired, and tampered tokens.
- [ ] VPS hardening checklist completed (firewall, SSH, monitoring).
- [ ] TLS valid and renewing automatically.

## 9. Pre-Phase 4 (External Alpha) Security Gates

- [ ] Multi-tenant RLS pen-test passes.
- [ ] Audit log integration tested.
- [ ] Stripe webhook signature verification tested.
- [ ] Privacy policy and ToS published, including:
  - Data residency (Supabase region, R2 region if used).
  - Provider keys are user-owned; ESFlows AI is not liable for provider abuse outside the platform.
  - AI-generated content provenance disclosure.
  - User export and deletion rights.
- [ ] Provider ToS reviewed for each of: Google AI Studio, Alibaba Model Studio, BytePlus ModelArk, Replicate. Documented in `docs/02_BRD.md` § 10.

## 10. Logging and Redaction

The redaction layer applies to:

- Sentry breadcrumbs and events.
- Server-side `console.log` / `console.error`.
- PostHog event properties (no provider key shapes accepted).
- tRPC error responses.

Redaction rules:

- Keys matching common provider patterns (e.g., `sk-`, `AIza`, `ya29.`, etc.) are replaced with `[REDACTED]` before logging.
- Header values containing `Authorization` or `x-api-key` are replaced.
- Any field named `apiKey`, `api_key`, `key`, `token`, or `secret` is replaced.
- Stack traces containing the provider response body are truncated.

The redaction layer is the **last line of defense**. The first line is "do not log the key in the first place" — enforced by code review and lint rules.
