# ESFlows AI Architecture

## 1. Core Design Philosophy

ESFlows AI uses a **three-tier serverless-plus-managed architecture** in Phase 1 and grows toward a **hybrid serverless + small-VPS architecture** in Phase 2 and 3. The boundary between layers is intentional: Vercel handles bursty user-facing traffic, Supabase owns persistence and auth, and a single small VPS picks up only what serverless cannot do (long-lived WebSocket for multiplayer, ffmpeg compositing for audio/video work).

The design avoids three traps:

- **Over-engineering with Kubernetes or a full microservice mesh.** Not warranted by the workload.
- **Coupling generation logic to one provider's SDK.** All providers go through one adapter contract.
- **Putting AI cost on the app owner.** All generation calls are billed to the user's own provider key.

## 2. System Layers

```text
+--------------------------------------------------------------------+
| LAYER 1 - BROWSER                                                  |
|   Next.js 15 React app                                             |
|   React Flow v12 canvas                                            |
|   Zustand ephemeral client state                                   |
|   tRPC client                                                      |
|   Supabase client (browser, anon)                                  |
+--------------------------------------------------------------------+
                           |
                           v
+--------------------------------------------------------------------+
| LAYER 2 - EDGE / API (VERCEL)                                      |
|   Next.js App Router                                               |
|   tRPC server (typed API)                                          |
|   Auth helpers (Supabase server client)                            |
|   Run dispatch + run poll routes                                   |
|   Server-only key decrypt + provider adapter call                  |
|   Pricing table lookup                                             |
+--------------------------------------------------------------------+
                           |
                           v
+--------------------------------------------------------------------+
| LAYER 3 - DATA AND AUTH (SUPABASE MANAGED)                         |
|   Postgres + RLS                                                   |
|   Supabase Auth                                                    |
|   Supabase Realtime                                                |
|   Supabase Storage (artifacts)                                     |
+--------------------------------------------------------------------+
                           |
                           v
+--------------------------------------------------------------------+
| LAYER 4 - VPS (PHASE 2+ ONLY)                                      |
|   Hocuspocus (Phase 2) - Yjs CRDT WebSocket server                 |
|   Redis + BullMQ (Phase 3)                                         |
|   Worker (Phase 3) - ffmpeg, audio, compositing                    |
+--------------------------------------------------------------------+
                           |
                           v
+--------------------------------------------------------------------+
| EXTERNAL - AI PROVIDERS (BYOK)                                     |
|   Google AI Studio (Imagen 4, Veo 3)                               |
|   Alibaba Model Studio (Wan 2.7)                                   |
|   BytePlus ModelArk (Seedance 2.0)                                 |
|   Replicate (Flux 1.1 Pro + scout/fallback)                        |
+--------------------------------------------------------------------+
```

## 3. Component Responsibilities

### Browser

- Renders the canvas and node UI.
- Maintains ephemeral state (selection, drag, hover, spotlight) in Zustand.
- Calls tRPC for all server interactions (auth-checked).
- Subscribes to Supabase Realtime channels for run status.
- Never holds a decrypted provider key. Settings page submits the cleartext key once and never sees it again.

### Vercel (Edge / API)

- Hosts the Next.js app routes and the tRPC handler.
- Runs all run-dispatch and run-poll endpoints. These are short-lived (1–3 seconds each).
- Decrypts user keys server-side using the master key from env. Decrypted key lives only in the request scope.
- Calls the AI provider via the appropriate `ProviderAdapter`.
- Writes run lifecycle records to Postgres. Postgres triggers / Realtime broadcast updates to subscribed clients.

### Supabase (Data / Auth / Realtime / Storage)

- Owns the Postgres source of truth.
- Manages auth (email/password, Google OAuth in Phase 1.5).
- Provides Realtime over WebSocket for run lifecycle events and (later) presence.
- Stores generated artifacts in Supabase Storage.
- RLS policies enforce per-workspace and per-user isolation.

### VPS (Phase 2+)

