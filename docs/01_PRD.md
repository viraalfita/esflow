# Product Requirements Document

## 1. Overview

ESFlows AI is a self-hosted, node-based AI creative canvas where each user brings their own API keys (BYOK) for every supported AI provider. The product gives one creative operator a workflow surface for image, video, and audio generation that is reusable, type-safe, non-destructive, and cost-transparent.

ESFlows AI should not feel like a paid wrapper around AI providers. It should feel like a workshop the operator owns: their canvas, their workflows, their keys, their cost ledger.

## 2. Problem Statement

Existing AI creative tools fail creative agency workflows in five ways:

- **Vendor lock equals margin tax.** Magnific and ElevenLabs charge per credit on top of the underlying model cost. At agency volume, the markup is meaningful.
- **Workflow reuse is broken.** Every deliverable that shares a format is rebuilt from scratch. No template, no inheritance.
- **Cost transparency is missing.** No tool tracks per-deliverable AI cost cleanly. This breaks client billing on retainers.
- **Provider choice is forced.** Tools tie the canvas to one provider's models. Switching means leaving the canvas.
- **Iteration is destructive or auto-rerun.** Editing a prompt either wipes downstream history or silently re-bills the user for nodes they did not touch.

## 3. Product Thesis

A creative operator will trust and adopt an AI workflow tool more if the tool behaves like infrastructure they own, not like a vendor service they rent. The tool must be model-agnostic, BYOK, type-safe at the canvas layer, non-destructive in iteration, and explicit about cost.

## 4. Target Users

### Primary Persona: Internal Operator (Phase 1–3)

- One designer/content creator at the agency. In this project: Vira.
- Builds deliverables for retainer clients: hero shots, social variants, product photo, short-form video.
- Already uses Freepik Spaces or ElevenLabs Flows occasionally; finds the cost markup and rigid format painful.
- Has accounts (or can create them) at Google AI Studio, Alibaba Model Studio, BytePlus ModelArk, and Replicate.
- Comfortable pasting an API key into a settings page once.

### Secondary Persona: Agency CEO (Stakeholder)

- Arya. Wants ROI: did we actually save margin and time?
- Reads cost-per-deliverable and time-saved data from the tool to inform retainer pricing.
- Decides whether to productize externally at Phase 4.

### Future Persona: External Agency User (Phase 4)

- Independent agency or freelancer. Pays a per-seat subscription.
- Brings their own keys for every provider.
- Wants the same canvas UX as Magnific Spaces but without the per-credit markup.

## 5. Product Goals

- Give the operator a canvas where any AI generation flow can be modeled as connected nodes.
- Support multiple model providers behind one uniform adapter contract.
- Run all generation calls under the operator's own API key, never the app owner's.
- Track cost per run and surface it on the node UI before and after execution.
- Mark downstream nodes stale on upstream edit, never auto-rerun.
- Let the operator pick "Run from here" for partial execution.
- Branch outputs from one source node into multi-format exports (16:9, 9:16, square).
- Preserve open-source-style documentation and decision logs from day one.

## 6. User Experience Principles

- The first frame after a Run is triggered must show the run as queued within 200 ms.
- Cost must be displayed on the node both as estimate (before Run) and actual (after Run completes).
- Stale state must be visually distinct (orange or equivalent) and persistent until the user re-runs that node.
- Spotlight (`/` key) is the canonical way to add a new node. The picker filters by what is connectable to the currently selected port.
- Type-safe ports reject invalid connections at drag time, not at runtime.
- Key entry happens once per provider in a settings dialog. No prompt for keys mid-canvas.
- Errors from providers are surfaced on the originating node, never as a global toast.

## 7. Primary User Journeys

### Journey A: First Run (BYOK Setup + Image Generate)

1. User signs up via Supabase Auth (email/password or OAuth).
2. User opens Settings → Provider Keys.
3. User pastes a Google AI Studio API key and saves. Key is encrypted server-side.
4. User opens a new canvas.
5. User presses `/` to open the spotlight, picks `Text` node, types a prompt.
6. User presses `/` again, picks `Imagen 4` node.
7. User connects the text output port to the imagen input port.
8. User clicks Run on the imagen node.
9. UI shows queued → running → complete; cost (estimated $0.04) displayed.
10. Generated image renders inside the imagen node.

### Journey B: Stale Iteration

1. User has a canvas with three connected nodes: text → imagen → upscale.
2. User edits the text prompt.
3. The imagen and upscale nodes turn orange (stale). No auto-rerun.
4. User clicks Run on the imagen node. Imagen reruns, becomes fresh.
5. Upscale stays orange because its input changed.
6. User clicks "Run from here" on upscale. Only upscale runs.

### Journey C: Branching Multi-Format Export

1. User has a generated image.
2. User adds two `Export` nodes: one 16:9, one 9:16.
3. User connects the image to both export nodes.
4. User clicks Run on each export. Each produces a downloadable artifact.
5. Cost ledger shows two export operations under this canvas.

### Journey D: Multi-Provider Switch

1. User has a video-gen workflow currently using Veo 3 (Google).
2. User adds a Wan 2.7 (Alibaba) node parallel to the Veo 3 node.
3. User connects the same prompt to both.
4. User runs both. Each calls a different provider with that user's respective key.
5. Cost ledger shows costs split by provider.

## 8. MVP Scope

