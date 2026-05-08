# Technical Requirements Document

## 1. Technical Strategy

ESFlows AI is a Next.js 15 web app on Vercel with Supabase managed as the data layer. The fast path for any generation run is:

```text
client Run click
  -> tRPC call to API route
  -> server decrypts user key
  -> ProviderAdapter dispatches to AI provider
  -> server stores run record (queued/running)
  -> client polls or subscribes via Supabase Realtime
  -> on complete, server uploads artifact to Supabase Storage
  -> server updates run record with actual cost and artifact id
  -> client renders artifact on the node
```

The architecture must keep this fast path simple and avoid VPS dependencies in Phase 1. VPS is introduced in Phase 2 (Hocuspocus) and expanded in Phase 3 (Redis + BullMQ + ffmpeg).

## 2. Target Platforms

| Platform | Phase | Notes |
| --- | --- | --- |
| Modern desktop browser (Chrome, Edge, Safari, Firefox) | First | Primary target. React Flow v12 is desktop-class. |
| Tablet browser | Phase 4 | Best-effort. Touch gestures supported by React Flow. |
| Mobile browser | Phase 4+ | Read-only / lightweight edits only. Not a Phase 1 concern. |
| Desktop app | Out of scope | No Electron/Tauri client planned. |

## 3. Proposed Workspace Structure

Phase 1 starts as a single Next.js app. Monorepo split is deferred until Phase 3 introduces the worker.

```text
esflows/
|-- app/                       # Next.js App Router
|   |-- (auth)/                # auth pages
|   |-- (app)/                 # authenticated app pages
|   |   |-- canvas/[id]/       # canvas editor
|   |   `-- settings/          # settings (keys, account)
|   `-- api/                   # API routes (tRPC handler, run dispatch, run poll)
|-- src/
|   |-- canvas/                # React Flow setup, node components, ports, spotlight
|   |-- providers/             # provider adapters (one file per provider)
|   |   |-- contract.ts        # ProviderAdapter type
|   |   |-- google.ts          # Google AI Studio adapter
|   |   |-- alibaba.ts         # Alibaba Model Studio adapter
|   |   |-- byteplus.ts        # BytePlus ModelArk adapter
|   |   `-- replicate.ts       # Replicate adapter
|   |-- runs/                  # run engine: dispatch, poll, status reconcile
|   |-- crypto/                # AES-256-GCM envelope encryption helpers
|   |-- pricing/               # versioned pricing tables
|   |-- supabase/              # Supabase client factories (browser, server, service)
|   |-- trpc/                  # tRPC routers
|   `-- lib/                   # shared types and utilities
|-- supabase/
|   |-- migrations/            # SQL migrations
|   `-- seed.sql               # local dev seed
|-- docs/                      # this folder
|-- .env.example               # required env vars
|-- next.config.ts
|-- tsconfig.json
|-- package.json
`-- pnpm-lock.yaml
```

When Phase 3 introduces the worker, split into:

```text
apps/
|-- web/                       # current Next.js app
`-- worker/                    # BullMQ worker (Node.js, runs on VPS)
packages/
|-- adapters/                  # ProviderAdapter contract + implementations (shared)
|-- pricing/                   # shared pricing tables
|-- crypto/                    # shared envelope encryption helpers
`-- types/                     # shared TS types
```

## 4. Core Runtime Requirements

- Node.js 20.x LTS (matches Vercel runtime).
- TypeScript strict mode across the workspace.
- pnpm package manager.
- Next.js 15 App Router. React 19 (paired with Next 15).
- tRPC v11 for the typed API surface.
- Zod for all input validation (auth, key submit, run dispatch, settings).
- Supabase JS v2 (browser, server, service-role variants).
- React Flow v12.
- Zustand for client-side ephemeral canvas state (selection, hover, drag).
- Yjs + Hocuspocus only when Phase 2 lands.
- No Node.js native dependencies in the web app (must run on Vercel runtime).
- Workers (Phase 3) may use ffmpeg static binary plus `bullmq` and `ioredis`.

## 5. Transport Requirements

Phase 1:

- HTTPS only. Vercel provides TLS.
- tRPC over HTTPS for typed RPC calls (settings, key vault, run dispatch, canvas state).
- Supabase Realtime over WebSocket for run status push and (optionally) presence.
- Direct calls from the browser to Supabase Storage signed URLs for artifact download.

Phase 2:

