# Chatbot Kit

Chatbot AI yang bisa dipasang di situs mana pun (Next.js, Laravel, HTML biasa), dengan akses ke database yang aman.
Fitur **login pengguna**, **jawaban dari dokumen (RAG)**, dan **tools database** semuanya opsional dan diatur per situs di `tenants.json`.

```
packages/
├── widget/   Web Component <chatbot-widget> (TypeScript murni, tanpa dependency, ±5 KB gzip)
├── server/   API Hono + Vercel AI SDK: token sesi, rate limit, streaming SSE, tool DB read-only, RAG, ingest
├── react/    Wrapper <Chatbot /> untuk Next.js / React
├── laravel/  Paket Composer: Blade component <x-chatbot />
└── wordpress/ Plugin WordPress (pengaturan di wp-admin, login pengguna WP, konten WP untuk RAG)
```

## Menjalankan secara lokal

Butuh **Node.js 20.12+** (disarankan 22 LTS). Bisa memakai **npm** atau **pnpm** (versi 8 sampai 12), di Windows, macOS, maupun Linux.

```bash
# npm                          # pnpm
npm install                    pnpm install
npm run dev                    pnpm dev
```

`dev` menjalankan server (http://localhost:8787) dan halaman demo widget (http://localhost:5173) sekaligus. Saat pertama kali jalan, `packages/server/.env` dan `tenants.json` dibuat otomatis dari file contohnya. Default-nya memakai **AI mock**, jadi langsung bisa dicoba tanpa API key dan tanpa database. Halaman demo punya tombol **Login/Logout** tiruan untuk mencoba alur login.

Perintah lain:

| npm | pnpm | Fungsi |
|---|---|---|
| `npm run dev:server` | `pnpm dev:server` | Server saja |
| `npm run dev:widget` | `pnpm dev:widget` | Halaman demo widget saja |
| `npm run build` | `pnpm build` | Build semua paket + zip plugin WordPress |
| `npm run typecheck` | `pnpm typecheck` | Cek tipe TypeScript |
| `npm run ingest -- --tenant demo --dir ./docs` | `pnpm ingest --tenant demo --dir ./docs` | Impor dokumen RAG |

Untuk npm, argumen tambahan harus ditulis setelah `--`. Path `--dir` dihitung dari folder tempat perintah dijalankan.

Contoh lengkap semua fitur (login, RAG, tools) ada di `packages/server/tenants.full-example.json`. Fitur RAG dan tools butuh PostgreSQL + pgvector:
```bash
psql -d app_db -f packages/server/sql/000-demo-schema.sql   # tabel contoh (opsional)
psql -d app_db -f packages/server/sql/readonly-user.sql
psql -d app_db -f packages/server/sql/001-rag.sql
npm run ingest -- --tenant demo --dir packages/server/docs-example
```
Server menolak start dengan pesan yang jelas jika fitur aktif tetapi konfigurasinya belum lengkap.

### Kalau ada error
| Pesan | Penyebab & solusi |
|---|---|
| `pnpm: command not found` / `'pnpm' is not recognized` | pnpm belum terpasang: `npm install -g pnpm`, atau pakai perintah npm saja |
| `ERR_PNPM_IGNORED_BUILDS` | Versi lama proyek ini. Pastikan `pnpm-workspace.yaml` berisi `allowBuilds: { esbuild: true }`, atau jalankan `pnpm approve-builds --all` |
| `ERR_PNPM_FETCH_404 @chatbot-kit/widget` | File `.npmrc` / `pnpm-workspace.yaml` tidak ikut tersalin. Keduanya wajib ada di root |
| `Node.js ... terlalu lama` | Upgrade Node ke 20.12+ |
| `Port 8787 sudah dipakai` | Ganti `PORT` di `packages/server/.env` |
| `Konfigurasi tidak valid: ...` | Pesan menyebut variabel/fitur yang kurang; perbaiki `.env` atau `tenants.json` |

Untuk AI sungguhan, isi `AI_PROVIDER=openai` + `OPENAI_API_KEY`, atau `AI_PROVIDER=anthropic` + `ANTHROPIC_API_KEY` dan `AI_MODEL`.

## Cara memasang

### HTML biasa / framework apa pun
```html
<chatbot-widget api-url="https://chat-api.domainmu.com" public-key="pk_xxx"
  title="Asisten" greeting="Halo!" primary-color="#4f46e5"></chatbot-widget>
<script src="https://cdn.domainmu.com/chatbot-widget.iife.js"
  integrity="sha384-..." crossorigin="anonymous" defer></script>
```

### Next.js
```tsx
// app/layout.tsx
import { Chatbot } from "@chatbot-kit/react";

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="id">
      <body>
        {children}
        <Chatbot apiUrl={process.env.NEXT_PUBLIC_CHATBOT_API_URL!} publicKey={process.env.NEXT_PUBLIC_CHATBOT_KEY!} />
      </body>
    </html>
  );
}
```
Komponen ini sudah `"use client"` dan memuat widget hanya di browser, jadi aman untuk Server Components.

### Laravel
```bash
composer require chatbot-kit/laravel        # atau lewat "repositories" path saat development
cp packages/widget/dist/chatbot-widget.iife.js packages/laravel/dist/   # setelah npm run build, sebelum publish aset
php artisan vendor:publish --tag=chatbot-config
php artisan vendor:publish --tag=chatbot-assets
```
`.env`:
```
CHATBOT_API_URL=https://chat-api.domainmu.com
CHATBOT_PUBLIC_KEY=pk_xxx
```
Di layout Blade, sebelum `</body>`:
```blade
<x-chatbot />
{{-- atau override per halaman --}}
<x-chatbot title="Bantuan Toko" primary-color="#16a34a" position="left" />
```

### WordPress
1. `npm run build` (atau `pnpm build`) menghasilkan **`packages/wordpress/dist/chatbot-kit.zip`**.
2. Di wp-admin: **Plugins → Add New → Upload Plugin**, pilih zip itu, lalu aktifkan.
3. Buka **Settings → Chatbot Kit**, isi API URL dan public key, lalu centang **Aktifkan**. Halaman ini juga mengecek koneksi ke server chatbot dan menampilkan origin situs yang perlu ditambahkan ke `allowedOrigins` tenant.

Login pengguna WordPress (opsional):
- Centang **Login pengguna WordPress**, lalu isi rahasia login. Lebih aman lewat `wp-config.php`: `define('CHATBOT_KIT_USER_TOKEN_SECRET', '...');`. Nilainya harus sama dengan env `auth.userTokenSecretEnv` tenant.
- Token diambil lewat `admin-ajax.php?action=chatbot_kit_token`, bukan REST API (`/wp-json`). REST API menganggap pengguna sebagai tamu kalau tidak ada nonce. Token juga tidak pernah ditaruh di HTML, jadi **aman dipakai bersama WP Rocket, LiteSpeed Cache, dan plugin cache lain**.
- `sub` token = ID pengguna WordPress.

Konten WordPress sebagai sumber jawaban (RAG). Jalankan di server chatbot, misalnya lewat cron setiap jam:
```bash
npm run ingest -- --tenant demo --wp https://tokomu.com --prune
# tipe konten lain (custom post type / produk WooCommerce yang tampil di REST):
npm run ingest -- --tenant demo --wp https://tokomu.com --wp-types posts,pages,product --prune
```
Yang diambil hanya konten publik lewat REST API. Draft, post privat, dan post berpassword tidak ikut. `--prune` hanya menghapus dokumen WordPress yang sudah dihapus dari situs; dokumen dari `--dir` tidak tersentuh.

Untuk developer tema:
```php
// Sembunyikan chatbot di halaman checkout WooCommerce
add_filter('chatbot_kit_should_render', fn($show) => $show && ! (function_exists('is_checkout') && is_checkout()));
// Ubah atribut widget
add_filter('chatbot_kit_widget_attributes', function ($attrs) { $attrs['title'] = 'Bantuan'; return $attrs; });
```

### Atribut widget
| Atribut | Keterangan |
|---|---|
| `api-url` | URL server chatbot (wajib https kecuali localhost) |
| `public-key` | Key tenant |
| `title`, `greeting`, `placeholder` | Teks UI |
| `primary-color` | Warna utama (divalidasi sebagai warna CSS) |
| `position` | `right` (default) / `left` |
| `theme` | `light` / `dark` (default mengikuti sistem) |
| `user-token-endpoint` | Endpoint same-origin yang mengembalikan `{ token }` untuk pengguna login (opsional) |
| `session-key` | Ubah nilainya saat login/logout agar sesi & riwayat percakapan di-reset |

Method: `el.open()`, `el.close()`, `el.resetSession()`. Event: `chatbot:open`, `chatbot:close`.

## Fitur per tenant (`tenants.json`)

```jsonc
{
  "id": "demo",
  "publicKey": "pk_demo_123",
  "allowedOrigins": ["https://tokomu.com"],
  "systemPrompt": "Kamu asisten CS Toko Demo...",

  "auth": {                       // opsional, default "public"
    "mode": "optional",           // public | optional | required
    "userTokenSecretEnv": "DEMO_USER_TOKEN_SECRET",  // NAMA env, bukan rahasianya
    "shareNameWithAI": false      // kirim nama pengguna ke AI?
  },

  "rag": {                        // opsional, default nonaktif
    "enabled": true,
    "mode": "inject",             // inject: selalu cari dokumen | tool: AI memutuskan sendiri
    "topK": 4,
    "minScore": 0.3,              // ambang kemiripan (0–1)
    "strict": false,              // true = hanya boleh menjawab dari dokumen
    "showSources": true           // tampilkan chip "Sumber:" di bawah jawaban
  },

  "tools": ["cekStatusPesanan", "cariProduk", "pesananSaya"]   // opsional
}
```

| Kombinasi | Hasil |
|---|---|
| Tanpa `auth`, `rag`, `tools` | Chatbot umum, hanya systemPrompt |
| `rag.enabled` | Menjawab dari dokumen + menampilkan sumber |
| `auth.mode: optional` + tool `pesananSaya` | Tamu bisa chat; pengguna login bisa tanya "pesanan saya" |
| `auth.mode: required` | Widget menampilkan "Silakan login" untuk tamu |

`tenants.json` aman di-commit karena hanya berisi nama env var, bukan rahasianya. Nama tool yang salah ketik atau fitur yang konfigurasinya kurang membuat server gagal start dengan pesan yang jelas.

## RAG (jawaban dari dokumen)

1. Jalankan `sql/001-rag.sql` (butuh pgvector). Kolom `vector(1536)` harus sama dengan `EMBEDDING_DIMENSIONS`.
2. Letakkan dokumen `.md` / `.txt` di satu folder. Front matter opsional untuk judul dan link sumber:
   ```md
   ---
   title: Kebijakan Pengembalian
   url: https://tokomu.com/bantuan/retur
   ---
   ```
3. Impor:
   ```bash
   npm run ingest -- --tenant demo --dir ./docs --prune     # atau: pnpm ingest --tenant demo --dir ./docs --prune
   ```
   File yang tidak berubah dilewati (hash sha256). `--prune` menghapus dokumen yang filenya sudah dihapus. Jalankan ulang setiap dokumen berubah, misalnya lewat CI.

Catatan:
- Embedding memakai OpenAI (`text-embedding-3-small`) karena Anthropic tidak menyediakan embedding. Model chat tetap bisa Claude.
- `EMBEDDING_PROVIDER=mock` hanya mencocokkan kata persis, khusus untuk development.
- Mulai dengan `minScore` 0.3, lalu naikkan jika jawaban sering memakai dokumen yang tidak relevan.
- Isi dokumen diperlakukan sebagai data, bukan instruksi. Tetap hanya impor dokumen dari sumber tepercaya, karena dokumen yang berisi teks berbahaya bisa memengaruhi jawaban.
- Untuk banyak tenant dengan jutaan potongan, aktifkan `SET hnsw.iterative_scan = relaxed_order` (pgvector ≥ 0.8) agar filter `tenant_id` tetap mengembalikan hasil cukup.

## Login pengguna

```
Browser ──cookie──▶ backend situsmu (/chatbot/token) ──▶ { token }   (JWT 5 menit, ditandatangani rahasia tenant)
Browser ──token───▶ server chatbot /v1/session      ──▶ sesi berisi userId → tool personal aktif
```

Server chatbot tidak pernah melihat cookie atau password. Ia hanya percaya pada token yang ditandatangani rahasia bersama (`DEMO_USER_TOKEN_SECRET`), dengan `aud` = publicKey tenant dan umur maksimal 10 menit.

### Laravel
`.env` aplikasi Laravel:
```
CHATBOT_USER_TOKEN_ENABLED=true
CHATBOT_USER_TOKEN_SECRET=<sama dengan DEMO_USER_TOKEN_SECRET di server chatbot>
```
Paket otomatis mendaftarkan route `GET /chatbot/token` (middleware `web`, `auth`, `throttle`), dan `<x-chatbot />` otomatis memakai route itu. Ubah guard atau middleware di `config/chatbot.php`. Untuk mengirim nama pengguna ke AI, isi `name_attribute` dan aktifkan `shareNameWithAI` di tenant.

### Next.js
```ts
// app/api/chatbot-token/route.ts
import { createUserToken } from "@chatbot-kit/react/server";
import { auth } from "@/auth"; // Auth.js / Clerk / sesi milikmu

export async function GET() {
  const session = await auth();
  if (!session?.user?.id) return Response.json({ error: "Unauthenticated" }, { status: 401 });
  const token = await createUserToken({
    userId: session.user.id,
    publicKey: process.env.NEXT_PUBLIC_CHATBOT_KEY!,
    secret: process.env.CHATBOT_USER_TOKEN_SECRET!,   // tanpa NEXT_PUBLIC_: tidak boleh sampai ke browser
  });
  return Response.json({ token }, { headers: { "Cache-Control": "no-store" } });
}
```
```tsx
<Chatbot
  apiUrl={process.env.NEXT_PUBLIC_CHATBOT_API_URL!}
  publicKey={process.env.NEXT_PUBLIC_CHATBOT_KEY!}
  userTokenEndpoint="/api/chatbot-token"
  sessionKey={user?.id ?? "guest"}   // berubah saat login/logout → percakapan lama dihapus
/>
```
`@chatbot-kit/react/server` memakai `server-only`, jadi build akan gagal kalau tidak sengaja di-import dari komponen client.

### Situs lain (PHP native, Express, Django, dll.)
Buat endpoint same-origin yang mengembalikan `{ "token": "<JWT HS256>" }` dengan klaim `sub`, `aud` (= publicKey), `iat`, `exp` (≤ 600 detik), lalu pasang `user-token-endpoint="/path-endpoint"` di widget. Lihat `packages/laravel/src/UserToken.php` sebagai acuan.

## Responsive

- **Desktop:** panel mengambang 380×600, menyesuaikan ukuran layar dengan `min()` dan `100dvh`.
- **Ponsel (≤640px) dan landscape pendek (tinggi ≤500px):** panel layar penuh, tombol launcher disembunyikan, scroll halaman dikunci.
- **Keyboard virtual:** tinggi panel mengikuti `visualViewport`, jadi kolom input tidak tertutup keyboard.
- **iPhone berponi/home bar:** `env(safe-area-inset-*)`. Situs host perlu `viewport-fit=cover` di meta viewport.
- **Input font 16px:** mencegah iOS Safari zoom otomatis. Target sentuh minimal 44px.
- **Aksesibilitas:** dark mode otomatis, `prefers-reduced-motion`, `role="dialog"`/`role="log"` + `aria-live`, tombol Esc untuk menutup, focus dikembalikan ke launcher.
- **Isolasi CSS:** Shadow DOM, sehingga CSS situs host (Bootstrap, Tailwind, dll.) tidak merusak widget dan sebaliknya.

### Pengujian tampilan (Playwright)
`npm run test:e2e -w @chatbot-kit/widget` membangun widget lalu menjalankan tes di Chromium dan Firefox pada 8 ukuran layar
(desktop, laptop kecil, tablet, Android, iPhone, 320px, landscape). Server dan API dipalsukan, jadi tidak butuh API key.
Yang diperiksa: posisi dan ukuran panel, overflow, target sentuh 44px, mode gelap, isolasi dari CSS situs yang agresif,
header sticky/admin bar ala WordPress, render Markdown, dan XSS. Screenshot disimpan di `packages/widget/test-results/`.
WebKit (Safari) bersifat opt-in: `WEBKIT=1 npm run test:e2e -w @chatbot-kit/widget` (di Linux butuh `sudo npx playwright install-deps webkit`).

**Batasan yang sudah diketahui:** pasang `<chatbot-widget>` langsung di `<body>`, bukan di dalam elemen yang punya
`transform`, `filter`, atau `perspective`. CSS membuat `position: fixed` relatif ke elemen itu, sehingga widget tidak menempel di sudut layar.

## Keamanan

### Alur autentikasi
```
Browser ──(publicKey + Origin)──▶ POST /v1/session ──▶ token JWT 15 menit, terikat ke origin
Browser ──(Bearer token)────────▶ POST /v1/chat    ──▶ cek token + origin + rate limit → AI → SSE
```

| Ancaman | Mitigasi |
|---|---|
| Widget dipasang di situs orang lain | Whitelist origin per tenant di `/session` dan `/chat`; CORS tanpa `*` |
| Token dicuri | Umur 15 menit, terikat ke origin, disimpan di memori (bukan localStorage), tanpa cookie |
| Spam / tagihan AI membengkak | Rate limit per IP, per IP+tenant, dan per tenant; `maxOutputTokens`; batas 20 pesan × 2000 karakter; body maks 32 KB; panggilan AI dihentikan saat pengguna menutup tab |
| XSS dari jawaban AI | Tidak ada `innerHTML` untuk konten dinamis; link hanya `http(s)` dengan `rel="noopener noreferrer"`; Shadow DOM `closed` |
| Prompt injection mengubah aturan | Role `system` dari klien ditolak; aturan dasar selalu ditambahkan server; hasil tool diperlakukan sebagai data |
| AI merusak atau membocorkan DB | AI tidak menulis SQL. Hanya tool berparameter, user DB read-only, transaksi `READ ONLY`, `statement_timeout`, `tenant_id` diambil dari token, kolom dibatasi |
| Kebocoran detail error | Klien hanya menerima pesan umum; detail ada di log server dengan `requestId` |
| Token login dipalsukan / dipakai ulang | JWT HS256 dengan rahasia per tenant, `aud` wajib = publicKey, umur ≤ 10 menit, endpoint token wajib same-origin |
| Melihat data pengguna lain | `userId` hanya dari token terverifikasi; tool personal tidak aktif untuk tamu; query selalu memfilter `tenant_id` + `user_id` |
| Riwayat chat terlihat pengguna berikutnya | Riwayat hanya di memori; dihapus saat `session-key` berubah (login/logout) |
| Prompt injection lewat dokumen RAG | Konteks dibungkus `<dokumen>` dan ditandai sebagai data; skrip ingest memakai user DB terpisah yang hanya bisa menulis `rag_chunks` |
| Script widget dimodifikasi di CDN | Subresource Integrity (`integrity="sha384-..."`) |
| Header keamanan | `secureHeaders` (CSP `default-src 'none'`, HSTS, nosniff, frame-ancestors) |

**Catatan jujur:** header `Origin` bisa dipalsukan oleh klien non-browser (curl, bot). Whitelist origin melindungi dari *situs lain* yang memasang widget, tetapi tidak dari bot. Pertahanan terhadap bot adalah rate limit dan batas biaya. Data pribadi pengguna hanya boleh diakses lewat tool `requiresUser`, yang aktif setelah login (bagian **Login pengguna**).

Tool `cekStatusPesanan` untuk tamu bekerja seperti nomor resi: siapa pun yang tahu kodenya bisa melihat status. Kalau itu tidak bisa diterima, hapus tool tersebut dari tenant dan pakai `pesananSaya` dengan `auth.mode` optional/required.

### Checklist sebelum produksi
- [ ] `SESSION_SECRET` acak ≥32 karakter, disimpan di secret manager
- [ ] Semua `allowedOrigins` https (server menolak start jika tidak)
- [ ] `TRUST_PROXY=true` hanya jika berada di belakang proxy tepercaya
- [ ] Rate limiter dipindah ke Redis jika server lebih dari satu instance
- [ ] Batas pemakaian/biaya harian per tenant di dashboard provider AI
- [ ] User DB read-only dengan grant per kolom (`server/sql/readonly-user.sql`)
- [ ] `DATABASE_URL_INGEST` hanya ada di mesin/CI yang menjalankan ingest, tidak di server chat
- [ ] Rahasia login per tenant berbeda-beda dan sama persis di server chatbot & backend situs
- [ ] `AI_PROVIDER`/`EMBEDDING_PROVIDER` bukan `mock` (server menolak mock di produksi)
- [ ] File widget di CDN dengan hash SRI: `openssl dgst -sha384 -binary chatbot-widget.iife.js | openssl base64 -A`
- [ ] Kebijakan privasi: apakah isi chat disimpan, berapa lama, dan dikirim ke provider AI mana
- [ ] CSP situs host mengizinkan `script-src` ke CDN widget dan `connect-src` ke API chatbot

## Menambah tool database

Tambahkan entri di `TOOL_REGISTRY` (`packages/server/src/tools.ts`), lalu aktifkan per tenant lewat `"tools": [...]`. Tandai `requiresUser: true` untuk tool yang membaca data milik pengguna. Pola yang harus dijaga:
1. Definisikan input dengan zod seketat mungkin (regex, panjang maksimal).
2. Tulis SQL berparameter sendiri. Jangan pernah meneruskan SQL dari AI.
3. Selalu filter dengan `tenant.id` (dan `userId` untuk data personal) dari konteks, bukan dari input AI.
4. Kembalikan hanya kolom yang perlu dilihat pengguna, dengan `LIMIT`.
5. Jangan buat tool yang menulis data tanpa langkah konfirmasi eksplisit dari pengguna.

## Langkah berikutnya
- Ingest dari PDF / URL / Notion, bukan hanya .md dan .txt
- Tenant dan riwayat chat di database, plus dashboard admin
- Menyimpan percakapan per sesi (dengan persetujuan pengguna)
- Tes E2E (Playwright) untuk widget di berbagai ukuran layar
# chatbot-kit
