# Checklist Kesiapan Publish & Deployment Produksi — TRAJA

Dokumen ini merangkum seluruh konfigurasi lingkungan (*environment*), migrasi basis data, build aplikasi web & mobile, serta hasil verifikasi teknis yang diamati sebelum merilis platform **TRAJA — Akuntansi & Distribusi** ke lingkungan produksi.

---

## 1. Prasyarat & Environment Variables Produksi

Pastikan seluruh *secret* dan URL produksi diisi dengan benar melalui pengelola rahasia (*secrets manager*) sebelum menyalakan layanan.

### A. `apps/api` (Fastify API Server)
| Variabel | Wajib | Keterangan |
|---|---|---|
| `NODE_ENV` | Ya | Set `production` agar *fallback* database lokal ditolak dan CORS ketat diberlakukan. |
| `DATABASE_URL` | Ya | String koneksi PostgreSQL untuk *app runtime* (peran non-superuser dengan RLS, contoh role `traja_app`). |
| `MIGRATION_DATABASE_URL` | Ya (saat migrasi) | String koneksi PostgreSQL dengan peran admin untuk menjalankan `npm run db:migrate`. |
| `DATABASE_SSL` | Opsional (Produksi: Ya) | Set `true` bila PostgreSQL produksi mewajibkan TLS. |
| `DATABASE_SSL_REJECT_UNAUTHORIZED` | Opsional | Default memvalidasi sertifikat (`!== "false"`). Set `false` hanya jika menggunakan sertifikat *self-signed* internal. |
| `PG_POOL_MAX` | Opsional | Ukuran pool koneksi PG (default `12`). |
| `HOST` | Opsional | Host bind server API (default `0.0.0.0`). |
| `PORT` | Opsional | Port HTTP API (default `4097`). |
| `TRAJA_CORS_ORIGINS` | **Ya** | Daftar origin yang diizinkan dipisahkan koma (mis. `https://app.traja.id,https://traja.id`). Di produksi (`NODE_ENV=production`), origin `localhost`/LAN otomatis ditolak jika tidak didaftarkan. |
| `TRAJA_TRUST_PROXY` | Direkomendasikan | Aktifkan bila `apps/api` berjalan di belakang reverse proxy (Nginx/Cloudflare/ALB) agar `req.ip` & protokol tercatat akurat. |
| `TRAJA_PRIVATE_KEY` | **Ya** | Kunci privat penandatanganan/enkripsi sesi & token internal. |
| `TRAJA_BACKUP_DIR` | Opsional | Direktori lokal cadangan (*backup*) bila menggunakan penyimpanan disk. |
| `TRAJA_BACKUP_SCHEDULER_ENABLED` | Opsional | Scheduler cadangan otomatis aktif secara default; set `false` jika diorkestrasi eksternal (cron/k8s). |
| `TRAJA_BACKUP_SCHEDULER_INTERVAL_MS` | Opsional | Interval pengecekan scheduler dalam milidetik (default `60000`). |
| `BACKUP_S3_BUCKET`, `S3_ENDPOINT`, `AWS_REGION` | Opsional / Produksi S3/R2 | Konfigurasi penyimpanan objek eksternal untuk arsip cadangan DB terjadwal. |
| `PHOTO_STORAGE_MODE`, `PHOTO_BUCKET`, `PHOTO_REPLICA_BUCKET` | Opsional / Produksi Foto | Mode dan bucket penyimpanan foto bukti kunjungan lapangan privat & replika. |
| `TRAJA_PRIVATE_PHOTO_DIR`, `TRAJA_PRIVATE_PHOTO_REPLICA_DIR`, `TRAJA_DOC_STORAGE_DIR` | Opsional | Path penyimpanan foto bukti privat, replika lokal, dan dokumen tercetak. |
| `IDLE_AFTER_SECONDS`, `OFFLINE_AFTER_SECONDS`, `LOG_LEVEL` | Opsional | Parameter timeout status sesi/petugas dan level logging Fastify. |

> [!CAUTION]
> **Kebersihan Seed Demo**: Jangan aktifkan variabel `TRAJA_BOOTSTRAP_*` (`TRAJA_BOOTSTRAP_TENANT`, `TRAJA_BOOTSTRAP_OWNER_EMAIL`, `TRAJA_BOOTSTRAP_OWNER_PASSWORD`, dll.) pada lingkungan komersial yang sudah berjalan kecuali untuk *provisioning* tenant awal yang memang dikehendaki. Pastikan password produksi unik dan kuat.

### B. `apps/dashboard` (Next.js 16 Web Dashboard)
| Variabel | Wajib | Keterangan |
|---|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | **Ya** | URL publik API produksi (mis. `https://api.traja.id`). |

### C. `apps/field` (Expo Mobile App — `id.traja.field`)
| Variabel | Wajib | Keterangan |
|---|---|---|
| `EXPO_PUBLIC_API_BASE_URL` | **Ya** | URL publik API produksi yang di-bake ke dalam bundle EAS Build (mis. `https://api.traja.id`). |

---

## 2. Basis Data & Migrasi PostgreSQL (`001`–`094`)

1. Jalankan migrasi pada database target menggunakan peran admin (`MIGRATION_DATABASE_URL`):
   ```bash
   cd apps/api
   npm run db:migrate
   ```
