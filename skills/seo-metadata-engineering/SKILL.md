---
name: seo-metadata-engineering
description: "Generate and validate SEO metadata for five targets — Adobe Stock, Pinterest, YouTube, Website, and Publishing — using a stdlib-only validator with explicit quality gates. Use when metadata is needed for a stock batch, a pin, a video, a web page, or a book/novel; when existing metadata must be checked before delivery; or when a batch report needs a pass/fail verdict. The skill only produces and validates metadata; it never uploads or publishes anything."
---

# SEO & Metadata Engineering

Metodologi diadaptasi dari claude-seo (cetak biru audit, schema, dan content brief)
dengan implementasi milik sendiri, Python standard library saja. Format skill
mengikuti standar agentskills. Dua gerbang kualitas diadaptasi dari
ExaltedTunic/muse-skills: gerbang verifikasi dan gerbang privasi.

## Batasan tegas

- Skill ini hanya **menghasilkan dan memvalidasi metadata**. Pengiriman atau
  upload tetap mengikuti alur yang sudah disetujui per platform (Adobe via
  browser portal, Pinterest via Postpone/native, YouTube via browser).
- **Tidak ada API berbayar.** Riset kata kunci memakai browser.search dan
  riset yang sudah ada. Tidak ada Playwright, tidak ada ekstensi live.
- **Tidak ada klaim tanpa bukti.** Angka performa, peringkat, atau klaim
  superlatif ("terlaris", "terbaik") tidak boleh masuk metadata kecuali
  terverifikasi dari dashboard pemilik.
- **Tidak ada data pribadi** di dalam metadata (nama, alamat, nomor akun,
  angka penghasilan).

## Modul

### 1. Keyword research & intent

Riset kata kunci tanpa API berbayar (browser.search, riset yang sudah ada).
Tentukan intent tiap kata kunci: komersial, informasional, atau navigasional.
Susun dari yang paling spesifik ke umum. Untuk Adobe Stock: 40–49 keyword
per aset, paling spesifik dulu.

### 2. Adobe Stock metadata

- Judul 5–200 karakter.
- Deskripsi wajib ada (portal Adobe tidak punya field deskripsi — deskripsi
  dipakai untuk laporan internal dan validasi).
- 40–49 keyword per aset, paling spesifik dulu.
- Tanpa keyword stuffing (satu keyword tidak diulang lebih dari 3 kali),
  tanpa merek dagang, tanpa klaim superlatif yang tidak terverifikasi,
  tanpa placeholder yang belum diisi.
- Penanda AI ("Created using generative AI tools") selalu dicentang saat
  upload. Tanpa orang di dalam gambar (aturan model release Adobe).
- Maksimal 1 regenerasi per konsep bila validator gagal (mengikuti aturan
  batch Adobe yang sudah ada).

### 3. Pinterest SEO

- Judul pin maksimal 100 karakter.
- Deskripsi maksimal 500 karakter.
- 2–3 hashtag.
- Pin afiliasi wajib mencantumkan disclosure `#ad`.
- Sudut pin harus segar (bukan duplikat); kecocokan board diperiksa.

### 4. YouTube metadata

- Judul maksimal 100 karakter.
- Deskripsi wajib ada.
- Total tag maksimal 500 karakter.
- Pemeriksaan gaya vidIQ (judul, deskripsi, tag). vidIQ tidak dapat
  mengunggah — upload tetap via browser ke YouTube Studio.

### 5. Website SEO

- Meta title 50–60 karakter.
- Meta description 150–160 karakter.
- Schema JSON-LD wajib punya `@context` dan `@type`
  (diadaptasi dari modul seo-schema claude-seo).
- Daftar periksa teknis: robots, sitemap, canonical, header keamanan
  (diadaptasi dari seo-technical; tanpa crawler).

### 6. Publishing metadata

Metadata buku/novel: judul, subtitle, sinopsis, keyword, dan kategori
semuanya wajib ada. Dipakai antara lain untuk novel
"Yang Tak Pernah Jadi Kita".

### 7. Validator & QA

Script `scripts/metadata_validator.py` (stdlib saja) memeriksa batas
karakter, jumlah keyword, stuffing, merek dagang, klaim tanpa bukti, dan
placeholder. Outputnya laporan lolos/gagal per item dengan alasan spesifik.

```bash
python3 scripts/metadata_validator.py --target adobe --input items.json
```

Format input: JSON `{"items": [...]}` atau list `[...]` langsung. Setiap item
adalah objek dengan field sesuai target (lihat `scripts/metadata_validator.py`).
Keluar: JSON ke stdout, exit code 0 bila semua lolos, 1 bila ada yang gagal,
2 bila input tidak bisa dibaca.

### 8. Pelaporan

Ringkasan metadata per batch mengikuti format laporan PDF yang sudah
berjalan (memakai builder yang ada di `~/workspace/scripts/`).

## Alur kerja

```
Brief → riset kata kunci → draf metadata per target → validasi otomatis
(validator) → gerbang verifikasi → gerbang privasi → laporan/deliver
```

Bila validator gagal, metadata diperbaiki dan divalidasi ulang (maksimal
1 regenerasi per konsep untuk Adobe).

## Gerbang verifikasi (diadaptasi dari verify-before-shipping)

Klaim adalah hasil pengujian, bukan niat. Sebelum metadata disebut lolos:

- Bukti berupa output validator (perintah, output lengkap, baris yang
  membawa klaim). Tanpa output validator, tidak ada klaim "lolos".
- Smoke matrix pada pengujian: happy path, input kosong, nilai batas,
  input rusak, flag yang dihilangkan, input ambigu.
- Cross-check dokumen vs perilaku: setiap perintah di SKILL.md ini
  dijalankan persis seperti tertulis; setiap file/path yang disebut
  diverifikasi ada.

## Gerbang privasi (diadaptasi dari scrub-before-sharing)

Sebelum metadata dibagikan atau dilaporkan: tidak ada nama, alamat, nomor
akun, angka penghasilan, atau data pribadi lain di dalamnya. Bila ada,
hapus dan laporkan apa yang dihapus.

## File dalam skill ini

- `SKILL.md` — dokumen ini.
- `scripts/metadata_validator.py` — validator (stdlib saja).
- `tests/run_tests.py` — suite pengujian fixture (data simulasi saja).
- `tests/dry_run_batch3.py` — dry run baca-saja pada metadata Adobe
  batch 3 (membaca manifest, tidak mengubah apa pun).
- `tests/results-YYYY-MM-DD.md` — hasil pengujian (dibuat saat suite jalan).
- `tests/dry-run-batch3-YYYY-MM-DD.md` — hasil dry run (dibuat saat jalan).
