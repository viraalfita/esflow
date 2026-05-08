# Business Requirements Document

## 1. Business Context

ESFlows AI is an internal tool project for Arya's creative agency. The business objective is not to create a third competitor in the AI canvas market. The objective is to give one agency operator a workflow surface that:

1. Eliminates the per-credit markup paid to Magnific (Freepik Spaces) and ElevenLabs Flows.
2. Tracks per-deliverable AI cost cleanly so retainer clients can be billed accurately.
3. Returns reusable workflow templates instead of one-off rebuilds.
4. Stays cheap to operate (~$56/mo fixed once Phase 3 infra is up; $0 incremental AI cost on owner side because of BYOK).

The Phase 4 productization option is a real upside but is not a Phase 1 commitment. Phase 4 only happens if Phase 1–3 prove the workflow value internally.

## 2. Business Objectives

| ID | Objective | Measure |
| --- | --- | --- |
| BRD-001 | Eliminate AI vendor markup on agency deliverables | All Phase 1+ generation calls are direct-API or direct-aggregator (Replicate) under user-owned keys |
| BRD-002 | Make per-deliverable AI cost visible | Every run record carries provider, model, params, and computed cost |
| BRD-003 | Reduce time-per-deliverable for repeat formats | Internal team reports ≥4 hours/week saved by week 12 |
| BRD-004 | Keep app-owner monthly run rate predictable | Fixed run rate ≤ $115/mo through Phase 3, with zero variable AI cost on owner side (BYOK) |
| BRD-005 | Validate or invalidate the productization thesis | Internal team uses ESFlows AI on real client work for ≥4 weeks before Phase 4 decision |
| BRD-006 | Keep Phase 1 walk-away cost low | Total Phase 1 sunk cost ≤ $96 if the demo at week 4 fails (VPS prepaid + domain only; AI testing cost is zero under BYOK) |
| BRD-007 | Preserve Phase 4 productization optionality | Architecture must already support per-user keys, per-user workspaces, and per-user billing surfaces |

## 3. Value Proposition

### For the agency (internal Phase 1–3)

- **Margin recovery.** Generation cost reduces to direct-provider rates. At ~120 image gens/month, this saves ~$60–120/month vs paying Magnific.
- **Capacity recovery.** Reusable canvases and templates save 4–6 hours/week previously spent rebuilding common formats.
- **Client billing accuracy.** Per-deliverable cost ledger lets the agency bill retainers with audit-grade transparency.
- **No new operational risk.** App owner does not pay AI cost. Worst-case month is the fixed $56–115 infra bill.

### For Phase 4 external users (if validated)

- **No markup.** External agencies pay per seat, not per credit. Their AI cost is exactly the provider's posted price.
- **Provider choice.** Use any subset of the four supported providers; switch any time.
- **Self-hosted UX precedent.** The same product runs in the same shape internally and externally.

## 4. Target Market

### Initial Market (Phase 1–3)

- One agency, one operator. Vira at Arya's agency.
- Real client work used as the validation corpus.

### Later Market (Phase 4 if validated)

- Boutique creative agencies and freelance designers in Vira's professional network.
- Agencies already paying for Magnific or ElevenLabs Flows credits and feeling the markup.

### Non-Market

- Solo hobbyists who do not have provider accounts. Friction from BYOK signup is real for casual users.
- Enterprise creative teams. Phase 4 is intentionally small (5 friendly agencies) and not enterprise-targeted.
- Users who want a single bundled subscription with model access included. ESFlows AI does not include AI cost.

## 5. Distribution Model

ESFlows AI is internal-first. Distribution paths over time:

- Phase 1–3: deployed at `esflows.ai` for internal team only. Auth-walled.
- Phase 4: invite-only beta. Five external agencies invited via Vira's network.
- Phase 5+: open self-serve signup at `esflows.ai`, behind a paid seat subscription.

ESFlows AI is not planned to be open-sourced in Phase 1. Source-available licensing or open-source release is a Phase 4 decision.

## 6. Monetization Options

No monetization is required for Phase 1–3. The internal team uses ESFlows AI as an unpaid internal tool. Owner-side cost is infrastructure only.

Future monetization options for Phase 4:

- **Per-seat subscription.** $30–50/seat/month, BYO keys. 20 paying seats = ~$700/mo MRR addition.
- **Workspace tier.** $200–500/month for team workspaces with shared canvases and audit log.
- **Hosted compositing add-on.** Pay-per-render for server-side ffmpeg compositing (Phase 3 feature).
- **Template marketplace.** Long-tail revenue if the canvas template idea catches on.

