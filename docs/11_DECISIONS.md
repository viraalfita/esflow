# Decision Log

This file records architecture decisions for ESFlows AI. Each decision is logged as an ADR (Architecture Decision Record) with status, decision, reasoning, and consequence.

## Accepted Decisions

---

**ADR-001: Pure BYOK from Phase 1**

Status: Accepted (2026-05-08).

Decision: All AI generation calls use the requesting user's own provider API key, from Phase 1 onward. The app owner does not pay for AI generation under any circumstance.

Reason:
- The original brief at `esflowsai.vercel.app` placed BYOK at Phase 4 only, with the app owner paying AI cost in Phase 1–3.
- The implementation plan (`esflows-idea.md`) and Vira's confirmed direction with Arya elevate BYOK to Phase 1 core.
- Eliminates AI cost from owner P&L. Phase 1 walk-away cost drops from ~$216 to ~$96.
- Phase 4 productization model (BYO API keys) becomes a flip-of-a-switch instead of a re-architecture.

Consequence:
- Onboarding requires the user to set up provider accounts and paste keys before any generation runs. Friction at signup.
- Encryption design (AES-256-GCM, envelope encryption) is in scope from Phase 1.
- Cost ledger is informational only; it never represents owner-paid spend.

---

**ADR-002: Provider Strategy Option C — Hybrid Direct + Replicate Scout**

Status: Accepted (2026-05-08, default; pending Arya formal sign-off).

Decision: Direct API integration for Google AI Studio (Imagen 4, Veo 3), Alibaba Model Studio (Wan 2.7), and BytePlus ModelArk (Seedance 2.0). Replicate is added as a fourth adapter for Flux 1.1 Pro and as a scout/fallback for new models.

Reason:
- Direct providers are 15–25% cheaper per call than going through aggregators at agency volume.
- One aggregator adapter (Replicate) validates the aggregator pattern early and keeps Phase 1 code paths flexible.
- Each provider adapter has a distinct purpose (Google = image+video, Alibaba = video, BytePlus = video, Replicate = scout).
- Built-in fallback path if a direct provider has an outage.

Consequence:
- Four billing accounts to manage instead of two.
- Engineering effort upfront: four adapters in Phase 1, not two.
- Adapter contract must be cleanly designed first; rework later is expensive.

---

**ADR-003: Stack — Next.js 15 + React Flow v12 + tRPC + Supabase + Zustand**

Status: Accepted (2026-05-08).

Decision: Web app on Next.js 15 with App Router. Canvas on React Flow v12. Server API on tRPC. Auth, database, realtime, and storage on Supabase managed. Client ephemeral state on Zustand.

Reason:
- Next.js 15 stack is familiar to Vira (used in adjacent agency projects).
- React Flow v12 is purpose-built for typed-port node graphs. tldraw was considered but is a whiteboard tool, not a node graph tool.
- tRPC gives a typed RPC surface across server + client without REST scaffolding.
- Supabase managed bundles auth + Postgres + RLS + Realtime + Storage in one vendor with one set of credentials.
- Zustand is lightweight enough for ephemeral canvas state without forcing a Redux store.

Consequence:
- Vendor exposure to Supabase. Mitigated by: Postgres is portable, storage paths are abstracted, RLS is schema-level not Supabase-specific.
- React Flow v12 must remain maintained through Phase 2.

---

**ADR-004: No VPS in Phase 1**

Status: Accepted (2026-05-08).

Decision: Phase 1 runs entirely on Vercel + Supabase managed. No VPS is provisioned until Phase 2 introduces Hocuspocus.

Reason:
- AI providers are async by design: dispatch returns a task id in 1–3 seconds; status checks return in under 1 second. No long-running server work needed.
- Vercel Hobby tier function timeout (10s default, configurable to 60s) is more than sufficient for the per-call work.
- Single-player Phase 1 has no need for long-lived WebSocket; Supabase Realtime covers status push.
- Avoids ops burden during the most exploratory phase.

Consequence:
- The architecture must avoid any feature in Phase 1 that requires long-lived processes or local CPU work.
- ffmpeg compositing and worker queues are deferred to Phase 3.

---

**ADR-005: Hocuspocus Self-Hosted in Phase 2 (over Liveblocks)**

Status: Accepted (2026-05-08, conditional on Phase 2 reaching go).

Decision: Phase 2 multiplayer uses Hocuspocus self-hosted on a single VPS. Liveblocks managed is rejected.

Reason:
- Self-host aligns with the project ethos (own the stack, no markup).
- One-time ops cost (~$7/mo VPS) vs ongoing per-MAU subscription with Liveblocks.
- Open-source MIT-licensed; no vendor lock-in for the multiplayer layer.

Consequence:
- Vira owns the Hocuspocus deployment, monitoring, and TLS renewal.
- A second box is needed for Phase 3 ffmpeg work, or the same box upgrades to 8GB.

---

**ADR-006: Supabase Storage in Phase 1, Cloudflare R2 by Phase 4**

Status: Accepted (2026-05-08).

Decision: Phase 1–3 store generated artifacts in Supabase Storage. Phase 4 introduces a `STORAGE_BACKEND` config flag and migrates to Cloudflare R2 if egress cost becomes meaningful.

Reason:
- Supabase Storage is already configured; one less service to set up.
- R2 has zero egress cost, important once external users download many videos.
- The artifact path abstraction is a one-day implementation; migrating storage backends is straightforward.

