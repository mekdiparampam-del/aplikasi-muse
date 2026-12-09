# PAKET DATA SATRYA — YouTube + Adobe Stock

**Untuk:** Satrya (akun Muse Reza — fokus YouTube + Adobe Stock)
**Disusun oleh:** Davina, 9 Desember 2026
**Perintah:** Reza — kirim semua data (login, kebutuhan skill, cara set up, cara upload, metadata, dll.)

> ⚠️ **ATURAN KEAMANAN:** Dokumen ini TIDAK berisi password, token, API key, atau kunci apa pun. Untuk login, hanya ditulis nama akun/channel dan cara akses yang aman (login via browser dengan akun Google yang tersimpan / Secure Vault — password tidak ditulis di sini). Jangan pernah menambahkan kredensial ke dokumen ini.

---

## A. YOUTUBE — The Money Future (@MoneyFutureUS)

### A.1 Identitas channel
- **Nama channel:** The Money Future (sebelumnya "CariNama", rebrand live 8 Des 2026)
- **Handle:** @MoneyFutureUS — https://www.youtube.com/@MoneyFutureUS
- **Channel ID:** UCN4b9l1bAMeCkQRoZryMWFg
- **Subscriber:** 2.050 (audit 8 Des 2026; turun 5 dalam 28 hari). Lifetime views lama 526.412 (bawaan channel lama).
- **Akun Google pemilik channel:** belum terverifikasi — tanya Davina (login via browser ke YouTube Studio dengan akun Google yang tersimpan; 2FA BELUM diaktifkan di akun Google ini — jangan diubah tanpa perintah Reza).
- **Banner:** masih banner lama (pegunungan) — ganti hanya kalau Reza memutuskan.
- **Status bersih-bersih 8 Des:** 157 Shorts lama di-Private semua, 3 long-form lama dihapus permanen, deskripsi Inggris + foto profil baru sudah live. Belum ada video baru yang di-upload (0 upload dalam 90 hari).

### A.2 Niche & audiens
- **Niche:** Finansial / uang, untuk audiens US, konten Bahasa Inggris. Edukasi umum saja.
- **Penonton utama:** dewasa Amerika biasa usia 25–44, yang merasa uang itu membingungkan dan mau penjelasan polos berbahasa Inggris dengan angka nyata. Pemula–menengah.
- **Panutan (ATM — tiru struktur/teknik saja, JANGAN salin kalimat/judul/thumbnail):** Magnates Media, Alux, Casual Finance, Crayon Capital, Uncle John Financial.
- **Pilar konten:** krisis & sistem uang 40% · matematika uang sehari-hari 35% · dasar membangun kekayaan 25%.
- **Format:** faceless (tanpa wajah), long-form 8–12 menit, 2x/minggu (Selasa + Jumat 12:00 WIB) + Shorts 30–60 detik (Senin + Kamis, 3 potongan per long-form).

### A.3 Target
- **4.000 watch hours sebelum 31 Jan 2027** (syarat YPP; mulai 1 Feb 2027 ambang naik jadi 8.000 jam untuk pendaftar baru). Posisi saat ini: ~1 jam watch time dalam 365 hari terakhir — target ini agresif, jangan pernah janjikan tanggal monetisasi.
- **Subscriber:** syarat 1.000 sudah terpenuhi. CTR target 5–8%, AVD target 40–50% (rentang benchmark, bukan janji).

### A.4 Video #1 — status produksi
- **Judul:** 'The 2008 Financial Crisis Explained Like You're 5'
- **Naskah + storyboard:** sudah di-ACC Reza. File: `~/workspace/muse-produktif/youtube/video-01-2008-crisis-script-storyboard.pdf` (dan `.docx`).
- **Analogi utama:** kotak buah busuk (rotten-fruit box). Satu angka konkret + satu pelajaran per bab.
- **Durasi naskah:** ~1.420 kata ≈ 10:30. 8 scene (hook → keluarga Johnson → bank ubah aturan → kotak buah busuk → stempel AAA → gelembung pecah → bailout → pelajaran + outro).
- **Status 8 Des malam:** pilot 60–90 detik = Scene 1–2. Scene 1 v4/v4.1 sudah ada preview (`preview-20s-v4.1.mp4` di folder video-01/out). Scene 2 prep selesai (VO 2 take, lihat A.5). Perakitan pilot = langkah berikut — status persisnya belum terverifikasi, tanya Davina.
- **Folder proyek:** `~/workspace/muse-produktif/youtube/video-01/` (src/, public/, out/, production-report-*.md).

