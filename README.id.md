# RankHub: Platform Papan Peringkat & Lelang Prioritas Universal

<p>
  <a href="./README.md">English</a> · <strong>Bahasa Indonesia</strong>
</p>

<p>
  <a href="https://rankhub-alpha.vercel.app"><img src="https://img.shields.io/badge/Demo%20Langsung-rankhub--alpha.vercel.app-0F172A?logo=vercel&logoColor=white" alt="Live Demo" /></a>
  <a href="https://github.com/Mufath/rankhub/actions/workflows/ci.yml"><img src="https://github.com/Mufath/rankhub/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Next.js-App%20Router-black?logo=next.js&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL%20%26%20Realtime-3ECF8E?logo=supabase&logoColor=white" alt="Supabase" />
</p>

**RankHub** adalah platform papan peringkat (*leaderboard*) dan lelang prioritas modular berbasis **Next.js App Router, React 19, Tailwind CSS v4, TypeScript, Framer Motion, dan Supabase** yang siap di-deploy secara instan ke **Vercel**.

Platform ini dapat digunakan untuk berbagai skenario:
1. **Lelang Urutan Bot SubSecond Priority Queue:** Menentukan urutan antrean eksekusi milidetik berdasarkan penawaran tertinggi yang sudah lunas (*verified*).
2. **Turnamen & Speedrun Pemrograman:** Pengurutan waktu eksekusi tersingkat (*lowest first / ms latency*).
3. **Papan Peringkat Universal:** Voting, lelang proyek, antrean audit VIP, dan kompetisi publik.

---

## Fitur Utama

- **Universal Multi-Board:** Kelola banyak papan peringkat independen dengan urutan **Highest First (`DESC`)** / **Lowest First (`ASC`)**, format skor **Rupiah (`Rp`)**, **Milidetik (`ms`)**, atau angka murni, status (`ACTIVE`, `LOCKED`, `ARCHIVED`), **Live Countdown Timer**, dan visibilitas `PUBLIC` / `UNLISTED`.
- **Podium Top 3 Interaktif:** Podium animasi Gold (`#1`), Silver (`#2`), dan Bronze (`#3`) lengkap dengan efek selebrasi confetti.
- **Tabel Peringkat Responsif:** Filter status instan (`Semua`, `Verified`, `Pending`), pencarian cepat, **Privacy Masking** otomatis untuk NIM/identitas (`211201****0088`), dan tombol salin satu klik.
- **Panel Admin Terproteksi (`/admin`):** Dilindungi `ADMIN_SECRET` / PIN untuk manajemen papan, penguncian lelang, verifikasi pembayaran, dan pengelolaan peserta.
- **Ekspor Data & API Integrasi Bot:** Ekspor ke **JSON** / **CSV**, serta endpoint `/api/boards/[slug]/ranks?format=queue` (CORS enabled) siap konsumsi oleh **Cloudflare Worker** atau bot SubSecond.

---

## Arsitektur

**RankHub** dibangun di atas **Next.js App Router** (region Vercel `sin1`). Halaman publik berlangganan pembaruan langsung lewat Server-Sent Events (`/api/boards/[slug]/live`) melalui `realtimeHub`, sementara penawaran dan aksi admin diproses oleh `src/app/api/boards/*`, logika *anti-sniping soft-close* (`src/lib/anti-sniping.ts`), dan webhook bertanda tangan HMAC (`src/lib/webhooks.ts`). Semua akses data melewati adapter `src/lib/storage.ts` menuju **Supabase PostgreSQL** (`boards`, `participants`, `bid_history`, `webhooks`) dengan fallback JSON lokal saat offline.

Buka peta interaktif pan/zoom (Overview L1, Alur Bid Live L2, dan Skema ER Database L3): **[Interactive Architecture Diagram Explorer](./docs/architecture-diagram.html)**.

