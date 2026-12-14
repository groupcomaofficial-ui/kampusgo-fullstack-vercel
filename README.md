# KampusGo — Proyek Full-Stack (Frontend, Backend, Database Terpisah)

Struktur folder proyek ini memisahkan lapisan tampilan, server API, dan basis data agar siap dikembangkan secara tim maupun di-*deploy* ke cloud.

```text
kampusgo-fullstack/
├── frontend/          # Tampilan web mahasiswa & mitra (HTML, CSS, JS)
├── backend/           # REST API Node.js + Express & koneksi database
└── database/          # Skema tabel PostgreSQL & data awal (seed)
```

## Cara Menjalankan Secara Lokal

### 1. Siapkan Database (PostgreSQL / Supabase)
Jalankan file `database/schema.sql` lalu `database/seed.sql` di PostgreSQL lokal atau Supabase SQL Editor.

### 2. Jalankan Backend
```bash
cd backend
cp .env.example .env
# Isi DATABASE_URL di file .env
npm install
npm start
```
Server API berjalan di `http://localhost:4000`.

### 3. Jalankan Frontend
Buka folder `frontend/` menggunakan Live Server (VS Code) atau `npx serve frontend`, lalu akses di browser.