### A.5 Voiceover (SUDAH DIPUTUSKAN Reza)
- **Voice:** Kokoro TTS, voice **`am_michael`** (pria US) — DI-ACC Reza 8 Des 16:35 WIB ("Suara cocok"). Hook VO sudah di-render dan di-ACC.
- **Catatan:** file skill `voiceover` masih menulis shortlist lama (af_heart pilihan pertama) — itu SUDAH KADALUWARSA, keputusan Reza (am_michael) yang berlaku.
- **Cara kerja:** Kokoro-82M lokal (Apache 2.0, gratis), jalan di SimularBox/InstaBox, BUKAN di VM Muse. Install: `pip install torch --index-url https://download.pytorch.org/whl/cpu` lalu `pip install "kokoro>=0.9.4" soundfile` + `espeak-ng`. Python 3.10–3.12 saja.
- **Pace:** ~135 wpm target. Angka diucapkan pelan dan dieja ("seven hundred billion dollars", "C-D-O", "M-B-S", "TARP" → "the Troubled Asset Relief Program, known as TARP"). Jeda `[beat]` ~0,8 detik setelah angka besar.
- **Aturan audio-first:** VO dulu, video mengikuti VO. Satu WAV per scene (`vo_s01_hook.wav`, dst.), 24 kHz. Word timing via faster-whisper → `public/captions.json`. Master akhir **−14 LUFS** (Shorts −16). Musik 0,2 di bawah VO, ducking 0,16 → 0,06 saat VO bicara.
- **DILARANG:** ElevenLabs (parked — sign-up gagal 6 Des), OpenAI TTS / Google / Azure TTS (berbayar, butuh key + ACC Reza), voice cloning siapa pun tanpa persetujuan orangnya + ACC Reza.
- **Catatan Scene 2:** take speed 1.0 = 185 wpm (terlalu cepat vs hook 147 wpm); take speed 0.85 = 163 wpm — rekomendasi pakai take lambat (`vo-scene2-slow.wav`). Jangan stretch/re-time VO di edit.

### A.6 Arah visual FINAL (hukum studio, Reza 8 Des 18:04 WIB)
- **Cinematic Photorealism + Advanced Motion Graphics.** Gambar fotorealistis sinematik, pencahayaan malam yang dominan dan dramatis, atmosfer realistis. BUKAN animasi 3D penuh, BUKAN whiteboard, BUKAN slideshow statis.
- **Mesin utama:** Remotion 4.0.549 — animated financial charts, kinetic typography (angka + kata kunci, timing sinematik), animated maps, timeline animation, data viz dinamis (angka berubah, jangan tempel statis), parallax + camera movement di atas visual fotoreal, HUD/interface finansial seperlunya, transisi halus mengikuti narasi.
- **Setiap scene harus punya fungsi visual yang jelas;** motion graphics TIDAK dipaksakan setiap detik. Hook kuat 3–5 detik. Satu gerakan kamera per scene. Tanpa hold >~3 detik tanpa gerakan.
- **Catatan sejarah arah (jangan ikuti yang lama):** v1–v3 arah "Cinematic 3D" / cartoon 3D DITOLAK Reza; "foto-real night" 8 Des 16:58 adalah langkah perantara; keputusan FINAL 18:04 adalah Cinematic Photorealism + Advanced Motion Graphics di atas.
- **Aturan render:** render berat HANYA di InstaBox / SimularBox, jangan di VM Muse. Mesin InstaBox `openclaw-hq`: start/resume saja, JANGAN PERNAH dihapus. Kontrak deterministik Remotion berlaku (`useCurrentFrame()` saja; larangan `Math.random`, `Date.now`, `requestAnimationFrame`, `THREE.Clock`, `useFrame`, animasi CSS).
- **Budget:** $0. Tanpa TTS berbayar, render berbayar, template berbayar, musik berbayar.

### A.7 Musik berlisensi (sudah diunduh + bukti lisensi ada)
- **Primer — Mikael Hellman** (gratis komersial, syarat: kredit). Track yang dipakai: **"Strain"** dan **"Nexus"**, diunduh 8 Des 17:38. Lisensi CC BY 4.0.
  - Bukti lisensi: `~/workspace/muse-produktif/youtube/music-licenses/strain-license-proof.md` + `strain-license-certificate.pdf` (sama untuk Nexus).
  - Atribusi WAJIB masuk deskripsi video SEBELUM publish: `"Strain" by Mikael Hellman — licensed under CC BY 4.0 https://creativecommons.org/licenses/by/4.0/`
  - Setelah upload (unlisted), cek YouTube Studio → Checks; kalau ada klaim, dispute dengan file bukti ini — JANGAN hapus video.
- **Alternatif:** YouTube Audio Library (gratis, klaim paling aman).
- **Fallback:** Scott Buckley (CC-BY, emosional).
- **Level mix:** musik ~0,2 di bawah VO. File musik: `~/workspace/muse-produktif/youtube/video-01/public/music/strain.mp3` (dan nexus — cek folder yang sama).

