<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/hero-intl-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/hero-intl-light.png" />
    <img alt="Mozhenzhen — Agent Skill resmi dan 22 alat MCP hanya-baca tanpa kunci" src="../../assets/hero-intl-light.png" width="100%" />
  </picture>
</div>

<h3 align="center">Sebelum beli AI, cek Mozhenzhen dulu — Agent Skill resmi dan 22 MCP publik hanya-baca tanpa kunci</h3>

<!-- mzz:lang-switcher:start -->
<p align="center">
  <a href="../../README.md">简体中文</a> ·
  <a href="README.zh-hant.md">繁體中文</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.pt.md">Português</a> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="README.vi.md">Tiếng Việt</a> ·
  <a href="README.th.md">ไทย</a> ·
  <strong>Bahasa Indonesia</strong>
</p>
<!-- mzz:lang-switcher:end -->

<p align="center">
  <a href="https://mozhenzhen.com/id/ai-assistant"><img alt="Website" src="https://img.shields.io/badge/Website-mozhenzhen.com-ffcc32?style=flat-square&labelColor=1f2129&color=ffcc32" /></a>
  <a href="https://mozhenzhen.com/api/mzz/mcp"><img alt="22 Read-Only MCP Tools" src="https://img.shields.io/badge/MCP%20Tools-22%20Read--Only-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="https://mozhenzhen.com/id/ai-assistant"><img alt="Zero-Key Free" src="https://img.shields.io/badge/Auth-Zero--Key%20Free-0f7a49?style=flat-square&labelColor=1f2129&color=0f7a49" /></a>
  <a href="../../LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
  <a href="README.en.md"><img alt="13 Languages" src="https://img.shields.io/badge/Languages-13-4b4f57?style=flat-square&labelColor=1f2129&color=4b4f57" /></a>
</p>

<p align="center">
  <a href="https://mozhenzhen.com/id">Situs resmi mozhenzhen.com</a> ·
  <a href="https://github.com/mozhenzhen">Halaman GitHub</a> ·
  <a href="https://github.com/mozhenzhen/ai-pricing-and-free-quota">Repositori data perbandingan harga publik</a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-skill"><strong>Agent Skill dan MCP</strong></a> ·
  <a href="https://github.com/mozhenzhen/mozhenzhen-cli">CLI uji keaslian model</a>
</p>

---