Consequence:
- A small migration is required at Phase 4 if R2 is enabled.
- Two storage backends supported in code adds minor complexity.

---

**ADR-007: AES-256-GCM Envelope Encryption for BYOK Keys**

Status: Accepted (2026-05-08).

Decision: BYOK API keys are encrypted with AES-256-GCM under a per-key data encryption key (DEK). The DEK is wrapped with a master key that lives only in environment variables. See `docs/14_SECURITY_THREAT_MODEL.md` for the full design.

Reason:
- Industry standard for at-rest credential storage.
- Master key rotation is straightforward (re-wrap DEKs without re-encrypting all ciphertext).
- The stored row reveals nothing useful if the database is compromised but the master key is not.

Consequence:
- Master key in env (`MASTER_ENCRYPTION_KEY`) is a critical secret. Procedure for generation, storage, and rotation must be documented before any key is encrypted.
- A failed-decrypt scenario must fail closed and surface a clear error, never a partial result.

---

**ADR-008: Single Repo, Single App in Phase 1; Monorepo Split in Phase 3**

Status: Accepted (2026-05-08).

Decision: Phase 1 ships as a single Next.js app at the repo root. Phase 3 (when the worker arrives) splits the repo into `apps/web` + `apps/worker` + shared `packages/`.

Reason:
- Single app keeps the build, deploy, and mental model simple in early phases.
- The worker introduces a separate runtime (Node.js process on VPS) that must share types and helpers with the web app. At that point the split pays for itself.
- pnpm workspaces handle the eventual split cleanly.

Consequence:
- Adapter code under `src/providers/` will move to `packages/adapters/` at Phase 3. Imports update at that time.

---

**ADR-009: Documentation Structure Adopted from cadis Project**

Status: Accepted (2026-05-08).

Decision: ESFlows AI documentation follows the numbered `00_PROJECT_CHARTER.md`, `01_PRD.md`, … structure observed in `Growth-Circle/cadis/docs`. Recommended reading order is the same.

Reason:
- The structure is battle-tested by an open-source project.
- It separates audience-specific docs cleanly (PRD for product, BRD for business, FRD for engineering, TRD for technical).
- ADRs in `11_DECISIONS.md` keep architecture decisions discoverable.

Consequence:
- Discipline required to keep these docs in sync with code as it lands.
- Some cadis docs (e.g., `26_WULAN_AVATAR_ENGINE.md`, `27_WORKSPACE_ARCHITECTURE.md`) are project-specific and not adopted here.

---

## Pending Decisions

---

**ADR-P-001: VPS Provider — Contabo vs Tencent**

Status: Pending (Phase 2 trigger).

Question: When Phase 2 starts, should the VPS be Contabo (EU) or Tencent Lighthouse SEA?

Considerations:
- Contabo: $6.99/mo, EU-based, well-known reliability, higher latency from Indonesia.
- Tencent Lighthouse SEA: ~$4/mo, Singapore region, lower latency, English billing UX is rougher.
- Multiplayer latency matters more for SEA-located users.

Default recommendation in the original brief: Contabo.
Vira's preference: TBD.

Decision deadline: before Phase 2 sprint starts (month 4).

---

**ADR-P-002: Auth Method — Email/Password Only vs OAuth in Phase 1**

Status: Pending.

Question: Should Phase 1 ship with Google OAuth in addition to email/password, or email-only and add OAuth later?

Considerations:
- Email-only is faster to build and easier to lock down.
- Google OAuth removes a step for Vira (already has a Google account) but adds a vendor dependency.
- Phase 4 external users will likely expect Google OAuth.

Decision deadline: before P1 sprint starts.

---

**ADR-P-003: License Choice for Public Release**

Status: Pending (Phase 4 trigger).

Question: What license does ESFlows AI ship under if/when it goes public?

Options:
- Source-available (Polyform, BSL): protects against direct cloning while allowing inspection.
- Apache-2.0: standard open-source.
- Proprietary: closed source, hosted SaaS only.

Decision deadline: before any external user has access to the source.

---

**ADR-P-004: Workspace Shared Keys vs Per-User Only**

Status: Pending (Phase 4 trigger).

Question: When workspaces have multiple members in Phase 4, can members share one team-level provider key, or must every member bring their own?

Considerations:
- Shared key: simpler for agencies; one billing relationship per workspace.
- Per-user: cleanest cost attribution; no risk of "who used what" disputes.

Default: per-user only in v1.0; revisit based on agency feedback.

Decision deadline: Phase 4 onboarding design.

---

**ADR-P-005: Pricing Strategy for Phase 4 Seats**

Status: Pending (Phase 4 trigger).

Question: What is the Phase 4 per-seat price?

Considerations:
- Brief default: $30–50/seat/mo, BYO API keys.
- Pricing tier strategy (single tier vs multiple tiers).
- Enterprise/agency discounts.

Decision deadline: before Phase 4 invites go out.

---

## Decision Rules

- Any decision that changes the architecture must be added here before being implemented.
- A decision becomes Accepted when Vira commits and (for budget/scope decisions) Arya signs off.
- A Pending decision must have an explicit deadline tied to a phase trigger.
- A reversed decision is recorded with a new ADR that supersedes the old one. The old ADR is retained for context, marked Superseded.
