# ESFlows AI Project Charter

## 1. Project Overview

ESFlows AI is a self-hosted, node-based AI creative canvas built for one creative agency's internal use first, with an explicit option to productize to external agencies in Phase 4 if internal validation succeeds. The product clones the visual workflow UX of Freepik Spaces (formerly Magnific Spaces) and ElevenLabs Flows, but with a different commercial model: **users bring their own API keys** (BYOK) for every AI provider.

The project does not aim to compete with Freepik or ElevenLabs on model breadth, marketing reach, or polish. It aims to give creative operators a workflow surface they own end-to-end, where they pay model providers directly instead of paying a markup to a vendor.

## 2. Strategic Origin

The original brief (`esflowsai.vercel.app`, 2026-05-06) framed ESFlows AI as an internal tool for Arya's agency. Three observations drove it:

1. **Workflow reuse is broken.** Every deliverable that shares a format (hero shot, social variants, product photo) is rebuilt from scratch. No template, no inheritance.
2. **Vendor lock equals margin tax.** Magnific and ElevenLabs charge per credit. Direct API access to Google, Alibaba, ByteDance, and Replicate is typically 30–60% cheaper at agency volume.
3. **Cost transparency is missing.** No tool tracks per-deliverable AI cost cleanly. This matters for client billing and ROI analysis on retainers.

The implementation plan (`esflows-idea.md`) introduced the BYOK architectural shift. Under BYOK, the cost-tax point in observation 2 is eliminated entirely: users pay providers directly through their own keys, not through any markup layer. This also turns out to be the cleanest path to Phase 4 productization, because the Phase 4 monetization model already assumes BYOK seats.

## 3. Strategic Decision

ESFlows AI is built fresh (not forked from any existing canvas product) on the following baseline:

- **Web-first.** Next.js 15 web app on Vercel. No desktop client.
- **Pure BYOK from Phase 1.** The app owner does not pay for AI generation, ever.
- **Multi-provider direct.** Google AI Studio, Alibaba Model Studio, BytePlus ModelArk all called directly. Replicate used as scout/fallback.
- **Self-hosted only where it matters.** Vercel for UI, Supabase managed for data and auth, VPS only when serverless cannot do the job (Phase 2 multiplayer, Phase 3 ffmpeg).
- **Internal first.** One operator (Vira, internal designer/engineer) uses the tool against real client work before any external rollout.

## 4. Core Philosophy

The product is built around four operating principles drawn from the brief and implementation plan:

1. **Iteration is non-destructive.** Editing one node never auto-reruns downstream. Stale state is marked, never silently invalidated.
2. **Type-safety at the canvas layer.** An image-output port can connect only to an image-input port. Wrong connections are rejected at the UX, not at runtime.
3. **Cost is visible per node.** Every run records and displays its cost. Users always know what they are about to spend before they hit Run.
4. **Keys never leave the server.** Encrypted at rest, decrypted only inside the API route that calls the provider, never returned to the browser, never logged.

## 5. Architectural Boundaries

- **Language:** TypeScript everywhere (Next.js + tRPC + Node.js worker later).
- **Storage:** Supabase managed Postgres for all structured data. Supabase Storage in Phase 1; migrate to Cloudflare R2 if egress cost becomes meaningful.
- **State:** Zustand client-side, Postgres source of truth in Phase 1. Hocuspocus + Yjs CRDT in Phase 2.
- **Encryption:** AES-256-GCM with envelope encryption for stored API keys. Master key in environment.
- **Hosting:** Vercel + Supabase free tier in Phase 1. VPS (Contabo or Tencent, single 4GB box) added in Phase 2. Larger VPS (8GB) in Phase 3 for ffmpeg.

## 6. MVP Scope Discipline

The Phase 1 MVP (v0.1) excludes deliberately:

- No multiplayer.
- No audio nodes.
- No server-side ffmpeg compositing.
- No background job queue (BullMQ).
- No more than one provider adapter at first launch (Google AI Studio: Imagen 4).
- No external user onboarding.
- No billing, no Stripe.
- No mobile app.

Inclusion: auth, BYOK key vault, single provider, canvas with basic node set, run scheduling via direct API polling, Supabase Realtime for status push, export.

## 7. Success Markers

- **v0.1 (Phase 1 internal demo, week 4):** Vira can run an end-to-end image generation through ESFlows AI using her own Google AI Studio key, with cost displayed per node.
- **v0.2 (Phase 1 internal usable, week 12):** All four target providers wired. Vira uses ESFlows AI for at least one real client deliverable.
- **v0.3 (Phase 2 multiplayer):** A second user can co-edit a canvas with Vira live.
- **v1.0 (Phase 4 external alpha):** Five external agencies onboarded with their own keys.

## 8. Non-Goals

ESFlows AI is not:

- A prompt marketplace.
- A model fine-tuning platform.
- A general-purpose creative suite (no vector editing, no compositing UI beyond node-level).
- A team chat or project management tool.
- A free public service. (Phase 4 is paid seats only.)

## 9. Stakeholders

- **Arya Pradana, CEO.** Approves budget, scope, productization. Sets the timeline gate.
- **Vira (operator).** First user. Owns engineering and design execution. Reports research and build status to Arya.
- **Future Phase 4 users.** External agencies invited to private beta. Not stakeholders during Phase 1–3.

## 10. Decision Authority

| Decision | Owner |
| --- | --- |
| Budget approval | Arya |
| Provider strategy (A/B/C) | Arya, with Vira's recommendation |
| VPS provider | Vira |
| Stack within agreed boundaries | Vira |
| Phase gate Pass/Fail | Arya based on Vira's demo |
| Productization timing (Phase 4) | Arya |

## 11. Planning Phase Exit Criteria

Planning is complete and Phase 1 implementation can begin when:

- Project charter, blueprint, PRD, BRD, FRD, TRD, architecture, implementation plan, master checklist, roadmap, risk register, and decision log all exist in `docs/`.
- Open decisions in `docs/11_DECISIONS.md` either have an answer or an explicit deferral note.
- Arya has approved the budget and provider strategy.
- The first sprint is explicit enough to start without redesign.
