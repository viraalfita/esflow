# ESFlows AI Roadmap

ESFlows AI follows a four-phase staged plan with clear go/no-go gates. The sequencing intent is: prove the canvas + BYOK + one provider before adding multiplayer; prove multiplayer before adding ffmpeg; prove the internal use case before opening to external users.

## Current Status

As of 2026-05-08, the project is in **Planning Phase**. No code has been written. Documentation in this folder is the source of truth.

The next milestone is **v0.1 Phase 1 demo** at week 4, conditional on Arya approving the budget and provider strategy.

## Core Development Philosophy

- Prove the canvas before building rich integrations.
- Prove one provider adapter before adding more.
- Prove internal use before opening to external users.
- Keep the walk-away cost low at every gate.

## Versioning

| Version | Milestone | Target |
| --- | --- | --- |
| v0.1 | Phase 1 demo: end-to-end image gen via BYOK | Week 4 |
| v0.2 | Phase 1 complete: all four providers, all node types, used on real client work | Week 12 |
| v0.3 | Phase 2 multiplayer | Month 5 |
| v0.4 | Phase 3 audio + compositing | Month 6 |
| v1.0 | Phase 4 external alpha: 5 paying agencies | Month 6+ |

## Phase Gates

Each phase has an explicit gate. The project does not advance past a gate without an approval signal.

### Gate 1 — Phase 1 Demo (Week 4)

Required:
- Auth, BYOK key vault, Google adapter (Imagen 4), canvas with text+imagen+export end-to-end.
- A live demo where Vira generates a real image using her own Google AI Studio key.
- Cost displayed on the node.
- Walk-away cost ≤ $96 if gate fails.

Pass: continue to v0.2.
Fail: stop or pivot.

### Gate 2 — Phase 1 Complete (Week 12)

Required:
- All four providers wired and conformance-tested.
- Stale propagation, "Run from here", branching outputs all work.
- Vira has shipped at least one real client deliverable through ESFlows AI.
- Per-deliverable cost ledger ≥30% cheaper than equivalent Magnific cost.

Pass: continue to Phase 2.
Fail: stop or productize learnings as a different shape.

### Gate 3 — Phase 2 Multiplayer (Month 5)

Required:
- Two users co-edit one canvas reliably.
- Hocuspocus + VPS operate at <1% downtime over 30 days.
- Internal team uses multiplayer on at least one shared client engagement.

Pass: continue to Phase 3.
Fail: keep single-player; revisit when there's a clearer collaboration need.

### Gate 4 — Phase 3 Audio + Compositing (Month 6)

Required:
- TTS audio node works.
- Compose node produces final video reliably.
- Worker uptime acceptable.

Pass: optionally continue to Phase 4 if external interest is real.
Fail: keep image+video only; consider third-party for compositing.

### Gate 5 — Phase 4 External Alpha (Month 6+)

Required:
- Five external agencies invited and accept.
- ≥3 of those 5 do at least 50 generations in their first month.
- Stripe billing operates without manual intervention.
- No security incident.

Pass: open broader access.
Fail: revisit pricing, onboarding, or value proposition.

## Path to Stability

v1.0 corresponds to Phase 4 alpha launch. v1.0 requires:
- Stable provider adapter contract (no breaking changes for ≥30 days).
- Stable canvas and node schema (with explicit migration path).
- Stable RLS policies that pass cross-tenant penetration testing.
- Stable cost ledger schema.
- Documented operations runbook for the VPS.

Post-v1.0 priorities:
- More providers as agency demand surfaces them (likely candidates: fal, Krea, Recraft).
- Workspace-level shared canvases and review flows.
- Plugin SDK for custom node types (Phase 5+ consideration).
- Mobile read-only viewer for client review sessions.

## Timeline Summary

```text
Week 0    : Planning approved. Repo + docs done.
Week 1-4  : Phase 1 Sprint to demo. Gate 1.
Week 5-12 : Phase 1 expansion. Gate 2.
Month 5   : Phase 2. Gate 3.
Month 6   : Phase 3. Gate 4.
Month 6+  : Phase 4 alpha. Gate 5.
```
