# ESFlows AI — Implementation Plan

> Implementation plan untuk membangun ESFlows AI berdasarkan brief PDF.
> Goal: clone Magnific Spaces / ElevenLabs Flows dengan **BYOK (Bring Your Own Key)**, internal-first → productize ke agency.
> Tanggal: 2026-05-08

## Konteks

ESFlows AI = node-based AI creative canvas dengan dua signature:
1. **Bring Your Own Key** — user pasang API key sendiri ke tiap provider, zero AI cost di sisi pemilik app
2. **Multi-provider direct** — bukan aggregator, tapi langsung ke Google AI Studio + Alibaba + BytePlus + Replicate untuk save 15-25% per call

Audience: internal team designer/content creator dulu, productize ke agency setelah validasi (~month 6).

## Tech Stack

### Frontend & Canvas
| Layer | Tools |
|---|---|
| Framework | Next.js 15 + TypeScript |
| Canvas engine | React Flow v12 |
| State (Phase 1) | Zustand + Postgres |
| State (Phase 2) | Hocuspocus self-hosted (CRDT/Yjs) |
| API layer | tRPC |

### Backend
| Layer | Tools | Lokasi |
|---|---|---|
| API | Next.js API Routes + tRPC | Vercel |
| Job queue | BullMQ + Redis | VPS (Phase 3+) |
| Worker | Node.js | VPS (Phase 3+) |
| Multiplayer server | Hocuspocus | VPS (Phase 2+) |

### Data Layer (Supabase managed)
- Database: Postgres + RLS
- Auth: Supabase Auth
- Realtime: Supabase Realtime
- Storage: Supabase Storage → Cloudflare R2 di scale

### AI Providers (Hybrid — Option C dari brief)
- **Google AI Studio** — Imagen 4 + Veo 3 (direct)
- **Alibaba Model Studio** — Wan 2.7 (direct, Singapore region)
- **BytePlus ModelArk** — Seedance 2.0 (direct, Singapore region)
- **Replicate** — Flux 1.1 Pro + scout/fallback untuk model baru

### Observability
- PostHog (analytics) — free tier
- Sentry (error tracking) — free tier

### Yang sengaja DITOLAK
Kubernetes, Docker Swarm, Liveblocks (vendor lock), AWS, self-host Supabase.

---

## Implementation Phases

Tiap phase dibreakdown: **fitur yang ship**, **infra yang jalan**, dan **kenapa spec VPS-nya begitu**.

---

## Phase 1 — Build Core (Week 1-4)

### Fitur yang ship
- BYOK key management (encrypted di DB, settings UI)
- Provider adapter layer (4 provider dengan interface seragam)
- Single-player canvas dengan node generate (image + video)
- UX upgrade: Spotlight `/` picker, Stale marker, "Run from here", Branching outputs
- Per-node cost estimate (lookup pricing table)

### Infra yang jalan
- **Vercel Hobby** — frontend + API routes (submit job + polling tick)
- **Supabase Free** — DB + Auth + Realtime + Storage

### Kenapa belum butuh VPS
Provider AI yang dipilih **semuanya async**:
- Submit ke Google/Replicate/fal/dll → return `task_id` dalam 1-3 detik
- Status check ke `/v1/predictions/{id}` → respond cepat (< 1 detik)
- Generation 30-120 detik **terjadi di server provider**, bukan di server kita

Pattern: client polling tiap 2-3 detik ke API route kita → API route cek status ke provider → return ke client. Tiap invocation cuma butuh 1-3 detik. Vercel function timeout 10s (Hobby default) atau 60s (configurable) **lebih dari cukup**.

State multiplayer? **Belum ada** di Phase 1 — single-player pakai Zustand + Postgres saja. Supabase Realtime handle "live status update" dari server (cukup tanpa Hocuspocus).

### Storage
Supabase Storage Free tier: 1GB. Cukup untuk internal team awal (asumsi user delete output lama secara berkala, atau auto-cleanup > 30 hari).

---

## Phase 2 — Multiplayer (Month 2-3)

### Fitur yang ship
- Hocuspocus + Yjs collaborative editing
- Presence indicator (avatar cursor user lain di canvas)
- Conflict resolution saat simultaneous edit di prompt yang sama
- History merge untuk concurrent operations

### Infra yang jalan
- Vercel Hobby (masih cukup)
- Supabase (Free → Pro saat DB > 500MB)
- **VPS — Hocuspocus dedicated**

