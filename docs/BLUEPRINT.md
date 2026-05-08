# ESFlows AI Blueprint

## Purpose

This blueprint normalizes the ESFlows AI product idea into a working baseline. It bridges the original brief deck (`esflowsai.vercel.app`) with the implementation plan in `esflows-idea.md`.

The key strategic shift from the original brief is the move to **Pure BYOK from Phase 1**. The brief assumed app-owner-paid AI cost during the internal phase, with BYOK only appearing as a Phase 4 monetization model. The implementation plan elevates BYOK to the core architectural decision: every AI call is billed to the user who owns the key, and the app owner pays only for hosting infrastructure.

## Name

- Product display name: ESFlows AI
- App name: `esflows`
- Domain: `esflows.ai` (premium .ai TLD; alternative `.com` / `.io` if cost-sensitive)
- Internal codename: ESFlows

## Positioning

ESFlows AI is a self-hosted, model-agnostic, node-based AI creative canvas. It coordinates image, video, and audio generation across multiple AI providers behind a single visual workflow surface. Users bring their own API keys.

The product is internal-team-first (one creative agency operator) and productizable later if internal validation succeeds.

## System Shape

```text
One web app: esflows (Next.js 15 on Vercel)
One canvas surface: React Flow v12 with typed-port nodes
Many node types: text, ref-image, image-gen, video-gen, audio-gen, upscale, compose, export
Many model providers: Google AI Studio, Alibaba Model Studio, BytePlus ModelArk, Replicate
Many user keys: each user pastes their own provider keys; encrypted at rest
One run engine: enqueue → poll provider → emit run events → render output to node
One policy surface: workspace ownership, key ownership, run cost transparency
```

## Product Principles

1. **BYOK from day one.** App owner does not pay for AI generation, ever.
2. **Model-agnostic.** Provider adapters are uniform; new providers slot in without core changes.
3. **Type-safe ports.** An image-output port can connect only to an image-input port. No silent coercion.
4. **Non-destructive iteration.** Editing a node marks downstream nodes stale, not auto-rerun. "Run from here" is explicit.
5. **Cost transparency per deliverable.** Every run records its cost (provider × model × params) so the owner can attribute spend to client retainers later.
6. **Self-host the things that matter.** Vercel for UI, Supabase managed for data, VPS only for things serverless cannot do (multiplayer, ffmpeg).
7. **Internal first, productize later.** Phase 1 validates UX with one operator. Phase 4 opens to external agencies if the data says so.
8. **Keys never leave the daemon path.** Encrypted at rest, decrypted only in the server that calls the provider. Never logged, never sent to the browser.

## Initial Architecture

```text
Browser (Next.js client)
React Flow canvas
  |
  v
Vercel API Routes + tRPC
  |
  +-- Auth (Supabase Auth)
  +-- Run scheduling
  +-- Key fetch + decrypt (server-only)
  +-- Provider adapter call
  +-- Run event emit (Supabase Realtime)
  |
  v
Supabase (managed)
  +-- Postgres + RLS (users, projects, canvases, nodes, runs, keys-encrypted)
  +-- Auth
  +-- Storage (generated images/videos)
  +-- Realtime (run status push)
  |
  v
External AI Providers (called from server, async)
  +-- Google AI Studio (Imagen 4, Veo 3)
  +-- Alibaba Model Studio (Wan 2.7)
  +-- BytePlus ModelArk (Seedance 2.0)
  +-- Replicate (Flux 1.1 Pro + scout/fallback)
```

VPS is not required in Phase 1. It is added in Phase 2 (Hocuspocus multiplayer) and expanded in Phase 3 (Redis, BullMQ worker, ffmpeg).

## First Build Target

The first target is **Phase 1: single-player canvas with one operator (Vira), one provider adapter (Google AI Studio: Imagen 4), end-to-end BYOK flow**. Multiplayer, audio, server-side ffmpeg, queues, and external user onboarding follow only after Phase 1 validates the BYOK + canvas UX thesis.

## Core Implementation Order

```text
repository baseline
docs and decisions
auth and BYOK key vault
provider adapter contract
one provider (Google AI Studio)
canvas baseline (React Flow v12)
node types: text, ref-image, image-gen, export
run scheduling and polling
run events and stale propagation
spotlight (slash) node picker
"run from here" partial execution
branching outputs and multi-format export
multiplayer (Hocuspocus)
additional providers (Alibaba, BytePlus, Replicate)
audio and server compositing
queue and worker
external onboarding and billing
```

## Technical Defaults

| Area | Default |
| --- | --- |
| Frontend framework | Next.js 15 + TypeScript |
| Canvas engine | React Flow v12 |
| State (Phase 1) | Zustand + Postgres |
| State (Phase 2) | Hocuspocus self-hosted (Yjs) |
| API layer | tRPC |
| Auth | Supabase Auth |
| Database | Supabase managed Postgres + RLS |
| Storage | Supabase Storage → Cloudflare R2 at scale |
| Realtime | Supabase Realtime |
| Queue (Phase 3+) | BullMQ + Redis |
| Worker host (Phase 2+) | VPS (Contabo or Tencent) |
| Key encryption | AES-256-GCM with envelope encryption; key in env |
| Observability | PostHog + Sentry (free tier) |
| Hosting | Vercel (Hobby → Pro), Supabase (Free → Pro) |
| License | Source-available; license decision deferred to Phase 4 |

## Guardrails

- Do not pay for AI generation on behalf of any user. BYOK only.
- Do not store API keys unencrypted. Never log keys. Never expose keys to the browser.
- Do not couple core run logic to a specific provider SDK; always go through the adapter contract.
- Do not auto-rerun downstream nodes when an upstream node changes. Mark stale and let the user trigger.
- Do not introduce a VPS in Phase 1. Vercel + Supabase free tier must be enough.
- Do not introduce Kubernetes, Liveblocks, or AWS unless an ADR explicitly accepts it.
- Do not put multiplayer logic on Vercel serverless. Hocuspocus requires a long-lived process.
- Do not let Phase 1 features assume Phase 2 multiplayer exists. Single-player must work standalone.
- Do not productize external until internal team has used the tool on real client work for at least 4 weeks.

## v0.1 Definition

ESFlows AI v0.1 is successful when:

- A user can sign up via Supabase Auth.
- A user can paste a Google AI Studio API key into a settings page; the key is stored encrypted.
- A user can create a canvas, add a `text` node, add an `image-gen` node (Imagen 4), connect them, and trigger a run.
- The run dispatches to Google AI Studio using the user's own key.
- The run streams status events back to the canvas; the output image renders inside the node when complete.
- Run cost (estimated from pricing table) is displayed on the node.
- Editing the prompt marks downstream nodes stale (orange) but does not auto-rerun.
- The user can export the final image.
- No app-owner credit is consumed for any generation.
