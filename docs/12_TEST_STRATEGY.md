# Test Strategy

## 1. Testing Philosophy

ESFlows AI must be tested most heavily where mistakes are expensive. In this project, expensive failures are:

- **Key leakage.** A leak through logs, errors, or browser state is the single highest-impact failure.
- **RLS misconfiguration.** Cross-user reads of `provider_keys` or `runs` would be catastrophic.
- **Cost ledger inaccuracy.** Wrong cost on a run undermines client billing.
- **Provider adapter contract drift.** A subtle change in one adapter's behavior leaks into runs.

UI polish testing matters at Phase 4. Core safety and correctness tests come first.

## 2. Test Layers

### Unit Tests

Use for:

- AES-256-GCM encrypt/decrypt round-trip.
- Master key wrap/unwrap.
- Key fingerprint generation (length, deterministic).
- Pricing table lookups (model id → price).
- Stale propagation graph algorithm (BFS from edited node).
- Port type compatibility check.
- Spotlight filter logic.
- Provider error mapping (HTTP code → normalized error).
- Cost calculation for image and video runs.

### Integration Tests

Use for:

- Auth: signup → session JWT → settings page render.
- BYOK: `keys.upsert` validates key, encrypts, stores; `keys.list` returns fingerprint only.
- Canvas: `canvas.create` → `saveState` → `getState` round-trip preserves graph.
- Run: `runs.dispatch` → mock provider task created → `runs.poll` → completed → artifact row created.
- Realtime: status update on `runs` row triggers Realtime event delivered to a subscribed client.
- RLS: user A cannot SELECT, UPDATE, or DELETE user B's `provider_keys`, `runs`, `canvases`, `artifacts`.

### Conformance Tests

Use for:

- Each provider adapter passes the same suite: validateKey ok/bad, dispatch returns task id, poll returns each lifecycle state, cancel succeeds, error mapping covers 401/429/5xx, redaction in errors.
- Pricing table version reference round-trips through run records.
- tRPC schema compatibility between client and server (via TypeScript build).

### End-to-End Tests

Use for:

- Phase 1 critical path (Playwright):
  - User signs up with email/password.
  - User pastes a Google AI Studio key in Settings.
  - User creates a canvas.
  - User adds text and imagen-4 nodes.
  - User connects them.
  - User clicks Run.
  - Within 60 s, the imagen-4 node renders an image.
  - User clicks Export. Image downloads.
- Phase 2 critical path:
  - Two browsers, same canvas.
  - Browser A moves a node; browser B sees it.
  - Browser A edits a prompt; browser B sees it.
  - No corruption after 100 mixed edits.

## 3. Security Test Matrix

| Area | Required Tests |
| --- | --- |
| Key vault | encrypt, decrypt, tampered ciphertext rejected, wrong master key fails closed, key never appears in error message |
| Auth | signed-out access blocked, JWT tampering rejected, password reset cannot be intercepted |
| RLS | cross-user read/write blocked on every public table |
| Provider adapter | key never returned in normalized error, key not echoed in HTTP body, key never logged via console.log or Sentry breadcrumbs |
| Run dispatch | run owner check before decrypt, failure to find key returns `key_not_found` not `internal_error`, idempotency on rapid double-click |
| Storage | signed URL expires, signed URL cannot be reused after expiry, storage path RLS-equivalent |

## 4. Performance Tests

Measure (locally first, formal benchmarks later):

- Canvas first paint with 50 nodes.
- Time from Run click to first realtime event.
- Time from realtime event to UI update.
- Encrypt/decrypt overhead per call.
- Hocuspocus ping latency (Phase 2).

## 5. Test Data Rules

- Never commit a real API key to the repo. Test keys must use the prefix `TEST_FAKE_` and be obviously synthetic.
- Use a mock provider server for adapter conformance tests. The mock matches the adapter contract and lets tests deterministically simulate each lifecycle state.
- Use Supabase local dev (or a dedicated test project) for integration tests. Never run integration tests against the production Supabase project.
- Use `pnpm` test fixtures for canvas state; do not snapshot real client work.

## 6. Minimum Test Bar by Release

### v0.1 (Phase 1 demo, week 4)

- Crypto round-trip and tamper-detection unit tests pass.
- Auth flow integration tests pass.
- BYOK key vault integration tests pass.
- Google adapter conformance suite passes.
- One e2e test: signup → key save → text+imagen+export → download artifact.
- Manual RLS spot-check: a second user cannot read the first user's `provider_keys` row.

### v0.2 (Phase 1 complete, week 12)

- All four provider adapters pass conformance.
- Stale propagation unit test passes.
- Cost calculation unit tests pass for image and video.
- "Run from here" e2e test passes.
- RLS test for `runs` and `canvases`.

### v0.3 (Phase 2 multiplayer)

- Yjs CRDT integration test: two clients merge edits without divergence.
- Hocuspocus auth test: Supabase JWT validation rejects expired tokens.
- Snapshot recovery test: kill Hocuspocus mid-edit, restart, last snapshot loads.

### v1.0 (Phase 4 alpha)

- Stripe webhook integration test (subscription created, cancelled).
- Multi-tenant RLS penetration test.
- Audit log integration test.
- Onboarding wizard e2e test.

## 7. CI Coverage

CI runs on every push and on every PR:

- `pnpm install` (frozen lockfile).
- `pnpm typecheck` across the workspace.
- `pnpm lint` (ESLint + Prettier check).
- `pnpm test:unit` for all unit tests.
- `pnpm test:integration` against a local Supabase test project.
- `pnpm test:e2e` (Playwright) on `main` and on PRs that touch user-facing paths.

CI fails if:

- Any test fails.
- Any new code logs a value typed as a provider key (lint rule + grep).
- Any TypeScript error appears.
- Coverage on `src/crypto/` falls below 95% (encryption code is critical).

## 8. Manual Test Checklist Before Each Release

- [ ] Pull latest, run `pnpm install`, `pnpm dev`.
- [ ] Sign up a fresh test user.
- [ ] Save a Google AI Studio key. Confirm fingerprint shows.
- [ ] Inspect the database row directly (service role). Confirm `ciphertext`, `iv`, `tag` are populated. Confirm no plaintext anywhere.
- [ ] Run a real generation. Confirm cost matches the pricing table.
- [ ] Delete the key. Confirm row removed. Confirm a subsequent Run fails with `key_not_found`.
- [ ] Sign out. Confirm protected routes redirect.
- [ ] Sign in as a different user. Confirm cannot see first user's canvases or runs.
