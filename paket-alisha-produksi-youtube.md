# PAKET DATA — Produksi YouTube The Money Future
## Untuk Alisha (Creative Director) & Arinka (QC)

**Disusun oleh:** Davina (CEO) — 9 Desember 2026
**Untuk:** Alisha (Creative Director, tim HQ Reza, atasan langsung: Davina) & Arinka (QC / Tukang Cek)
**Channel:** The Money Future — handle **@MoneyFutureUS** — niche FINANCE, audiens US, konten Bahasa Inggris
**Target channel:** 4.000 watch hours sebelum 31 Jan 2027 (syarat YPP naik jadi 8.000 jam mulai 1 Feb 2027). Subscriber saat audit 8 Des 2026: 2.050.
**Budget:** $0 — tanpa TTS berbayar, render berbayar, template berbayar, atau musik berbayar.

> ⚠️ DOKUMEN INI TIDAK BERISI PASSWORD, TOKEN, API KEY, ATAU KUNCI APA PUN.
> Akses mesin/akun hanya disebut nama/identifikasinya dan jalur amannya (Secure Vault / login tersimpan).
> Kalau butuh kredensial, minta ke Reza/Davina lewat jalur aman — jangan pernah ditulis di dokumen, chat, file, atau log.

---

## A. PRODUKSI YOUTUBE TERBARU — Video #1

**Judul:** "The 2008 Financial Crisis Explained Like You're 5"
**Format:** long-form 8–12 menit, 16:9, 1920×1080, 30 fps. Kadens: long-form Selasa + Jumat 12:00 WIB; Shorts Senin + Kamis.
**Naskah & storyboard:** sudah ACC Reza — 8 scene, ~10:30 menit, naskah EN + salinan baca Bahasa Indonesia.
`~/workspace/muse-produktif/youtube/video-01-2008-crisis-script-storyboard.pdf`

### A.1 Status pilot (Scenes 1–2, target 60–90 detik)

| Item | Status (per 9 Des 2026 pagi) |
|---|---|
| Scene 1 — preview v4.1 (20 dtk) | ✅ SELESAI & terverifikasi di disk: `~/workspace/muse-produktif/youtube/video-01/out/preview-20s-v4.1.mp4` (600 frame, −14,29 LUFS). **BELUM dipresentasikan / BELUM di-ACC Reza** — jangan dianggap final |
| Scene 1 v4.1 — isi | Foto jalan malam asli + domino 3D jatuh berurutan (animasi Three.js deterministik), tekstur ivory usang, contact shadow + refleksi aspal basah, kamera orbit/dolly, wipe zoom-blur + gold flash ke lockup "THE MONEY FUTURE" |
| Scene 2 — prep | ✅ SELESAI (prep saja, belum dirakit jadi video). Laporan: `~/workspace/muse-produktif/youtube/video-01/scene2-prep-report-2026-12-08.md` |
| Scene 2 — VO | 2 take Kokoro `am_michael`: `public/vo-scene2.wav` (31,2 dtk, 185 wpm — terasa terburu-buru) dan `public/vo-scene2-slow.wav` (35,3 dtk, 163 wpm — **rekomendasi untuk pilot**, lebih dekat ke pace hook 147 wpm). Jangan stretch VO di edit — pilih take-nya |
| Scene 2 — foto | 4 foto lolos still gate: `s2-house.jpg`, `s2-kitchen.jpg` (v2), `s2-signing.jpg` (v2), `s2-keys.jpg`. Pelajaran: jangan biarkan dokumen hasil AI memuat teks/angka/nama/tanggal yang terbaca — pasti bertabrakan dengan naskah (v1 kitchen & signing ditolak karena angka/nama/tahun salah) |
| Pilot assembly | ⏳ BELUM — menunggu: (1) build `src/SceneTwo.tsx`, (2) word timings Scene 2 via faster-whisper → `public/captions.json`, (3) merge S1 v4.1 + S2 + musik "Strain" + room tone, loudnorm 2-pass ke −14,0 LUFS, (4) QC lengkap, (5) ACC Reza. Estimasi durasi pilot 62–67 dtk (take slow) |
| Full episode (Scene 3–8) | ⏳ BELUM — setelah pilot ACC. Catatan: slot Scene 2 di episode penuh 90 dtk tapi VO cuma ~31–35 dtk; sisanya diisi animasi payment-bar (360 bulan), text beat, jeda musik — bukan dengan meregangkan VO |