- Phase 2: runs Hocuspocus for live multi-user canvas editing.
- Phase 3: runs Redis (loopback only), BullMQ worker, and ffmpeg.
- Single Linux box (Contabo or Tencent), 4GB RAM Phase 2, 8GB RAM Phase 3.
- TLS terminated at the box; subdomain `multiplayer.esflows.ai` (Phase 2) and `worker.esflows.ai` (Phase 3, internal only).

### AI Providers (External, BYOK)

- Receive requests using the user's own API key.
- Return task ids and stream or poll status until completion.
- Bill the user's own account directly. ESFlows AI does not pass through any payment.

## 4. Data Model (Phase 1)

```sql
-- Profiles, one-to-one with auth.users
create table public.profiles (
  user_id uuid primary key references auth.users(id) on delete cascade,
  display_name text,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- Workspaces. Phase 1: one per user. Phase 4: multi-member.
create table public.workspaces (
  id uuid primary key default gen_random_uuid(),
  owner_user_id uuid not null references auth.users(id) on delete cascade,
  name text not null,
  created_at timestamptz default now()
);

create table public.workspace_members (
  workspace_id uuid not null references public.workspaces(id) on delete cascade,
  user_id uuid not null references auth.users(id) on delete cascade,
  role text not null check (role in ('owner','editor','viewer')),
  primary key (workspace_id, user_id)
);

-- BYOK keys. Encrypted at rest. RLS-gated.
create table public.provider_keys (
  id uuid primary key default gen_random_uuid(),
  owner_user_id uuid not null references auth.users(id) on delete cascade,
  provider_id text not null,                      -- 'google', 'alibaba', 'byteplus', 'replicate'
  ciphertext bytea not null,                      -- AES-256-GCM ciphertext of the API key
  iv bytea not null,                              -- nonce
  tag bytea not null,                             -- auth tag
  wrapped_dek bytea not null,                     -- DEK wrapped by master key
  fingerprint text not null,                      -- sha256 prefix, displayed in UI
  last_used_at timestamptz,
  last_validated_at timestamptz,
  created_at timestamptz default now(),
  updated_at timestamptz default now(),
  unique (owner_user_id, provider_id)
);

-- Canvas metadata
create table public.canvases (
  id uuid primary key default gen_random_uuid(),
  workspace_id uuid not null references public.workspaces(id) on delete cascade,
  owner_user_id uuid not null references auth.users(id) on delete cascade,
  title text not null,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- Canvas state. Phase 1: jsonb snapshot. Phase 2: Yjs binary blob lives in Hocuspocus + periodic snapshot here.
create table public.canvas_state (
  canvas_id uuid primary key references public.canvases(id) on delete cascade,
  state jsonb not null default '{}'::jsonb,
  yjs_snapshot bytea,                             -- Phase 2
  updated_at timestamptz default now()
);

-- Runs
create table public.runs (
  id uuid primary key default gen_random_uuid(),
  canvas_id uuid not null references public.canvases(id) on delete cascade,
  node_id text not null,                          -- node id within canvas
  owner_user_id uuid not null references auth.users(id) on delete cascade,
  provider_id text not null,
  model_id text not null,
  params jsonb not null,
  pricing_version text not null,
  estimated_cost_usd numeric(10,4) not null,
  actual_cost_usd numeric(10,4),
  status text not null check (status in ('queued','running','completed','failed','cancelled')),
  provider_task_id text,
  error jsonb,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- Artifacts
create table public.artifacts (
  id uuid primary key default gen_random_uuid(),
  run_id uuid not null references public.runs(id) on delete cascade,
  owner_user_id uuid not null references auth.users(id) on delete cascade,
  mime_type text not null,
  size_bytes bigint,
  storage_path text not null,                     -- supabase://bucket/key or r2://...
  created_at timestamptz default now()
);
```

## 5. RLS Policy Examples

```sql
-- provider_keys: only the owner can read or write. Service role (server-only) bypasses.
alter table public.provider_keys enable row level security;
create policy "owner_read_keys" on public.provider_keys
  for select using (owner_user_id = auth.uid());
create policy "owner_write_keys" on public.provider_keys
  for all using (owner_user_id = auth.uid()) with check (owner_user_id = auth.uid());

-- canvases: owner or workspace member.
alter table public.canvases enable row level security;
create policy "workspace_member_canvas" on public.canvases
  for select using (
    workspace_id in (select workspace_id from public.workspace_members where user_id = auth.uid())
  );
```