### A.8 Pipeline produksi (10 tahap)
Dokumen induk — BACA DULU sebelum produksi:
- `~/workspace/muse-produktif/CREATIVE_PRODUCTION_PIPELINE.md` (pipeline 10 tahap + gate)
- `~/workspace/muse-produktif/MASTER_SKILL_INVENTORY.md` (audit skill lengkap, 8 Des 2026 — berisi keputusan Reza yang mengalahkan teks skill lama; baca bagian "Decisions that override skill text" dulu)
- Konteks channel (single source of truth): `~/workspace/muse-produktif/youtube/youtube-context.md`

Ringkasan tahap: 0 Pilih episode → 1 Riset + fact-pack (setiap angka wajib ada sumber primer) → 2 Naskah EN + storyboard PDF → 3 Shot design + still gate → 4 Aset foto-real + chart → 5 VO Kokoro → 6 Build Remotion → 7 Preview 20 detik + VO → viewer test → ACC Reza → 8 Full render (split 2 box) → QC frame-by-frame → 9 Paket + upload → 10 Shorts (3 potongan/long-form).
- **Gate keras:** tidak ada full render sebelum preview 20 detik di-ACC. Tidak ada upload sebelum Reza ACC video + judul + deskripsi + thumbnail versi persisnya.

### A.9 Cara upload (browser ke YouTube Studio)
- **Rute:** browser ke YouTube Studio. vidIQ TIDAK BISA upload/edit/publish (riset/analitik saja — dan connect-nya rusak, aap.vidiq.com NXDOMAIN, 8 Des). Jangan tanya Reza soal vidIQ kecuali dia yang mengangkat.
- **Alur:** Davina/Satrya siapkan video + judul + deskripsi + thumbnail versi persis → Reza ACC versi persis itu → upload/jadwalkan (Selasa/Jumat 12:00 WIB; atau Private dulu untuk cek akhir Reza) → cek live link setelah publish.
- **Checklist pre-publish:** file video terverifikasi (ffprobe + tonton awal/tengah/akhir) → judul/deskripsi/tag/chapter dari paket yang di-ACC → thumbnail ter-upload → disclaimer "not financial advice" di deskripsi → end screen + cards → cek live link.
- **JANGAN PERNAH:** upload tanpa ACC Reza atas paket persisnya; ubah setting monetisasi; sentuh banner tanpa diminta; hapus/private video yang sudah publish tanpa perintah eksplisit Reza.

### A.10 Aturan konten (Wajib)
- Edukasi umum saja; disclaimer **"not financial advice"** di video DAN deskripsi.
- Semua angka dari sumber primer: IRS / Fed / BLS / Treasury. Tanpa angka karangan, tanpa "katanya channel X".
- **DILARANG:** crypto, get-rich-quick, nasihat finansial personal, "guaranteed returns", pamer gaya hidup mewah sebagai aspirasi.
- Jangan pernah menyajikan analitik kreator lain sebagai milik The Money Future. Analitik hanya dari YouTube Studio channel ini.
- Judul ≤70 karakter, keyword di 40 karakter pertama, tanpa clickbait yang tidak ditepati video, tanpa kata "INSANE"/"SHOCKING".
- Thumbnail: 1280×720, navy `#0B1F3A` + gold `#D4A017`, satu gambar fokus + maks 4 kata, tanpa wajah (faceless). Brief + 3 varian A/B di `~/workspace/muse-produktif/youtube/thumbnails/<video-slug>/`.
- Deskripsi: 2 baris pertama = hook + apa yang dipelajari → chapter + timestamp → sumber → disclaimer → subscribe + jadwal upload.
- Tags 10–15 (3 topik persis, 5 berdekatan, 2 brand channel, sisanya long-tail). Hashtag maks 3.
- **API key YouTube Data API v3:** BELUM ada — butuh keputusan Reza, jangan buat sendiri. Channel bisa jalan sepenuhnya tanpa API (data manual dari Studio).

---

## B. ADOBE STOCK

### B.1 Akun & ritme harian
- **Akun kontributor Adobe Stock:** display name **"Aira"**, Member ID 213504279. Sign-in via Google (akun fhystyfldaa@gmail.com — lihat B.2). Tax/payout sudah lengkap.
- **Akses upload:** HANYA via portal kontributor di browser (stock.adobe.com/contributor). **Tidak ada SFTP, tidak ada API Adobe Stock untuk submit.** Password tidak ditulis di sini — login via browser dengan sesi/akun yang tersimpan.
- **Ritme harian — 25 aset/hari**, komposisi tetap: 5 background/texture · 5 business mockup · 5 food · 10 seasonal (2 slot × 5, dua hari libur terdekat — aturan rolling, lihat B.4).
- **Jadwal harian (WIB):**
  - **00:45** — cek sesi Gemini (skill `adobe_gemini_prep_session`): pastikan badge Plus muncul. Sesi hilang = perbaiki sebelum 01:00.
  - **01:00** — prep: generate 25 aset via Gemini web app.
  - **07:30** — laporan PDF harian ke Reza untuk QC.
  - **00:00 (tengah malam, run berikutnya)** — upload batch via portal browser.
