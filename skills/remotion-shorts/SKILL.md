---
name: remotion-shorts
description: Make vertical 9:16 Shorts (30-60 s) in the code-drawn stick-figure / What If style — one rig cast, SVG in Remotion, animation first, plain subtitles only, storyboard + self-check before animation, 20-second preview gate. Use for The Money Future Shorts (Mon/Thu funnel to the long-form), and for any vertical short that must be cheap, fast, and repeatable. Adapted as patterns (not copied code) from kelano86/what-if-animation (MIT), deenukhan/stick-figure-shorts (NO LICENSE — patterns only), playlikemen/roblox-reels-skill (MIT), and kaomei/stickman-video-director (MIT).
---

# Remotion Shorts — Vertical Stick-Figure / What If Shorts

## Provenance — read first

- Adapted as **patterns only** from four repos studied 8 Dec 2026 as text
  (report: `~/workspace/muse-produktif/studi-remotion-batch2-2026-12-08.md`):
  what-if-animation (MIT), stick-figure-shorts (**no LICENSE — never copy
  its `kit.tsx`/template/scripts**), roblox-reels-skill (MIT),
  stickman-video-director (MIT). No code was copied, cloned, or run.
- **Voice:** ElevenLabs appears in all four repos and is **PARKED**
  (6 Des 2026, sign-up failed) — paid TTS is REJECTED. Candidate
  replacement: **Kokoro local TTS** (from roblox-reels) — **not yet
  tested** on studio machines. Until a voice is proven, Shorts ship
  **silent + SFX + music**, or with a voice only after Reza approves a
  tested free/local route.
- **Cemong / cats are DEAD** (Reza, 8 Des 2026) — never use cat examples
  or cat characters. This skill serves **The Money Future** (US financial,
  English).

## Kontrak studio (berlaku penuh — lihat `remotion-video-production`)

- Semua animasi = fungsi murni `frame` + `fps` via `useCurrentFrame()`.
  **DILARANG:** `Math.random()`, `Date.now()`, `requestAnimationFrame()`,
  `THREE.Clock`, `setTimeout`, CSS transition/animation, `useFrame()`.
- Render **BUKAN di VM** — ikut `remotion-distributed-render`
  (SimularBox `main` / InstaBox `openclaw-hq`, bagi frame bila deadline).
- Aset async digate `delayRender`/`continueRender`; tidak ada network
  fetch saat render; font self-host (jangan muat Google Fonts saat render).
- **Remotion V2 explainer PARKED sejak 6 Des 2026** sampai Reza bilang
  'lanjut' — skill ini untuk video baru, bukan membangkitkan proyek itu.

## Kapan dipakai

- Shorts vertikal 9:16, 30–60 dtk, untuk The Money Future — **corong
  Senin & Kamis** ke long-form Selasa & Jumat (lihat `cartoon-3d-short`
  § Varian Finance explainer).
- Satu Short = **1 angka + 1 pelajaran** dari long-form yang sama
  (bukan topik baru yang butuh riset sendiri).
- Bila tugasnya long-form 8–12 menit, pakai `remotion-video-production`
  + `cartoon-3d-short`; bila tugasnya short cerita kartun 3D 55–70 dtk,
  pakai `cartoon-3d-short`.

## Format

- Vertikal **1080×1920, 30 fps, 30–60 dtk** (30 dtk ≈ 55–95 kata;
  60 dtk ≈ 140–160 kata). Kalimat pendek 3–9 kata.
- Voice (bila ada) mulai frame 15 — tanpa intro, tanpa logo, tanpa outro.
  Tanpa voice: musik + SFX + subtitle polos membawa videonya.
- **Satu-satunya teks yang selalu ada = subtitle polos** (satu baris,
  putih semua, tanpa highlight karaoke). Teks dalam scene hanya satu
  potong pendek di prop/set, timed ke kata (angka di chart, price tag).
- **DILARANG:** fact card, tipografi fullscreen, chip, stakes tag, stamp,
  meter, floating label, title card, baris sumber di layar. Sumber masuk
  `BRIEF.md`, bukan ke video.
- Loudness **−16 LUFS** (30 dtk) atau **−14 LUFS** (60 dtk).
- Bahasa: **English only** — target penonton Amerika. Inggris sederhana,
  kalimat pendek, tanpa slang Indonesia.

## Visual grammar (stick-figure, implementasi studio sendiri)

- **Karakter:** kepala bulat putih outline tinta, anggota stick, satu
  warna kostum per karakter sebagai identitas (navy/emas untuk
  The Money Future). Satu fungsi menggambar tiap karakter di semua shot —
  tidak ada drift, tidak ada generate.
