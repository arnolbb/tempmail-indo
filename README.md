# Kotak Kilat -Temp Mail

Kotak Kilat -Temp Mail adalah website email sementara berbahasa Indonesia. UI dibuat sederhana: buat alamat, buka inbox, salin OTP, dan simpan link inbox agar alamat bisa dibuka lagi.

## Live URL

https://tempmail-indo.wawanjuvizuar.workers.dev

## Fitur

- Buat email sementara custom atau acak.
- Pilih domain `arnlxb.my.id` atau `arnol.my.id`.
- Inbox 1 halaman, ringan, tanpa build step frontend.
- Link inbox bisa disalin dan dibuka ulang di perangkat lain.
- Auto refresh inbox setiap 8 detik, bisa dimatikan.
- Deteksi OTP otomatis dari isi email.
- Tombol salin alamat, salin link, dan salin OTP.
- UI Bahasa Indonesia penuh.
- Berjalan di Cloudflare Workers + D1 + Email Routing.

## Struktur Project

```text
tempmail-indo/
├─ db/                 # Schema dan migration D1
├─ static/             # Frontend statis
│  └─ index.html
├─ worker/             # Cloudflare Worker
│  ├─ src/
│  ├─ package.json
│  └─ wrangler.toml
└─ README.md
```

## API Frontend

```text
POST   /api/new_address
GET    /api/parsed_mails?offset=0&limit=25
GET    /api/parsed_mail/:id
DELETE /api/delete_address
DELETE /api/clear_inbox
```

Endpoint inbox memakai header:

```text
Authorization: Bearer <jwt>
```

## Setup Lokal

Masuk ke folder worker:

```bash
cd E:\CFNEW\tempmail-indo\worker
```

Install dependency:

```bash
npm install
```

Jalankan dev server:

```bash
npm run dev
```

## Deploy

Deploy ke Cloudflare Workers:

```bash
cd E:\CFNEW\tempmail-indo\worker
wrangler deploy
```

Frontend ada di:

```text
static/index.html
```

Wrangler akan upload asset dari folder `static/` sesuai konfigurasi `worker/wrangler.toml`.

## Environment dan Secrets

Jangan simpan kredensial di repo publik. Simpan secret lewat Wrangler:

```bash
wrangler secret put ADMIN_PASSWORDS
wrangler secret put JWT_SECRET
```

Konfigurasi non-secret ada di:

```text
worker/wrangler.toml
```

## Database

Project memakai Cloudflare D1:

```text
binding: DB
database_name: temp-email-db
```

Schema dan patch SQL ada di folder:

```text
db/
```

## Domain Email

Domain aktif:

```text
arnlxb.my.id
arnol.my.id
```

Email masuk diproses lewat Cloudflare Email Routing ke Worker.

## Lisensi

Private/internal project. Ubah bagian ini jika repo mau diberi lisensi publik.