### Kenapa BUTUH VPS sekarang
Hocuspocus = **persistent WebSocket server**. Tiga karakteristik yang nggak bisa di Vercel serverless:
1. **Long-lived TCP connection** — WebSocket harus stay open puluhan menit/jam, Vercel function max 5 menit (Pro) / 60s (Hobby)
2. **Connection state in-memory** — Yjs document state harus persist antar message, serverless reset tiap invocation
3. **Pub/sub antar client** — broadcast ke semua connected client di room yang sama, butuh single process yang tahu siapa connected

### Spek VPS Phase 2 — minimum 4GB RAM, 2 vCPU

**Breakdown RAM 4GB:**

| Komponen | Estimasi RAM | Reasoning |
|---|---|---|
| **Hocuspocus Node.js process baseline** | 200-300MB | Node.js runtime + Hocuspocus core + dependencies |
| **Yjs doc state in-memory** | 100MB-500MB | Tiap active document = 100KB-2MB tergantung size canvas. Internal scale: 5-50 active docs simultan = 5-100MB. Add buffer untuk spike |
| **WebSocket connections** | 50-150MB | Tiap connected client ~50-100KB. 10-30 user concurrent = 0.5-3MB, tapi buffer untuk reconnect storm |
| **OS (Linux + systemd)** | 400-500MB | Ubuntu/Debian baseline + monitoring agent ringan |
| **Headroom (spike + GC)** | 1.5-2.5GB | V8 garbage collector butuh ruang, plus buffer untuk traffic spike. Jangan run server di > 70% RAM steady state |

**Total kebutuhan: ~2.5GB peak, tapi pilih 4GB karena:**
- Headroom untuk Phase 3 (tinggal nambah Redis + Worker tanpa upgrade VPS)
- Linux file cache butuh ruang biar I/O cepat
- Spike traffic saat banyak user join bareng

**Kenapa 2 vCPU cukup:**
Hocuspocus **I/O bound**, bukan CPU bound. Workload-nya:
- Receive WebSocket message (network I/O)
- Apply Yjs update (sangat ringan, < 1ms)
- Broadcast ke client lain (network I/O)
- Periodic save ke disk (disk I/O)

CPU usage typical < 10% di 2 vCPU. CPU baru jadi bottleneck kalau > 100 concurrent user di banyak room. Untuk internal team, 2 vCPU lebih dari cukup.

**Kenapa 40GB SSD cukup:**
- OS + Node ecosystem: ~5-8GB
- Yjs persistence ke disk: MB-scale (compact binary format)
- Logs: 1-2GB (rotate weekly)
- Buffer: ~25GB headroom

### Alternatif tanpa VPS
**Liveblocks managed** — handle multiplayer infra di sisi mereka. Trade-off:
- Plus: zero ops, langsung jalan, scaling otomatis
- Minus: vendor subscription, anti-ethos brief PDF yang prefer self-host

---

## Phase 3 — Audio + Server Compositing + Queue (Month 3-4)

### Fitur yang ship
- Audio node (text-to-speech, voice generation via ElevenLabs/Cartesia)
- Server-side ffmpeg untuk compositing audio + video multi-track
- Job queue (BullMQ + Redis) untuk handle concurrency banyak user
- Migrate storage ke Cloudflare R2 (kalau egress Supabase mahal)

### Infra yang jalan
- **Vercel Pro** — function timeout 300s (5 menit), invocation limit naik
- **Supabase Pro** — DB > 500MB
- **VPS upgrade** — Hocuspocus + Redis + BullMQ Worker + ffmpeg

### Kenapa upgrade VPS dari Phase 2

Tambah 3 komponen baru di box yang sama:

1. **Redis** — store BullMQ job queue + cache pricing table + pub/sub
2. **BullMQ Worker (Node.js)** — process job async (audio gen, video compositing, batch export)
3. **ffmpeg subprocess** — encoding/compositing yang nggak muat di browser ffmpeg.wasm (limit ~2GB browser memory)

### Spek VPS Phase 3 — minimum 8GB RAM, 4 vCPU

**Breakdown RAM 8GB:**