- **Set:** gelap tak jenuh + **satu motivated light per shot** (kerucut
  lampu, spotlight, layar ponsel). Warna kostum hero = satu-satunya hue
  jenuh. Partikel (debu/hujan) selalu bergerak di udara.
- **Animation first:** setiap ide diperagakan karakter/prop/cahaya/kamera
  — penonton paham dengan suara mati. Fakta diperagakan, bukan kartu.
- **Dua gaya gerak:** **frames-only** (tableau diam + drift handheld,
  push-in, impact shake, dip hitam 2 frame sebelum reveal besar) untuk
  Shorts cepat/murah; **full animation** (jalan, menoleh, meraih,
  tersentak) untuk beat yang butuh akting.
- **Kamera:** cut tiap 2,5–4 dtk; tiap shot satu slow push eased
  (1.00 → 1.04–1.14). Rotasi shot: wide → insert → medium → close-up →
  fakta yang diperagakan → payoff wide → close-up pada pertanyaan.
- **Timing kata (30 fps):** frame film = 15 + round(detik × 30).
  Tiap shot 1–6 dtk; shot mulai pada (atau 2–3 frame sebelum) kata
  kuncinya; aksi mendarat tepat pada kata.
- **Selalu render lewat `entry.tsx` proyek sendiri**, bukan `src/index.ts`
  utama (satu proyek rusak merusak bundle utama).

## Pipeline (8 langkah — gabungan what-if + stick-figure + Autopilot)

### 1. Pilih angka + pelajaran (dari long-form)

- Ambil SATU angka dan SATU pelajaran dari long-form minggu itu.
  Contoh: long-form "The 2008 Financial Crisis Explained Like You're 5"
  → Short: "$700 billion bailout = $2,100 per American. Here's what
  that money could have bought instead."
- Angka harus sudah terverifikasi di `SCRIPT.md` long-form (IRS/Fed/BLS).
  Jangan pakai angka baru yang belum dicek.

### 2. Naskah — struktur hook → problem → twist → payoff → question

| Beat | Waktu (30 dtk) | Tugas |
|---|---|---|
| Hook | 0–3 dtk | Orang kedua, present tense, objek/angka konkret di baris pertama |
| Problem | 3–15 dtk | Pilihan/bahaya, dibuat spesifik |
| Twist | 15–25 dtk | Satu fakta nyata yang membalik ekspektasi |
| Payoff | 25–29 dtk | Artinya, ditunjukkan sebagai aksi |
| Question | 3 dtk terakhir | Satu baris pendek ke penonton; hold pada hero, tanpa title card |

- Formula What If 7-beat (untuk Shorts "what if" keuangan):
  cold open demo cepat → premis sebagai title card → fun (eskalasi 3
  demo) → turn (satu fakta nyata dengan angka) → penutup. 45–65 kata
  untuk 15–25 dtk; skala ke 55–95 kata untuk 30 dtk.
- Satu hero, maksimal dua karakter lain. Baca naskah keras-keras:
  tiap baris harus jadi satu gambar.

### 3. Voice (bila ada) + word timings

- Voice hanya dari rute gratis/lokal yang sudah diuji (Kokoro — status:
  belum diuji; lihat `remotion-video-production` § (f) batch 2).
  Jangan pakai ElevenLabs.
- Word timings dari faster-whisper / whisper.cpp lokal → `words.json`.
  Perbaiki manual word timings-nya — semua timing visual mengikuti
  `words.json`. Kunci konstanta waktu gambar SEBELUM suara dibuat.

### 4. Shot list

- Satu shot per gambar dalam naskah (biasanya 9–14 shot untuk 30–60 dtk),
  ukuran/sudut bervariasi tiap cut. Target **27+ cut/menit di opening**,
  tidak ada shot statis >3 dtk.
- Tulis `shots`: id, ukuran, set, frame kunci, catatan "apa yang terlihat".
  Tulis `edit`: cut dicue pada kata yang mendarat. `fx`: flash/shake
  satu frame pada momen impact.

### 5. Storyboard + self-check (GATE — tidak boleh dilewati)

- Render 1 still per shot → contact sheet `storyboard.jpg`.
- Jalankan checklist 11 poin (`remotion-video-production` § (a) batch 2)
  + QA checklist stick-figure: hook di baris 1; semua fakta cocok dengan
  sumber primer; tidak ada karakter/judul/warna channel lain yang disalin;
  dengan suara mati semua ide tetap terbaca dari animasi; tanpa kartu
  fakta/chip/tag/stamp/meter; subtitle polos dan tidak menutupi wajah;
  tiap shot mulai pada kata kuncinya; tidak ada shot <1 dtk atau >6 dtk;
  ink outline sama beratnya di semua karakter; satu motivated light per
  shot; tiap shot punya satu slow push; musik tidak menutupi kata;
  SFX mendarat pada beat gambarnya; MP4 1080×1920, 30 fps, H.264 + AAC.