- **Cron terkait:** `~/workspace/goals/adobe-stock-commercial-production/crons/daily/` — `adobe-stock-morning-prep-0500__daily@01:00:00.md`, `adobe-stock-nightly-2200__daily@00:00:00.md`, `daily-morning-report-0730__daily@07:30:00.md`.

### B.2 Cara kerja Gemini web app (mesin generate)
- **Tempat:** gemini.google.com, tool **"Buat gambar"**, rasio **1:1** — download terukur 2048×2048 = **4,19 MP** (memenuhi minimum Adobe 4 MP secara native).
- **Akun Gemini:** fhystyfldaa@gmail.com dengan **Google AI Plus**. WAJIB verifikasi akun + badge Plus SEBELUM generate. Kalau sesi sudah logout / akun salah / 2FA / checkpoint / CAPTCHA: BERHENTI dan lapor — jangan sign-in sendiri, jangan masukkan kode.
- **JANGAN PERNAH pakai `media.generate_image`** untuk aset stock (output ~2,5 MP, di bawah minimum). **Jangan pernah upsample** (Adobe melarang).
- **Syarat file:** JPEG sRGB, 4–100 MP, maks 45 MB, tanpa watermark/timestamp/merek terlihat.
- **Larangan isi gambar:** TIDAK PERNAH ada orang (butuh model release; orang hasil generate tidak ada yang bisa tanda tangan). Tanpa teks terbaca, huruf, angka, logo, merek, trademark, orang nyata, artis, karakter fiksi.
- **Satu prompt = satu gambar.** Prompt ~600–1000 karakter, 5 bagian berurutan: subject → action → setting → light → copy space. Akhiri setiap prompt dengan eksklusi keras: "no people, no text" (+ "no logos", "no brands" bila relevan).
- **Setiap konsep ditulis dalam 4 blok:** Concept Overview (kalimat buyer) · Full Generation Prompt · Negative Exclusions · Top 10 Keywords.
- **QC pasca-generate:** ukur semua file dengan PIL (hanya ≥4 MP yang masuk manifest); inspeksi full-size (cacat: jari menyatu, geometri mustahil, pseudo-text di sudut/detail kecil, logo); pastikan copy space benar-benar kosong; konsep yang meleset dari brief = hold, bukan pass.
- **Aturan regenerasi:** maks 1 regenerasi per konsep. Konsep gagal QC 2x = ganti konsep baru, jangan reroll yang sama.
- **Pelajaran dari batch terakhir:** jangan minta uang kertas (koin saja, muka kosong); jangan minta tangan memegang sesuatu; scene kafe harus "completely EMPTY, no customers, no staff"; area dinding copy-space harus "plain empty wall, no decorations, pictures, frames or lettering"; scene makanan/musiman berlatar harus "completely empty background, no people, no blurred figures" (orang blur di background = GAGAL QC).
- **Download:** ambil via file-transfer route, BUKAN klik download biasa (Batch 18: 20 download klik biasa tidak mendarat di VM; harus diunduh ulang dari percakapan Gemini).

### B.3 Metadata & aturan portal (skill `adobe_stock_metadata_seo`)
- **Judul:** ~70 karakter (maks 200), satu kalimat natural: Subject + Action + Setting. Tulis dari gambar final (lihat pikselnya dulu), BUKAN dari prompt. Larangan: "generative AI", nama model/tool/artis, orang nyata, karakter fiksi, merek, trademark, lembaga pemerintah.
- **Keywords:** **40–49 per aset**, paling spesifik dulu. 10 pertama = bobot pencarian terberat (harus menamai yang terlihat di gambar; keyword pertama harus berbagi kata ≥3 huruf dengan judul). 11–25: setting/mood/konsep (+ "no people" bila benar). 26+: kategori luas & gaya ("top view", "close-up", "copy space"). Kata benda tunggal; tanpa kata subjektif ("best", "beautiful"); tanpa spek kamera ("4k", "ISO"), merek kamera, nama negara telanjang ("usa"); tanpa duplikat; tanpa hyphen malformasi. Jangan pernah beri dua gambar judul + keyword set yang sama.
- **Deskripsi:** hanya untuk laporan batch internal — panel foto portal TIDAK ADA field deskripsi (hanya judul + keywords yang sampai ke Adobe).
- **Kategori:** pilih dari subjek utama yang terlihat (1 Animals … 21 Travel — daftar lengkap ada di skill). Jangan biarkan kategori default lolos. Contoh: nampan kue = Food; altar berhias = Culture and Religion.
- **Flag portal (WAJIB):**
  - ☑ **"Created using generative AI tools"** di SEMUA gambar AI. Tanpa label ini = ditolak, dan penolakan dihitung ke rejection rate.
  - ☑ **"People and Property are fictional"** — hanya bila benar (AI-generated, tanpa orang nyata, properti fiktif). Catatan 29 Nov: 5 foto macet di New karena checkbox ini tidak tercentang.
  - Jangan pernah tandai gambar AI sebagai illustrative editorial.
  - Vektor hasil code-draw (bukan generative AI): JANGAN centang flag AI — tapi arah sekarang adalah vektor AI-generated, jadi kasus ini jarang; kalau muncul, tanya dulu sebelum upload.