| Komponen | Estimasi RAM | Reasoning |
|---|---|---|
| **Hocuspocus** | 500MB-1GB | Naik dari Phase 2 karena lebih banyak user/doc |
| **Redis** | 500MB-1GB | Queue jobs + cached data. Tiap job ~5-50KB (URL + params). 1000 active jobs = 5-50MB, tapi Redis butuh baseline ~50MB + buffer untuk pub/sub channels + key expiration tracking |
| **BullMQ Worker (Node.js)** | 800MB-1.2GB | Worker process baseline 300-400MB, plus heap untuk concurrent job handling |
| **ffmpeg subprocess (peak)** | 1.5-3GB | Per concurrent encoding job: video < 30s pakai 500MB-1GB, video panjang/multi-track 1.5-3GB. Asumsi 1-2 concurrent encode |
| **OS** | 500MB | Linux + monitoring |
| **Headroom** | 1-2GB | GC, file cache, spike |

**Total kebutuhan steady state: ~5-6GB. Pilih 8GB karena ffmpeg spike bisa nelan 3GB tiba-tiba** — kalau RAM cuma 6GB, OS bakal mulai swap, latency hancur.

**Kenapa 4 vCPU jadi penting di Phase 3:**

Phase 2 cukup 2 vCPU karena semua I/O bound. Phase 3 ada **ffmpeg yang CPU intensive**:
- Video encoding pakai 100% 1-2 core saat aktif
- Audio mixing pakai ~50% 1 core
- Tanpa CPU dedicated, Hocuspocus message passing jadi tersendat saat ffmpeg jalan = bad UX multiplayer

Pembagian 4 vCPU:
- 2 vCPU untuk ffmpeg (kalau jalan parallel)
- 1 vCPU untuk Hocuspocus + Redis (I/O ringan)
- 1 vCPU untuk Worker + OS

**Kenapa 50-80GB SSD:**
- Phase 2 baseline: ~10GB
- **Temp video files saat processing**: tiap job download input video (10-100MB) + generate output (10-200MB), stored sementara. Concurrent 2 job = 200-600MB temp
- Redis persistence (RDB/AOF): 100MB-1GB
- Logs Worker (job history): 5-10GB over weeks
- Buffer untuk Redis growth + log rotation

### Alternatif: split ffmpeg ke serverless
Kalau nggak mau VPS gede, ffmpeg bisa di:
- AWS Lambda dengan ffmpeg layer (max 15 menit, 10GB memory)
- Modal.com / Banana.dev (per-second billing)

Trade-off: lebih kompleks ops (multi-cloud), tapi VPS bisa stay 4GB.

---

## Phase 4 — Productize External (Month 6+)

### Fitur yang ship
- Open private beta ke 5 friendly agencies
- Stripe billing + subscription tier
- Multi-tenant strict (workspace isolation, RLS rewrite untuk external user)
- Audit log per workspace
- Quota / rate limiting per user
- Onboarding flow (sign up, BYOK setup wizard, sample workflow)

### Infra yang jalan
- Vercel Pro
- Supabase Pro (atau Team kalau butuh dedicated DB)
- **VPS arsitektur split atau scale-up**
- Cloudflare R2 (storage)
- Stripe + webhook handler
- Sentry Team + PostHog Growth

### Kenapa harus mikir ulang VPS arsitektur

Di Phase 3, semua jalan di 1 VPS. Risk di Phase 4:
1. **Single point of failure** — 1 VPS down = multiplayer mati + queue mati + processing mati. External user nggak terima downtime serampangan
2. **Resource contention** — saat ffmpeg spike 3GB, Hocuspocus latency naik = collab user kerasa lag
3. **Scaling limits** — 8GB cuma muat 50-100 concurrent multiplayer user dengan margin, butuh 16GB+ untuk skala paying user

Dua opsi:

### Opsi A — Vertical scale (single VPS, lebih gede)

**Spec: 16GB RAM, 6-8 vCPU, 100-200GB SSD**

**Breakdown RAM 16GB:**

| Komponen | RAM | Reasoning |
|---|---|---|
| **Hocuspocus** | 2-3GB | 100+ concurrent user, banyak room aktif |
| **Redis** | 1.5-2GB | Queue depth lebih tinggi, lebih banyak cache |
| **2-3 Worker processes parallel** | 2.5-3.5GB | Multiple worker biar concurrent job nggak antre lama |
| **ffmpeg buffer (3-5 concurrent encode)** | 6-8GB | Peak saat banyak user export bareng |
| **OS + headroom** | 2GB | |

**CPU 6-8 vCPU** karena ffmpeg parallel butuh dedicated core per job + Hocuspocus jangan terganggu.

Pro: simpler ops (1 box doang).
Con: single point of failure tetep ada, scaling hit ceiling sekitar 200-300 user.

### Opsi B — Horizontal split (2 VPS)

**VPS 1: Hocuspocus dedicated (4-8GB RAM, 2-4 vCPU)**

