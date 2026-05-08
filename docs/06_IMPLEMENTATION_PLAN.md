# ESFlows AI Implementation Plan

## 1. Build Strategy

ESFlows AI is built from the inside out:

```text
repo + docs -> auth + key vault -> one provider adapter -> canvas baseline
-> node types + ports -> run engine + realtime -> stale + cost
-> additional providers -> internal usage on real client work
-> multiplayer (Phase 2) -> audio + compositing (Phase 3) -> productize (Phase 4)
```

This order makes sure the most expensive design decisions (BYOK encryption, provider adapter contract) are validated before any UI polish or feature breadth.

## 2. Phase Summary

| Phase | Name | Outcome |
| --- | --- | --- |
| P0 | Repository Foundation | Repo, docs, env, deployment skeleton |
| P1 | Auth and BYOK Key Vault | Sign in, paste key, key encrypted and validated |
| P2 | Provider Adapter Contract | One adapter (Google AI Studio: Imagen 4) shipping |
| P3 | Canvas Baseline | React Flow canvas, persistence, basic node set |
| P4 | Node Types and Ports | Text, ref-image, imagen-4, export with type-safe ports |
| P5 | Run Engine | Dispatch, poll, complete, artifact upload, realtime |
| P6 | Stale and Cost | Stale propagation, cost estimate + actual display |
| P7 | Spotlight + UX Polish | Slash picker, "Run from here", branching outputs |
| P8 | Additional Providers | Veo 3, Wan 2.7, Seedance 2.0, Flux 1.1 Pro |
| P9 | Internal Usage | Vira ships at least one real client deliverable through ESFlows AI |
| P10 | Multiplayer (Phase 2) | Hocuspocus on VPS, two-user co-edit |
| P11 | Audio + Compositing (Phase 3) | Audio node, ffmpeg compose, BullMQ worker |
| P12 | External Productize (Phase 4) | Stripe billing, multi-tenant hardening, invite alpha |

## 3. P0 — Repository Foundation

Goals:
- Repo exists with planning docs, env example, and deployment skeleton.
- Vercel project linked to repo, deploys on push to `main`.
- Supabase project created (Singapore region preferred for SEA latency).
- Domain `esflows.ai` registered or alternative chosen.

Tasks:
- [ ] `git init` and push to private GitHub repo.
- [ ] Add `package.json`, `pnpm-workspace.yaml` (single app for now), `tsconfig.json`, `next.config.ts`, `.gitignore`, `.env.example`.
- [ ] Add docs folder (this folder, already exists).
- [ ] Add README, LICENSE (decision pending — see ADR), CONTRIBUTING (defer to Phase 4).
- [ ] Set up Vercel project, link repo, configure env vars.
- [ ] Set up Supabase project. Capture URL, anon key, service role key in Vercel env.
- [ ] Generate `MASTER_ENCRYPTION_KEY` (32 random bytes base64) and store in Vercel env.
- [ ] Buy `esflows.ai` (or alt) domain.
- [ ] Wire DNS to Vercel.

Exit criteria: empty Next.js app deploys at the chosen domain. Health check route returns 200.

## 4. P1 — Auth and BYOK Key Vault

Goals:
- Users can sign up and sign in with email/password via Supabase Auth.
- Settings page lets a user paste an API key, validate it, and save it encrypted.
- The encrypted key round-trips through encrypt → store → fetch → decrypt → use against the provider.

Tasks:
- [ ] Add Supabase JS clients (browser, server, service-role).
- [ ] Build sign-up, sign-in, sign-out, password reset flows.
- [ ] Create Postgres tables: `profiles`, `workspaces`, `workspace_members`, `provider_keys`.
- [ ] Add RLS policies for all tables.
- [ ] Implement crypto helpers: `encryptKey`, `decryptKey`, `wrapDek`, `unwrapDek`, `fingerprint`.
- [ ] Crypto unit tests: round-trip, tampered ciphertext detection, wrong master key fails.
- [ ] Build settings page with `Provider Keys` section showing supported providers.
- [ ] tRPC router `keys`: `list` (returns fingerprint and timestamps only), `upsert`, `delete`.
- [ ] Validation flow: on `upsert`, call `ProviderAdapter.validateKey` before storing.
- [ ] Workspace bootstrap: every new user gets one default workspace.

Exit criteria: Vira can sign up, paste a Google AI Studio key, see "Saved · last validated 30s ago", and the row in `provider_keys` is encrypted (manual SQL inspection).

## 5. P2 — Provider Adapter Contract

Goals:
- The `ProviderAdapter` contract is defined and documented.
- One adapter (Google AI Studio: Imagen 4) is fully implemented.
- Adapter conformance tests pass against a mock server.

Tasks:
- [ ] Write `src/providers/contract.ts` with `ProviderAdapter` interface and supporting types.
- [ ] Write `src/providers/google.ts` implementing the contract for Imagen 4.
- [ ] Write `src/pricing/google.ts` versioned pricing table.
- [ ] Write conformance test suite that any adapter must pass.
- [ ] Run conformance suite against the Google adapter.
- [ ] Document the adapter contract in `src/providers/README.md`.

