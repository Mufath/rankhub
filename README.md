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