| Komponen | RAM |
|---|---|
| Hocuspocus | 1-3GB |
| OS + headroom | 1-2GB |
| **Total** | 4-8GB |

Multiplayer realtime di-isolasi. Kalau Worker box down, multiplayer tetep jalan (cuma processing mati).

**VPS 2: Worker + Redis + ffmpeg (8-16GB RAM, 4-8 vCPU)**

| Komponen | RAM |
|---|---|
| Redis | 1-2GB |
| Worker processes | 2-4GB |
| ffmpeg buffer | 6-10GB |
| OS + headroom | 2GB |
| **Total** | 8-16GB |

Pro: resilient (1 box mati nggak total mati), bisa scale individual layer sesuai bottleneck.
Con: 2x ops complexity (deploy, monitor, secure 2 box), latency antar service meningkat (intra-DC harusnya < 1ms tapi tetep ada).

### Storage Phase 4
Migrate dari Supabase Storage ke **Cloudflare R2**:
- Egress R2 gratis (Supabase Storage charge bandwidth)
- Per-GB storage R2 lebih murah daripada Supabase
- Urgensi muncul saat user generate banyak video → bandwidth jadi cost driver

---

## Rekap VPS per Phase

| Phase | VPS? | RAM minimum | vCPU | SSD | Komponen utama |
|---|---|---|---|---|---|
| **1** | ❌ tidak | — | — | — | All di Vercel + Supabase |
| **2** | ✅ ya | **4GB** | 2 | 40GB | Hocuspocus saja |
| **3** | ✅ upgrade | **8GB** | 4 | 50-80GB | + Redis + Worker + ffmpeg |
| **4A** | ✅ scale up | **16GB** | 6-8 | 100-200GB | Single box, all-in |
| **4B** | ✅ split 2 box | **4-8GB** + **8-16GB** | 2-4 + 4-8 | 40GB + 80GB | Hocuspocus dedicated + Worker dedicated |

### Prinsip pemilihan spec

**RAM** = jumlahin baseline tiap komponen + spike buffer **minimal 30%**. Jangan jalan di > 70% RAM steady state — Linux butuh file cache, Node V8 butuh GC headroom, dan spike traffic harus bisa di-absorb tanpa swap.

**vCPU** = ditentukan oleh **CPU-intensive component**:
- Tanpa ffmpeg: 2 vCPU enough (semua I/O bound)
- Dengan ffmpeg: minimal 4 vCPU (1-2 untuk encode, sisanya untuk service lain)
- Parallel encoding: 6-8 vCPU
- AI generation **bukan** CPU-bound di sisi kita (di-outsource ke provider) — jadi nggak butuh CPU gede karena itu

**SSD** = OS baseline + log retention + temp processing files + persistence buffer. Phase 3+ banyak butuh ruang temp untuk ffmpeg.

---

## Decision Points

**Sebelum mulai Phase 1:**
- Confirm BYOK strategy (pure BYOK semua provider, bukan hybrid)
- Pilih provider pertama yang adapter-nya dibangun (Google + Replicate + fal direkomendasi)

**Sebelum Phase 2:**
- Decide: Hocuspocus self-hosted vs Liveblocks managed
- Pilih VPS provider (Hetzner/Contabo/Tencent/DigitalOcean)
- Multiplayer beneran dibutuhin? Atau cukup Supabase Realtime untuk "lihat status live"?

**Sebelum Phase 3:**
- ffmpeg compositing beneran dibutuhin server-side, atau ffmpeg.wasm browser cukup?
- Pilih queue strategy: BullMQ + Redis di VPS, atau serverless queue (Inngest, Trigger.dev, AWS SQS)?

**Sebelum Phase 4:**
- Validasi paying user / agency interest beneran ada
- Pilih architecture: vertical scale 1 VPS atau split 2 VPS
- Storage migration ke R2 (kapan triggernya?)

---

## Saran Realistic

Build incremental, jangan all-in dari Week 0:

1. **Phase 1 cukup dulu** untuk validate thesis BYOK + UX. Tanpa VPS = ops simple, focus ke fitur
2. **Naik Phase 2** cuma kalau user beneran request multiplayer
3. **Phase 3** kalau audio/server compositing jadi blocker
4. **Phase 4** tunda sampai signal pasti (agency mau bayar, internal team scale-up)

Brief PDF nge-spec VPS dari Phase 1 — itu over-engineered untuk launch awal. Setiap phase tambah infra **on demand**, bukan upfront.