```mermaid
flowchart TB
  actor_viewer(("Viewer / Bidder"))
  actor_admin(("Admin"))

  subgraph layer_client ["Next.js App Router UI"]
    home_ui["Directory Page (src/app/page.tsx)"]
    public_ui["Leaderboard Page (src/app/board)"]
    admin_ui["Admin Console (src/app/admin)"]
    shared_ui["UI Components (src/components)"]
  end

  subgraph layer_api ["API Routes & Auth Guard"]
    auth_api["Auth Guard (src/lib/auth.ts)"]
    boards_api["Boards API (api/boards)"]
    participants_api["Bids API (participants/route.ts)"]
    ranks_api["Queue API (ranks/route.ts)"]
    sse_api["Live Stream (live/route.ts)"]
  end

  subgraph layer_domain ["Domain Services & Adapters"]
    storage_lib["Storage Adapter (src/lib/storage.ts)"]
    anti_snipe["Anti-Sniping (anti-sniping.ts)"]
    realtime_hub["SSE Hub (realtime-hub.ts)"]
    webhook_lib["Webhook Sender (webhooks.ts)"]
  end

  subgraph layer_data ["Persistence Layer"]
    supabase_db[("Supabase PG (schema.sql)")]
    local_cache[("JSON Fallback (.data / /tmp)")]
  end

  subgraph layer_infra ["CI & Deploy"]
    ci_cfg["CI & Vercel (ci.yml, vercel.json)"]
  end

  bot_ext["SubSecond Worker / Bots"]
  webhook_ext["Discord / HTTP Webhooks"]

  actor_viewer -->|"Views & bids"| home_ui
  actor_viewer -->|"Opens slug"| public_ui
  actor_admin -->|"Manages boards"| admin_ui
  home_ui -.->|"Renders"| shared_ui
  public_ui -.->|"Renders"| shared_ui
  shared_ui -->|"SSE subscribe"| sse_api
  shared_ui -->|"POST bid"| participants_api
  admin_ui -->|"Login secret"| auth_api
  admin_ui -->|"CRUD boards"| boards_api
  admin_ui -->|"Verify & edit"| participants_api
  boards_api -.->|"Checks auth"| auth_api
  participants_api -.->|"Checks auth"| auth_api
  ranks_api -.->|"Checks auth"| auth_api
  bot_ext -->|"GET queue (CORS)"| ranks_api
  boards_api -->|"Reads / writes"| storage_lib
  participants_api -->|"Saves & audits"| storage_lib
  ranks_api -->|"Reads ranks"| storage_lib
  sse_api -->|"Initial load"| storage_lib
  sse_api -->|"Subscribes"| realtime_hub
  participants_api -.->|"Soft-close check"| anti_snipe
  participants_api -->|"Broadcasts live"| realtime_hub
  boards_api -->|"Broadcasts update"| realtime_hub
  participants_api -.->|"Dispatches event"| webhook_lib
  boards_api -.->|"Status event"| webhook_lib
  storage_lib -->|"Primary DB"| supabase_db
  storage_lib -.->|"Offline fallback"| local_cache
  webhook_lib -.->|"Signed POST"| webhook_ext

  click home_ui "https://github.com/Mufath/rankhub/blob/main/src/app/page.tsx" "Open home page"
  click public_ui "https://github.com/Mufath/rankhub/tree/main/src/app/board" "Open board pages"
  click admin_ui "https://github.com/Mufath/rankhub/tree/main/src/app/admin" "Open admin console"
  click shared_ui "https://github.com/Mufath/rankhub/tree/main/src/components" "Open UI components"
  click auth_api "https://github.com/Mufath/rankhub/blob/main/src/lib/auth.ts" "Open auth guard"
  click boards_api "https://github.com/Mufath/rankhub/tree/main/src/app/api/boards" "Open boards API"
  click participants_api "https://github.com/Mufath/rankhub/tree/main/src/app/api/boards" "Open bids API folder"
  click ranks_api "https://github.com/Mufath/rankhub/tree/main/src/app/api/boards" "Open queue API folder"
  click sse_api "https://github.com/Mufath/rankhub/tree/main/src/app/api/boards" "Open SSE route folder"
  click storage_lib "https://github.com/Mufath/rankhub/blob/main/src/lib/storage.ts" "Open storage adapter"
  click anti_snipe "https://github.com/Mufath/rankhub/blob/main/src/lib/anti-sniping.ts" "Open anti-sniping logic"
  click realtime_hub "https://github.com/Mufath/rankhub/blob/main/src/lib/realtime-hub.ts" "Open SSE hub"
  click webhook_lib "https://github.com/Mufath/rankhub/blob/main/src/lib/webhooks.ts" "Open webhook sender"
  click supabase_db "https://github.com/Mufath/rankhub/blob/main/supabase/schema.sql" "Open database schema"
  click local_cache "https://github.com/Mufath/rankhub/blob/main/src/lib/seed-data.ts" "Open local seed fallback"
  click ci_cfg "https://github.com/Mufath/rankhub/blob/main/.github/workflows/ci.yml" "Open CI workflow"

  classDef client fill:#E0F2FE,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
  classDef backend fill:#E0E7FF,stroke:#4F46E5,stroke-width:1.5px,color:#1E1B4B
  classDef data fill:#DCFCE7,stroke:#16A34A,stroke-width:1.5px,color:#14532D
  classDef external fill:#FEF3C7,stroke:#D97706,stroke-width:1.5px,color:#78350F
  classDef security fill:#FFE4E6,stroke:#E11D48,stroke-width:1.5px,color:#881337
  classDef infra fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A

  class actor_viewer,actor_admin,home_ui,public_ui,admin_ui,shared_ui client
  class auth_api security
  class boards_api,participants_api,ranks_api,sse_api,storage_lib,anti_snipe,realtime_hub,webhook_lib backend
  class supabase_db,local_cache data
  class ci_cfg infra
  class bot_ext,webhook_ext external
```

*Legenda warna: Biru langit = Client/Actor, Rose = Keamanan/Auth, Biru = API/Domain, Hijau = Data/Storage, Amber = Layanan Eksternal, Abu-abu = CI/Infra.*