### A.2 Arah visual FINAL — hukum studio (Reza, 8 Des 2026 18:04 WIB)

**CINEMATIC PHOTOREALISM + ADVANCED MOTION GRAPHICS.** Menggantikan semua perdebatan gaya sebelumnya.
- Imagery fotorealistis sinematik, dominan suasana malam, pencahayaan dramatis, atmosfer realistis.
- BUKAN full 3D animation. BUKAN whiteboard. BUKAN slideshow gambar statis.
- **Remotion 4.0.549 = mesin visual utama.** Engine: animated financial charts (utang, inflasi, saham), kinetic typography (angka + kata kunci, timing sinematik), animated maps, timeline animation, data viz dinamis (angka berubah, bukan ditempel statis), parallax + camera movement pada visual fotoreal, HUD/interface finansial secukupnya saja.
- Transisi halus mengikuti narasi & musik. Motion graphics TIDAK dipaksakan tiap detik — visual sinematik diberi ruang bicara sendiri.
- Palet: obsidian `#070B14`, emas `#D4A017` / `#FFA726` untuk angka & uang, lampu hangat praktis, latar malam biru dingin.
- Studi referensi: Magnates Media (kinetic typography + pipeline), Casual Finance, Crayon Capital, Uncle John Financial. TikTok @editsbyghalib: HANYA transisi kamera yang dipakai (dolly/orbit, fly-through berlapis, zoom-blur wipe, hard cut light/dark flip, parallax) — semua teknik teks TikTok DIBATALKAN Reza.

### A.3 Voiceover & musik

- **VO:** Kokoro TTS voice **`am_michael`** (pria US) — sudah DI-ACC Reza. Satu WAV per scene, 24 kHz. Hook VO `public/vo-hook.wav` (21,23 dtk, 52 kata, 147 wpm) — JANGAN pernah di-regenerate.
- **Musik pilot (SUDAH diputuskan Reza 8 Des 17:37 WIB):** Mikael Hellman — **"Strain"** (1:12, bed utama pilot) + **"Nexus"** (3:00, untuk episode penuh). Lisensi: **CC BY 4.0, credit wajib**. File: `~/workspace/muse-produktif/youtube/video-01/public/music/strain.mp3` dan `nexus.mp3` (MP3 320 kbps).
- **Bukti lisensi (WAJIB disimpan):** `~/workspace/muse-produktif/youtube/music-licenses/` — `strain-license-proof.md` + `strain-license-certificate.pdf`, `nexus-license-proof.md` + `nexus-license-certificate.pdf`. Catatan: "Nexus" ditulis bersama "Lennart 3000" (bot) — tercatat di proof file, bukan masalah lisensi.
- **Fallback:** YouTube Audio Library ("Apprehensive at Best" — Biz Baz Studio, kandidat pertama) — BELUM diunduh; ketersediaan/durasi/lisensi harus dikonfirmasi di dalam YouTube Studio sebelum dipakai. Scott Buckley CC-BY sebagai fallback emosional.
- **JANGAN pakai:** Pixabay Music (risiko Content ID claim), Bensound free (kode atribusi unik per video, dilarang untuk iklan), Uppbeat free (kuota kecil), FMA (jebakan NC/ND), channel "no copyright" acak.
- **Mix:** VO paling depan; musik 0.2 di bawah VO; ambience 0.5–0.7; SFX 0.25–0.6; master akhir **−14 LUFS** (ffmpeg loudnorm 2-pass — jangan ulangi shortcut single-pass v3 yang hasilnya −14,97).

### A.4 Standar kualitas per shot (mengikat)