- **Manifest upload:** tulis `pending-upload-YYYY-MM-DD.json` di `~/workspace/COMMERCIAL_ASSETS/08_METADATA_REPORT/` untuk setiap batch. Isi: path laporan batch + per file: path, judul, deskripsi, keywords, dimensi, MP. Hanya file ≥4 MP. Batch parsial → manifest hanya berisi yang siap, dan laporan harus menyebut batch itu parsial.
- **File final:** simpan JPG yang lolos QC di folder kategori `~/workspace/COMMERCIAL_ASSETS/01_BACKGROUND_TEXTURE/` s.d. `06_SEASONAL/` + salinan di `07_FINAL_APPROVED/`. File gagal QC ke `09_REJECTED/` (dengan suffix `-qc-fail`).
- **Angka akun (terverifikasi 29 Nov 2026):** approval 52,9% (37 dari 70 file yang sudah diputuskan). Penolakan didominasi Similar content (22 dari batch awal). **Belum ada penjualan tercatat.** Jangan pernah janjikan acceptance atau tanggal penjualan. Perkiraan komunitas: penjualan pertama sekitar hari ke-60 pada ~164 file — itu anekdot, bukan janji.

### B.4 Penolakan & aturan Similar content
- **Similar content = musuh utama.** Jangan pernah submit ulang file yang ditolak dalam bentuk sama. Konsep yang ditolak = vonis atas konsep itu — buat konsep baru yang berbeda (beda subject, action, ATAU setting; ganti warna/crop/angle/filter saja TIDAK cukup).
- **Uji distinctness sebelum generate:** dua gambar dengan subject + action + setting yang sama = satu konsep. Gabung atau ubah salah satunya.
- **Cek konsep baru terhadap SEMUA batch sebelumnya** (file laporan di `08_METADATA_REPORT/`). Jangan submit dua gambar mirip dalam gelombang yang sama — pisah ke gelombang berbeda.
- **Quality:** lokalisasi dulu cacatnya sebelum menebak penyebab dari label. **Metadata error:** perbaiki field persis yang disebut, re-validasi seluruh batch.
- **Sebelum file diputuskan:** tulis prediksi penolakan di laporan run (file mana yang diperkirakan ditolak + kenapa), lalu hitung benar/salah saat keputusan keluar.
- **Seasonal rolling rule:** selalu 2 slot musiman (5 gambar tiap slot) pada 2 hari libur terdekat. Kalender saat ini: Natal 25 Des 2026 · Tahun Baru 1 Jan 2027 · Ramadan ~8 Feb 2027 · Idul Fitri ~9 Mar 2027 · Idul Adha ~16 Mei 2027 (tanggal Islam estimasi sampai rukyat; verifikasi tiap tanggal libur via web search sebelum planning). Slot Natal jadi Ramadan pada 25 Des; slot Tahun Baru berganti pada 1 Jan. Kirim karya musiman idealnya 12 minggu sebelum event; jendela terakhir 8 minggu — batch musiman yang telat = no-go, tawarkan event berikut atau angle evergreen.
- **Uji buyer (bar lolos tiap gambar):** Mau bayar lisensinya? Pilih ini dibanding kompetitor di Adobe Stock? Kualitas cukup profesional untuk dibayar? Ada guna desain/komersial nyata? Cukup unik untuk dipilih? Satu "tidak" = jangan approve. Katakan "passed local review", JANGAN PERNAH "will be accepted".

### B.5 Batas submit portal (PENTING — sudah terjadi berulang)
- **Portal membatasi jumlah file yang bisa di-submit untuk moderasi per gelombang.** Gejala: banner merah "Not all of your contents could be submitted for moderation", tombol Submit nonaktif setelah sebagian ter-submit.
- **Batch 17 (upload 8 Des 00:00–00:46):** upload 25/25, tapi hanya 16 yang ter-submit (In review jadi 50 file); 9 file tertahan di New. "New" berisi 66 file saat itu (bukan 58 seperti tercatat 7 Des) — selalu cek angka "New" dulu sebelum upload.
- **Batch 18:** upload 18/18, File ID 2271698603–2271699096, semuanya menunggu di New (limit submit penuh). **Rencana:** coba submit ulang 9 file Batch 17 + backlog saat limit reset; jangan hapus apa pun dari backlog.
- **CAPTCHA manusia** bisa muncul di tengah submit — lewati via agen bot-challenge, jangan panik, jangan hapus file.
- **Sebelum upload:** cek Uploaded Files dulu — jangan pernah re-upload file yang sudah ada di portal. Jangan sentuh portfolio, file lain, atau setting tax/payout.

