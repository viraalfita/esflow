# Risk Register

## Risk Summary

ESFlows AI carries significant risk in three areas:

1. **Security risk on BYOK.** The product holds many users' API keys. A leak — through logs, error reports, browser, or compromised infrastructure — would destroy trust and could cost users money.
2. **Provider dependency risk.** Generation depends on four external providers. A provider can change pricing, deprecate a model, or change ToS to block BYOK SaaS use.
3. **Adoption risk.** The internal team or external agencies may find ESFlows AI slower or less polished than the incumbents (Magnific, ElevenLabs Flows). If adoption fails internally, Phase 4 cannot start.

The mitigation strategy is to keep authority centralized, the architecture observable, and the walk-away cost low at every gate.

## Register

| ID | Risk | Impact | Likelihood | Mitigation | Owner |
| --- | --- | --- | --- | --- | --- |
| R-001 | API key leaks via logs or errors | Critical | Medium | Redact-by-default; lint rule; key never returned to browser; tests | Vira |
| R-002 | Master encryption key compromise | Critical | Low | Master key in Vercel env only; rotation runbook; envelope encryption | Vira |
| R-003 | Provider ToS prohibits BYOK in SaaS context | High | Medium | ToS review per provider before Phase 4; documented in `docs/02_BRD.md` and `11_DECISIONS.md` | Arya + Vira |
| R-004 | Provider deprecates a target model | Medium | Medium | Adapter contract is stable; replace the model behind it; pricing table versioned | Vira |
| R-005 | Provider price increase erases BYOK savings vs Magnific | Medium | Medium | Cost ledger surfaces deltas; switch providers if needed | Vira |
| R-006 | Internal team finds ESFlows AI slower than Magnific in real use | High | Medium | Phase 1 retro before Phase 2; honest go/no-go | Arya |
| R-007 | External BYOK setup friction kills Phase 4 conversion | High | Medium | Onboarding wizard, clear copy on each provider's signup steps | Vira |
| R-008 | Vercel function timeout on long provider polls | Medium | Low | Polling is short-lived (1–3s per call); long generation handled by client polling | Vira |
| R-009 | Supabase free tier limits hit before Phase 1 ends | Medium | Medium | Monitor DB size; upgrade to Pro at 80% capacity (~$25/mo) | Vira |
| R-010 | RLS misconfiguration leaks one user's data to another | Critical | Medium | RLS policy tests; cross-user integration test; manual review before Phase 4 | Vira |
| R-011 | XSS in canvas allows reading decrypted data | High | Low | Decrypted keys never reach browser; CSP; sanitized inputs | Vira |
| R-012 | Race condition double-charges a user (run dispatched twice) | Medium | Medium | Idempotency on dispatch; client-side run-in-flight guard | Vira |
| R-013 | Hocuspocus VPS goes down, multiplayer offline | Medium | Medium | Single-player keeps working; status page; auto-restart via systemd | Vira |
| R-014 | Yjs document corruption during concurrent edit | Medium | Medium | CRDT correctness tests; periodic Postgres snapshot; recovery via snapshot | Vira |
| R-015 | ffmpeg compositing job runs out of VPS RAM | Medium | Medium | Per-job RAM limit; queue concurrency=1 if needed; monitor | Vira |
| R-016 | Vendor lock-in to Supabase becomes a problem at scale | Low | Medium | Postgres + storage are portable; migration plan if needed | Vira |
| R-017 | One person (Vira) is single point of operational knowledge | High | High | Runbook docs; key rotation procedure; backup contact at Phase 4 | Arya + Vira |
| R-018 | Phase 4 multi-tenant leak via shared infrastructure | Critical | Medium | RLS hardening; penetration test before Phase 4 launch | Vira |
| R-019 | Generated content rights/provenance issue with a client deliverable | Medium | Medium | Provenance metadata on exports; document provider attribution requirements | Vira |
| R-020 | Indonesian PDPL or other regulator complains about external user data handling | Medium | Low | Region selection (Singapore), data handling notice before Phase 4 | Arya |
| R-021 | Cost ledger inaccuracy makes client billing wrong | High | Medium | Pricing table versioned; manual audit on first 50 runs; reconciliation script | Vira |
| R-022 | Unauthorized access to Supabase service role key | Critical | Low | Vercel env scope only; no commit to repo; rotation runbook | Vira |

## Top Risks to Address Before v0.1 (Phase 1 Demo)

1. **R-001 / R-002**: BYOK key handling. The encryption design must be correct before any key touches the database.
2. **R-010 / R-022**: RLS and service-role key handling. Wrong policies leak data across users.
3. **R-008**: Vercel timeout shape. Confirm the polling architecture works within Hobby tier limits.
4. **R-021**: Cost ledger fidelity. If the demo shows wrong cost, Arya will not trust later phases.

## Top Risks to Address Before Phase 4 (External Alpha)

1. **R-003**: Provider ToS review. Confirmed-okay for SaaS BYOK on each provider.
2. **R-018**: Multi-tenant RLS hardening. Pen-test required.
3. **R-007**: Onboarding friction. Wizard tested with at least one external user before invites go out.
4. **R-019 / R-020**: Provenance and data residency. Both must be addressed in privacy/ToS pages.

## Risk Review Cadence

- Review this document at the end of each Phase gate (week 4, week 12, month 5, month 6).
- Add a new risk row when adding a new provider, a new infrastructure component, or a new external integration (Stripe, R2, etc.).
- Treat any Critical-impact risk as a release blocker until mitigation is shipped.