- Hocuspocus over WebSocket for Yjs CRDT sync. Hocuspocus runs on a VPS behind a domain like `multiplayer.esflows.ai`.
- Hocuspocus auth uses a Supabase JWT validated server-side.

Phase 3:

- Redis on the same VPS as the worker. Bind to localhost; never exposed publicly.
- BullMQ uses Redis as transport.
- Worker reads encrypted keys from Supabase via service role.

## 6. Event Requirements

Run events emitted via Supabase Realtime carry:

- `event_id` (uuid)
- `event_type` (`run.queued`, `run.running`, `run.progress`, `run.completed`, `run.failed`, `run.cancelled`)
- `timestamp`
- `run_id`
- `canvas_id`
- `node_id`
- `owner_user_id`
- `payload` (status-specific)

Important event categories:

- run lifecycle (queued → running → completed/failed/cancelled)
- run progress (provider-reported pct or step name when available)
- node stale state changes
- canvas update (debounced persistence)
- presence (Phase 2, multiplayer only)

All events must be serializable JSON and free of any provider key material.

## 7. Data and Persistence Requirements

Default schema (high-level; full SQL in `05_ARCHITECTURE.md`):

```text
auth.users                    -- managed by Supabase
public.profiles               -- one-to-one with auth.users
public.workspaces             -- multi-user prep; for Phase 1 each user has one
public.workspace_members      -- role: owner, editor, viewer
public.provider_keys          -- encrypted BYOK credentials, RLS-gated to owner
public.canvases               -- canvas metadata, owner_user_id, workspace_id
public.canvas_state           -- jsonb snapshot or Yjs binary blob (Phase 2)
public.runs                   -- run lifecycle records
public.artifacts              -- generated images/videos metadata
public.cost_ledger            -- view aggregating runs by canvas, provider, month
```

Rules:

- Every table has `owner_user_id` and `workspace_id`.
- Every table has RLS enabled.
- RLS policies restrict reads/writes to rows where the requesting user is in the workspace.
- `provider_keys` rows are read only via server-side service-role client. Browser cannot SELECT raw rows.
- All inserts/updates use atomic SQL with conflict handling.
- JSONB is preferred over deeply nested tables for canvas state in Phase 1.

## 8. Security Requirements

### Key Vault

Every provider key:

- Is generated and pasted by the user, not by the app.
- Is encrypted with AES-256-GCM under a per-key data encryption key (DEK).
- The DEK is wrapped by a master key envelope. Master key lives only in Vercel + worker env.
- Stored fields: ciphertext, iv (nonce), tag, wrapped DEK, key fingerprint (sha256 prefix), provider id, owner user id, last-used and last-validated timestamps.
- Decrypted only inside the API route or worker that calls the provider.
- Decrypted key is never logged. Errors must be redacted.
- Decrypted key is never returned to the browser.

### Risk Classes

```text
key-read           -- reading and decrypting a stored API key (server-only)
provider-call      -- making a billable provider call on behalf of a user
artifact-upload    -- uploading generated content to Supabase Storage
artifact-download  -- generating a signed URL for artifact download
canvas-mutate      -- modifying canvas state
key-write          -- saving or replacing a user's key
key-delete         -- deleting a user's key
admin-config       -- changing global app settings (env-driven only in Phase 1)
```

### Approval-Like Requirements

- Key replace must require the user to type the provider name as confirmation in the UI.
- Run dispatch verifies the run owner equals the requesting user before decrypting the key.
- Cost ceiling (Phase 1: warning only) shows a modal if the next run will push the canvas over a configurable threshold.

## 9. Performance Requirements

| Area | Requirement |
| --- | --- |
| Auth round-trip | p95 under 500 ms |
| Settings render | p95 under 700 ms (includes key fingerprint fetch) |
| Run dispatch (Vercel API route) | p95 under 1.5 s (network-bound; provider acknowledgement) |
| Run status poll | every 2.5 s while in `queued` or `running`; cancelled when terminal |
| Realtime push to canvas | p95 under 500 ms after server-side run record update |
| Canvas debounce-save | 500 ms |
| Stale-marker propagation | under 100 ms |
| Cost estimate render | under 100 ms |

## 10. Provider Adapter Requirements

The `ProviderAdapter` contract must support:

