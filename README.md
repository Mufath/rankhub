# RankHub: Universal Ranking & Priority Leaderboard Platform

<p>
  <strong>English</strong> · <a href="./README.id.md">Bahasa Indonesia</a>
</p>

<p>
  <a href="https://rankhub-alpha.vercel.app"><img src="https://img.shields.io/badge/Live%20Demo-rankhub--alpha.vercel.app-0F172A?logo=vercel&logoColor=white" alt="Live Demo" /></a>
  <a href="https://github.com/Mufath/rankhub/actions/workflows/ci.yml"><img src="https://github.com/Mufath/rankhub/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/Next.js-App%20Router-black?logo=next.js&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL%20%26%20Realtime-3ECF8E?logo=supabase&logoColor=white" alt="Supabase" />
</p>

**RankHub** is a modular leaderboard and priority-queue auction platform built with **Next.js App Router, React 19, TypeScript, Tailwind CSS v4, Framer Motion, and Supabase**, ready for instant deployment on **Vercel**.

Designed for multiple real-time ranking workflows:
1. **SubSecond Bot Priority Queue Auctions:** Ranks millisecond execution order by highest verified bid.
2. **Programming Tournaments & Speedruns:** Sorts lowest-first latency/execution scores (`ms`).
3. **Universal Public Leaderboards:** Voting boards, project auctions, VIP audit queues, and community competitions.

---

## Key Features

- **Universal Multi-Board Engine:** Independently configure multiple boards with:
  - Sort modes: **Highest First (`DESC`)** or **Lowest First (`ASC`)**
  - Score units: **IDR Currency (`Rp`)**, **Milliseconds (`ms`)**, **Pure Numbers**, or custom labels
  - Lifecycle statuses: `ACTIVE`, `LOCKED`, `ARCHIVED`
  - **Live Real-Time Cutoff Countdown Timer**
  - Visibility controls: `PUBLIC` (listed) or `UNLISTED` (direct link only)
- **Interactive Top-3 Podium:** Animated Gold (`#1`), Silver (`#2`), and Bronze (`#3`) podiums with dynamic heights and confetti celebrations (`canvas-confetti`).
- **Responsive Ranking Table:**
  - Instant status filtering (`All`, `Verified / Paid`, `Pending`) & fast alias/ID search
  - **Automatic Privacy Masking:** Redacts public student IDs/identifiers (`211201****0088`)
  - One-click identifier copy action
- **Protected Admin Console (`/admin`):**
  - Secured via `ADMIN_SECRET` / Master PIN
  - Full board CRUD, auction locking, participant management, payment status verification (`Pending` -> `Verified`), and score updates
- **Data Export & Bot Queue API:**
  - Export boards directly to **JSON** and **CSV**
  - CORS-enabled `/api/boards/[slug]/ranks?format=queue` endpoint built for **Cloudflare Workers** / SubSecond bot ingestion + optional webhook notifications

---

## Architecture

**RankHub** runs on **Next.js App Router** (deployed to Vercel `sin1`). Public leaderboard pages subscribe to live Server-Sent Events (`/api/boards/[slug]/live`) via `realtimeHub`, while bids and admin mutations pass through `src/app/api/boards/*`, anti-sniping soft-close checks (`src/lib/anti-sniping.ts`), and HMAC-signed webhooks (`src/lib/webhooks.ts`). All reads and writes go through the unified `src/lib/storage.ts` adapter targeting **Supabase PostgreSQL** (`boards`, `participants`, `bid_history`, `webhooks`) with an automatic in-memory/JSON fallback when offline.

Explore the full pan/zoom map (Overview L1, Live Bid Sequence L2, and Database ER Schema L3): **[Interactive Architecture Diagram Explorer](./docs/architecture-diagram.html)**.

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

*Layer colors: Sky = Client/Actors, Rose = Security/Auth, Blue = API/Domain, Emerald = Data/Storage, Amber = External Services, Slate = CI/Infra.*

### Component-to-Path Map