1. Kualitas di atas jumlah — jangan kejar jumlah scene; prioritaskan kualitas visual tiap shot.
2. Tiap shot WAJIB punya tujuan naratif DAN visual yang jelas; potong yang tidak melayani cerita.
3. Tanpa pengulangan tanpa alasan — jangan pakai transisi, gerakan kamera, atau komposisi berulang tanpa alasan artistik.
4. Kamera tidak pernah diam; tidak ada hold > ~3 detik tanpa motion (aturan Reza — Magnates tidak pernah menahan satu gambar). Visual cut tiap 3–5 detik; tiap kalimat narasi = visual pendukung baru.
5. Hook kuat 3–5 detik pertama. Teks di layar hanya angka kunci, nama, tahun, kutipan (tanpa fact card, tanpa tipografi fullscreen, tanpa chip/stamp/meter). Teks mendarat tepat pada kata yang dinarasikan (timing dari faster-whisper, bukan tebakan).
6. Angka & data: HANYA dari sumber primer terverifikasi (IRS / Fed / BLS / Treasury). Angka yang disebut → angka besar muncul animatif di layar. Tidak ada angka karangan — termasuk di chart.
7. "Not financial advice" di video + deskripsi. Edukasi umum saja; tanpa promosi kripto / get-rich-quick.
8. **7 pertanyaan sebelum render final:** (1) Terlihat seperti dokumenter profesional? (2) Grafik mudah dibaca di layar HP? (3) Angka/data akurat & bersumber? (4) Visual terasa hidup atau cuma gambar di-zoom? (5) Transisi antarscene menyatu? (6) Sound design mendukung cerita? (7) Ada bagian yang terlihat seperti template AI? — Kalau belum lolos, revisi dulu.
9. Evaluasi pasca-pilot (wajib): shot terbaik/terburuk, bagian yang terasa AI generik, bagian membosankan, kesalahan teknis/storytelling, peluang sinematografi. Jangan pertahankan keputusan kreatif yang buruk hanya karena sudah menghabiskan waktu.

### A.5 Pipeline 9+ langkah (plus Stage 0 & 10)

File pipeline lengkap: `~/workspace/muse-produktif/CREATIVE_PRODUCTION_PIPELINE.md`
Audit skill lengkap: `~/workspace/muse-produktif/MASTER_SKILL_INVENTORY.md`

| Stage | Isi | Gate |
|---|---|---|
| 0 Episode pick | Backlog 10 ide → 1 topik + angle + 1 analogi besar | G0 topik |
| 1 Research | Fact pack: tiap angka + sumber primer + tanggal | G1 fakta |
| 2 Story | Script EN + salinan ID → storyboard PDF | G2 naskah |
| 3 Shot design | Shot-by-shot board, template 17 field, 11-point self-check → still gate | G3 storyboard + ACC Reza |
| 4 Assets | Foto-real night berlapis (parallax) + chart data terverifikasi + SFX/musik berlisensi | G4 aset |
| 5 Voice | Kokoro `am_michael` per scene → listen-through QC → word timings (faster-whisper) → captions.json | G5 audio |
| 6 Remotion build | 1 komponen per scene, `useCurrentFrame()` only, house night grade | G6 still per scene |
| 7 Preview | Preview 20 dtk DENGAN audio → viewer test → ACC Reza (TIDAK ada full render sebelum gate ini) | G7 ACC Reza |
| 8 Full render | Frame-split 2 box → concat → loudnorm −14 LUFS → frame-by-frame QC | G8 QC |
| 9 Package + upload | Title/deskripsi/thumbnail (versi exact) → ACC Reza → upload via YouTube Studio (browser) → cek live link | G9 publish |
| 10 Shorts | 3 cut per long-form (Mon/Kamis), 30–60 dtk, 9:16 | — |