### Included in v0.1 (Phase 1 internal demo)

- Auth (Supabase Auth).
- BYOK settings page for one provider (Google AI Studio).
- Encrypted key storage (AES-256-GCM, envelope encryption).
- Canvas with React Flow v12.
- Node types: `text`, `ref-image-upload`, `imagen-4` (image generation), `export`.
- Spotlight (`/`) node picker.
- Type-safe ports.
- Run scheduling via direct API polling from Vercel API Routes.
- Run status push via Supabase Realtime.
- Cost estimate (lookup table) and actual cost display per node.
- Stale-marker propagation.
- "Run from here" partial execution.
- Image export (PNG/JPG download).

### Included in v0.2 (Phase 1 complete)

- Three additional provider adapters: Veo 3 (Google), Wan 2.7 (Alibaba), Seedance 2.0 (BytePlus), Flux 1.1 Pro (Replicate).
- Video-gen node type.
- Branching outputs (multi-format export).
- Per-canvas cost ledger view.

### Excluded from v0.x (deferred)

- Multiplayer (Phase 2).
- Audio nodes (Phase 3).
- Server-side ffmpeg compositing (Phase 3).
- BullMQ + Redis worker (Phase 3).
- External user onboarding (Phase 4).
- Stripe billing (Phase 4).
- Mobile app.
- Public marketing site.

## 9. Product Requirements

| ID | Requirement |
| --- | --- |
| PRD-001 | Every AI generation call must use the requesting user's own API key. The app owner's keys must not be used to fulfill generation requests. |
| PRD-002 | API keys must be encrypted at rest using AES-256-GCM with envelope encryption. |
| PRD-003 | API keys must never be sent to the browser after initial submission. |
| PRD-004 | API keys must never appear in logs, error messages, run records, or analytics events. |
| PRD-005 | The canvas must support typed ports; invalid connections must be rejected at drag time. |
| PRD-006 | Editing a node must mark all transitively downstream nodes stale, not auto-rerun them. |
| PRD-007 | Each node must display its run cost both as estimate (pre-run) and actual (post-run). |
| PRD-008 | Run status events must reach the canvas within 500 ms of provider acknowledgment. |
| PRD-009 | The canvas must support "Run from here" for partial execution starting at a chosen node. |
| PRD-010 | The canvas must support branching outputs from a single node into multiple downstream paths. |
| PRD-011 | Provider adapters must conform to a common contract; adding a new provider must not require core changes. |
| PRD-012 | The product must support self-hosting on Vercel + Supabase managed without VPS in Phase 1. |
| PRD-013 | Spotlight (`/` key) must be the canonical way to add a new node. |
| PRD-014 | Settings UI must allow the user to add, replace, and delete API keys per provider. |
| PRD-015 | The product must support an open-source-style docs structure under `docs/`. |

## 10. Performance Targets

| Metric | Target |
| --- | --- |
| Time to canvas first paint | Under 2 seconds on a fresh load |
| Time to first run-event after Run click | Under 500 ms |
| Provider polling cadence | 2–3 seconds |
| Cost estimate render | Under 100 ms after node connection completes |
| Stale-marker propagation | Under 100 ms after upstream edit |
| Key encrypt/decrypt overhead | Under 50 ms server-side |

## 11. Product Metrics

- Number of runs per week (per user).
- Number of provider adapters in active use.
- Median time from Run click to first status event.
- Cost variance: estimated vs actual cost per run.
- Stale-rerun ratio: how often does the user trigger downstream rerun after stale.
- Time to first deliverable through ESFlows AI vs prior tool.

## 12. Release Criteria

### v0.1 Phase 1 internal demo (week 4)

- Auth works.
- One provider adapter (Google AI Studio: Imagen 4).
- Canvas with `text → imagen-4 → export` end-to-end.
- BYOK key save and use.
- Cost display.
- Vira can demo a real image generation to Arya.

### v0.2 Phase 1 complete (week 12)

- All four target providers wired.
- Video and image node types both work.
- Stale-marker, "Run from here", branching outputs all functional.
- Cost ledger view per canvas.
- Vira has produced at least one real client deliverable inside ESFlows AI.

### v0.3 Phase 2 multiplayer (month 5)

- Hocuspocus running on a VPS.
- Two users can co-edit one canvas live with presence cursors.
- Concurrent edits do not corrupt run state.

### v1.0 Phase 4 external alpha (month 6+)

- Five external agencies onboarded.
- Stripe per-seat billing.
- Multi-tenant workspace isolation under RLS.

## 13. Dependencies

- Next.js 15 stable.
- React Flow v12.
- Supabase managed (Free tier through Phase 1).
- Vercel (Hobby tier through Phase 1).
- Provider accounts at Google AI Studio, Alibaba Model Studio, BytePlus ModelArk, Replicate.
- Domain: `esflows.ai`.

## 14. Open Product Questions

- Should the spotlight picker show all node types or filter by what is connectable to the currently selected port?
- Should "Run from here" require explicit confirmation if it will spend more than a configurable threshold (e.g., $1)?
- Should the cost ledger be per-canvas, per-project, or per-month?
- Should we allow workspace-level shared keys (one team key) or strictly per-user keys?
- Should the export node always include EXIF/provenance metadata for AI-generated content?
- Phase 2: do we keep Hocuspocus self-hosted or evaluate Liveblocks again at that point?