| Component | Layer | Repo Path | Responsibility |
| :--- | :--- | :--- | :--- |
| Directory & Board UI | Client | [`src/app/page.tsx`](https://github.com/Mufath/rankhub/blob/main/src/app/page.tsx), [`src/app/board`](https://github.com/Mufath/rankhub/tree/main/src/app/board) | Server-rendered landing and dynamic `[slug]` leaderboard routes |
| Admin Console | Client | [`src/app/admin`](https://github.com/Mufath/rankhub/tree/main/src/app/admin) | Protected board CRUD, participant verification, and export console |
| UI Components | Client | [`src/components`](https://github.com/Mufath/rankhub/tree/main/src/components) | `RankHubLeaderboard` (SSE client), `Podium`, `SubmitBidModal`, `ExportModal` |
| Auth Guard | Security | [`src/lib/auth.ts`](https://github.com/Mufath/rankhub/blob/main/src/lib/auth.ts), [`src/app/api/auth/route.ts`](https://github.com/Mufath/rankhub/blob/main/src/app/api/auth/route.ts) | `ADMIN_SECRET` verification via Bearer, API key header, cookie, or query |
| Boards / Bids / Queue / SSE API | Backend | [`src/app/api/boards`](https://github.com/Mufath/rankhub/tree/main/src/app/api/boards) | CRUD, `participants/route.ts`, CORS `ranks/route.ts`, SSE `live/route.ts` |
| Storage Adapter | Backend | [`src/lib/storage.ts`](https://github.com/Mufath/rankhub/blob/main/src/lib/storage.ts) | Supabase snake_case mapping, `bid_history` logging, local JSON fallback |
| Anti-Sniping Engine | Backend | [`src/lib/anti-sniping.ts`](https://github.com/Mufath/rankhub/blob/main/src/lib/anti-sniping.ts) | Dynamic soft-close deadline extension on last-minute bids |
| SSE Hub | Backend | [`src/lib/realtime-hub.ts`](https://github.com/Mufath/rankhub/blob/main/src/lib/realtime-hub.ts) | In-memory pub/sub broadcasting live board, rank, and outbid events |
| Webhook Sender | Backend | [`src/lib/webhooks.ts`](https://github.com/Mufath/rankhub/blob/main/src/lib/webhooks.ts) | HMAC-SHA256 signed JSON webhooks and Discord embed formatting |
| Supabase Schema | Data | [`supabase/schema.sql`](https://github.com/Mufath/rankhub/blob/main/supabase/schema.sql) | `boards`, `participants`, `bid_history`, `webhooks`, triggers, realtime pub |
| JSON Fallback & Seed | Data | [`src/lib/seed-data.ts`](https://github.com/Mufath/rankhub/blob/main/src/lib/seed-data.ts) | Offline demo seed mirrored to `.data/rankhub-store.json` or `/tmp` |
| CI & Deployment | Infra | [`.github/workflows/ci.yml`](https://github.com/Mufath/rankhub/blob/main/.github/workflows/ci.yml), [`vercel.json`](https://github.com/Mufath/rankhub/blob/main/vercel.json) | TypeScript CI gate and Vercel `sin1` region config |

---

## Project Structure

```text
rankhub/
├── src/
│   ├── app/
│   │   ├── api/
│   │   │   ├── auth/route.ts                     # Admin secret auth & session
│   │   │   ├── boards/
│   │   │   │   ├── route.ts                      # List & create boards
│   │   │   │   └── [slug]/
│   │   │   │       ├── route.ts                  # Board detail, PATCH, DELETE
│   │   │   │       ├── participants/route.ts     # Participant management
│   │   │   │       └── ranks/route.ts            # External bot queue endpoint (CORS)
│   │   │   └── reset/route.ts                    # Reset to seed data
│   │   ├── board/[slug]/                         # Public leaderboard & podium view
│   │   ├── admin/                                # Protected admin console & modals
│   │   └── page.tsx                              # Public board directory
│   ├── components/                               # Navbar, CountdownTimer, Podium, LeaderboardTable, Modals
│   ├── lib/                                      # Auth, seed data, storage/Supabase adapter, formatters
│   └── types/                                    # TypeScript domain models
├── supabase/                                     # Database schema & SQL migrations
├── .env.example
└── package.json
```

---

## External Bot Integration API

The `/api/boards/[slug]/ranks` endpoint enables CORS (`*`) and supports the following query parameters:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `format` | `standard` | Set `format=queue` for compact SubSecond bot queue payloads |
| `status` | `VERIFIED` | Filter entries (`VERIFIED`, `PENDING`, or `ALL`) |
| `limit` | *All* | Cap returned top entries (e.g., `limit=10`) |
| `secret` | `-` | Admin secret (or `x-api-key` header) to unmask raw identifiers |

### Example Request
```bash
curl -X GET "https://rankhub-alpha.vercel.app/api/boards/lelang-subsecond-w10/ranks?format=queue" \
  -H "x-api-key: YOUR_ADMIN_SECRET"
```

### Example Response (`format=queue`)
```json
{
  "success": true,
  "board": {
    "slug": "lelang-subsecond-w10",
    "title": "Lelang SubSecond Priority Queue W10",
    "status": "ACTIVE",
    "sortOrder": "DESC",
    "unitType": "CURRENCY_IDR"
  },
  "count": 2,
  "queue": [
    {
      "priorityIndex": 1,
      "identifier": "21120120140088",
      "alias": "CyberSniper_99",
      "bidValue": 550000,
      "status": "VERIFIED",
      "delayOffsetMs": 5
    },
    {
      "priorityIndex": 2,
      "identifier": "21120120140042",
      "alias": "Mhs_FastTrack",
      "bidValue": 480000,
      "status": "VERIFIED",
      "delayOffsetMs": 15
    }
  ]
}
```

---

## Getting Started

### Prerequisites
- **Node.js** `20+`
- **pnpm** `10+`

### Local Setup
```bash
# 1. Clone and install
git clone https://github.com/Mufath/rankhub.git
cd rankhub
pnpm install

# 2. Configure environment variables
cp .env.example .env.local

# 3. Start development server
pnpm dev
```

- Public directory: [http://localhost:3000](http://localhost:3000)
- Admin console: [http://localhost:3000/admin](http://localhost:3000/admin) (default local secret in `.env.example`: `rankhub2026`)

---

## Deployment (Vercel)

1. Import this repository into **Vercel**.
2. Set `ADMIN_SECRET` (and optional `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `RANKHUB_WEBHOOK_URL`) in Vercel Environment Variables.
3. Click **Deploy**.

---

## License

Licensed under the [MIT License](./LICENSE).
