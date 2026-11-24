# Noptzy engineering skills

Eleven skills. One entry point asks what is being built, then loads only the skills that match.

```
noptzy-start                 pintu masuk: tanya keputusan, tulis .claude/, muat skill lain
├── noptzy-web-ui-picker     pilih library UI (daftar terbuka, bisa diganti kapan saja)
├── noptzy-web-prototype     prototipe HTML dulu, direview, lalu dikunci
├── noptzy-web-core          standar frontend: TanStack SPA, UI/logic dipisah, @web, RBAC, UX
│   └── landing.md               landing: Aceternity (shadcn CLI), motion, Lenis, Lottie
├── noptzy-backend-common    kontrak backend untuk semua bahasa
│   ├── noptzy-backend-go        Go: chi + Huma + pgx/sqlc + River
│   ├── noptzy-backend-ts        TypeScript: Hono + oRPC OpenAPI + Drizzle + better-auth
│   └── noptzy-backend-rust      Rust: Axum + utoipa + SeaORM + outbox worker
├── noptzy-env-deploy        staging/production terpisah, Docker, Nginx, CI/CD, backup
├── noptzy-observability-lite log, health, error tracking, Beszel, Uptime Kuma, RUM ringan
└── noptzy-load-chaos        k6 per tingkat beban + chaos engineering
```

## Cara pakai

Taruh folder `skills/` ini di repo skill sendiri, lalu salin skill yang dipakai ke `.claude/skills/` pada proyek, atau ke `~/.claude/skills/` agar tersedia di semua proyek. Mulai dengan `noptzy-start`; skill itu yang memanggil sisanya.

Pin ke commit, jangan "latest". Isi skill adalah instruksi untuk AI, jadi perubahan yang belum ditinjau akan mengubah cara semua proyek dibangun.

## Keputusan yang sudah ditetapkan

| Hal | Keputusan |
|---|---|
| Tingkat beban | `standar` minimal 1.500 RPM (25 RPS) atau `tinggi` minimal 500 RPS. Target 3.000 RPS lama dihapus |
| Kontrak API | OpenAPI 3.1 untuk ketiga bahasa, jadi frontend sama apa pun backend-nya |
| Error | RFC 9457 problem+json dengan kode stabil. Teks server tidak pernah sampai ke pengguna |
| Auth | Session cookie + token opaque sebagai default. JWT hanya untuk API publik atau klien native, dengan rotasi dan pencabutan |
| Dashboard | Wajib punya halaman login dan register, plus lupa/reset password dan undangan |
| Prototipe | HTML statis dulu di `design/prototype/`, dikunci sebelum `apps/web` ditulis. Bebas dari aturan 200 LOC |
| RUM | Di `noptzy-observability-lite`, bukan di skill web |
| Library UI | Daftar terbuka. Dibungkus di `components/ui/` supaya bisa ditukar tanpa menyentuh kode fitur |
| Landing | Default: shadcn CLI + registry Aceternity UI, `motion`, Lenis untuk smooth scroll, dan Lottie lewat `react-useanimations`. Setup dan jebakannya di `noptzy-web-core/landing.md` |
| Pengecek aturan | Tidak ada script pengecek. Aturan diikuti AI, dan ada subagent peninjau read-only |

## Celah keamanan yang diperbaiki dari skill sebelumnya

**Rust** — token tidak bisa dicabut (sekarang session cookie, atau JWT dengan rotasi refresh dan denylist); cek izin manual di handler (sekarang layer deklaratif plus authorization matrix test); tanpa rate limit, timeout, body limit, dan load shedding (sekarang ada semuanya); email masuk ke span log (sekarang hanya ID); konflik dideteksi dengan pencocokan string (sekarang `SqlErr` typed); bootstrap admin tanpa aturan kredensial (sekarang password dari env, wajib diganti); pagination tanpa batas; tanpa `cargo audit` dan `cargo deny`; tanpa OpenAPI.

**TypeScript** — default yang gagal terbuka (`NODE_ENV`, URL localhost, secret 16 karakter); dokumentasi API terbuka di production; tanpa rate limit, timeout, body limit, dan cek Origin; tanpa panduan transaksi untuk tulis ganda; envelope respons masih punya `message`; reset password, verifikasi email, lockout, dan idle timeout tidak disebut; argon2 sinkron memblokir event loop.

**Go** — tanpa perlindungan SSRF; tanpa pemindaian secret dan image di CI; tanpa pengerasan host dan firewall; cache tanpa autentikasi; backup tanpa enkripsi; tanpa cek Origin; tanpa verifikasi tanda tangan webhook; tanpa kebijakan password.

**Ketiganya** — tidak ada authorization matrix test yang menggagalkan endpoint tanpa izin, dan tidak ada daftar cek keamanan sebelum selesai. Keduanya sekarang ada di `noptzy-backend-common`.

## Yang belum diverifikasi

Harga, lisensi, versi, dan kebutuhan resource library serta alat monitoring belum dicek ulang satu per satu. Skill-nya sendiri mewajibkan pengecekan itu sebelum merekomendasikan, dan mewajibkan sumbernya dicatat di `.claude/keputusan-proyek.md`.

Isi skill ditulis dalam bahasa Inggris agar konsisten dengan skill sebelumnya dan lebih hemat token, dengan contoh teks UI dalam bahasa Indonesia.