- **ACC Reza atas storyboard** sebelum animasi. Perbaiki shot yang gagal,
  render ulang still-nya saja, bangun ulang sheet-nya.

### 6. Animate

- Hidupkan tiap shot dari pose kuncinya: `poseAt` (anticipation, hold,
  overshoot), `faceAt` (ekspresi), camera moves dengan keyframe,
  `fx` (flash/shake). Render draft → **motion grid** (baca grid seperti
  flipbook terhadap checklist gerak) → perbaiki → render ulang grid.

### 7. Sound

- Mix di dalam komposisi: voice 1.0 · musik 0.2 di bawah voice, 0.34
  setelahnya · ambience 0.5–0.7 · SFX 0.25–0.6. SFX dari library
  self-host (`@remotion/sfx`, file `.wav` di `public/`) atau SFX yang
  dibuat sendiri — satu SFX per aksi yang terlihat, hit hanya di jeda
  voice (kecuali hit yang disengaja). Cek mix: tidak ada momen saat kata
  diucapkan di mana efek/musik berada dalam 3 dB dari voice.

### 8. Preview 20 dtk → render → deliver

- **Gate Autopilot (dari stickman-video-director):** render preview
  20 dtk (dengan audio) → ACC Reza → baru render full.
- Render: `npx remotion render <Comp> out/<nama>/video.mp4 --crf 18
  --gl=swangle` (di box; `--gl=swiftshader` di VM bila diizinkan).
  Normalisasi akhir ke −16/−14 LUFS dengan FFmpeg `loudnorm`.
- QA akhir (ikut `~/workspace/3d-video-studio/shared/render-qa-checklist.md`):
  cek black/white/frozen/pop frames, loudness, contact sheet.
  **Jangan klaim video berhasil sebelum MP4 ada di disk dan diperiksa.**
- Kirim MP4 final ke Reza untuk ACC, update memory, tulis catatan laporan.

## Shorts pertama The Money Future (contoh terapan)

Dari long-form #1 "The 2008 Financial Crisis Explained Like You're 5":

1. **"$700B = $2,100 per American"** — Hook: "In 2008, the government
   spent $700 billion saving the banks." Twist: "That's $2,100 from
   every single American — including you." Payoff: stick figure memegang
   tagihan $2,100. Question: "What would YOU have done with $2,100?"
2. **"Houses, not wars"** — Hook: "The world economy almost stopped in
   2008. Not because of war. Because of houses." (metafora domino/Jenga
   dari riset Magnates Media.)
3. **"Rotten fruit in a premium box"** — analogi MBS/CDO: buah busuk
   dicampur buah segar, kotaknya dijual sebagai premium.

## Aturan konten (wajib — finance)

- Edukasi umum saja; disclaimer **"not financial advice"** di video dan
  deskripsi; semua angka bersumber (IRS/Fed/BLS); **larang** saran
  finansial personal, janji cuan, promosi crypto/get-rich-quick.
- Jangan sebut nama channel sumber riset (Magnates/Alux/dll.) di
  voice-over/deskripsi Shorts.

## Gotchas

- Stick-figure mudah terbaca "murahan" bila cahaya/komposisi
  asal-asalan — grammar-nya (satu cahaya, satu warna kostum, cut
  2,5–4 dtk) yang membedakan dari "AI slop", bukan sekadar gambar
  stick figure.
- Jangan letakkan subtitle di atas wajah; subtitle di zona aman bawah,
  8–10% dari tepi.
- Hold datar ≥12 frame terbaca sebagai freeze di QA — tiap hold butuh
  creeping push-in.
- File scratch `.ts` di dalam `out/` merusak `tsc`: beri nama `.txt`.

## Referensi

- Studi batch 2: `~/workspace/muse-produktif/studi-remotion-batch2-2026-12-08.md`
- Skill studio: `remotion-video-production` (kontrak, gate storyboard,
  voice Kokoro), `cartoon-3d-short` (varian finance explainer, jadwal
  2×/minggu + Shorts Senin/Kamis), `atm-research` (Amati, Tiru,
  Modifikasi — riset sebelum produksi).
- Sumber (dibaca sebagai teks, 8 Des 2026 — TIDAK diinstal/diclone/
  dijalankan): https://github.com/kelano86/what-if-animation (MIT),
  https://github.com/deenukhan/stick-figure-shorts (tanpa lisensi —
  pola saja), https://github.com/playlikemen/roblox-reels-skill (MIT),
  https://github.com/kaomei/stickman-video-director (MIT).