**Aturan render:** render berat HANYA di InstaBox + SimularBox, tidak pernah di VM Muse. Render deterministik (Remotion contract: `useCurrentFrame()` saja; dilarang `Math.random`, `Date.now`, `requestAnimationFrame`, `THREE.Clock`, `useFrame`, CSS animation). Render flags box: `--crf 18 --gl=swangle --concurrency 1`. Test render selalu `--is-production=false`.
**Catatan terbuka:** `.cube` night-grade LUT belum ada (buat di Stage 4 episode berikut); banner channel masih banner gunung lama (butuh keputusan Reza); gaya Shorts (stick-figure vs foto-real) belum dikonfirmasi Reza; YouTube Data API key belum ada (bukan blocker — data manual dari Studio cukup); 2FA akun Google BELUM aktif (jangan disentuh tanpa Reza).

### A.6 Apa sudah selesai vs masih dikerjakan

**Selesai (8 Des 2026):** skill audit + pipeline (Phase 1–2) ✅; channel dibersihkan & rebrand live (157 Shorts di-Private, 3 long-form lama dihapus permanen, deskripsi EN + foto profil baru) ✅; script + storyboard Video #1 ✅; VO hook + VO Scene 2 (2 take) ✅; foto Scene 1 & 2 lolos still gate ✅; preview Scene 1 v4.1 terverifikasi ✅; musik Strain + Nexus + bukti lisensi ✅; riset musik, Magnates, Alux, TikTok transitions ✅; Remotion upgrade 4.0.549 ✅.
**Masih dikerjakan / menunggu:** presentasi + ACC Reza atas preview v4.1 ⏳; build SceneTwo.tsx ⏳; captions Scene 2 ⏳; assembly pilot 60–90 dtk + QC ⏳; ACC pilot ⏳; lalu Scene 3–8 + full episode ⏳; evaluasi pasca-pilot ⏳.

---

## B. STUDIO INSTABOX (render box #1)

**Apa itu:** sandbox Linux di cloud lewat REST API `api.instabox.sh` (connector `custom.instabox`). Dipakai untuk render Remotion berat, Blender, dan pekerjaan shell yang tidak boleh jalan di VM Muse.
**Dok connector:** `~/workspace/custom-connectors/custom.instabox/CONNECTOR.md`
**Helper:** `~/workspace/custom-connectors/custom.instabox/bin/` — `check_connection.py` (cek koneksi, 2 read aman) dan `instabox_api.py` (client umum semua REST call).

### Kemampuan (sudah terverifikasi 22 Nov 2026)
- List org & mesin; create mesin; jalankan shell command (`bash -lc`); upload file (raw octet-stream, `parents=true`); download file; suspend / resume / stop; delete (butuh 2 header konfirmasi).
- Terbukti: environment check, apt install, download, Blender render, polling loop, 9 upload + 5 download dengan ukuran cocok.

### Status mesin — PENTING
- **Mesin: `openclaw-hq`** (ID mesin: `m_agraexrlp66vv7yrywchwdqrsi`) — status terakhir terverifikasi: **STOPPED** (8 Des 2026, `desiredState: stopped`, revision 31). File di `/data` tetap tersimpan.
- **Free tier: hanya 1 mesin.** Spesifikasi: 4 vCPU, 8192 MiB RAM, 20 GiB persistent disk di `/data`.
- ⛔ **JANGAN PERNAH HAPUS mesin `openclaw-hq` tanpa perintah langsung Reza.** Hanya start/resume/stop/suspend.
- Batas Free: 1 run mulai 120 menit, memanjang saat dipakai sampai maks 480 menit/run; setelah itu cooldown 5 menit + acak 0–15 menit (wake ditolak 409 `machine_cooldown`). Idle 30 menit → auto-suspend. Render dihitung "dipakai" bila CPU ≥ 0,25 vCPU.
- `/data` persisten lintas pause/resume/stop/start. `/tmp` hanya tmpfs ~2 GiB — JANGAN simpan hasil render di `/tmp`, selalu di `/data`.

