# tempmail-indo — MailDrop ID Indonesia
Simple mode temp email website, Bahasa Indonesia.

## Live URL
https://tempmail-indo.wawanjuvizuar.workers.dev

## Fitur
- Simple mode: hanya 1 halaman, email + inbox
- Bahasa Indonesia full
- Desain minimal: Tailwind CDN + Instrument Sans/Serif + Fragment Mono
- Auto OTP detect (styled >123456<, phrase kode verifikasi, fallback \b\d{6}\b)
- Auto refresh 8 detik, toggleable
- Copy alamat 1 klik, copy OTP floating
- Share DB dengan my-temp-v2 & cloudflare-temp-email (temp-email-db) jadi email langsung masuk via Email Routing arnlxb.my.id + arnol.my.id
- No build step untuk UI (single index.html di static/)
- Worker: same as my-temp-v2 tapi TITLE Indonesia

## Deploy
cd E:\CFNEW\tempmail-indo\worker
wrangler deploy

## Edit UI
Edit E:\CFNEW\tempmail-indo\static\index.html lalu wrangler deploy (assets upload auto)

## API (dipakai frontend)
POST /api/new_address -> {address, jwt, address_id}
GET  /api/parsed_mails?offset=0&limit=25 -> {results, count} Authorization: Bearer jwt
GET  /api/parsed_mail/:id -> single parsed
DELETE /api/delete_address
DELETE /api/clear_inbox

## Domain
- arnlxb.my.id, arnol.my.id (shared)
- Custom domain next: temp.arnlxb.my.id -> Email Routing -> tempmail-indo worker

## Kredensial
Jangan simpan kredensial di repo publik.
Set secrets lewat Cloudflare Wrangler:

```bash
wrangler secret put ADMIN_PASSWORDS
wrangler secret put JWT_SECRET
```

## DB
temp-email-db e5afde9b-09da-4a54-b737-b78d4d8c6ea6 (193+ alamat, aktif)
