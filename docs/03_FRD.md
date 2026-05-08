# Functional Requirements Document

## 1. Scope

This document defines functional requirements for ESFlows AI from planning baseline through the first internal-complete milestone (v0.2). Requirements are grouped by subsystem and use stable IDs for backlog tracking.

Priorities:

- P0 = required for v0.1 (week 4 internal demo)
- P1 = required for v0.2 (week 12 internal complete)
- P2 = required for v0.3 (Phase 2 multiplayer, month 5)
- P3 = required for v1.0 (Phase 4 external alpha, month 6+)

## 2. Auth and Account

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-AUTH-001 | Provide email + password sign-up via Supabase Auth. | P0 |
| FRD-AUTH-002 | Provide email + password sign-in via Supabase Auth. | P0 |
| FRD-AUTH-003 | Provide password reset via Supabase Auth. | P0 |
| FRD-AUTH-004 | Provide OAuth sign-in (Google) via Supabase Auth. | P1 |
| FRD-AUTH-005 | Sign out clears session client- and server-side. | P0 |
| FRD-AUTH-006 | Authenticated routes are protected by middleware. | P0 |
| FRD-AUTH-007 | Workspace-scoped RLS isolates one user's canvases from another. | P0 |
| FRD-AUTH-008 | Workspace ownership and member roles support multi-user workspaces. | P3 |

## 3. BYOK Key Vault

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-KEY-001 | Settings page lists supported providers and the user's current key status (set/unset, last-used timestamp). | P0 |
| FRD-KEY-002 | User can paste a new key for any provider; existing key is replaced. | P0 |
| FRD-KEY-003 | User can delete a stored key. | P0 |
| FRD-KEY-004 | Keys are encrypted at rest using AES-256-GCM with envelope encryption. | P0 |
| FRD-KEY-005 | Keys are decrypted only inside the API route that calls the provider. Decrypted key is never returned to the browser. | P0 |
| FRD-KEY-006 | Key submission must validate the key by making a low-cost provider check (e.g., list-models call) before saving. | P0 |
| FRD-KEY-007 | Failed key validation returns a structured error referencing only the provider and the failure reason; never echoes the key. | P0 |
| FRD-KEY-008 | Key records carry no data beyond ciphertext, nonce, provider id, owner user id, last-used timestamp, last-validated timestamp, and key fingerprint. | P0 |
| FRD-KEY-009 | Key fingerprint is a hash prefix used only to confirm the user is replacing the right key. Never sent in clear. | P0 |
| FRD-KEY-010 | Workspace-shared keys (one team key) are explicitly out of scope for v0.x; per-user keys only. | P0 |

## 4. Provider Adapters

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-PROV-001 | Define a uniform `ProviderAdapter` contract with `dispatch`, `pollStatus`, `cancel`, `estimateCost`, and `validateKey`. | P0 |
| FRD-PROV-002 | Implement Google AI Studio adapter for Imagen 4 (image-gen). | P0 |
| FRD-PROV-003 | Implement Google AI Studio adapter for Veo 3 (video-gen). | P1 |
| FRD-PROV-004 | Implement Alibaba Model Studio adapter for Wan 2.7 (video-gen, Singapore region). | P1 |
| FRD-PROV-005 | Implement BytePlus ModelArk adapter for Seedance 2.0 (video-gen, Singapore region). | P1 |
| FRD-PROV-006 | Implement Replicate adapter for Flux 1.1 Pro and as scout/fallback. | P1 |
| FRD-PROV-007 | Adapter must accept the user's decrypted key as a parameter; must never read keys from a global store. | P0 |
| FRD-PROV-008 | Adapter must surface provider errors using a normalized error shape: `{ providerId, code, message, retryable }`. | P0 |
| FRD-PROV-009 | Adapter must redact the key before any error is logged. | P0 |
| FRD-PROV-010 | Adapter cost-estimate must use a versioned local pricing table; pricing version stored on the run record. | P0 |
| FRD-PROV-011 | Adapter conformance tests must cover dispatch, poll, cancel, error mapping, and key redaction. | P1 |