The browser client uses the `anon` key with the user JWT. The server (Vercel API routes) uses the `service_role` key for operations that need to bypass RLS — specifically the key-decrypt path and run dispatch.

## 6. Run Lifecycle

```text
1. User clicks Run on node.
   client -> tRPC mutation `runs.dispatch({ canvasId, nodeId, modelId, params })`
2. Server validates ownership, fetches encrypted key for provider, decrypts in-memory.
3. Server inserts `runs` row with status='queued', estimated_cost computed.
4. Server calls ProviderAdapter.dispatch(modelId, params, decryptedKey).
5. Adapter returns providerTaskId.
6. Server updates `runs` row with provider_task_id and status='running'.
   Realtime: emits run.running event.
7. Client polls tRPC `runs.poll({ runId })` every 2.5 s.
8. Server's poll route calls ProviderAdapter.pollStatus(providerTaskId, decryptedKey).
9. On completed:
   - Server downloads outputs from provider.
   - Server uploads to Supabase Storage under artifacts/{owner}/{runId}/.
   - Server inserts artifacts rows.
   - Server updates `runs` row with actual_cost_usd, status='completed'.
   - Realtime: emits run.completed event.
10. Client receives realtime event, fetches signed URL, renders artifact in node.
```

Cancellation: client calls `runs.cancel({ runId })`. Server calls `ProviderAdapter.cancel(providerTaskId, key)` and updates the run record to `cancelled`.

Failure: server records normalized error JSON (no key material) on the run record and broadcasts `run.failed`.

## 7. BYOK Encryption Flow

```text
+------------------+        +------------------------+        +-------------------+
| User pastes key  |  --->  | tRPC `keys.upsert`     |  --->  | Server-side only: |
| in Settings UI   |        | (TLS, with auth JWT)   |        | 1. validateKey()  |
+------------------+        +------------------------+        | 2. generate DEK   |
                                                              | 3. encrypt key    |
                                                              |    AES-256-GCM    |
                                                              |    using DEK      |
                                                              | 4. wrap DEK with  |
                                                              |    master key     |
                                                              | 5. compute        |
                                                              |    fingerprint    |
                                                              | 6. upsert row     |
                                                              +-------------------+
                                                                       |
                                                                       v
                                                              +-------------------+
                                                              | provider_keys row |
                                                              | (no plaintext)    |
                                                              +-------------------+
```

Master key:
- Stored in `MASTER_ENCRYPTION_KEY` env on Vercel and on the worker VPS (Phase 3).
- 32 random bytes, base64-encoded.
- Rotated by re-wrapping all DEKs in a maintenance script. Rotation procedure documented in `docs/14_SECURITY_THREAT_MODEL.md`.

Decrypt path:
- Only `runs.dispatch` and `runs.poll` API routes hold a decrypted key.
- The key string is never logged, never serialized to telemetry, never returned to the browser.
- After the provider call returns, the key is removed from request scope. (No persistent in-memory cache.)

## 8. Provider Adapter Contract

```ts
type ProviderId = 'google' | 'alibaba' | 'byteplus' | 'replicate';

type ProviderAdapter = {
  id: ProviderId;
  capabilities: {
    models: ModelDescriptor[];
    supportsCancel: boolean;
    supportsRefImage: boolean;
    supportsProgress: boolean;
  };
  validateKey(key: string): Promise<{ ok: boolean; reason?: string }>;
  estimateCost(modelId: string, params: Record<string, unknown>):
    Promise<{ usd: number; pricingVersion: string }>;
  dispatch(modelId: string, params: Record<string, unknown>, key: string):
    Promise<{ providerTaskId: string }>;
  pollStatus(providerTaskId: string, key: string):
    Promise<{
      status: 'queued' | 'running' | 'completed' | 'failed';
      progress?: number;
      outputs?: Output[];
      error?: NormalizedError;
    }>;
  cancel(providerTaskId: string, key: string): Promise<void>;
};

type NormalizedError = {
  providerId: ProviderId;
  code: string;       // stable snake_case error code
  message: string;    // user-safe message; no key material
  retryable: boolean;
};
```