### Peta Komponen ke Path

| Komponen | Layer | Path Repo | Peran |
| :--- | :--- | :--- | :--- |
| Directory & Board UI | Client | [`src/app/page.tsx`](https://github.com/Mufath/rankhub/blob/main/src/app/page.tsx), [`src/app/board`](https://github.com/Mufath/rankhub/tree/main/src/app/board) | Halaman utama dan rute dinamis `[slug]` leaderboard |
| Admin Console | Client | [`src/app/admin`](https://github.com/Mufath/rankhub/tree/main/src/app/admin) | Panel terproteksi untuk CRUD papan, verifikasi peserta, dan ekspor |
| UI Components | Client | [`src/components`](https://github.com/Mufath/rankhub/tree/main/src/components) | `RankHubLeaderboard` (SSE client), `Podium`, `SubmitBidModal`, `ExportModal` |
| Auth Guard | Security | [`src/lib/auth.ts`](https://github.com/Mufath/rankhub/blob/main/src/lib/auth.ts), [`src/app/api/auth/route.ts`](https://github.com/Mufath/rankhub/blob/main/src/app/api/auth/route.ts) | Verifikasi `ADMIN_SECRET` via Bearer, header API key, cookie, atau query |
| Boards / Bids / Queue / SSE API | Backend | [`src/app/api/boards`](https://github.com/Mufath/rankhub/tree/main/src/app/api/boards) | CRUD, `participants/route.ts`, CORS `ranks/route.ts`, SSE `live/route.ts` |
| Storage Adapter | Backend | [`src/lib/storage.ts`](https://github.com/Mufath/rankhub/blob/main/src/lib/storage.ts) | Pemetaan Supabase, pencatatan `bid_history`, dan fallback JSON lokal |
| Anti-Sniping Engine | Backend | [`src/lib/anti-sniping.ts`](https://github.com/Mufath/rankhub/blob/main/src/lib/anti-sniping.ts) | Perpanjangan deadline otomatis saat ada penawaran di menit akhir |
| SSE Hub | Backend | [`src/lib/realtime-hub.ts`](https://github.com/Mufath/rankhub/blob/main/src/lib/realtime-hub.ts) | Registry pub/sub in-memory untuk event papan, peringkat, dan outbid |
| Webhook Sender | Backend | [`src/lib/webhooks.ts`](https://github.com/Mufath/rankhub/blob/main/src/lib/webhooks.ts) | Pengiriman webhook HMAC-SHA256 dan format embed Discord |
| Supabase Schema | Data | [`supabase/schema.sql`](https://github.com/Mufath/rankhub/blob/main/supabase/schema.sql) | Tabel `boards`, `participants`, `bid_history`, `webhooks`, trigger, publikasi realtime |
| JSON Fallback & Seed | Data | [`src/lib/seed-data.ts`](https://github.com/Mufath/rankhub/blob/main/src/lib/seed-data.ts) | Data seed offline yang dicerminkan ke `.data/rankhub-store.json` atau `/tmp` |
| CI & Deployment | Infra | [`.github/workflows/ci.yml`](https://github.com/Mufath/rankhub/blob/main/.github/workflows/ci.yml), [`vercel.json`](https://github.com/Mufath/rankhub/blob/main/vercel.json) | Gate CI TypeScript dan konfigurasi region Vercel `sin1` |

---

## Integrasi Eksternal (Cloudflare Worker / SubSecond Bot)

| Parameter | Default | Keterangan |
| :--- | :--- | :--- |
| `format` | `standard` | Setel `format=queue` untuk format array ringkas bot SubSecond |
| `status` | `VERIFIED` | Filter status (`VERIFIED`, `PENDING`, atau `ALL`) |
| `limit` | *Semua* | Batas jumlah entri teratas (mis. `limit=10`) |
| `secret` | `-` | Admin secret (atau header `x-api-key`) untuk mendapatkan identitas asli tanpa sensor |

```bash
curl -X GET "https://rankhub-alpha.vercel.app/api/boards/lelang-subsecond-w10/ranks?format=queue" \
  -H "x-api-key: YOUR_ADMIN_SECRET"
```

---

## Menjalankan Secara Lokal

```bash
git clone https://github.com/Mufath/rankhub.git
cd rankhub
pnpm install
cp .env.example .env.local
pnpm dev
```

- Direktori publik: [http://localhost:3000](http://localhost:3000)
- Panel admin: [http://localhost:3000/admin](http://localhost:3000/admin) (default lokal di `.env.example`: `rankhub2026`)

---

## Deploy ke Vercel

1. Impor repositori ke **Vercel**.
2. Tambahkan `ADMIN_SECRET` (dan kredensial Supabase/Webhook opsional sesuai `.env.example`) di **Environment Variables**.
3. Klik **Deploy**.

---

## Lisensi

Dirilis di bawah [Lisensi MIT](./LICENSE).