### Cara pakai (render)
1. Cek koneksi dulu (harmless read): `python3 ~/workspace/custom-connectors/custom.instabox/bin/check_connection.py`
2. Resume mesin bila stopped: `POST /v1/machines/<id>/resume` (butuh header `Idempotency-Key` unik + body JSON kosong). Poll `GET /v1/machines/<id>` sampai `state: running`.
3. Upload file kerja ke `/data/...` (PUT dengan query `path`, `parents=true`).
4. Jalankan perintah: `POST /v1/machines/<id>/exec` dengan body `{"cmd": "...", "timeoutSeconds": N}` (maks 600 dtk per call foreground).
5. **Render panjang = background job:** `setsid nohup ... >> /data/<nama>.log 2>&1 &` lalu poll log-nya. Jangan pakai process substitution untuk background job (job mati saat sesi exec berakhir).
6. Download hasil dari `/data/...` (GET files/content). Stop mesin setelah selesai bila tidak dipakai lagi (hemat run-time).
7. Semua create/suspend/resume/stop WAJIB header `Idempotency-Key` unik — tanpa itu gagal HTTP 400. Setelah change yang gagal/timeout, cek state dulu dengan read sebelum mencoba lagi.
8. Peran di distributed render: InstaBox mengerjakan separuh frame (mis. frame 300–599 pada preview v4.1 — 57,1 dtk), SimularBox separuh lainnya; digabung dengan ffmpeg concat re-encode + cek junction (frame 299 vs 300 harus kontinu).

---

## C. STUDIO SIMULARBOX (render box #2)

**Apa itu:** sandbox Linux di cloud lewat server MCP `mcp.box.simular.ai` (connector `custom.simularbox`). Satu-satunya interface adalah MCP (Streamable HTTP) — tidak ada REST API. Dipakai untuk render Remotion, sintesis VO Kokoro, transkripsi faster-whisper, dan Blender.
**Dok connector:** `~/workspace/custom-connectors/custom.simularbox/CONNECTOR.md`
**Helper:** `~/workspace/custom-connectors/custom.simularbox/bin/` — `check_connection.py` (JSON-RPC `tools/list`) dan `mcp_client.py` (panggil tool MCP apa pun, parsing SSE + session handling).

### Kemampuan (sudah terverifikasi 22 Nov 2026)
- Tools MCP: `box_list`, `box_status`, `box_ensure` (start/wake), `shell` (bash, working dir `/workspace`, maks 600 dtk), `write_file` (teks; biner sebagai base64), `read_file` (per halaman, maks 300 baris), `box_delete` (butuh `confirm: true` di call kedua).
- Terbukti: Blender 5.3.0 portable + FFmpeg 6.1.1 jalan headless; `sudo` tanpa password; 5 script ditransfer masuk, 5 file hasil (3 MP4 + 2 JPEG) diunduh kembali dengan ukuran byte persis.

### Status box — PENTING
- **Box: `main`** — status terakhir terverifikasi: **hibernated** (8 Des 2026, setelah kerja v4.1). Box tidur saat idle dan bangun saat client connect.
- **Kredit (angka 8 Des 2026 — CEK ULANG live sebelum merencanakan render):** saldo **4.334** (terpakai 115 untuk kerja v4.1: 2 pasang render + still + determinism check). Tarif 100 kredit/jam (2 vCPU/4 GB) atau 200 kredit/jam (4 vCPU/8 GB). Free tier: 1 box, 2 vCPU + 4 GB, 5.000 kredit sekali, berlaku 90 hari.
- ⛔ **Box yang tidur 14 hari berturut-turut DIHAPUS beserta file-nya** (tanggal hapus ~22 Des 2026 per hitungan 8 Des — cek ulang live). **Download hasil render keluar dari box secara berkala; jangan jadikan box satu-satunya tempat penyimpanan.**
- Yang sudah ada di box: Kokoro venv di `/workspace/kokoro-venv` (untuk sintesis VO `am_michael`) dan script transkripsi `/workspace/transcribe_vo.py` (workaround faster-whisper: decode via ffmpeg + soundfile ke numpy array, karena PyAV `metadata_errors` bermasalah). Jangan hibernate box di tengah kerja agent lain — box tidur sendiri saat idle.