The contract is the seam where the rest of the system stops caring about Google vs Alibaba vs Replicate. Adding a future provider means writing one `ProviderAdapter` implementation plus its tests.

## 9. Phase 2: Multiplayer with Hocuspocus

Hocuspocus runs as a long-lived Node.js process on a 4GB VPS. The client opens a WebSocket to `wss://multiplayer.esflows.ai/canvas/{canvasId}` carrying a Supabase JWT.

```text
client (browser) <--WSS--> Hocuspocus (VPS) <----> Postgres (canvas_state.yjs_snapshot)
                                |
                                +--> on disconnect / debounce, persist Yjs snapshot to Postgres
```

Hocuspocus owns:
- Yjs document state in memory per active canvas.
- Authorization: validate JWT, then verify the user is a workspace member who owns or can edit the canvas.
- Periodic snapshots back to Postgres (every 30 s of changes, or 2 minutes idle).

Run state stays in Postgres + Supabase Realtime. Hocuspocus has nothing to do with runs.

## 10. Phase 3: Worker for Audio + Compositing

Phase 3 adds:
- Redis (loopback only) on the same VPS.
- BullMQ producer in Vercel API routes for audio/compositing jobs.
- BullMQ worker process on the VPS that consumes jobs.
- ffmpeg static binary on the VPS.

Image and video provider runs continue to flow through the Vercel-only path. Worker is reserved for jobs that require local CPU work (compositing) or sustained subprocesses (TTS streaming + mux).

## 11. Phase 4: External Productization

Phase 4 introduces:
- Stripe billing webhook handler at `/api/billing/webhook`.
- Subscription state stored in `public.subscriptions` table.
- Workspace-level seat enforcement.
- Tightened RLS policies for cross-tenant isolation.
- Audit log per workspace (`public.audit_events`).
- Storage migration to Cloudflare R2 (config flag `STORAGE_BACKEND=r2`).

## 12. Cross-Cutting Concerns

### Observability

- Sentry: all Vercel API routes wrap handlers with Sentry; provider errors are redacted before send.
- PostHog: client-side event capture for product analytics.
- Run trace ids: every run carries a trace id propagated to Sentry breadcrumbs and to provider request headers when the provider supports it.

### Configuration

Single `.env` shape across environments:

```text
# Supabase
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
SUPABASE_SERVICE_ROLE_KEY=...

# Encryption
MASTER_ENCRYPTION_KEY=...        # base64 32 bytes

# Observability
NEXT_PUBLIC_POSTHOG_KEY=...
SENTRY_DSN=...

# App
NEXT_PUBLIC_APP_URL=https://esflows.ai
ALLOWED_ORIGINS=https://esflows.ai

# Phase 3+
REDIS_URL=...
HOCUSPOCUS_URL=...
STORAGE_BACKEND=supabase           # or 'r2'
R2_ACCOUNT_ID=...                  # if r2
R2_ACCESS_KEY_ID=...
R2_SECRET_ACCESS_KEY=...
```

No provider keys live in env. All provider keys are user-owned and stored encrypted in Postgres.

### Error Handling

Errors use stable snake_case codes:

- `auth_required`
- `key_not_found`
- `key_invalid`
- `provider_unauthorized`
- `provider_rate_limited`
- `provider_unavailable`
- `provider_unknown_error`
- `run_not_found`
- `run_not_owner`
- `canvas_not_found`
- `internal_error`

Client maps codes to human messages in the UI. Server logs full context (minus key material).

## 13. Deployment Topology

| Component | Host | Phase |
| --- | --- | --- |
| Web app | Vercel (Hobby → Pro) | Phase 1+ |
| Database, Auth, Realtime, Storage | Supabase managed (Free → Pro) | Phase 1+ |
| Hocuspocus | VPS (Contabo 4GB or Tencent SEA 4GB) | Phase 2+ |
| Redis + Worker + ffmpeg | Same VPS or VPS upgrade (8GB) | Phase 3+ |
| Stripe webhook handler | Vercel API route | Phase 4+ |
| Storage (artifacts, optional) | Cloudflare R2 | Phase 4+ |