- `validateKey(key: string): Promise<{ ok: boolean; reason?: string }>`
- `estimateCost(modelId, params): Promise<{ usd: number; pricingVersion: string }>`
- `dispatch(modelId, params, key): Promise<{ providerTaskId: string }>`
- `pollStatus(providerTaskId, key): Promise<{ status: 'queued' | 'running' | 'completed' | 'failed'; progress?: number; outputs?: unknown; error?: string }>`
- `cancel(providerTaskId, key): Promise<void>`
- `capabilities: { models: string[]; supportsCancel: boolean; supportsRefImage: boolean; ... }`

Contract rules:

- Adapter receives the decrypted key as a function parameter only. No global key store.
- Adapter must redact the key in any thrown error (log layer should also redact defensively).
- Adapter must map provider HTTP errors to a normalized shape: `{ providerId, code, message, retryable }`.
- Adapter must use a versioned pricing table reference; the version travels with each run record.
- Adapter must be testable with a mock provider server.

Capability vocabulary:

```text
text_input
ref_image_input
image_output
video_output
audio_output
async_polling
sync_response
supports_cancel
supports_progress
supports_seed
max_resolution
max_duration_seconds
```

## 11. Run Engine Requirements

The run engine is split between Vercel API routes and (eventually) a worker:

Phase 1 (no worker):

- Run dispatch is a Vercel API route. Returns the run record id immediately.
- Run polling is another API route. Called by the client every 2.5 s while the run is non-terminal.
- The poll route updates the run record and emits Supabase Realtime updates.

Phase 3 (worker added):

- For audio + compositing only. Image and video runs continue to use the Vercel-only path.
- Worker pulls jobs from BullMQ on Redis.
- Worker runs ffmpeg compositing.
- Worker uploads to Supabase Storage / R2.

Run engine rules:

- Concurrent runs on a canvas are allowed.
- A run is owned by one user; only the owner can cancel it.
- A failed run records the normalized provider error. No retry by default.
- Idempotency: a Run click while a run is already in flight on the same node is a no-op.

## 12. Coding Work Isolation

Not applicable in the same way as the cadis project (ESFlows AI users are not autonomous coding agents). Equivalent boundaries here:

- Per-user keys: a user's run never touches another user's keys.
- Per-canvas runs: a canvas's runs never read another canvas's stale state.
- Per-workspace RLS: cross-workspace reads/writes are blocked at the database layer.

## 13. UI Technical Requirements

- Tailwind CSS for styling.
- shadcn/ui as the component library baseline. Customize via Tailwind tokens.
- React Flow v12 default theme overridden with brand tokens (colors TBD).
- Spotlight implemented as a custom React component using `cmdk` or equivalent.
- All UI strings centralised in a single i18n file. Indonesian and English are first-class.
- All forms validated with `zod` on both client and server.
- Optimistic UI for canvas mutations; reconcile via tRPC response.
- Settings UI must explicitly call out that keys are stored encrypted and never returned to the browser.

## 14. Testing Requirements

### Unit Tests

- Provider adapter contract tests (mock provider).
- Pricing table lookups.
- Crypto envelope encrypt/decrypt round-trip.
- Stale propagation graph algorithm.
- Connection type compatibility check.

### Integration Tests

- Auth signup → settings → key save → key fingerprint visible.
- Canvas create → add nodes → connect → save → reload restores state.
- Run dispatch → status poll → completed → artifact uploaded.
- RLS prevents cross-user read of `provider_keys`.

### Conformance Tests

- Each provider adapter passes the same conformance suite (validate, dispatch, poll, cancel, error mapping, redaction).

### End-to-End Tests

- Phase 1 critical path: signup → save Google AI Studio key → create canvas → text + imagen-4 + export → download artifact.
- Phase 2 critical path adds: two-user co-edit on one canvas without state corruption.

## 15. Release Engineering Requirements

- GitHub repo at `github.com/<org>/esflows` (private through Phase 3).
- CI on every push: lint, typecheck, unit + integration tests, e2e on main.
- Deploy preview per PR via Vercel.
- Production deploy from `main` branch only.
- Database migrations applied via Supabase CLI in CI.
- Changelog maintained from v0.1.

## 16. Documentation Requirements

- All planning docs in `docs/` follow the cadis-style numbering and structure.
- Architecture decisions tracked in `docs/11_DECISIONS.md`.
- Security-sensitive behavior documented before implementation in `docs/14_SECURITY_THREAT_MODEL.md`.
- Code comments are minimal; non-obvious WHY only.
- Provider adapter docs live next to each adapter (`src/providers/google.md`, etc.) and cover: model list, pricing, error semantics, key format, ToS link.