### B.6 Status batch terakhir (per 9 Des 2026 pagi)
- **Batch 19 — DIBLOKIR, 0/25.** Prep 01:00 WIB 9 Des berhenti di STEP 0: Gemini di browser login ke **akun yang SALAH** (rezafalda07@gmail.com, tanpa Plus) — bukan fhystyfldaa@gmail.com (Plus). Tidak ada yang di-generate, tidak ada yang di-download, **TIDAK ADA manifest `pending-upload-2026-12-09.json`**. Tidak ada file untuk upload malam ini.
  - **Yang membuka blokir:** Reza sendiri yang mengganti tab Gemini ke fhystyfldaa@gmail.com, lalu batch bisa di-run ulang dari plan file.
  - **Plan siap:** `~/workspace/COMMERCIAL_ASSETS/08_METADATA_REPORT/batch19-generation-plan-2026-12-09.md` — 25 konsep (5 background / 5 mockup / 5 food / 5 Natal / 5 Tahun Baru), termasuk retry 5 konsep Batch 18 yang tidak tergenerate + pengganti 2 konsep gagal QC Batch 18.
  - Laporan harian 9 Des: `~/workspace/reports/2026-12-09/3-adobe-stock.pdf`.
- **Batch 18 (8 Des) — batch terakhir yang tersedia:** generate 20/25 (Gemini overload), QC lolos 18/20. Gagal QC: N3 roasted chestnuts + Y4 mint mocktail (orang blur di background). Tidak tergenerate: M4 mortar & pestle, F1 ayam betutu, F2 ikan bakar, F5 bakwan jagung, N1 cranberry sauce (5 konsep ini di-retry di Batch 19). Manifest: `pending-upload-2026-12-08.json` (parsial, 18 file). Laporan: `~/workspace/COMMERCIAL_ASSETS/08_METADATA_REPORT/batch18-metadata-report-2026-12-08.md`.
- **Batch 17 (7 Des):** upload 25/25, submit 16/25 (lihat B.5). Laporan: `~/workspace/COMMERCIAL_ASSETS/08_METADATA_REPORT/batch17-metadata-report-2026-12-07.md`.

---

## C. SKILL & SETUP YANG DIBUTUHKAN SATRYA

### C.1 Skill (baca SKILL.md-nya sebelum kerja)
| Skill | Path | Pakai untuk |
|---|---|---|
| `youtube-creator` | `~/workspace/custom-skills/youtube-creator/SKILL.md` | Semua kerja YouTube: router 14 command, formula retensi, paket SEO/metadata, brief thumbnail, paket Shorts, checklist upload, baca analitik |
| `voiceover` | `~/workspace/custom-skills/voiceover/SKILL.md` | VO Kokoro am_michael, timing audio-first, word timing, QC listen-through, level mix −14 LUFS |
| `remotion-video-production` | `~/workspace/custom-skills/remotion-video-production/SKILL.md` | Mesin utama video: scaffold, compose, caption, render deterministik, still gate, preview 20 detik |
| `remotion-shorts` | `~/workspace/custom-skills/remotion-shorts/SKILL.md` | Shorts vertikal 9:16, 30–60 detik |
| `remotion-distributed-render` | `~/workspace/custom-skills/remotion-distributed-render/SKILL.md` | Render frame-split di VM / InstaBox / SimularBox, merge ffmpeg |
| `remotion-agent-skills` | `~/workspace/custom-skills/remotion-agent-skills/SKILL.md` | Pelengkap skill resmi Remotion (Elements, map, caption .srt, upgrade) |
| `cinematic-3d-camera` | `~/workspace/custom-skills/cinematic-3d-camera/SKILL.md` | Bahasa kamera sinematik (satu gerakan per scene) |
| `professional-lighting-materials` | `~/workspace/custom-skills/professional-lighting-materials/SKILL.md` | Lighting 3-point, PBR, grading 2 lapis |
| `3d-animation-motion-graphics` | `~/workspace/custom-skills/3d-animation-motion-graphics/SKILL.md` | Animasi deterministik + motion graphics (kinetic type, chart 3D) |
| `threejs-3d-modeling` | `~/workspace/custom-skills/threejs-3d-modeling/SKILL.md` | Scene Three.js, pipeline GLB/Blender |
| `react-three-fiber` | `~/workspace/custom-skills/react-three-fiber/SKILL.md` | Three.js di dalam Remotion |
| `blender-3d` | `~/workspace/custom-skills/blender-3d/SKILL.md` | Blender headless (model/render/GLB) |
| `atm-research` | `~/workspace/custom-skills/atm-research/SKILL.md` | Riset channel panutan (Amati-Tiru-Modifikasi, teks/web publik saja) |
| `adobe-stock-prompt-engineering` | `~/workspace/custom-skills/adobe-stock-prompt-engineering/SKILL.md` | Prompt komersial Gemini untuk batch Adobe (buyer-first, Similar-content defense, seasonal rolling) |
| `adobe-stock-metadata-seo` | `~/workspace/custom-skills/adobe-stock-metadata-seo/SKILL.md` | Judul/keyword/kategori Adobe, flag portal, manifest, loop penolakan |
| `adobe_gemini_prep_session` | `~/workspace/custom-skills/adobe_gemini_prep_session/SKILL.md` | Cek sesi Gemini 00:45 sebelum prep 01:00 |
| `seo-metadata-engineering` | `~/workspace/custom-skills/seo-metadata-engineering/SKILL.md` | Validator metadata bersama (script `metadata_validator.py`) + modul YouTube |
| `copywriting` | `~/workspace/custom-skills/copywriting/SKILL.md` | Judul/hook/CTA (EN/ID) |
| `system-resource-manager` | `~/workspace/custom-skills/system-resource-manager/SKILL.md` | Jaga RAM VM, antrean job berat (render) |
| `documents` | `/opt/muse/skills/documents/SKILL.md` | Bukti/fact-pack, dokumen, PDF |
| `image-search` | `/opt/muse/skills/image-search/SKILL.md` | Sourcing foto arsip (provenance ≠ izin pakai — verifikasi hak sebelum pakai) |