## 5. Canvas Engine

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-CANVAS-001 | Canvas surface uses React Flow v12. | P0 |
| FRD-CANVAS-002 | Canvas supports pan, zoom, and node selection. | P0 |
| FRD-CANVAS-003 | Canvas supports node creation via drag from sidebar and via spotlight. | P0 |
| FRD-CANVAS-004 | Canvas state is persisted to Postgres on debounce (500 ms). | P0 |
| FRD-CANVAS-005 | Canvas state is loaded from Postgres on mount. | P0 |
| FRD-CANVAS-006 | Canvas supports undo/redo for node create, delete, move, and connect. | P1 |
| FRD-CANVAS-007 | Canvas supports multi-select and group move. | P1 |
| FRD-CANVAS-008 | Canvas supports copy/paste of node subgraphs. | P1 |
| FRD-CANVAS-009 | Canvas surface integrates Hocuspocus + Yjs for live multi-user editing. | P2 |
| FRD-CANVAS-010 | Canvas supports presence cursors for other connected users. | P2 |

## 6. Node Types

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-NODE-001 | `text` node: holds a string prompt; emits a text output port. | P0 |
| FRD-NODE-002 | `ref-image-upload` node: accepts an image upload; emits an image output port. | P0 |
| FRD-NODE-003 | `imagen-4` node: accepts text input, optional ref-image input; emits image output. | P0 |
| FRD-NODE-004 | `export` node: accepts image or video input; produces a downloadable file. | P0 |
| FRD-NODE-005 | `veo-3` node: accepts text input; emits video output. | P1 |
| FRD-NODE-006 | `wan-27` node: accepts text and optional image input; emits video output. | P1 |
| FRD-NODE-007 | `seedance-20` node: accepts text input; emits video output. | P1 |
| FRD-NODE-008 | `flux-11-pro` node: accepts text input; emits image output. | P1 |
| FRD-NODE-009 | `upscale` node: accepts image input; emits upscaled image output. | P1 |
| FRD-NODE-010 | `audio-gen` node (TTS): accepts text input; emits audio output. | P3 |
| FRD-NODE-011 | `compose` node (server-side ffmpeg): accepts image+audio inputs; emits video output. | P3 |

## 7. Ports and Connections

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-PORT-001 | Each port declares a type: `text`, `image`, `video`, `audio`. | P0 |
| FRD-PORT-002 | A connection is rejected at drag time if source and target port types differ. | P0 |
| FRD-PORT-003 | A node may have multiple input ports (e.g., text + ref-image). | P0 |
| FRD-PORT-004 | A node may have one or more output ports of the same type for branching. | P1 |
| FRD-PORT-005 | A connection is visually highlighted on hover and shows the source port type. | P0 |
| FRD-PORT-006 | A connection in stale state is rendered with a stale color (orange). | P0 |

## 8. Spotlight (Slash) Picker

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-SPOT-001 | Pressing `/` opens the spotlight picker at the cursor position. | P0 |
| FRD-SPOT-002 | Spotlight lists all available node types with name and icon. | P0 |
| FRD-SPOT-003 | Spotlight supports text filter; matches on node name and tags. | P0 |
| FRD-SPOT-004 | Selecting a node creates it at the cursor position and connects to the previously selected port if compatible. | P1 |
| FRD-SPOT-005 | Spotlight closes on Escape, Enter (select), or click outside. | P0 |

## 9. Run Engine

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-RUN-001 | A user-initiated Run on a node creates a `run` record in Postgres. | P0 |
| FRD-RUN-002 | Run records carry: id, owner user id, canvas id, node id, provider id, model id, params, pricing version, estimated cost, actual cost (post-run), status, created/updated timestamps, output artifact ids, error. | P0 |
| FRD-RUN-003 | Run dispatch happens in a Vercel API route which decrypts the user's key, calls the provider, and stores the provider's task id. | P0 |
| FRD-RUN-004 | Run status is polled by a separate API route every 2–3 seconds while the run is in `queued` or `running`. | P0 |
| FRD-RUN-005 | Run status changes are emitted via Supabase Realtime to the canvas. | P0 |
| FRD-RUN-006 | Completed runs upload artifact(s) to Supabase Storage and update the run record with artifact id. | P0 |
| FRD-RUN-007 | "Run from here" allows the user to start a run at a given node and propagate forward through unblocked downstream nodes. | P1 |
| FRD-RUN-008 | A run can be cancelled by the owner; the adapter must call provider cancel if available. | P0 |
| FRD-RUN-009 | Concurrent runs on the same canvas are allowed; the canvas tracks per-node run state. | P0 |
| FRD-RUN-010 | Run failure surfaces a normalized error on the originating node. | P0 |