**[Mozhenzhen](https://mozhenzhen.com/id)** adalah repositori integrasi Agent Skill (`SKILL.md`) dan MCP publik hanya-baca yang dikelola resmi. Setelah dipasang, asisten coding atau AI chat Anda dapat langsung menanyakan data publik Mozhenzhen, tanpa pendaftaran, tanpa login, dan sama sekali tidak meminta API Key; setiap kesimpulan menyertakan tautan halaman asli `mozhenzhen.com` yang dapat diverifikasi.

> **Posisi netral**: Gratis untuk pengguna · Tidak menjual layanan AI sendiri · Peringkat tidak dapat dibeli · Sumber dapat diverifikasi

---

## Pahami dalam 3 detik: apa yang bisa langsung dicek AI untuk Anda setelah dipasang

> **Data per · 2026-12-23** · [Tabel yang diperbarui setiap hari](https://github.com/mozhenzhen/ai-pricing-and-free-quota/tree/main/data)

| Uji keaslian model dan perbandingan Penyedia API | Paket dan Langganan resmi global | Kuota gratis harian dan Relay gratis | Startup AI dan dukungan komputasi |
| :--- | :--- | :--- | :--- |
| Mencakup **10,900+** Penyedia API dan **1,300+** arsip model publik. Periksa catatan uji keaslian 30 hari terakhir, harga resmi vs harga aktual Penyedia API dan harga cache, untuk menilai apakah channel saat ini terlalu mahal. | Bandingkan **143** paket bulanan dan paket coding yang dijual (dihitung berdasarkan anggaran, pemakaian bulanan, dan rasio cache hit 0%/50%/95%/99%), serta bandingkan harga Langganan resmi dan Gift Card di berbagai region global. | Lihat **124** kuota AI gratis resmi dan **103** Relay gratis, lengkap dengan siklus pembaruan, model yang tersedia, tanggal verifikasi dan tenggat, serta tautan klaim resmi. | Mencakup **30** kredit cloud startup tanpa ekuitas dari perusahaan besar, **6,900+** Aplikasi AI dalam toolbox, **22** panduan pengurusan kualifikasi startup, kawasan kebijakan OPC nasional, dan kalkulator biaya tahun pertama. |

---

## Mulai dalam satu langkah

### Cara 1: Pasang Agent Skill resmi (direkomendasikan untuk asisten coding)

Cocok untuk klien yang mendukung standar Agent Skills seperti Claude Code, Cursor, Codex, OpenClaw, Windsurf, Antigravity, dan lainnya:

```bash
npx skills add mozhenzhen/mozhenzhen-skill
```

### Cara 2: Koneksi langsung ke MCP hanya-baca tanpa kunci (Streamable HTTP)

Dengan MCP, Asisten AI Anda dapat otomatis melakukan kueri publik real-time dalam percakapan, tanpa kunci autentikasi apa pun:

- **Endpoint publik hanya-baca**: `https://mozhenzhen.com/api/mzz/mcp`
- **Panduan grafis dan uji coba online tanpa instalasi**: <https://mozhenzhen.com/id/ai-assistant>

---

## Konfigurasi koneksi klien populer (salin langsung pakai)

### Claude Code

```bash
# 1. Pasang Agent Skill (atau tulis manual ke ~/.claude/skills/mozhenzhen/SKILL.md)
npx skills add mozhenzhen/mozhenzhen-skill

# 2. Tambahkan server MCP hanya-baca tanpa kunci
claude mcp add --transport http mozhenzhen https://mozhenzhen.com/api/mzz/mcp
```

### Cursor

Jalankan `npx skills add mozhenzhen/mozhenzhen-skill` terlebih dahulu, lalu tambahkan di **Settings > Tools & MCP** Cursor (atau `.cursor/mcp.json` proyek):

```json
{
  "mcpServers": {
    "mozhenzhen": {
      "url": "https://mozhenzhen.com/api/mzz/mcp"
    }
  }
}
```

### Codex

```bash
# 1. Pasang Agent Skill (bisa juga unduh dengan curl ke ~/.codex/skills/mozhenzhen/SKILL.md)
npx skills add mozhenzhen/mozhenzhen-skill

# 2. Tambahkan server MCP hanya-baca tanpa kunci
codex mcp add mozhenzhen --url https://mozhenzhen.com/api/mzz/mcp
```

Jika perlu menulis secara manual ke `~/.codex/config.toml`:

```toml
[mcp_servers.mozhenzhen]
url = "https://mozhenzhen.com/api/mzz/mcp"
```

### OpenClaw

```bash
# Cara A: Pasang melalui Skills CLI standar
npx skills add mozhenzhen/mozhenzhen-skill

# Cara B: Tulis langsung dari sumber situs resmi ke direktori skill lokal
mkdir -p ~/.openclaw/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.openclaw/skills/mozhenzhen/SKILL.md
```

Jika Anda mengaktifkan plugin klien MCP di OpenClaw, cukup arahkan endpoint Streamable HTTP remote ke `https://mozhenzhen.com/api/mzz/mcp` (tanpa perlu mengisi header autentikasi).

<details>
<summary>Klien lain (Cherry Studio / Streamable HTTP umum / AI chat sehari-hari / fallback tanpa MCP)</summary>

#### 1. Cherry Studio dan klien MCP Streamable HTTP umum

Di pengaturan MCP klien, pilih tipe **Streamable HTTP**, masukkan alamat `https://mozhenzhen.com/api/mzz/mcp`, tanpa perlu mengisi kunci. Klien yang mendukung impor JSON dapat langsung menggunakan:

```json
{
  "mcpServers": {
    "mozhenzhen": {
      "url": "https://mozhenzhen.com/api/mzz/mcp"
    }
  }
}
```

#### 2. AI chat sehari-hari (ChatGPT / Kimi / Doubao / Claude, dll.)

Unduh [`https://mozhenzhen.com/SKILL.md`](https://mozhenzhen.com/SKILL.md) (atau [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) dari repositori ini) lalu unggah ke jendela percakapan, atau kirim langsung teks panduan berikut ke AI yang mendukung koneksi internet:

> Silakan baca dulu petunjuk penggunaan di `https://mozhenzhen.com/SKILL.md`. Nanti saat saya bertanya tentang keaslian Penyedia API, harga model, paket bulanan, perbandingan Langganan resmi, Kuota AI Gratis, atau dukungan cloud startup dari perusahaan besar, bantu saya mengecek data publik Mozhenzhen sesuai petunjuk ini, dan sertakan tautan halaman asli situs resmi di setiap kesimpulan.

#### 3. Unduh Skill manual dan fallback HTTP / Markdown tanpa MCP

```bash
# Unduh manual ke Claude Code (untuk Codex, ganti .claude dengan .codex)
mkdir -p ~/.claude/skills/mozhenzhen && curl -fsSL https://mozhenzhen.com/SKILL.md -o ~/.claude/skills/mozhenzhen/SKILL.md

# Jika MCP belum terpasang, bisa langsung uji via JSON-RPC HTTP (maksimal 3 item per batch)
curl -fsSL -X POST https://mozhenzhen.com/api/mzz/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_model_prices","arguments":{"model":"claude-opus-4-6","limit":5}}}'
```

Jika klien hanya mendukung pembacaan halaman web, Anda juga dapat langsung mengakses halaman Markdown teks biasa pendamping dan indeks seluruh situs:

- Dokumen pendamping halaman entitas: `/models/{slug}.md`, `/providers/{slug}.md`, `/relay-market/{brand}.md`, `/software/{slug}.md`, `/plans/{slug}.md`, `/wool/{slug}.md`, `/guides/{slug}.md`, `/ai-accounts/providers/{id}.md`, `/ai-accounts/official-prices/{product}/{plan}.md`, `/ai-accounts/gift-cards/{brand}/{region}.md`
- Indeks situs: `https://mozhenzhen.com/llms.txt` dan `https://mozhenzhen.com/llms-full.txt`

</details>

---

## Cara kerja

```mermaid
flowchart LR
    A["Asisten AI Anda<br/>Claude Code / Cursor / Codex / OpenClaw"] --> B["Deskripsi skill SKILL.md<br/>Alur kerja kueri dan batasan standar objektif"]
    A --> C["Endpoint MCP tanpa kunci<br/>POST /api/mzz/mcp"]
    B -.->|"Panduan kombinasi panggilan sesuai skenario"| C
    C --> D["Replika hanya-baca publik Mozhenzhen<br/>22 alat (15 inti + 7 startup)"]
    D --> E["Hasil terstruktur dan tautan halaman asli<br/>https://mozhenzhen.com/..."]
```

---
## Daftar 22 Alat MCP Read-Only Tanpa Kunci

Saat ini tersedia secara publik **22 alat read-only** (versi protokol `2025-06-18` / `2025-03-26` / `2024-11-05`, `GET https://mozhenzhen.com/api/mzz/mcp` dapat langsung menarik daftar JSON real-time):

| Grup | Jumlah | Ringkasan cakupan |
| :--- | :---: | :--- |
| **Alat evaluasi inti dan perbandingan harga** | **15 item** | Penyaringan/profil/uji keaslian Penyedia API, perbandingan harga aktual model, uji mandiri mahal atau tidak, indeks pasar Penyedia API, perbandingan paket bulanan dan paket coding, perbandingan Langganan resmi dan Gift Card global, kuota gratis harian, Relay gratis, penurunan harga dan peringatan risiko terkini, akun dan Panduan AI |
| **Alat Startup AI dan sumber daya komputasi** | **7 item** | Perbandingan lintas kota kebijakan OPC nasional dan voucher komputasi, taman OPC dan workstation bebas sewa, 30 kredit cloud startup tanpa ekuitas dari perusahaan besar, kotak alat 6.900+ Aplikasi AI, 22 panduan kualifikasi startup, studi kasus nyata Startup AI, kalkulator biaya tahun pertama dan penghematan |

<details>
<summary>Perluas untuk melihat: evaluasi inti, perbandingan harga, kuota gratis, dan panduan penggunaan (15 item)</summary>

| Nama alat | Skenario penggunaan | Parameter kunci | Poin yang dikembalikan |
| :--- | :--- | :--- | :--- |
| `search_providers` | Cari Penyedia API yang andal | `keyword?`, `brand?`, `operating?`, `min_pass_rate?`, `sort?`, `limit?` | Daftar situs, status operasional, jumlah model yang tercakup, tingkat kelulusan uji keaslian, referensi harga, dan tautan halaman utama |
| `get_provider_detail` | Lihat profil satu Penyedia API | `query` (wajib), `price_limit?` | Status operasional, situs resmi terverifikasi, harga aktual model representatif (grup/saluran/harga cache/hari observasi), uji keaslian 30 hari terakhir, reputasi, dan peringatan risiko |
| `check_provider_verification` | Lihat catatan uji keaslian Penyedia API | `query` (wajib) | Tingkat kelulusan uji keaslian 30 hari terakhir dan kumulatif, jumlah ketidakcocokan identitas, dan tautan laporan uji keaslian publik terbaru |
| `compare_model_prices` | Bandingkan harga aktual model | `model` (wajib), `limit?` | Harga referensi resmi dibandingkan harga aktual Penyedia API yang lolos uji keaslian dalam 30 hari terakhir (grup, saluran, harga baca/tulis cache, ekuivalen diskon, hari observasi) |
| `check_price_fairness` | Uji apakah saluran saat ini terlalu mahal | `provider` (wajib), `model` (wajib) | Membandingkan harga saat ini, harga terendah yang lolos uji keaslian dalam 30 hari terakhir, dan harga referensi resmi; mengembalikan kesimpulan intuitif serta tautan alternatif |
| `get_relay_market_prices` | Lihat kondisi pasar Penyedia API | `brand?`, `model?`, `limit?` | Mengembalikan median tiap saluran sebagai ekuivalen diskon dari harga resmi berdasarkan merek atau model, perubahan 7 hari terakhir, dan jumlah situs yang menjual |
| `compare_subscription_plans` | Perbandingan paket bulanan dan paket coding | `model?`, `keyword?`, `domestic_only?`, `max_price_cny?`, `monthly_yi?`, `cache_percent?`, `night_only?`, `include_team?`, `sort?`, `limit?` | Menggunakan kumpulan data dan skor komprehensif yang sama dengan situs resmi; menghitung Token yang tersedia per bulan dan biaya per 100 juta berdasarkan model dan rasio cache hit (0%/50%/95%/99%) |
| `compare_official_subscription_prices` | Perbandingan Langganan resmi antarwilayah global | `product?`, `plan?`, `region?`, `channel?`, `limit?` | Harga Langganan resmi di berbagai negara dan wilayah yang diverifikasi dalam 7 hari terakhir (situs resmi / App Store / Google Play) dan peringkat ekuivalen dalam RMB |
| `compare_gift_card_prices` | Perbandingan Gift Card global | `brand?`, `region?`, `denomination?`, `limit?` | Nilai nominal isi ulang langsung resmi Apple / Google Play dan saluran publik, harga aktual, ekuivalen RMB, dan metode pembayaran |
| `list_daily_wool` | Ambil Kuota AI Gratis Harian resmi | `cycle?`, `api_only?`, `limit?` | Siklus penyegaran, estimasi nilai, model yang tersedia, tanggal verifikasi dan berakhir, pintu masuk klaim resmi, dan tautan tutorial |
| `list_free_relays` | Cari Relay gratis | `keyword?`, `open_only?`, `limit?` | Status pendaftaran terbuka, model yang tersedia, kuota dan penjelasan batasan, serta tautan halaman detail di situs |
| `get_daily_updates` | Lihat penurunan harga dan peringatan risiko terkini | `days?` (1–7), `kind?`, `limit?` | Dinamika publik 1–7 hari terakhir: penurunan harga Penyedia API, temuan ketidakcocokan identitas, dan peringatan penghentian layanan |
| `search_account_guides` | Cari akun dan Panduan AI | `keyword?`, `kind?`, `limit?` | Ringkasan manual merek dan entri umum, poin kepatuhan pencegahan pemblokiran, tanggal verifikasi, dan tautan `/guides/{slug}` |
| `get_account_guide` | Baca satu Panduan AI | `slug` (wajib) | Kesimpulan inti, tingkatan paket, perbandingan jalur, penanganan masalah umum, dan tautan halaman pendamping `.md` |
| `search_account_market` | Lihat akun publik dan harga isi ulang | `kind?`, `brand?`, `keyword?`, `buy_method?`, `limit?` | Harga produk yang dijual publik, durasi, status pemenuhan garansi, atau tautan profil penyedia layanan publik |

</details>

<details>
<summary>Perluas untuk melihat: Startup AI, kebijakan OPC, dan dukungan komputasi cloud (7 item)</summary>

| Nama alat | Skenario penggunaan | Parameter kunci | Poin yang dikembalikan |
| :--- | :--- | :--- | :--- |
| `search_opc_policies` | Lihat kebijakan OPC nasional dan voucher komputasi | `city?`, `policy_type?`, `keyword?`, `verified_only?`, `compare_cities?`, `limit?` | Kebijakan dukungan OPC yang berlaku di tiap daerah serta voucher komputasi/voucher Token, perbandingan lintas kota, teks resmi, dan tautan lampiran |
| `search_opc_parks` | Lihat taman OPC nasional dan reputasinya | `city?`, `keyword?`, `gov_only?`, `supports_desk_registration?`, `limit?` | Workstation bebas sewa, dukungan registrasi workstation, fasilitas komputasi, lokasi presisi, dan ulasan penghuni nyata |
| `search_startup_cloud_credits` | Lihat kredit cloud tanpa ekuitas dari perusahaan besar | `region?`, `category?`, `self_funded_only?`, `keyword?`, `limit?` | 30 paket dukungan Startup AI dan komputasi cloud resmi dari perusahaan besar dalam dan luar negeri (kredit tanpa ekuitas, ambang pengajuan langsung mandiri, dan pintu masuk aplikasi resmi) |
| `search_startup_toolbox` | Lihat kotak alat Startup AI real-time | `scene?`, `open_source_only?`, `free_only?`, `keyword?`, `limit?` | Terhubung langsung ke pustaka 6.900+ Aplikasi AI, menyaring bintang real-time, alternatif open source, dan solusi gratis berdasarkan 6 skenario pengembangan independen utama |
| `get_compliance_guide` | Lihat pengurusan kualifikasi startup dan penghindaran jebakan | `topic?`, `stage?`, `scenario?`, `category?` | 22 panduan praktik siklus penuh: biaya resmi vs harga perantara, langkah mandiri, daftar dokumen, templat pemeriksaan mandiri yang bisa disalin, dan penghindaran jebakan penolakan berkas |
| `search_startup_cases` | Lihat studi kasus nyata Startup AI | `topic?`, `keyword?`, `limit?` | Mengumpulkan monetisasi independen garis depan, praktik rekayasa pengurangan biaya, dan retrospektif penghindaran risiko, disertai tautan teks asli `/news/{slug}` |
| `estimate_startup_plan` | Kalkulator biaya tahun pertama Startup AI | `city?`, `business_model?`, `stage?`, `monthly_yi?`, `team_size?` | Membandingkan secara real-time total pengeluaran tunai tahun pertama jalur konvensional vs jalur hemat, garis burn rate bulanan, jumlah pesanan untuk balik modal, dan kumpulan referensi kebijakan non-garansi/kredit cloud |

</details>

---
## Setelah terpasang, Anda bisa langsung bertanya seperti ini

Pertanyaan berikut dapat langsung disalin ke Asisten AI yang sudah terhubung dengan Skill / MCP Mozhenzhen:

1. **Uji keaslian dan perbandingan harga Penyedia API**
   > Tolong cek berapa harga referensi resmi `Claude Opus 4.6`? Dalam 30 hari terakhir, di antara Penyedia API yang sudah teruji keasliannya di Mozhenzhen, mana saja yang harga aktualnya lebih rendah, sertakan tautan halaman aslinya.
2. **Periksa apakah harga di channel saat ini terlalu mahal**
   > Saya menggunakan `Claude Sonnet 4.6` di sebuah Penyedia API, tolong cocokkan catatan uji keaslian 30 hari terakhir penyedia ini, sekaligus nilai apakah harga saya sekarang kemahalan.
3. **Pilih paket bulanan coding**
   > Anggaran bulanan saya di bawah 100 yuan, perlu dukungan pembelian langsung domestik, penggunaan sekitar 500 juta Token per bulan (dihitung dengan 95% cache hit rate), tolong pilihkan beberapa paket coding AI yang hemat.
4. **Cari kuota API gratis hari ini dan Relay gratis**
   > Hari ini kuota AI gratis resmi apa saja yang mendukung panggilan API dan bisa diklaim? Sekaligus carikan beberapa Relay gratis yang masih membuka pendaftaran.
5. **Hitung biaya Startup AI dan komputasi gratis dari perusahaan besar**
   > Saya seorang diri membangun SaaS AI di Hangzhou, tolong hitung dengan Mozhenzhen biaya tahun pertama, bandingkan kebijakan voucher komputasi OPC Beijing/Hangzhou/Wuhan, lalu daftarkan kuota cloud tanpa ekuitas dari perusahaan besar yang bisa langsung diajukan oleh tim yang dibiayai sendiri.

---

## Batas privasi, standar uji keaslian, dan catatan sinkronisasi

- **Batas tanpa kredensial**: Repositori ini dan MCP publik sama sekali tidak meminta API Key, Token, atau kata sandi akun Anda. Jika Anda perlu menguji langsung antarmuka suatu Penyedia API, silakan kunjungi halaman web [Uji keaslian model Mozhenzhen](https://mozhenzhen.com/id/verify) atau gunakan alat baris perintah open source independen [`mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli).
- **Standar uji keaslian yang objektif**: Uji keaslian Mozhenzhen didasarkan pada **pengambilan sampel independen multi-putaran** yang dibandingkan dengan **sampel acuan resmi**. Hasil yang dikembalikan secara ketat membedakan antara "belum ada sampel uji keaslian", "tidak dapat ditentukan", dan "identitas tidak cocok"; ketika terdeteksi "identitas tidak cocok", hanya kesimpulan publik yang disajikan apa adanya, tanpa dugaan tanpa dasar mengenai model di baliknya, dan juga tidak menampilkan secara publik penilaian latensi atau stabilitas Penyedia API. Informasi perbandingan harga yang melibatkan Hong Kong, Makau, dan Taiwan semuanya ditandai sesuai ketentuan region Tiongkok.
- **Mekanisme sinkronisasi otomatis**: [`skills/mozhenzhen/SKILL.md`](../../skills/mozhenzhen/SKILL.md) setiap hari secara otomatis menyinkronkan dari sumber resmi `https://mozhenzhen.com/SKILL.md` melalui `.github/workflows/sync-skill.yml` (tidak ada commit jika tidak ada perubahan), repositori hanya menyimpan satu berkas skill di jalur standar, memastikan instalasi `npx skills add mozhenzhen/mozhenzhen-skill` bersih tanpa konflik.

---

## Ekosistem open source Mozhenzhen

| Repositori / Pintu masuk | Posisi | Skenario penggunaan |
| :--- | :--- | :--- |
| **[`mozhenzhen/mozhenzhen`](https://github.com/mozhenzhen)** | Halaman utama brand | Memahami dengan cepat kemampuan seluruh situs Mozhenzhen, skala data real-time, dan pintu masuk kerja sama mitra open source |
| **[`mozhenzhen/ai-pricing-and-free-quota`](https://github.com/mozhenzhen/ai-pricing-and-free-quota)** | Repositori data perbandingan harga publik yang disinkronkan harian | Melihat atau mengutip versi Markdown perbandingan harga paket coding, kuota gratis, Relay gratis, dukungan cloud perusahaan besar, dan harga Langganan resmi global |
| **[`mozhenzhen/mozhenzhen-cli`](https://github.com/mozhenzhen/mozhenzhen-cli)** | Alat uji keaslian baris perintah tanpa dependensi | Meluncurkan uji keaslian model dengan satu perintah di terminal, pemeriksaan input tersembunyi dan penagihan cache, serta perbandingan dua situs dalam satu layar |
| **[`mozhenzhen.com/ai-assistant`](https://mozhenzhen.com/id/ai-assistant)** | Integrasi grafis dan uji coba online | Merasakan kueri MCP real-time secara online tanpa instalasi, melihat langkah bergambar untuk berbagai klien |

---

## Kontribusi dan lisensi open source

- Menemukan kesalahan atau kekurangan dokumentasi, perubahan integrasi klien, atau ingin menambahkan terjemahan: silakan baca [Panduan kontribusi](../../CONTRIBUTING.md) atau ajukan [Issue umpan balik](../../.github/ISSUE_TEMPLATE/feedback.md).
- Koreksi data publik situs web atau penambahan petunjuk: silakan langsung menuju [Umpan balik masalah Mozhenzhen](https://mozhenzhen.com/id/feedback).
- Kode dan dokumentasi repositori ini bersumber terbuka berdasarkan [MIT License](../../LICENSE).