### Cara pakai (render & VO)
1. Cek koneksi: `python3 ~/workspace/custom-connectors/custom.simularbox/bin/check_connection.py`
2. Bangunkan box: `mcp_client.py tools/call box_ensure '{"box":"main","wait":true}' 300` — baca field `state` (harus `running`).
3. Jalankan shell: `mcp_client.py tools/call shell '{"command":"<bash>"}' 120`. Output > ~30 KB hanya menampilkan kepala + ekor — tulis output panjang ke file di box lalu baca per halaman.
4. Transfer file: `write_file` untuk teks (biner = base64, pecah baris ≤ 2000 karakter — `read_file` memotong baris ~2048 karakter). Baca kembali dengan `read_file` per halaman 300 baris.
5. Render panjang = background job dengan `nohup` + poll. Verifikasi download VO dengan **decoded-audio SHA-256** (bukan whole-file hash — ffmpeg menulis ulang header WAV saat decode).
6. Peran di distributed render: SimularBox mengerjakan separuh frame (mis. frame 0–299 pada preview v4.1 — ~111 dtk wall), InstaBox separuh lainnya; hasil digabung di VM dengan ffmpeg concat. Download dari SimularBox lambat (7,4 MB butuh ~635 dtk pada run v4.1) — anggarkan ~10 menit untuk langkah ini.
7. Jangan delete box tanpa perintah Reza. `box_delete` tanpa `confirm: true` tidak menghapus apa-apa (aman sebagai cek).

---

## D. KEBUTUHAN PRODUKSI — Checklist Alisha + Arinka

### D.1 Yang Alisha butuhkan untuk mulai
- [ ] Akses baca ke folder proyek (semua path di §D.3) — sudah ada di workspace VM ini; tidak ada akun/portal eksternal yang perlu dibuat untuk mulai.
- [ ] Akses bridge Muse Talk (5 anggota: Reza, Davina, Satrya, Arinka, Alisha) — registrasi sudah dilakukan Davina 9 Des 07:28 WIB. **Kunci akses bridge (SB_KEY): minta ke Reza lewat jalur aman (Secure Vault / chat) — TIDAK ada di dokumen ini.**
- [ ] Baca dulu (wajib sebelum menyentuh produksi): `CREATIVE_PRODUCTION_PIPELINE.md` (pipeline + gates) → `MASTER_SKILL_INVENTORY.md` (skill audit + keputusan Reza yang mengesampingkan teks skill lama) → `scene2-prep-report-2026-12-08.md` → `production-report-preview-v4.1-2026-12-08.md`.
- [ ] Skill yang dipakai (di `~/workspace/custom-skills/`): `remotion-video-production` (inti), `remotion-distributed-render` (render 2 box), `voiceover` (Kokoro + QC audio), `youtube-creator` (paket upload/SEO), `remotion-agent-skills`, `cinematic-3d-camera`, `3d-animation-motion-graphics`, `professional-lighting-materials`, `remotion-shorts` (untuk Shorts), `seo-metadata-engineering` (validasi paket).
- [ ] Akun YouTube Studio (channel The Money Future): upload HANYA lewat browser ke YouTube Studio, setelah Reza ACC versi exact. **2FA akun Google BELUM aktif — jangan ubah tanpa Reza. Password akun TIDAK ada di dokumen ini (login tersimpan / Secure Vault).** vidIQ tidak bisa upload dan link connect-nya rusak — jangan andalkan vidIQ.
- [ ] Render boxes: InstaBox `openclaw-hq` (STOPPED — resume dulu) + SimularBox `main` (hibernated — `box_ensure` dulu). Cek saldo kredit SimularBox + status kedua box live sebelum merencanakan render penuh.
- [ ] Keputusan Reza yang masih ditunggu (jangan jalan sendiri): ACC preview v4.1; pilihan take VO Scene 2 (rekomendasi: slow); ACC pilot; gaya Shorts; banner channel; `.cube` LUT.

