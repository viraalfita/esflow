# Glossary

## Adapter

See **Provider Adapter**.

## Artifact

A generated output (image, video, audio file) produced by a run, stored in Supabase Storage and referenced by an `artifacts` row.

## BYOK (Bring Your Own Key)

The product model where each user supplies their own API keys for every supported AI provider. The app owner does not pay for any AI generation. ESFlows AI is BYOK from Phase 1.

## Canvas

A user-owned visual workspace containing nodes and connections. One canvas equals one workflow. Each canvas belongs to a workspace.

## Cost Ledger

A canvas-level (and later workspace-level) view that aggregates run costs by provider, model, and time period. Used for client billing and ROI analysis.

## DEK (Data Encryption Key)

The per-key AES key used to encrypt one BYOK API key. The DEK is itself wrapped by the master key. See `14_SECURITY_THREAT_MODEL.md`.

## Envelope Encryption

The pattern of encrypting data with a per-record key (the DEK) and then encrypting that DEK with a master key. Allows master-key rotation without re-encrypting all ciphertext.

## ESFlows AI

The product. A self-hosted, node-based AI creative canvas with BYOK from Phase 1. Domain: `esflows.ai`.

## Fingerprint

A short hash prefix (sha256-derived) of a stored BYOK key, displayed in the UI so the user can identify which key is currently saved without revealing the key itself.

## Hocuspocus

A self-hosted, open-source server for Yjs CRDT synchronization. Used in Phase 2 for live multi-user canvas editing. Runs as a Node.js process on a VPS.

## Master Key

The application-level encryption key that wraps all DEKs. Stored only in environment variables on Vercel and on the worker VPS. Rotated by re-wrapping DEKs.

## Multiplayer

Live, simultaneous editing of one canvas by two or more users with conflict-free state merging. Available from Phase 2 via Hocuspocus.

## Node

A box on the canvas that performs one operation. Examples: `text` (holds a prompt), `imagen-4` (generates an image via Google AI Studio), `export` (produces a downloadable file).

## Node Type

The class of a node, identified by an id like `text`, `imagen-4`, `wan-27`. Each type declares its input ports, output ports, and run behavior.

## Normalized Error

The standard error shape `{ providerId, code, message, retryable }` returned by every provider adapter when a provider call fails. Decouples the run engine from provider-specific error formats.

## Port

A typed connection point on a node. Each port is `text`, `image`, `video`, or `audio`. Ports of the same type can be connected; mismatched types are rejected at drag time.

## Pricing Table

A versioned, repo-checked module that maps `(provider, model, params)` to USD cost. Each run record stores the pricing table version it used so historical cost is reproducible.

## Pricing Version

A semver-like string identifying a snapshot of the pricing table. Captured on every run.

## Provider

An external AI service called via API. ESFlows AI Phase 1 supports four: Google AI Studio, Alibaba Model Studio, BytePlus ModelArk, Replicate.

## Provider Adapter

The TypeScript implementation of the `ProviderAdapter` contract for one provider. Lives at `src/providers/<id>.ts`. Adding a new provider means writing one adapter plus its conformance tests.

## Realtime

In ESFlows AI, "realtime" usually refers to Supabase Realtime — the WebSocket-based change-data-capture stream used to push run lifecycle events to the canvas.

## RLS (Row-Level Security)

Postgres feature used to restrict which rows a user can SELECT, UPDATE, or DELETE based on their auth context. ESFlows AI uses RLS on every public table.

## Run

One generation request from one node. A run record carries provider, model, params, pricing version, estimated and actual cost, status, provider task id, and a reference to the resulting artifact(s).

## Run From Here

A canvas action that triggers runs for a chosen node and propagates forward through downstream nodes that are stale, in topological order. Avoids running upstream nodes that are already fresh.

## Spotlight

The slash (`/`) keyboard-triggered picker for adding nodes to the canvas. Filters by node name. Optionally connects the new node to a previously selected port.

## Stale

The state of a node whose inputs have changed since its last successful run. Stale nodes are visually marked (orange) and do not auto-rerun. The user must explicitly Run.

## tRPC

The typed RPC framework used between the Next.js client and Vercel API routes. Provides end-to-end type safety without hand-written REST schemas.

## Type-Safe Port

A port that declares an input/output type and rejects connection attempts that do not match. Implemented via React Flow's `isValidConnection`.

## Workspace

A group of one or more users sharing canvases, runs, and (later) keys. In Phase 1, every user has one default workspace. Phase 4 introduces multi-member workspaces.

## Yjs

The CRDT library that Hocuspocus uses to merge concurrent canvas edits without conflicts. Used from Phase 2 onward.
