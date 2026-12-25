- *Nama:* Fathan Ghani
- *NIM:* 103122400053
- *Kelas:* SE-08-02
- *Program Studi:* S1 Rekayasa Perangkat Lunak, Universitas Telkom Direktorat Kampus Purwokerto
- *Repositori Aplikasi:* https://github.com/Ghanzxx/inventaris-toko/tree/main
- *URL Frontend Produksi:* https://inventaris-toko-fe-fawn.vercel.app/
- *URL Backend Produksi:* https://inventaris-toko-api-three.vercel.app/

Seluruh hasil tangkapan layar bukti pengerjaan dan pengujian untuk setiap modul disimpan di github
## Teknologi dan Arsitektur

- *Backend (inventaris-be):* NestJS 12 ESM, Prisma 6.19.3, PostgreSQL, bcrypt, JWT, helmet, express-rate-limit, Google Gemini API
- *Frontend (inventaris-fe):* React, Vite
- *Database Cloud:* Neon PostgreSQL
- *Deployment:* Vercel Frontend dan Vercel Serverless Runtime Node.js 24.x untuk backend

## Struktur Direktori

text
.
├── inventaris-be/
├── inventaris-fe/
└── README.md


---

## Modul 11 — Autentikasi JWT dan Keamanan Dasar

### Ringkasan Implementasi

- Menambahkan model User pada skema Prisma dan menjalankan migrasi database PostgreSQL dengan nama migrasi add_user.
- Membangun endpoint autentikasi /auth/register dan /auth/login menggunakan hashing password bcrypt, pembuatan token JWT, serta validasi variabel lingkungan melalui validateEnv.
- Menerapkan proteksi endpoint menggunakan JwtAuthGuard dan JwtStrategy, pencatatan aktivitas request melalui LoggerMiddleware, keamanan HTTP header menggunakan helmet, serta pembatasan request.
- Mengintegrasikan antarmuka React pada inventaris-fe untuk alur pendaftaran, login, logout, dan penanganan respons 401 Unauthorized.

## Modul 12 — Pengujian dan Optimisasi Performa

### Ringkasan Implementasi

- Membuat unit test pada layanan backend dengan mock Prisma untuk memastikan logika bisnis berjalan sesuai spesifikasi tanpa bergantung pada koneksi database langsung.
- Membuat pengujian end-to-end menggunakan Supertest untuk memvalidasi alur permintaan dan respons endpoint API.
- Mengoptimalkan performa query database melalui penerapan pagination dan penambahan index melalui migrasi Prisma.
- Melakukan evaluasi dampak optimisasi query menggunakan EXPLAIN ANALYZE pada PostgreSQL.

## Modul 13 — Integrasi AI Google Gemini

### Ringkasan Implementasi

- Mengintegrasikan Google Gemini API pada backend inventaris-be untuk memproses input teks bahasa natural menjadi data produk terstruktur secara otomatis.
- Menyediakan fitur *Buat Produk dari Bahasa Natural (AI)* pada frontend inventaris-fe agar pengguna dapat mengisi form produk otomatis dari satu kalimat, seperti nama barang, SKU, kategori, harga, stok, dan stok minimum.
- Melakukan unit testing dan validasi endpoint terhadap fitur parsing produk berbasis AI.

## Modul 14 — Deployment Cloud dan Integrasi Produksi

### Ringkasan Implementasi

- Memigrasikan database produksi ke *Neon PostgreSQL* dengan tabel users, categories, dan products.
- Melakukan deployment frontend inventaris-fe ke *Vercel* dengan VITE_API_URL mengarah ke URL backend produksi.
- Melakukan deployment backend inventaris-be ke *Vercel Serverless* dengan runtime nodejs24.x sebagai alternatif gratis dari Render.
- Menyelesaikan kendala runtime ERR_REQUIRE_ESM akibat paket CommonJS @nestjs/throttler yang memanggil require('@nestjs/common') pada NestJS 12 ESM dengan menggantinya menggunakan express-rate-limit pada commit 2a941c6.
- Melengkapi tujuh environment variables di proyek backend Vercel: DATABASE_URL, DIRECT_URL, JWT_SECRET, JWT_EXPIRES_IN, CORS_ORIGIN, GEMINI_API_KEY, dan GEMINI_MODEL.

---

## Cara Menjalankan di Lingkungan Lokal

bash
# Backend
cd inventaris-be
npm install
npx prisma migrate dev
npm run start:dev

# Frontend (terminal terpisah)
cd inventaris-fe
npm install
npm run dev