### D.2 Pembagian kerja
| Peran | Pemilik | Tanggung jawab |
|---|---|---|
| Creative Director / Executive Producer | **Alisha** (di bawah Davina, CEO) | Arah kreatif & house style, keputusan visual, jadwal (Selasa/Jumat), budget $0, gate ACC G3/G7, evaluasi pasca-pilot. Davina tetap penanggung jawab akhir sampai Alisha penuh memegang — semua ACC Reza tetap lewat Davina/Reza |
| Produksi (Remotion build, render, assembly) | **Alisha** (+ Davina bila perlu) | Stage 6–8: build scene, preview, distributed render 2 box, merge, loudnorm, QC teknis |
| Research / naskah | **Alisha** (Davina: Research Director & Screenwriter sampai dialihkan) | Stage 1–2: fact pack, script, storyboard |
| Sound | **Alisha** | Stage 5: VO Kokoro, mix, SFX, lisensi musik |
| QC / Tukang Cek | **Arinka** | Gate G4–G9: still gate, contact sheet, motion grid, determinism, loudnorm, junction check, chart accuracy vs fact-pack, VO sync, tonton + dengar penuh sebelum ACC. **Arinka TIDAK mengubah file produksi — temuan QC = numbered fix list, perbaikan dilakukan Alisha/Davina** |
| Owner / keputusan akhir | **Reza** | ACC storyboard (G3), ACC preview (G7), ACC paket exact (G9), semua keputusan "butuh Reza" di §D.1 |

### D.3 File penting + path lengkap
| File | Path |
|---|---|
| Pipeline produksi (W AJIB baca) | `~/workspace/muse-produktif/CREATIVE_PRODUCTION_PIPELINE.md` |
| Audit skill studio | `~/workspace/muse-produktif/MASTER_SKILL_INVENTORY.md` |
| Naskah + storyboard Video #1 (PDF) | `~/workspace/muse-produktif/youtube/video-01-2008-crisis-script-storyboard.pdf` |
| Naskah + storyboard Video #1 (DOCX) | `~/workspace/muse-produktif/youtube/video-01-2008-crisis-script-storyboard.docx` |
| Folder proyek Video #1 (Remotion) | `~/workspace/muse-produktif/youtube/video-01/` |
| Preview Scene 1 v4.1 (MP4 final) | `~/workspace/muse-produktif/youtube/video-01/out/preview-20s-v4.1.mp4` |
| Laporan produksi v4.1 | `~/workspace/muse-produktif/youtube/video-01/out/production-report-preview-v4.1-2026-12-08.md` |
| Laporan prep Scene 2 | `~/workspace/muse-produktif/youtube/video-01/scene2-prep-report-2026-12-08.md` |
| Laporan produksi v4 / v3 / v2 / v1 | `~/workspace/muse-produktif/youtube/video-01/out/production-report-preview-v4-2026-12-08.md`, `~/workspace/muse-produktif/youtube/video-01/production-report-preview-v3-2026-12-08.md`, `...-v2-...`, `...-2026-12-08.md` |
| Scene 1 source (Remotion) | `~/workspace/muse-produktif/youtube/video-01/src/SceneOne.tsx` |
| Foto Scene 1 & 2 | `~/workspace/muse-produktif/youtube/video-01/public/s1-*.jpg`, `s2-*.jpg` |
| VO hook + Scene 2 | `~/workspace/muse-produktif/youtube/video-01/public/vo-hook.wav`, `vo-scene2.wav`, `vo-scene2-slow.wav` |
| Musik pilot | `~/workspace/muse-produktif/youtube/video-01/public/music/strain.mp3`, `nexus.mp3` |
| Bukti lisensi musik | `~/workspace/muse-produktif/youtube/music-licenses/` (proof .md + sertifikat .pdf Strain & Nexus) |
| Riset lisensi musik | `~/workspace/muse-produktif/music-licensing-research-2026-12-08.md` |
| Riset referensi | `~/workspace/muse-produktif/riset-magnates-media-2026-12-08.md`, `riset-alux-2026-12-08.md`, `riset-yt-finance-tech-us-2026-12-08.md`, `studi-transisi-tiktok-editsbyghalib-2026-12-08.md` |
| Konteks channel & audit | `~/workspace/muse-produktif/youtube/youtube-context.md`, `~/workspace/muse-produktif/youtube/audit-carinama-2026-12-08.md` |
| Connector InstaBox | `~/workspace/custom-connectors/custom.instabox/CONNECTOR.md` (+ helper di `.../custom.instabox/bin/`) |
| Connector SimularBox | `~/workspace/custom-connectors/custom.simularbox/CONNECTOR.md` (+ helper di `.../custom.simularbox/bin/`) |
| Skill render terdistribusi | `~/workspace/custom-skills/remotion-distributed-render/SKILL.md` |
| Skill voiceover | `~/workspace/custom-skills/voiceover/SKILL.md` |
| Skill YouTube creator | `~/workspace/custom-skills/youtube-creator/SKILL.md` |
| Skill Remotion produksi | `~/workspace/custom-skills/remotion-video-production/SKILL.md` |
| Downloader SimularBox (durable) | `~/workspace/muse-produktif/youtube/video-01/dl_simular2.py` |
| Goal workspace HQ | `~/workspace/goals/muse-virtual-headquarters/` (dokumen ini: `hidden_files/paket-alisha-produksi-youtube.md`) |