The core canvas must remain useful at the per-seat tier without forcing users into add-ons.

## 7. Business Constraints

- The project must not turn into a paid-credit reseller. BYOK is the line.
- The project must not create a margin layer between user and provider. No usage-based markup, ever.
- Provider terms-of-service must be respected; some providers (Google AI Studio) restrict resale of API output. Reading the ToS for each provider is a release blocker before Phase 4.
- The product must remain operable by one engineer (Vira) through Phase 3. No "needs a DevOps hire" infrastructure choices.
- Total monthly run rate (infra) must stay under $115 through Phase 3.
- Phase 4 cannot start until internal team has used the product on real client work for at least 4 weeks.

## 8. Stakeholder Requirements

| Stakeholder | Requirement |
| --- | --- |
| Arya (CEO) | Cost visibility, ROI evidence, productization optionality |
| Vira (operator) | Fast canvas, type-safe ports, low-friction BYOK setup |
| Future Phase 4 user | Equivalent or better UX vs Magnific Spaces, no markup, BYO keys |
| Provider compliance | All API calls use the user's own key and respect provider ToS |

## 9. Operational Requirements

- The product must be deployable from a single Vercel project + a single Supabase project in Phase 1.
- Releases use semantic versioning. v0.x while internal-only, v1.0 at first external invite.
- Changelog is maintained from v0.1 onward.
- Every architectural decision is recorded as an ADR in `docs/11_DECISIONS.md`.
- Public docs (Phase 4+) must avoid agency-specific client names.
- Provider keys never appear in logs, telemetry, or error reports.

## 10. Compliance and License Requirements

- Provider Terms of Service review is a release blocker before Phase 4. Each provider's stance on resale, attribution, and key-sharing must be documented.
- AI-generated output may need provenance metadata (C2PA or equivalent) before external release.
- User data residency: Supabase region selection (Singapore preferred for SEA latency) must be documented.
- License decision for any potential open-source release is deferred to Phase 4.
- Indonesian PDPL applies if external users include Indonesian residents; data handling notice must be reviewed before Phase 4 launch.

## 11. Business Success Metrics

### Phase 1 (week 4 demo)

- Vira generates one real image using her own Google AI Studio key through ESFlows AI.
- Sunk cost stays under $96 if Phase 1 fails.

### Phase 1 complete (week 12)

- All four providers wired.
- Vira has shipped one real client deliverable through ESFlows AI.
- Cost ledger shows per-deliverable cost ≥30% below the equivalent Magnific cost.

### Phase 2 (month 5)

- Two users co-editing one canvas without corruption.
- Real multi-user workflow used on at least one client engagement.

### Phase 4 (month 6+)

- Five external agencies onboarded.
- ≥3 of those 5 do at least 50 generations in their first month.
- Phase 4 MRR ≥ $300/month within 60 days of opening.

## 12. Assumptions

- Google AI Studio, Alibaba Model Studio, and BytePlus ModelArk all permit BYOK API access from third-party SaaS at the rates published in May 2026.
- Supabase Singapore region remains available and within free tier limits during Phase 1.
- Vercel Hobby tier remains usable for the small internal-team workload through Phase 1.
- React Flow v12 stays maintained and stable through Phase 2.
- Alibaba Singapore region remains accessible from Indonesia / Vercel edge.
- The agency's retainer clients will accept "AI-assisted" deliverables and care about cost transparency.

## 13. Business Risks

- Provider ToS blocks BYOK in a SaaS context, forcing a CLI-only or private-instance fallback.
- Internal team finds ESFlows AI slower than Magnific in real workflows and does not adopt it.
- BYOK setup friction is too high for Phase 4 external users; conversion stalls.
- Provider pricing rises and erases the BYOK savings vs Magnific.
- Phase 2 multiplayer turns out to be unnecessary for internal use, sinking VPS spend.
- A provider deprecates a model that the canvas templates depend on.

## 14. Exit Criteria for Planning Phase

- Charter, Blueprint, PRD, BRD, FRD, TRD, Architecture, Implementation Plan, Master Checklist, Roadmap, Risk Register, and Decision Log all exist in `docs/`.
- Phase 1 sprint plan is concrete enough to start without redesign.
- Provider strategy (Option C from the brief) is confirmed.
- VPS provider (Contabo or Tencent) is selected, even if the box is not yet provisioned.
- BYOK encryption design is documented in `docs/14_SECURITY_THREAT_MODEL.md` before any code is written.
