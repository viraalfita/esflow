# Master Checklist

This checklist tracks the concrete deliverables across all phases. Items are checked when shipped, not when planned.

## Section 1: Repository Foundation

- [ ] Create project folder.
- [ ] Initialize git repository.
- [ ] Add README.
- [ ] Add LICENSE (decision deferred to Phase 4; placeholder OK).
- [ ] Add CHANGELOG.
- [ ] Add `.gitignore` (Node, Next.js, env, Supabase).
- [ ] Add `.env.example` with all required env vars commented.
- [ ] Add `package.json` with pnpm setup.
- [ ] Add `pnpm-workspace.yaml` (single app for now).
- [ ] Add `tsconfig.json`.
- [ ] Add `next.config.ts`.
- [ ] Add `.editorconfig` and Prettier config.
- [ ] Add ESLint config.
- [ ] Add CI workflow (lint, typecheck, test).
- [ ] Connect repo to Vercel project.
- [ ] Connect repo to Supabase project.
- [ ] Buy domain `esflows.ai` (or alt) and wire DNS to Vercel.
- [ ] Verify health check route returns 200 in production.

## Section 2: Planning Documentation

- [x] Project charter.
- [x] Blueprint normalization.
- [x] PRD.
- [x] BRD.
- [x] FRD.
- [x] TRD.
- [x] Architecture.
- [x] Implementation plan.
- [x] Master checklist (this document).
- [ ] Roadmap.
- [ ] Risk register.
- [ ] Decision log.
- [ ] Test strategy.
- [ ] Glossary.
- [ ] Security threat model.
- [ ] Provider configuration guide (per-provider keys, billing, ToS notes).
- [ ] User installation guide (Phase 4 onboarding).
- [ ] Developer setup guide.

## Section 3: Auth and Workspace

- [ ] Supabase project provisioned.
- [ ] `auth.users` baseline.
- [ ] `profiles` table with RLS.
- [ ] `workspaces` table with RLS.
- [ ] `workspace_members` table with RLS.
- [ ] Sign-up flow.
- [ ] Sign-in flow.
- [ ] Sign-out flow.
- [ ] Password reset flow.
- [ ] Workspace bootstrap on first login.
- [ ] Auth-protected route middleware.

## Section 4: BYOK Key Vault

- [ ] `provider_keys` table with RLS.
- [ ] AES-256-GCM envelope encryption helpers.
- [ ] Master key in Vercel env (`MASTER_ENCRYPTION_KEY`).
- [ ] tRPC `keys.list` (returns fingerprint and timestamps only).
- [ ] tRPC `keys.upsert` with validate-then-encrypt-then-store flow.
- [ ] tRPC `keys.delete`.
- [ ] Settings UI: list providers and key state.
- [ ] Settings UI: paste key, validate, save.
- [ ] Settings UI: delete key with confirmation.
- [ ] Crypto unit tests: round-trip, tamper detection, wrong master key.
- [ ] Lint rule preventing log statements that include key parameters.
- [ ] Documentation: BYOK encryption design in security threat model.

## Section 5: Provider Adapter Contract

- [ ] `ProviderAdapter` TypeScript interface.
- [ ] `NormalizedError` shape and code vocabulary.
- [ ] Capabilities metadata shape.
- [ ] Mock provider server for tests.
- [ ] Conformance test suite.
- [ ] Adapter README documenting how to add a new provider.

## Section 6: Google AI Studio Adapter

- [ ] Google adapter — Imagen 4 dispatch.
- [ ] Google adapter — Imagen 4 poll.
- [ ] Google adapter — cancel.
- [ ] Google adapter — validateKey.
- [ ] Google adapter — error mapping.
- [ ] Google adapter — pricing table v1.
- [ ] Google adapter — conformance pass.
- [ ] Google adapter — Veo 3 dispatch / poll / cancel / validate.
- [ ] Google adapter — Veo 3 pricing.

## Section 7: Alibaba Model Studio Adapter

- [ ] Alibaba adapter — Wan 2.7 dispatch.
- [ ] Alibaba adapter — poll.
- [ ] Alibaba adapter — cancel.
- [ ] Alibaba adapter — validateKey.
- [ ] Alibaba adapter — error mapping.
- [ ] Alibaba adapter — pricing v1.
- [ ] Alibaba adapter — conformance pass.

## Section 8: BytePlus ModelArk Adapter

- [ ] BytePlus adapter — Seedance 2.0 dispatch.
- [ ] BytePlus adapter — poll.
- [ ] BytePlus adapter — cancel.
- [ ] BytePlus adapter — validateKey.
- [ ] BytePlus adapter — error mapping.
- [ ] BytePlus adapter — pricing v1.
- [ ] BytePlus adapter — conformance pass.

## Section 9: Replicate Adapter