### C.2 Connector & alat
- **Browser (YouTube Studio + portal Adobe + Gemini):** semua upload & generate lewat browser; tidak ada API untuk upload YouTube maupun submit Adobe Stock.
- **InstaBox / SimularBox** (connector: `~/workspace/custom-connectors/custom.instabox/`, `custom.simularbox/`): mesin render + Kokoro TTS. SimularBox hibernate (jangan delete). InstaBox `openclaw-hq`: start/resume saja, jangan delete.
- **vidIQ:** riset/analitik saja, TIDAK bisa upload; connect rusak (NXDOMAIN) — jangan andalkan.
- **YouTube Data API v3:** belum ada key — butuh keputusan Reza (bukan blocker).

### C.3 Setup awal Satrya (checklist)
1. Baca `MASTER_SKILL_INVENTORY.md` + `CREATIVE_PRODUCTION_PIPELINE.md` + `youtube-context.md` (YouTube) dan kedua skill Adobe (B.2–B.3).
2. Pastikan akses browser ke: YouTube Studio (channel The Money Future), Gemini (akun fhystyfldaa@gmail.com + Plus), portal Adobe Stock (akun "Aira"). Semua via sesi browser yang tersimpan — password TIDAK ada di dokumen ini; kalau sesi mati, minta Reza login sendiri atau tanya Davina.
3. Pastikan akses ke box render (InstaBox/SimularBox) + venv Kokoro di SimularBox (`/workspace/kokoro-venv`).
4. Jangan install/clone/jalankan script baru tanpa ACC Reza (aturan studio).
5. **Eskalasi ke Davina/Reza bila:** sesi login mati, Gemini akun salah / tanpa Plus, limit submit Adobe penuh, CAPTCHA berulang, atau ada keputusan kreatif yang belum diputuskan Reza.

---

## D. DAFTAR FILE PENTING

### D.1 YouTube — dokumen induk
- `~/workspace/muse-produktif/MASTER_SKILL_INVENTORY.md` — audit skill studio + keputusan Reza yang mengalahkan teks skill lama
- `~/workspace/muse-produktif/CREATIVE_PRODUCTION_PIPELINE.md` — pipeline 10 tahap + gate produksi
- `~/workspace/muse-produktif/youtube/youtube-context.md` — konteks channel (single source of truth)
- `~/workspace/muse-produktif/youtube/audit-carinama-2026-12-08.md` — audit channel saat rebrand
- `~/workspace/goals/the-money-future-youtube-channel/GOAL.md` — goal channel

### D.2 YouTube — Video #1
- `~/workspace/muse-produktif/youtube/video-01-2008-crisis-script-storyboard.pdf` — naskah + storyboard (ACC Reza)
- `~/workspace/muse-produktif/youtube/video-01-2008-crisis-script-storyboard.docx` — versi edit
- `~/workspace/muse-produktif/youtube/video-01/` — folder proyek Remotion (src/, public/, out/, production-report-*.md, scene2-prep-report-2026-12-08.md)
- `~/workspace/muse-produktif/youtube/video-01/public/music/strain.mp3` — musik pilot
- `~/workspace/muse-produktif/youtube/music-licenses/strain-license-proof.md` — bukti lisensi Strain (Mikael Hellman)
- `~/workspace/muse-produktif/youtube/music-licenses/nexus-license-proof.md` — bukti lisensi Nexus
- `~/workspace/muse-produktif/youtube/music-licenses/strain-license-certificate.pdf` — sertifikat lisensi Strain
- `~/workspace/muse-produktif/youtube/music-licenses/nexus-license-certificate.pdf` — sertifikat lisensi Nexus