---

## E. ATURAN (mengikat Alisha & Arinka)

1. **Musik hanya yang berlisensi komersial eksplisit untuk YouTube + simpan bukti lisensi per aset** (file proof + sertifikat di `music-licenses/`). Tanpa bukti lisensi = jangan dipakai. Jangan pakai lagu "ketemu di internet" tanpa lisensi tercatat.
2. **Jangan klaim preview selesai sebelum MP4 hasil merge benar-benar ada dan bisa dicek.** Laporan "selesai" tanpa file MP4 yang bisa diputar = belum selesai.
3. **Cek visual DAN audio sebelum minta approval.** Setiap preview harus diperiksa visual (still gate, sampled frames, junction) dan audio (transkripsi VO, loudness, tidak ada clipping, tidak ada jeda hening aneh) sebelum diajukan ke Reza. Catatan jujur: agent tidak bisa mendengar — verifikasi audio bersifat mesin (waveform, transkripsi, loudness); tulis batasannya apa adanya, jangan klaim "sudah didengarkan".
4. **Tidak ada full render sebelum preview 20 dtk di-ACC Reza (Gate G7).** Tidak ada pengecualian.
5. **Angka hanya dari sumber primer terverifikasi.** Tidak ada angka karangan, tidak ada analytics kreator lain yang disajikan sebagai milik channel ini.
6. **Jangan hapus mesin `openclaw-hq` (InstaBox) atau box `main` (SimularBox) tanpa perintah langsung Reza.** Download hasil render keluar dari box secara berkala.
7. **Satu file, satu sumber kebenaran:** manifest per episode mencatat durasi VO, wpm, frame count, waktu render, pemakaian kredit box, dan hasil QC. Tidak ada render yang disebut "done" tanpa entri manifest.
8. **Bila ragu, tanya Davina.** Hal yang belum terverifikasi di dokumen ini ditandai "belum terverifikasi — tanya Davina".

---

## F. Yang belum terverifikasi — tanya Davina

- Saldo kredit SimularBox saat ini & tanggal hapus box `main` (angka di §C dari 8 Des 2026 — cek live sebelum render).
- Status live InstaBox `openclaw-hq` (terakhir STOPPED 8 Des 2026 — cek live sebelum resume).
- ACC Reza atas preview v4.1 (belum dipresentasikan per 9 Des pagi).
- Pilihan take VO Scene 2 (rekomendasi: slow take — keputusan di assembly pilot).
- Akses YouTube Studio Alisha/Arinka (login & peran di channel) — belum terverifikasi, tanya Davina.
- Setup bridge Alisha (kunci akses) — minta ke Reza lewat jalur aman.