Exit criteria: `pnpm test` runs the conformance suite green for Google. A second engineer (or an LLM) could read the contract doc and produce a stub adapter for another provider.

## 6. P3 — Canvas Baseline

Goals:
- A canvas page renders, persists to Postgres, and reloads.
- Adding, removing, moving nodes works.
- Connecting and disconnecting nodes works (without type checks yet).

Tasks:
- [ ] Add React Flow v12 with the default node renderer.
- [ ] Build canvas page route `app/(app)/canvas/[id]/page.tsx`.
- [ ] tRPC `canvas`: `create`, `list`, `getState`, `saveState` (debounced 500 ms).
- [ ] Postgres table `canvases` and `canvas_state`.
- [ ] Zustand store for selection, hover, drag.
- [ ] Persist node and edge changes with optimistic update + tRPC reconcile.

Exit criteria: Vira can create a canvas, drag two default nodes, connect them, refresh the page, and see the same state.

## 7. P4 — Node Types and Ports

Goals:
- Custom node components for `text`, `ref-image-upload`, `imagen-4`, `export`.
- Ports are typed; invalid connections rejected at drag time.
- Each node has a configuration panel.

Tasks:
- [ ] Define node type registry (id → component, default params, port spec).
- [ ] Build `text` node component with multiline textarea.
- [ ] Build `ref-image-upload` node with file input, upload to Supabase Storage.
- [ ] Build `imagen-4` node with model params (size, count, seed) and a Run button.
- [ ] Build `export` node with format selector and download button (disabled until artifact present).
- [ ] Add port type metadata (`text`, `image`, `video`, `audio`).
- [ ] Override React Flow `isValidConnection` to enforce types.
- [ ] Add a sidebar palette listing all node types.

Exit criteria: Vira can build a `text → imagen-4 → export` chain, where dragging from a text-output to a video-input is rejected with a visible reason.

## 8. P5 — Run Engine

Goals:
- Click Run on a node → run record created → adapter dispatched → status polled → artifact uploaded → node renders artifact.
- Realtime push works for status changes.
- Cancellation works.

Tasks:
- [ ] Postgres tables `runs`, `artifacts`. RLS policies.
- [ ] tRPC `runs`: `dispatch`, `poll`, `cancel`, `listForCanvas`.
- [ ] Server-side run dispatch: validate ownership, decrypt key, call adapter, insert run row.
- [ ] Server-side poll route: call `pollStatus`, on completed download outputs and upload to Storage, update run row.
- [ ] Client-side: subscribe to Supabase Realtime channel for the canvas's runs.
- [ ] Client-side: imagen-4 node renders queued / running / progress / completed / failed visual states.
- [ ] Cancel button on running node.
- [ ] Failure surface: error message rendered in the node footer.

Exit criteria: Vira clicks Run, sees status changes within 500 ms, and the generated image renders inside the imagen-4 node when complete. Cost field is populated.

## 9. P6 — Stale and Cost

Goals:
- Editing a node marks downstream nodes stale.
- Estimated cost shows on every node as soon as inputs are connected.
- Actual cost shows on the run after completion.

Tasks:
- [ ] Add `is_stale` flag on node-level state in `canvas_state`.
- [ ] On node param edit, propagate stale forward through the graph.
- [ ] Visual treatment: stale nodes get an orange border and a stale chip.
- [ ] Estimated cost computed via `ProviderAdapter.estimateCost` on connection or param change.
- [ ] Actual cost taken from the run record on completion.
- [ ] A small panel on the canvas footer summing canvas cost.

Exit criteria: changing a prompt in the text node turns the imagen-4 and export nodes orange. Cost summary updates correctly.

## 10. P7 — Spotlight and UX Polish

Goals:
- `/` opens spotlight to add nodes.
- "Run from here" propagates partial execution.
- Branching outputs let one source feed multiple downstream nodes.

Tasks:
- [ ] Spotlight component (`cmdk`-based) listing all node types with filter.
- [ ] Keyboard shortcut: `/` opens spotlight at cursor.
- [ ] Spotlight selection creates the chosen node, optionally connecting to the focused port.
- [ ] "Run from here" command: dispatches runs for a node and all stale downstream nodes in topological order.
- [ ] React Flow already supports multi-edge from one source; ensure UI reads cleanly.

Exit criteria: Vira navigates the canvas without touching the sidebar palette. "Run from here" runs the imagen + export chain in one click.

## 11. P8 — Additional Providers

Goals:
- Veo 3 (Google), Wan 2.7 (Alibaba), Seedance 2.0 (BytePlus), Flux 1.1 Pro (Replicate) all wired.
- Each adapter passes the conformance suite.
- Each provider's pricing table version is logged on the run record.

Tasks:
- [ ] Implement `src/providers/google.ts` Veo 3 model entries.
- [ ] Implement `src/providers/alibaba.ts` for Wan 2.7.
- [ ] Implement `src/providers/byteplus.ts` for Seedance 2.0.
- [ ] Implement `src/providers/replicate.ts` for Flux 1.1 Pro.
- [ ] Pricing tables for each provider.
- [ ] Conformance tests against each adapter (live API where possible, otherwise mocked).
- [ ] Add corresponding node types: `veo-3`, `wan-27`, `seedance-20`, `flux-11-pro`.