- [ ] Replicate adapter — Flux 1.1 Pro dispatch.
- [ ] Replicate adapter — poll.
- [ ] Replicate adapter — cancel.
- [ ] Replicate adapter — validateKey.
- [ ] Replicate adapter — error mapping.
- [ ] Replicate adapter — pricing v1.
- [ ] Replicate adapter — conformance pass.

## Section 10: Canvas Engine

- [ ] React Flow v12 baseline.
- [ ] Canvas page route.
- [ ] tRPC `canvas.create`, `list`, `getState`, `saveState`.
- [ ] `canvases` and `canvas_state` tables with RLS.
- [ ] Debounced persistence (500 ms).
- [ ] Optimistic UI for node move and connect.
- [ ] Multi-select and group move.
- [ ] Copy/paste of node subgraphs.
- [ ] Undo/redo.

## Section 11: Node Types and Ports

- [ ] `text` node component.
- [ ] `ref-image-upload` node component.
- [ ] `imagen-4` node component.
- [ ] `export` node component.
- [ ] `veo-3` node component.
- [ ] `wan-27` node component.
- [ ] `seedance-20` node component.
- [ ] `flux-11-pro` node component.
- [ ] `upscale` node component.
- [ ] Port type metadata enforcement.
- [ ] Sidebar palette listing all node types.
- [ ] Spotlight (`/`) picker.

## Section 12: Run Engine

- [ ] `runs` table with RLS.
- [ ] `artifacts` table with RLS.
- [ ] tRPC `runs.dispatch`.
- [ ] tRPC `runs.poll`.
- [ ] tRPC `runs.cancel`.
- [ ] tRPC `runs.listForCanvas`.
- [ ] Server-side decrypt-then-call flow.
- [ ] Output download from provider and upload to Supabase Storage.
- [ ] Realtime channel subscription on the canvas.
- [ ] Per-node visual run states (queued, running, progress, completed, failed, cancelled).
- [ ] Cancel button.
- [ ] Error surfacing on the originating node.

## Section 13: Stale and Cost

- [ ] `is_stale` flag on node-level state.
- [ ] Forward stale propagation on param edit.
- [ ] Stale visual treatment.
- [ ] Estimated cost rendering.
- [ ] Actual cost rendering.
- [ ] Per-canvas cost ledger view.

## Section 14: Storage and Artifacts

- [ ] Supabase Storage bucket for artifacts.
- [ ] Signed download URLs valid 24 hours.
- [ ] RLS-equivalent policy at storage layer.
- [ ] Phase 4: Cloudflare R2 backend behind `STORAGE_BACKEND` flag.

## Section 15: Realtime

- [ ] Supabase Realtime channel for runs per canvas.
- [ ] Client reconcile with optimistic state.
- [ ] Phase 2: Hocuspocus presence channel.

## Section 16: Multiplayer (Phase 2)

- [ ] VPS provisioned (Contabo or Tencent).
- [ ] Hocuspocus systemd unit.
- [ ] TLS via Caddy or nginx + Let's Encrypt.
- [ ] Subdomain `multiplayer.esflows.ai`.
- [ ] Auth: Supabase JWT validation in Hocuspocus.
- [ ] Yjs document per canvas.
- [ ] Periodic snapshot to Postgres.
- [ ] Client Yjs provider.
- [ ] Presence cursors.

## Section 17: Audio and Compositing (Phase 3)

- [ ] VPS upgrade to 8GB or split to second box.
- [ ] Redis (loopback bind).
- [ ] BullMQ producer in Vercel API routes.
- [ ] Worker process on VPS.
- [ ] ffmpeg static binary.
- [ ] Audio-gen node with TTS adapter.
- [ ] Compose node with ffmpeg pipeline.
- [ ] Worker → Realtime status emission.

## Section 18: External Productize (Phase 4)

- [ ] Stripe products and prices.
- [ ] Stripe webhook handler.
- [ ] `subscriptions` and `seats` tables.
- [ ] Seat enforcement on workspace operations.
- [ ] Onboarding wizard for new tenants.
- [ ] Audit log per workspace.
- [ ] Hardened RLS for cross-tenant isolation.
- [ ] Privacy policy and ToS pages.
- [ ] Provider attribution disclosure.
- [ ] AI provenance metadata on exports if required.
- [ ] Cloudflare R2 storage backend behind config flag.

## Section 19: Observability

- [ ] Sentry DSN configured.
- [ ] Sentry wrapping on all API routes.
- [ ] Provider error redaction before Sentry send.
- [ ] PostHog client wired.
- [ ] Trace IDs propagated through run records.
- [ ] Local dev debug mode for run lifecycle events.

## Section 20: Release Readiness

- [ ] CI green on `main`.
- [ ] All Phase 1 conformance tests passing.
- [ ] Phase 1 demo recorded for Arya.
- [ ] Phase 1 retro written.
- [ ] Phase 2 go/no-go decision recorded in `docs/11_DECISIONS.md`.
- [ ] Phase 4 go/no-go decision recorded after Phase 3 completion.