## 10. Stale Propagation

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-STALE-001 | Editing a node's params marks the node and all transitively downstream nodes as stale. | P0 |
| FRD-STALE-002 | Stale state is persisted in Postgres. | P0 |
| FRD-STALE-003 | Stale state is rendered visually (orange tint, stale badge). | P0 |
| FRD-STALE-004 | A node leaves stale state only when its own run completes successfully. | P0 |
| FRD-STALE-005 | Auto-rerun on stale is forbidden. The user must click Run explicitly. | P0 |

## 11. Cost Display

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-COST-001 | Each node displays an estimated cost as soon as its inputs are connected. | P0 |
| FRD-COST-002 | Each completed run displays its actual cost on the node. | P0 |
| FRD-COST-003 | Estimated cost is computed from the local versioned pricing table and the configured params. | P0 |
| FRD-COST-004 | Actual cost is computed from the same pricing table snapshot recorded on the run. | P0 |
| FRD-COST-005 | A canvas-level cost ledger view aggregates run costs, grouped by provider and model. | P1 |
| FRD-COST-006 | A monthly cost report can be exported as CSV. | P3 |

## 12. Storage and Artifacts

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-STORE-001 | Generated images and videos are uploaded to Supabase Storage under `artifacts/{user_id}/{run_id}/`. | P0 |
| FRD-STORE-002 | Artifact records carry: id, owner user id, run id, mime type, size, storage path, created timestamp. | P0 |
| FRD-STORE-003 | Artifact access is RLS-gated to the owner. | P0 |
| FRD-STORE-004 | Export node generates a signed download URL valid for 24 hours. | P0 |
| FRD-STORE-005 | Storage migration to Cloudflare R2 is supported behind a config flag. | P3 |

## 13. Realtime and Status Push

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-RT-001 | The canvas subscribes to Supabase Realtime for the runs of canvases it has open. | P0 |
| FRD-RT-002 | Run status updates appear on the canvas within 500 ms of provider acknowledgment. | P0 |
| FRD-RT-003 | The canvas reconciles realtime updates with optimistic local state. | P0 |
| FRD-RT-004 | Hocuspocus delivers presence and CRDT updates for live multi-user editing. | P2 |

## 14. Multiplayer (Phase 2)

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-MULTI-001 | Hocuspocus runs on a VPS, exposed over WebSocket. | P2 |
| FRD-MULTI-002 | Each canvas is a Yjs document; all node and connection state lives in the doc. | P2 |
| FRD-MULTI-003 | Concurrent edits to the same node are merged via CRDT. | P2 |
| FRD-MULTI-004 | Run state is not in the Yjs doc; it stays in Postgres and arrives via Supabase Realtime. | P2 |
| FRD-MULTI-005 | Workspace-level membership controls who can connect to a Yjs doc. | P2 |

## 15. Audio and Compositing (Phase 3)

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-AUDIO-001 | Audio-gen node calls a TTS provider via the same `ProviderAdapter` contract. | P3 |
| FRD-AUDIO-002 | Compose node enqueues a BullMQ job; the worker runs ffmpeg on the VPS. | P3 |
| FRD-AUDIO-003 | Worker streams progress events back to the canvas via Supabase Realtime. | P3 |
| FRD-AUDIO-004 | Worker uploads composed video to Supabase Storage (or R2 if enabled). | P3 |

## 16. Settings and Configuration

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-CONFIG-001 | Settings page exposes: provider keys, default canvas size, theme, and account email. | P0 |
| FRD-CONFIG-002 | Settings page exposes a hard cap on monthly run cost per user (informational warning, not enforced in Phase 1). | P1 |
| FRD-CONFIG-003 | Server-side environment exposes: Supabase URL/keys, master encryption key, sentry DSN, posthog key, allowed origins. | P0 |
| FRD-CONFIG-004 | Pricing table is versioned and stored as a typed module checked into the repo. | P0 |

## 17. Observability

| ID | Requirement | Priority |
| --- | --- | --- |
| FRD-OBS-001 | All API routes emit structured logs (route, user id, run id when applicable, duration, status). | P0 |
| FRD-OBS-002 | Sentry captures all unhandled errors. Provider errors must be redacted before send. | P0 |
| FRD-OBS-003 | PostHog tracks: signup, key save (no key payload), canvas create, run start, run complete, run fail, export. | P0 |
| FRD-OBS-004 | Run records carry trace ids correlating client → API route → provider call. | P1 |
| FRD-OBS-005 | A debug mode dumps run lifecycle events to the local dev console. | P0 |
