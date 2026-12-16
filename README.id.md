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