2. Verifikasi seluruh migrasi termasuk fitur Accurate-parity terbaru telah terpasang:
   - `087` (`#0B6E65` default Brand Kit TRAJA v2.0)
   - `088` (DP Penjualan, PPh Pasal 23, & Instrumen Cek/Giro)
   - `089` (Rekonsiliasi Bank CSV & pencocokan mutasi)
   - `090` (Aset Tetap, Kategori Fiskal/Komersial, & Penyusutan Bulanan)
   - `091` (Pelacakan Nomor Serial / Batch & Tanggal Kedaluwarsa)
   - `092` (Permintaan Pembelian PR & Pembiayaan Pesanan / Landed Cost)
   - `093` (Ongkos Kirim / Freight, Diskon Termin, & Transaksi Berulang)
   - `094` (Multi-Mata Uang + Kurs + Revaluasi FX, Proyek / Cost Center, & RMA)
3. Verifikasi `apps/api` berjalan menggunakan koneksi `DATABASE_URL` non-superuser agar kebijakan **Row-Level Security (RLS)** (`traja_tenant_visible`) aktif penuh.

---

## 3. Build, Startup & Healthcheck Layanan Backend & Web

1. **Jalankan API (`apps/api`)**:
   ```bash
   cd apps/api
   NODE_ENV=production npm start
   ```
2. **Verifikasi Healthcheck & Readiness Endpoint**:
   - `GET /health` -> mengembalikan HTTP `200` dengan payload `{ "status": "ok", "service": "traja-api", "time": "..." }`.
   - `GET /ready` -> menguji `SELECT 1` ke PostgreSQL dan mengembalikan HTTP `200` (`{ "status": "ready", "db": "ok" }`) atau `503` jika DB belum siap.
3. **Build & Jalankan Dashboard (`apps/dashboard`)**:
   ```bash
   cd apps/dashboard
   npm run build
   npm start
   ```
4. **Verifikasi Keamanan Header & Rute Publik**:
   - `next.config.ts` otomatis mengirim header `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, dan `Referrer-Policy: strict-origin-when-cross-origin`.
   - Pastikan rute publik [`/kebijakan-privasi`](apps/dashboard/src/app/kebijakan-privasi/page.tsx) dan [`/ketentuan`](apps/dashboard/src/app/ketentuan/page.tsx) dapat diakses tanpa login (`HTTP 200`, tanpa *redirect* ke `/masuk`).

---

## 4. Kesiapan Rilis Mobile (`apps/field` — Traja Lapangan)

Konfigurasi pada `apps/field/app.json`:
- **Nama Aplikasi**: `Traja Lapangan` (`slug: traja-lapangan`, `version: 1.0.0`, `scheme: trajalapangan`)
- **Identitas Store**:
  - Android Package: `id.traja.field`
  - iOS Bundle Identifier: `id.traja.field`
- **Aset Visual**:
  - `./assets/icon.png` (`9.531` bytes)
  - `./assets/splash-icon.png` (`13.524` bytes, latar `#0B6E65`)
  - `./assets/adaptive-icon.png` (`13.524` bytes, latar `#0B6E65`)
  - `./assets/favicon.png` (`1.194` bytes)
- **Izin & Kepatuhan Privasi App Store / Play Store**:
  - Izin kamera (`CAMERA` / `NSCameraUsageDescription`) & GPS (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION` / `NSLocationWhenInUseUsageDescription`) sudah dideklarasikan jelas dalam Bahasa Indonesia.
  - Halaman publik `/kebijakan-privasi` & `/ketentuan` pada domain dashboard produksi wajib diisikan pada kolom **Privacy Policy URL** di Google Play Console & App Store Connect (selaras dengan pengungkapan pengumpulan lokasi GPS, foto kunjungan, dan verifikasi wajah di layar `login.tsx` & `akun.tsx`).
- **Build Store (EAS)**:
  - Pastikan `EXPO_PUBLIC_API_BASE_URL` mengarah ke HTTPS API produksi sebelum menjalankan `eas build --platform android --profile production` / `eas build --platform ios --profile production`.

---

## 5. Hasil Verifikasi Teknis Terakhir (Pasca-Edit Final)

Seluruh pengujian dan build produksi berikut dijalankan langsung pada workspace setelah perubahan terakhir:

| Komponen | Perintah Verifikasi | Hasil Teramati |
|---|---|---|
| **Database Lokal (`traja`)** | `npm run db:migrate` (`apps/api`) | **Lulus (`RC=0`)** — migrasi `090`–`094` terpasang bersih |
| **API Backend (`apps/api`)** | Seluruh `test/*.test.mjs` secara berurutan | **114/114 file lulus (`671/671` kasus uji lulus, `0` gagal, `0` skipped)** |
| **Web Dashboard (`apps/dashboard`)** | `npm run typecheck` | **Lulus (`RC=0`)** |
| **Web Dashboard (`apps/dashboard`)** | `node --test test/*.test.mjs` (`44` file) | **407/407 kasus uji lulus (`0` gagal, `RC=0`)** |
| **Web Dashboard (`apps/dashboard`)** | `npm run build` (`next build` 16.4.6 Turbopack) | **Lulus (`RC=0`)** — **65/65 rute** static & dynamic terkompilasi bersih |
| **Mobile Field (`apps/field`)** | `npm run typecheck` | **Lulus (`RC=0`)** |
| **Mobile Field (`apps/field`)** | `npm test` | **96/96 kasus uji lulus (`RC=0`)** |
| **Mobile Field (`apps/field`)** | `npx expo export --platform web` | **Lulus (`RC=0`)** — ter-ekspor ke `dist/` (`880 modules`) |
