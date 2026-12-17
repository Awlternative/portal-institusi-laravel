# Portal Institusi Perguruan Tinggi — Laravel 13

Proyek praktikum *vibe coding* **Portal Institusi Perguruan Tinggi** menggunakan **Laravel 13**, dari perancangan PRD hingga *deployment* online di **Vercel** dengan database **PostgreSQL (Supabase)**.

## Status
Sedang dalam tahap pengerjaan (penyiapan PRD, prompt desain, dan konfigurasi awal).

## Alur Kerja
`PRD` → `Prompt Agen` → `Desain (Google Stitch)` → `MCP (Antigravity IDE)` → `Kode (OpenCode)` → `Database (Supabase)` → `Deploy (Vercel)`

## Stack
- **Backend:** Laravel 13 (PHP 8.3+)
- **Frontend:** Blade, Tailwind CSS, Alpine.js (Vite)
- **Database:** MySQL 8 (lokal) → PostgreSQL via Supabase (produksi)
- **Storage:** Lokal (`public`) → Supabase Storage (S3)
- **Deployment:** Vercel (FrankenPHP container)

## Struktur Dokumen
- `AGENTS.md` — Aturan kerja untuk coding agent.
- `docs/PRD.md` — Dokumen kebutuhan produk (*Product Requirements Document*).
- `docs/prompt-desain.md` — Prompt desain antarmuka untuk Google Stitch.
- `docs/refleksi.md` — Catatan kesalahan agen & cara memperbaikinya.
- `design/DESIGN.md` — Aturan desain hasil ekspor Stitch MCP.

## Tautan Live
- **URL Vercel:** [https://NAMA-PROYEK.vercel.app](https://NAMA-PROYEK.vercel.app) 