Exit criteria: each provider can run a real generation using a real key in development. Conformance suite passes for all four.

## 12. P9 — Internal Usage

Goals:
- Vira uses ESFlows AI on at least one real client deliverable.
- A retro identifies what is missing for daily use.

Tasks:
- [ ] Vira picks one real upcoming deliverable.
- [ ] Build the workflow in ESFlows AI.
- [ ] Ship the deliverable.
- [ ] Capture cost data: ESFlows AI cost vs estimated Magnific equivalent.
- [ ] Retro: what was painful, what was great, what is missing.
- [ ] Retro feeds into Phase 2 priority decisions.

Exit criteria: a written retro in `docs/` with concrete next-step priorities. Arya signs off on Phase 2 (or stops the project).

## 13. P10 — Multiplayer (Phase 2)

Goals:
- Hocuspocus on a VPS.
- Yjs CRDT for canvas state.
- Two users co-edit one canvas with presence cursors.

Tasks:
- [ ] Provision VPS (Contabo 4GB or Tencent 4GB; ADR pending).
- [ ] Install Hocuspocus, Node.js LTS, systemd unit.
- [ ] TLS via Caddy or nginx + Let's Encrypt.
- [ ] Subdomain `multiplayer.esflows.ai` pointing at the VPS.
- [ ] Hocuspocus auth: validate Supabase JWT on connection.
- [ ] Migrate canvas state to Yjs document; periodic snapshot to Postgres.
- [ ] Client side: Yjs provider hooked to Hocuspocus.
- [ ] Presence cursors (other users' cursors visible on the canvas).

Exit criteria: Vira and a second user co-edit a canvas, both see each other's cursors and edits, no state corruption after 30 minutes of mixed editing.

## 14. P11 — Audio + Compositing (Phase 3)

Goals:
- Audio-gen node calls a TTS provider (e.g., ElevenLabs or Cartesia, BYOK).
- Compose node enqueues a BullMQ job; worker runs ffmpeg on the VPS.
- Output video appears in the canvas.

Tasks:
- [ ] Upgrade VPS to 8GB or split to a second box (ADR pending).
- [ ] Install Redis (loopback bind only).
- [ ] Worker process: BullMQ consumer, ffmpeg static binary, Supabase service-role key for storage uploads.
- [ ] tRPC `runs.dispatch` for audio and compose enqueues a BullMQ job instead of calling provider directly.
- [ ] Worker emits status via Supabase Realtime.
- [ ] Audio node: ElevenLabs or Cartesia adapter (BYOK).
- [ ] Compose node: ffmpeg pipeline (image+audio → video).

Exit criteria: end-to-end image + audio → composed video works, served from Supabase Storage.

## 15. P12 — External Productize (Phase 4)

Goals:
- Five external agencies invited.
- Stripe per-seat billing.
- Multi-tenant hardening.
- Storage migrated to R2 if egress cost demands.

Tasks:
- [ ] Stripe integration: products, prices, webhook handler.
- [ ] `subscriptions` and `seats` tables.
- [ ] Workspace seat enforcement on auth callbacks.
- [ ] Onboarding wizard: paste keys for each provider in 4-step flow.
- [ ] Audit log per workspace.
- [ ] Tighter RLS policies for cross-tenant isolation; add penetration tests.
- [ ] Storage backend abstraction; opt into R2 via config flag.
- [ ] Privacy and ToS pages, provider attribution disclosure, AI provenance metadata if required.

Exit criteria: five external invites accepted, at least three actively using ESFlows AI weekly within 30 days.

## 16. Suggested Sprint Order

Phase 1 sprints (12 weeks total):
- Sprint 1 (week 1): P0 + P1 (repo, deploy skeleton, auth, key vault)
- Sprint 2 (week 2): P2 + P3 (Google adapter, canvas baseline)
- Sprint 3 (week 3): P4 + P5 starts (node types, ports, run dispatch)
- Sprint 4 (week 4): P5 finish + P6 (run polling, realtime, stale, cost). **Phase 1 demo gate.**
- Sprint 5 (week 5–6): P7 (spotlight, run from here)
- Sprint 6 (week 7–9): P8 (additional providers)
- Sprint 7 (week 10–12): P9 (internal usage + retro). **Phase 1 complete gate.**

Phase 2 (month 5): P10. Phase 3 (month 6): P11. Phase 4 (month 6+): P12.

## 17. Implementation Rules

- No code is merged without an updated decision log if it changes architecture.
- No new dependency is added without a one-line justification in the PR.
- No provider key is logged, ever. Lint rule + tests must catch this.
- No production deploy on Friday afternoons.
- Every PR includes the affected FRD-IDs in the description.
- When a feature is built, update the FRD priority annotations to reflect actual landed state.
- Stop and ask Arya if the architecture must change. Do not silently re-architect.