### D.3 YouTube — riset & studi
- `~/workspace/muse-produktif/riset-magnates-media-2026-12-08.md` — ATM Magnates Media
- `~/workspace/muse-produktif/riset-alux-2026-12-08.md` — ATM Alux
- `~/workspace/muse-produktif/riset-yt-finance-tech-us-2026-12-08.md` — riset finance vs tech US
- `~/workspace/muse-produktif/music-licensing-research-2026-12-08.md` — riset lisensi musik
- `~/workspace/muse-produktif/studi-voiceover-youtube-2026-12-08.md` — studi voiceover
- `~/workspace/muse-produktif/studi-remotion-official-skills-2026-12-08.md` — studi skill resmi Remotion
- `~/workspace/muse-produktif/upgrade-report-4.0.549-2026-12-08.md` — laporan upgrade Remotion 4.0.549

### D.4 Adobe Stock — laporan & manifest
- `~/workspace/COMMERCIAL_ASSETS/08_METADATA_REPORT/batch19-generation-plan-2026-12-09.md` — plan Batch 19 (siap di-run ulang setelah blokir akun selesai)
- `~/workspace/COMMERCIAL_ASSETS/08_METADATA_REPORT/batch18-metadata-report-2026-12-08.md` — laporan Batch 18 (batch terakhir tersedia)
- `~/workspace/COMMERCIAL_ASSETS/08_METADATA_REPORT/batch18-generation-plan-2026-12-08.md` — plan Batch 18
- `~/workspace/COMMERCIAL_ASSETS/08_METADATA_REPORT/pending-upload-2026-12-08.json` — manifest upload Batch 18
- `~/workspace/COMMERCIAL_ASSETS/08_METADATA_REPORT/batch17-metadata-report-2026-12-07.md` — laporan Batch 17
- `~/workspace/COMMERCIAL_ASSETS/08_METADATA_REPORT/pending-upload-2026-12-07.json` — manifest Batch 17
- `~/workspace/goals/adobe-stock-commercial-production/hidden_files/upload-run-2026-12-08.md` — log upload Batch 17 (25/25, submit 16/25)
- `~/workspace/reports/2026-12-09/3-adobe-stock.pdf` — laporan harian Adobe 9 Des (Batch 19 diblokir)
- `~/workspace/goals/adobe-stock-commercial-production/files/laporan-penolakan-adobe-stock-2026-11-22.md` — laporan penolakan
- `~/workspace/goals/adobe-stock-commercial-production/files/laporan-upgrade-quality-gate-2026-11-22.md` — laporan upgrade quality gate

### D.5 Adobe Stock — folder aset
- `~/workspace/COMMERCIAL_ASSETS/01_BACKGROUND_TEXTURE/` — background/texture final
- `~/workspace/COMMERCIAL_ASSETS/02_BUSINESS_MARKETING/` — mockup bisnis final
- `~/workspace/COMMERCIAL_ASSETS/03_FOOD_BEVERAGE/` — food final
- `~/workspace/COMMERCIAL_ASSETS/04_NATURE_BOTANICAL/` — nature/botanical
- `~/workspace/COMMERCIAL_ASSETS/05_EVERYDAY_OBJECTS/` — objek sehari-hari
- `~/workspace/COMMERCIAL_ASSETS/06_SEASONAL/` — musiman final
- `~/workspace/COMMERCIAL_ASSETS/07_FINAL_APPROVED/` — salinan semua final yang lolos QC
- `~/workspace/COMMERCIAL_ASSETS/08_METADATA_REPORT/` — semua laporan batch + manifest
- `~/workspace/COMMERCIAL_ASSETS/09_REJECTED/` — file gagal QC / ditolak

### D.6 Goal & cron
- `~/workspace/goals/the-money-future-youtube-channel/GOAL.md`
- `~/workspace/goals/adobe-stock-commercial-production/GOAL.md`
- `~/workspace/goals/adobe-stock-commercial-production/crons/daily/adobe-stock-morning-prep-0500__daily@01:00:00.md` — cron prep 01:00
- `~/workspace/goals/adobe-stock-commercial-production/crons/daily/adobe-stock-nightly-2200__daily@00:00:00.md` — cron upload 00:00
- `~/workspace/goals/adobe-stock-commercial-production/crons/daily/daily-morning-report-0730__daily@07:30:00.md` — cron laporan 07:30

---

## E. YANG BELUM TERVERIFIKASI — TANYA DAVINA
- Akun Google pemilik channel YouTube The Money Future (login Studio pakai akun yang mana).
- Status persis pilot Video #1 (Scene 1 v4.1 → perakitan pilot) setelah 8 Des malam.
- Apakah Reza sudah mengganti tab Gemini ke fhystyfldaa@gmail.com sehingga Batch 19 bisa di-run ulang.
- Apakah limit submit portal Adobe sudah reset (untuk submit ulang 9 file Batch 17 + 18 file Batch 18 yang menunggu di New).
- Judul final Video #1 (3 varian) — paket SEO/metadata belum dibuat (dibuat saat video mendekati upload).
