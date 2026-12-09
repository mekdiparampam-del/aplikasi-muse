---
name: remotion-video-production
description: Build and render deterministic programmatic video with Remotion 4.0.548 — scaffold, Composition, staticFile, delayRender, still-frame check, render flags for this VM, captions, transitions, audio-first timing, and OpenTimelineIO export. Use whenever a video is scaffolded, composed, rendered, or captioned in the 3D Video Production Studio.
---

# Remotion Video Production

## Kontrak deterministik (berlaku di setiap file skill studio — baca dulu)

- Semua animasi = fungsi murni `frame` + `fps` via `useCurrentFrame()`.
- **DILARANG:** `Math.random()` (pakai `random(seed)` dari Remotion atau seeded noise), `Date.now()`, `requestAnimationFrame()`, `THREE.Clock`, `setTimeout`, CSS transition/animation, `useFrame()` untuk apa pun yang harus frame-exact.
- Aset async digate `delayRender`/`continueRender`; tidak ada network fetch saat render; environment map self-hosted.
- Render ulang 2× harus menghasilkan file identik (cek di `render-qa-checklist.md`).

## Stack kanonis

Remotion 4.0.548 + three 0.187.0 + @react-three/fiber 9.8.2 + React 19 + TypeScript + ffmpeg 8.1.2. VM: 1,5 core, RAM cell 6.144 MB, **tanpa GPU** (SwiftShader saja). Tanpa layanan berbayar. Render berat hanya bila gate "Jalur Ringan" terbuka (PSI <0,5, swap rate 0, RSS <512 MB, oom 0), `--concurrency` 1–2, `--gl=swiftshader`.

## Kapan dipakai

- Scaffold proyek video baru, menulis `<Composition>` dan `Root.tsx`, memilih durasi/fps/format.
- Mengatur aset (`public/` + `staticFile()`), audio, caption, transisi, dan motion blur.
- Render MP4, cek still frame, preview di Studio, export OpenTimelineIO.
- Bila tugasnya kamera, pakai `cinematic-3d-camera`; bila lighting/material, pakai `professional-lighting-materials`.
- Bila render harus jalan di InstaBox/SimularBox, atau frame dibagi ke beberapa mesin untuk deadline, pakai `remotion-distributed-render` (skill ke-7: lifecycle box/mesin, bagi frame `--frames=START-END`, gabung ffmpeg concat, akuntansi kredit SimularBox). Render di VM saja tetap memakai skill ini.

## Workflow langkah-demi-langkah

### 1. Scaffold

- Buat proyek dari template kosong, tanpa Tailwind:
  `npx create-video@latest --yes --blank --no-tailwind <nama-proyek>`
- Jangan hapus `.env`/`.git` sebagai "file disposable".
- Instal paket inti di proyek: `npm i remotion @remotion/cli @remotion/three three @react-three/fiber @remotion/transitions @remotion/media-utils @remotion/noise`, lalu `npm i -D typescript @types/three`.
- Pasang Chromium milik Remotion sekali: `npx remotion browser install` (~150 MB, gratis). Browser bawaan VM tidak bisa headless — jangan pakai `--browser-executable` kecuali diminta Reza.
- Sebelum instalasi pertama: `npm audit` + review lockfile (rantai pasok belum diaudit).

### 2. Tulis komposisi

- Satu komposisi per format. Ukuran dan durasi ikut preset di `~/workspace/3d-video-studio/shared/presets-9x16-16x9.md` (9:16 1080×1920, 16:9 1920×1080, 1:1 1080×1080; fps 30).
- Daftarkan komposisi di `Root.tsx` dengan `calculateMetadata` bila durasi bergantung pada aset (lihat pola di bawah). Props ter-skema Zod (`zColor`, `zTextarea`) agar bisa diubah di Studio.
- Aset selalu di `public/` dan dibaca via `staticFile()` — jangan path relatif mentah, jangan URL remote.
- Scene 3D wajib dibungkus `<ThreeCanvas width height>`; `<Sequence>` di dalam `<ThreeCanvas>` wajib `layout="none"`.

```tsx
// src/Root.tsx — pola minimal
import { Composition, staticFile } from "remotion";
import { MyScene } from "./MyScene";

export const RemotionRoot = () => (
  <Composition
    id="CinematicWorld"
    component={MyScene}
    durationInFrames={270}
    fps={30}
    width={1080}
    height={1920}
    defaultProps={{ title: "Dunia 3D" }}
    calculateMetadata={async ({ props }) => {
      // durasi dari aset bila perlu; default 270 frame = 9 detik
      return { durationInFrames: 270, props };
    }}
  />
);
```

### 3. Gate aset async

- Setiap aset yang dimuat async (model, font, audio, video) digate, kalau tidak frame render sebelum aset siap:

```tsx
import { delayRender, continueRender, staticFile } from "remotion";
import { useEffect, useState } from "react";

const [handle] = useState(() => delayRender("loading model"));
useEffect(() => {
  loadModel(staticFile("models/city.glb")).then(() => continueRender(handle));
}, [handle]);
```

- Font: self-host file `.woff2`/`.ttf` di `public/`, muat via `loadFont` (pola template-tiktok). Jangan andalkan unduhan font tiap render.
- Video sebagai tekstur: `<Video headless muted onVideoFrame>` menggambar tiap frame ke `OffscreenCanvas` → `CanvasTexture`, lalu `texture.needsUpdate = true` + `invalidate()` (pola template-three).

### 4. Preview di Studio

- Jalankan `npx remotion studio` (long-running) segera setelah proyek bisa jalan, sebelum menulis komposisi yang panjang.
- Preview membuktikan scene tampil benar; **preview bukan bukti render berhasil** — bukti hanya file MP4 di disk yang sudah dicek (langkah 6).

### 5. Audio-first timing

- Urutan kerja: audio dulu, durasi video mengikuti audio — bukan sebaliknya.
- Ukur durasi audio dengan `getAudioData` / `getAudioDurationInSeconds` dari `@remotion/media-utils`, atau mediabunny `computeDuration()`; catat ke manifest JSON; lalu:

```ts
// durationInFrames = ceil((durasiVO + buffer 0,3–0,8 dtk) × fps)
const durationInFrames = Math.ceil((voSeconds + 0.5) * fps);
```

- Beat sync: `framesPerBeat = fps × 60 / bpm`. Ducking BGM 0,16 → 0,06 saat ada VO. Target akhir −14 LUFS (normalisasi akhir dengan FFmpeg `loudnorm`).
- Narasi/TTS berbayar (ElevenLabs/Azure/Google) **DITOLAK** — PoC senyap atau SFX + musik bed lokal. SFX gratis dari `@remotion/sfx` (32 suara, peak −3 dB): **unduh file `.wav`-nya ke `public/`** — paket menunjuk CDN `remotion.media`, dan fetch saat render melanggar kontrak.
- Waveform/audiogram: `visualizeAudio({ fps, frame, audioData, numberOfSamples })` atau `getWaveformPortion`; `useWindowedAudioData` khusus `.wav` untuk visualisasi hemat memori.

### 6. Caption kata-per-kata 9:16

- Pola template-tiktok: transkripsi lokal (whisper.cpp, langkah manual satu kali — lihat "Perlu perhatian" di bawah) → caption JSON word-level di `public/captions.json` → `@remotion/captions` (`createTikTokStyleCaptions`) → satu halaman per kata (`SubtitlePage`).
- Teks caption di bottom-third, safe margin 8–10% dari tepi. Layout teks rapi dengan `@remotion/layout-utils` (`measureText`, `fillTextBox`).
- Jangan letakkan teks penting di 10% atas (notch/status bar) atau 12% bawah (UI TikTok/Reels).

### 7. Transisi dan entrance

- Antar-scene: `<TransitionSeries>` + `@remotion/transitions` (`fade`/`slide`/`wipe`/`flip`, atau presentasi kustom ~20 baris seperti punch-zoom, whip-pan, depth-push). Durasi transisi 12–24 frame.
- Entrance overlay/teks 2D di atas scene 3D: komponen onda (copy-paste per komponen, pertahankan Zod schema-nya) — `blur-reveal`, `word-stagger`, `typewriter`, `mask-reveal`. Onda proyek muda (34★, push terakhir Agu 2026): adopsi per-komponen, bukan dependensi runtime, supaya kode yang disalin tetap milik studio bila proyek mati.
- Motion blur: `@remotion/motion-blur` seperlunya saja — biaya render naik (sampel ekstra per frame) di SwiftShader.

### 8. Render

- Selalu cek satu frame dulu sebelum render penuh:
  `npx remotion still [id] --frame=30`
- Iterasi cepat pada rentang frame: `npx remotion render [id] out/video.mp4 --frames=0-90`
- Render master (template perintah kanonis — jangan ubah flag tanpa alasan):

```bash
npx remotion render [id] out/video.mp4 --crf 18 --gl=swiftshader --concurrency 1
```

- `--crf 18` master; iterasi cepat boleh `--crf 23`. `--gl=swiftshader` wajib di Linux VM ini (`--gl=angle`/`egl` hanya dicoba di PoC, bukan default). `--concurrency` 1 (naik ke 2 hanya bila gate Jalur Ringan terbuka). Render berat di jam shift malam (00:00–02:00 WIB).
- Render beda ukuran dari SATU komposisi dengan `--scale`; perubahan aspek (16:9 → 9:16) butuh komposisi terpisah/responsif.
- Anti-judder gerakan lambat (hanya shot hero, biaya 4× frame): render 120 fps lalu `ffmpeg -i in120.mp4 -vf "tblend=all_mode=average,fps=30" out30.mp4`.
- Render hanya bila diminta eksplisit ("Render the video" / "Export" / "Berikan MP4-nya"). Jangan render spekulatif.
- **Jangan klaim video berhasil sebelum file MP4 benar-benar ada di disk dan sudah diperiksa** (langkah 9).

### 9. QC + export

- Ikuti `~/workspace/3d-video-studio/shared/render-qa-checklist.md` selengkapnya: ffprobe metadata, `ffmpeg fps=1` sampled frames (awal/tengah/akhir), scene-detect, `volumedetect`, determinisme render 2× identik, rubrik acceptance 7 poin.
- Export ke editor (DaVinci/Premiere): OpenTimelineIO export dari Remotion. Video transparan bila dibutuhkan (alpha).
- Encoding ulang/grading pasca-render dengan FFmpeg bila perlu (lihat `professional-lighting-materials` § grading; master 9:16: `scale=1080:1920:flags=lanczos,setsar=1`, libx264 `-crf 18 -preset slow -pix_fmt yuv420p -r 30 -movflags +faststart`).

## Paket @remotion/* yang dipakai

| Paket | Pakai untuk |
|---|---|
| `@remotion/media-utils` | `getAudioData`, `getAudioDurationInSeconds`, `visualizeAudio`, `getWaveformPortion`, `useWindowedAudioData`, `getImageDimensions` |
| `@remotion/transitions` | `<TransitionSeries>`, `fade/slide/wipe/flip`, `springTiming`/`linearTiming` |
| `@remotion/noise` | `noise2D/3D/4D(seed)` — noise seeded deterministik (handheld drift, partikel) |
| `@remotion/captions` | Tipe `Caption`, `createTikTokStyleCaptions` |
| `@remotion/shapes` | Primitif SVG (`Circle`, `Rect`, `Triangle`, `Star`, `Arrow`…) untuk lower-third/overlay 9:16 |
| `@remotion/paths` | `getLength`, `evolvePath`, `interpolatePath` — animasi goresan logo/path SVG |
| `@remotion/layout-utils` | `measureText`, `fillTextBox` — layout caption/lower-third |
| `@remotion/animation-utils` | `makeTransform([...])`, `interpolateStyles` |
| `@remotion/lottie` | `<Lottie animationData>` frame-driven; JSON **self-host** di `public/` |
| `@remotion/effects` | 70+ efek termasuk `lut()` file `.cube`, `colorCorrection`, `curves`, `vignette`, `glow` |
| `@remotion/motion-blur` | `<MotionBlur>` — hemat, hanya bila perlu (biaya render naik) |
| `@remotion/google-fonts` | Muat font; self-host `.woff2` ke `public/`, jangan unduh tiap render |
| `@remotion/sfx` | 32 SFX gratis — **file `.wav` wajib self-host** (paket menunjuk CDN remotion.media) |
| `@remotion/media` | `<Video>`/`<Audio>` frame-exact (mediabunny di baliknya) |
| `@remotion/zod-types` | `zColor()`, `zTextarea()` — props ter-skema untuk Studio |
| `@remotion/install-whisper-cpp` | Unduh whisper.cpp + model — **manual satu kali**, bukan cron |
| `mediabunny` 1.66.5 (MPL-2.0) | Metadata kanonis untuk `calculateMetadata`: `computeDuration()`, `computeFrameRateMetrics()` |

### Media: catatan penggantian yang wajib diingat

- `getVideoMetadata()` dari `@remotion/renderer` **DEPRECATED** — gagal membaca H.265 di Linux. Pakai mediabunny `calculateMetadata` (pola template-three):

```ts
import { Input, ALL_FORMATS, UrlSource } from "mediabunny";
const input = new Input({ formats: ALL_FORMATS, source: new UrlSource(src) });
const durationInSeconds = await input.computeDuration();
const track = await input.getPrimaryVideoTrack();
const fpsMetrics = track ? await track.computeFrameRateMetrics() : null;
const fps = fpsMetrics && fpsMetrics.probedPacketCount >= 2
  ? fpsMetrics.bestGuessFrameRate : null;
const durationInFrames = Math.ceil(durationInSeconds * fps);
```

- Mediabunny berlisensi MPL-2.0 (copyleft per file): memakai library bebas, termasuk komersial; kewajiban berbagi hanya muncul bila studio **mengubah file mediabunny itu sendiri** — tidak ada rencana mengubahnya.

### NANTI (belum dipakai)

- `@remotion/animated-emoji` — fetch aset saat render **belum terverifikasi**; verifikasi self-host dulu atau hindari.
- `@remotion/gif`, `@remotion/rive`, `@remotion/skia` — tidak dibutuhkan PoC (pakai `<Video>`/`<Img>`/shapes saja; Rive butuh aset `.riv` + editor).
- `@remotion/player` — komponen `<Player>` untuk web/dashboard preview, bukan untuk render.
- `@remotion/fonts`, `@remotion/tailwind` — studio memakai CSS biasa + font self-host.

## Tambahan 8 Des 2026 — dari studi Threads @elbiilll

Laporan lengkap: `~/workspace/muse-produktif/studi-cartoon-3d-2026-12-08.md`.
Semua sumber dibaca sebagai teks saja; tidak ada yang diinstal/diclone/dijalankan.

### 1. Blok siap pakai dulu — pola HyperFrames registry

- HyperFrames (heygen-com/hyperframes, Apache-2.0, ~97k stars) punya registry
  ~450 blok/komponen siap pakai: transisi, overlay, judul, kinetic type,
  caption, chart, map, 3D, camera move — diinstal sebagai source yang bisa
  diedit.
- **Aturan studio (diadopsi sebagai POLA, bukan dependensi):** sebelum
  membangun efek bernama sendiri (scanline CRT, glitch, film grain, chart
  race, camera shake), cek dulu apakah pola itu sudah ada sebagai blok —
  lalu adaptasi polanya ke komponen Remotion sendiri (copy-paste
  per-komponen, seperti onda), bukan menginstal runtime HyperFrames.
- **Belum diadopsi:** CLI HyperFrames (`npx hyperframes ...`), Studio app,
  dan skill HyperFrames — butuh keputusan Reza + audit rantai pasok dulu.
  HyperFrames Studio **Pro $25/bln DITOLAK** tanpa izin Reza (aturan $0).
- Cloud render HyperFrames / Lambda **DITOLAK** — sama seperti
  `@remotion/lambda` (lihat § DITOLAK).

### 2. Aturan wajib — dikonfirmasi remotion-best-practices

Aturan-aturan ini sudah ada di kontrak deterministik skill ini; studi
8 Des 2026 mengonfirmasi semuanya dari rules upstream (animations.md,
3d.md — dibaca sebagai teks):

- Semua animasi HARUS digerakkan `useCurrentFrame()`. Tulis animasi dalam
  detik lalu kalikan `fps` dari `useVideoConfig()` — jangan hardcode 30 di
  logika animasi.
- **CSS transition/animation dan class animasi Tailwind DILARANG** — tidak
  akan ter-render.
- `useFrame()` dari fiber **DILARANG** untuk animasi frame-exact — akan
  flicker saat render. Semua animasi 3D dari `useCurrentFrame()`.
- `<ThreeCanvas>` wajib punya prop `width` dan `height`; `<Sequence>` di
  dalam `<ThreeCanvas>` wajib `layout="none"`.
- `spring()` untuk gerakan natural: damping tinggi = reveal halus tanpa
  pantulan; damping rendah = entrance playful dengan pantulan. Petakan
  output spring (0–1) ke rentang yang dibutuhkan dengan `interpolate()`.
- `interpolate()` tanpa clamp bisa keluar dari rentang — pakai
  `extrapolateLeft/Right: 'clamp'` bila nilai harus tinggal di rentang.
- **CATATAN BATAS:** satu halaman yang diambil saat studi (rules timing +
  skill registry HyperFrames) tidak lolos pemeriksaan keamanan saat
  dibaca, jadi detail perintah CLI katalog/add dan tabel konfigurasi
  spring dari halaman itu TIDAK dipakai di skill ini. Yang dipakai hanya
  yang terkonfirmasi dari README HyperFrames + aturan di atas.

### 3. Motlab — kapan dipakai, kapan tetap Remotion

- motlab (staryone/motlab, MIT OR Apache-2.0, ~460+ stars, dev Indonesia):
  tiap scene = halaman canvas dengan `renderAt(t)`; render MP4 di headless
  Chrome (WebCodecs, paralel per scene, ffmpeg hanya gabung + audio);
  export 720p/1080p/1440p/4K; butuh Node 24+, Chrome/Chromium, ffmpeg.
- **Klaim kecepatan (BELUM terverifikasi di mesin studio):** benchmark SATU
  laptop author (Ryzen 7 5800H, RTX 3060) untuk 300 frame 1080p: motlab
  ~10–12 dtk vs HyperFrames 27 dtk vs Remotion 31 dtk. Jangan pakai angka
  ini untuk estimasi deadline — ukur dulu di SimularBox/InstaBox bila
  dicoba.
- **Kapan motlab lebih cocok:** scene 2D berbasis canvas/DOM (iklan,
  explainer motion-graphics, UI), revisi cepat frame-by-frame, tanpa
  adegan 3D berat.
- **Kapan tetap Remotion:** semua scene 3D three.js/R3F (dunia Cemong,
  cartoon-3d-short), pipeline studio yang sudah ada, render terdistribusi
  bagi-frame, dan bila determinisme 2× hash sudah terbukti di jalur itu.
- **Belum diadopsi:** engine motlab TIDAK diinstal. Mencoba motlab butuh
  keputusan Reza (instalasi + uji benchmark di box + bandingkan dengan
  angka SimularBox ~0,4 dtk/frame yang sudah terukur).
- **Pola QC yang DIADOPSI dari motlab (tanpa engine-nya):** revisi
  frame-by-frame via catatan bernomor — viewer motlab menyimpan catatan
  ke `selection.json` (klik/kotak/coreng + catatan per frame), agen
  mengerjakan catatan itu berdasarkan nomor. Di studio, terapkan pola yang
  sama dengan cara yang sudah ada: stills + contact sheet + daftar
  perbaikan bernomor dengan nomor frame (lihat `cartoon-3d-short`
  § Look checks dan § Look-match loop). Jangan tunggu tool viewer —
  pola catatannya yang dipakai, bukan softwarenya.
- Skill kedua `motlab-assets` (ikon, karakter 2D rig, objek 3D, export
  PNG transparan/SVG/GLB/FBX/OBJ) — **belum diadopsi**; aset 3D studio
  tetap lewat jalur `threejs-3d-modeling` + `blender-3d` (GLB <5 MB,
  tekstur ≤1024 px, lisensi per aset dicatat).

### DITOLAK (tambahan 8 Des 2026 — batch 2, Threads @mahfudwear)

Laporan lengkap: `~/workspace/muse-produktif/studi-remotion-batch2-2026-12-08.md`.
Semua sumber dibaca sebagai teks saja; tidak ada yang diinstal/diclone/dijalankan.

#### (a) Storyboard-dulu + self-check sebelum render — pola what-if-animation

- what-if-animation (kelano86/what-if-animation, MIT, 461 stars): episode
  stick-figure 15–25 dtk, formula 7-beat, storyboard 1 still/shot +
  **self-check 11 poin SEBELUM animasi**, cast orisinal satu rig, ruangan
  perspektif nyata, cahaya lampu/jendela, SFX per aksi, master −14 LUFS.
- **Gate baru (wajib untuk semua video studio):** tidak ada render animasi
  sebelum storyboard lolos self-check. Urutan: naskah → shot list di atas
  kata (target 27+ cut/menit di opening, tidak ada shot statis >3 dtk) →
  storyboard (1 still/shot, contact sheet) → checklist 11 poin (adaptasi
  dari what-if + QA checklist stick-figure di bawah) → **ACC Reza atas
  storyboard** → baru animasi → draft → motion grid → render penuh.
- Checklist 11 poin (diadaptasi): (1) hook di baris pertama naskah;
  (2) tiap fakta punya sumber di `SCRIPT.md`/`BRIEF.md` sebelum di-voice;
  (3) tiap shot punya satu gambar yang jelas (satu ide per shot);
  (4) tidak ada karakter/hero channel lain; (5) cahaya konsisten per shot
  (satu motivated light); (6) tidak ada prop yang terbaca salah (lihat
  gotchas `cartoon-3d-short`); (7) teks di layar hanya yang diizinkan
  (lihat § (b) — tanpa kartu fakta); (8) cut bervariasi (wide/insert/
  medium/close-up, tidak ada dua wide berturut-turut tanpa alasan);
  (9) reaksi visual mendarat 0–3 frame SEBELUM kata yang bersangkutan;
  (10) tidak ada shot yang komposisinya bertabrakan dengan safe zone
  (caption 8–10% tepi, 10% atas / 12% bawah); (11) durasi total sesuai
  format (short 30–60 dtk / long-form 8–12 mnt).
- **Motion grid QC (diadopsi dari what-if):** render grid frame dari
  shot yang diragukan dan baca seperti flipbook terhadap checklist gerak
  (anticipation → hold → overshoot, tidak ada jitter accident, tidak ada
  freeze ≥12 frame). Perbaiki shot itu saja, render ulang grid-nya,
  jangan render penuh dulu.
- **Yang TIDAK diadopsi dari what-if:** canvas landscape-only
  (1920×1080, tanpa vertikal) — formula 7-beat-nya diadaptasi ke 9:16,
  bukan canvas-nya; font Google Fonts saat render (melanggar kontrak —
  font wajib self-host); ElevenLabs (lihat § Voice di bawah).

#### (b) Visual grammar stick-figure — pola deenukhan/stick-figure-shorts

- **PERINGATAN LISENSI:** repo deenukhan/stick-figure-shorts (64 stars)
  **tidak punya file LICENSE** — tanpa lisensi, kode/template-nya
  berstatus all rights reserved. **Jangan salin `kit.tsx`, template,
  atau skripnya.** Yang diadopsi hanya grammar + pipeline + QA
  (ide/metode), ditulis ulang dengan implementasi studio sendiri.
- **Animation first (aturan inti):** setiap ide diperagakan oleh
  karakter, prop, cahaya, dan kamera — penonton paham dengan suara mati.
  Fakta diperagakan, **bukan kartu**. Satu-satunya teks yang selalu ada =
  **subtitle polos** (satu baris, putih semua, tanpa highlight karaoke).
  Teks dalam scene hanya pelengkap premium: satu potong pendek di prop/
  set, timed ke kata (tanda pintu berubah "2/3", price tag di koper,
  angka di chart yang sedang digambar).
- **DILARANG di gaya ini:** fact card, tipografi fullscreen, chip,
  stakes tag, stamp, meter, floating label, title card, baris sumber di
  layar — terbaca sebagai "AI slop". Sumber masuk `BRIEF.md`, bukan ke
  video.
- **Konstruksi karakter (implementasi studio sendiri, bukan salinan):**
  kepala bulat putih outline tinta, anggota stick, satu warna kostum per
  karakter sebagai identitas (navy/emas untuk The Money Future).
- **Cahaya:** set gelap tak jenuh + **satu motivated light per shot**
  (kerucut lampu, spotlight, layar ponsel) + warna kostum hero sebagai
  satu-satunya hue jenuh. Partikel (hujan/debu) selalu bergerak di udara.
- **Dua gaya gerak:** **frames-only** (tableau diam + drift handheld,
  push-in, impact shake, dip hitam 2 frame sebelum reveal besar) untuk
  Shorts cepat/murah; **full animation** (karakter jalan, menoleh,
  meraih, tersentak) untuk beat yang butuh akting.
- **Kamera:** cut tiap 2,5–4 dtk; tiap shot satu slow push eased
  (1.00 → 1.04–1.14). Rotasi shot: wide → insert → medium → close-up →
  fakta yang diperagakan → payoff wide → close-up pada pertanyaan.
- **Timing kata (30 fps):** frame film = 15 + round(detik × 30).
  Tiap shot 1–6 dtk; shot mulai pada (atau 2–3 frame sebelum) kata
  kuncinya; aksi mendarat tepat pada kata.
- **Naskah Shorts (formula stick-figure):** Hook (0–3 dtk, orang kedua,
  present tense, objek/angka konkret) → Problem (3–15 dtk) → Twist
  (15–25 dtk, satu fakta nyata) → Payoff (25–29 dtk, ditunjukkan sebagai
  aksi) → Pertanyaan (3 dtk terakhir, hold pada hero, tanpa title card).
  30 dtk ≈ 55–95 kata; 60 dtk ≈ 140–160 kata. Kalimat pendek 3–9 kata.
- **Sound (gaya ini):** voice 1.0 · musik 0.2 di bawah voice, 0.34
  setelahnya · ambience 0.5–0.7 · SFX 0.25–0.6. Final mix −16 LUFS
  (film 30 dtk) atau −14 LUFS (60 dtk). SFX hanya di jeda voice, kecuali
  hit yang disengaja (title boom, turn).
- **Selalu render lewat `entry.tsx` proyek sendiri**, bukan `src/index.ts`
  utama (satu proyek rusak merusak bundle utama).

#### (c) Director vs Autopilot — pola kaomei/stickman-video-director

- stickman-video-director (kaomei, MIT, 10.473 stars): 18 gaya —
  Model Engine A1–A9 (Classic Black & White, Modern Pop, Prehistoric
  Cave, Cozy Storytelling, Historical Cartoon, Amber Noir, Rubber Hose
  Animation, Studio Ghibli, Voxel Sandbox) dan Code Engine B1–B9
  (Minimal Line Art, Colorful Hand-Drawn, Retro TV, Survival Thriller,
  Avatar Explainer, Meme Story Animation, Pixel Theater, Greek Mythology,
  Whiteboard Animation). **Relevan untuk finance: B9 Whiteboard
  Animation, B5 Avatar Explainer, B1 Minimal Line Art.**
- **Director Mode (dipakai sebagai POLA, bukan untuk generate):**
  treatment + shot list + prompt per klip ~10 dtk. Dipakai untuk
  storyboard dan perencanaan shot long-form. **Jangan generate klip
  dengan model video** — Flow sudah DITOLAK Reza 29 Nov 2026
  ("Kreditnya cuy"), Gemini/Flow bukan jalur studio.
- **Autopilot Mode (diadopsi sebagai gate):** naskah → **preview 20
  detik (dengan audio)** → ACC Reza → baru full video (renderer Node +
  FFmpeg, caption + SFX). **Gate preview 20 dtk berlaku untuk semua
  video studio** — tidak ada full render sebelum preview 20 dtk
  disetujui.
- **DITOLAK dari repo ini:** API partner berbayar (DeepTime, APIMart,
  SJolt, Renoise) — jangan daftar, jangan pakai. Kit thumbnail/judul/
  deskripsi-nya boleh dipakai sebagai pola (bukan disalin mentah).

#### (d) Katalog gaya Lemo — pola lemomo-ai/lemo-opuscar

- lemo-opuscar (lemomo-ai, 26.855 stars): **99 gaya film dalam 15
  kategori** (01 Edit & Documentary, 02 Painting & Illustration,
  03 Sketch & Board, 04 Traditional Crafts, 05 Print & Printmaking,
  06 Graphic & Type, 07 Line Diagrams, 08 Cartoons, 09 Games, 10 Film &
  Tape, 11 Screens & Interfaces, 12 Light & Lines, 13 3D & Miniature,
  14 Instruments & Evidence, 15 Data & Maps). Tiap gaya = prompt gaya +
  film demo yang dibuat sepenuhnya dengan kode (tanpa model video).
- **Cara pakai di studio (sebagai MENU, bukan di-copy mentah):** pilih
  1 gaya per video dari katalog, catat kenapa gaya itu cocok untuk
  topiknya, lalu adaptasi ke gaya house navy/emas The Money Future.
  Gaya yang relevan untuk finance: kategori **07 Line Diagrams,
  15 Data & Maps, 01 Edit & Documentary, 06 Graphic & Type**.
- **"Make a style your own" (diadopsi sebagai proses gaya house):**
  ubah gaya library jadi gaya sendiri — maks 5 perubahan per ronde;
  yang aman diubah: palet, tipografi, pace, suara, signature move;
  yang mengubah karakter: material/rendering, logika warna, tata kamera;
  yang tidak boleh diubah: esensi gaya. Proses: 1 frame gaya dulu →
  demo 15–30 dtk → ACC Reza → simpan sebagai gaya house studio
  (di `~/workspace/3d-video-studio/shared/style-house-the-money-future.md`
  bila sudah diputuskan). Tiga gaya Lemo butuh image generator
  (Manga Panels, Text Flash Cuts, Comic History Cartoon) — **tidak
  dipakai** tanpa tool gambar.
- **Praktis:** satu film butuh agent ~30–60 menit + token besar;
  default 1920×1080 **24 fps** — bila memakai pola/teknik Lemo,
  konversi ke 30 fps studio dan cek ulang timing. Skor orisinal dari
  sample library gratis; narasi TTS (lihat § Voice).
- **Lisensi (penting, tidak sesederhana MIT):** kode MIT; dok
  CC BY-NC 4.0 **dengan izin tambahan** — orang yang bekerja pada sebuah
  film boleh membaca/menyalin/mengadaptasi dok untuk membuat film
  sendiri, **termasuk komersial**, dan memasukkannya ke file proyek film
  itu. Izin ini TIDAK mencakup membagikan dok/adaptasinya ke orang lain
  atau menjualnya (butuh lisensi komersial). **Film yang kita buat
  adalah milik kita, termasuk komersial, tanpa perlu kredit.**
  **Dikecualikan:** 6 track voice demo (ikut syarat layanan voice-nya),
  karakter **Clawd** (milik Anthropic — jangan dipakai), dan merek/
  nama/logo pihak ketiga.

#### (e) Pola "In this town" — referensi format cerita SAJA

- playlikemen/roblox-reels-skill (MIT, 15 stars): reel 30–60 dtk
  "In this town", karakter blocky orisinal, three.js di Remotion,
  caption kata-per-kata, output 1440×2560. Harishisonline/rblx-animates
  (Blender 5.3 kit, reel 9:16 90–120 dtk, ~5 jam/episode, 2,5 jam
  render tanpa pengawasan, ~8 GB disk sementara).
- **Yang dipakai:** format cerita "satu aturan dunia → eskalasi →
  twist" sebagai referensi struktur Shorts — dan **approval gate per
  tahap** rblx-animates: riset → naskah (ACC) → musik → voice
  (didengar) → SFX + mix → animasi + QA → look-dev stills (ACC) →
  render final → delivery. Tidak pernah posting tanpa izin eksplisit.
- **Yang TIDAK dipakai di finance:** tone blocky/anak-anak dan karakter
  Roblox-style — tidak cocok untuk audiens Amerika dewasa soal uang.
  Musik default "Numbers" by TEMPOREX berhak cipta dan tidak ada di
  repo — jangan pakai; bed orisinal dibuat sendiri atau musik self-host
  gratis.
- **Lisensi rblx-animates: ambigu** (field GitHub "Other (NOASSERTION)",
  README mengklaim kode/dok MIT). **Jangan salin kode/aset dari repo
  ini** sampai lisensinya jelas — hanya pola alur + gate-nya yang
  dipakai.

#### (f) Voice — pengganti ElevenLabs yang pertama kali konkret: Kokoro lokal

- **Masalah:** 4 dari 5 repo batch 2 bergantung pada ElevenLabs
  (what-if 152 kredit/episode; stick-figure-shorts; rblx-animates
  paid plan ~2.000 karakter/episode). ElevenLabs **PARKED sejak
  6 Des 2026** (sign-up gagal), TTS berbayar **DITOLAK** — jadi semua
  pola voice ElevenLabs di repo-repo itu dicatat sebagai
  **"butuh pengganti gratis/lokal"** dan JANGAN diasumsikan tersedia.
- **Kandidat pengganti: Kokoro TTS lokal** (dari roblox-reels-skill:
  `pip install kokoro`, plus faster-whisper untuk word timing).
  Gratis, lokal, tanpa API key. **Status: BELUM DIUJI** — kualitas
  suara Inggris, aksen US, dan kestabilan word timing harus diuji di
  box (SimularBox/InstaBox) sebelum dipakai produksi. Uji benchmark
  butuh izin Reza untuk instalasi uji (bukan instalasi produksi).
- Sampai ada voice yang terbukti: semua video finance tetap **tanpa
  voiceover final** (PoC senyap + SFX + musik, seperti aturan studio
  sekarang). Jangan janjikan voiceover ke Reza sebelum uji Kokoro lolos.

### DITOLAK (tambahan 8 Des 2026)

- HyperFrames Studio Pro ($25/bln) dan cloud render HyperFrames.
- Instalasi engine motlab / `npx skills add` apa pun tanpa keputusan Reza
  + audit rantai pasok (lihat `remotion-video-production` §1: `npm audit`
  saat instalasi pertama).
- Menyalin template/komponen komunitas tanpa lisensi verbatim ke karya
  komersial (sudah ada di Pitfalls — ditegaskan lagi untuk keempat sumber
  studi ini).

### DITOLAK

- `@remotion/lambda` — render cloud AWS berbayar, melanggar batasan $0.
- TTS berbayar (ElevenLabs/Azure/Google) + template TTS resmi — butuh API key + billing.
- Template/komponen berbayar (Remotion Store, Lexington Motion $99).
- Registry skill pihak ketiga (SkillHub, SkillCritic, dsb.) — duplikat skill resmi dengan provenance tidak jelas.

## Pitfalls

- **CSS `transition`/`animation` dan class animasi Tailwind tidak akan render** — semua gerakan harus lewat `useCurrentFrame()` + `interpolate()`/`spring()`. Pakai properti CSS `scale`/`translate`/`rotate`, bukan string `transform`.
- `fps` selalu dari `useVideoConfig()` untuk konversi detik→frame; jangan hardcode 30 di logika animasi.
- `useFrame()` dari fiber **dilarang** untuk animasi frame-exact — akan flicker saat render. Semua animasi 3D dari `useCurrentFrame()` (contoh: `rotationY = frame * 0.02`).
- Jangan pakai `--browser-executable` dengan browser bawaan VM — headless-nya ditolak kebijakan domain WebGL. Pakai Chromium milik Remotion.
- Jangan render saat gate Jalur Ringan tertutup (PSI ≥0,5, swap terpakai, RSS ≥512 MB) — tunggu jam sepi; jangan paksa.
- Jangan instal Element dari URL yang tidak Reza percayai (`remotion-elements` menginstal dan menjalankan source pihak ketiga).
- Jangan salin template komunitas tanpa lisensi verbatim ke karya komersial (`remotion-templates-community` tanpa LICENSE = all rights reserved; ada `Math.random()` di `typewriter-subtitle.tsx` — ganti `random(seed)` bila diadopsi sebagai pola).
- `create-video` menjalankan `npm install` (normal untuk scaffolding); Studio menjalankan server lokal long-running — itu yang diharapkan, bukan anomali.
- Jangan pakai `getVideoMetadata()` (deprecated, gagal H.265 di Linux) — mediabunny.
- Jangan fetch gambar remote (Pexels/Unsplash) di template — ganti aset lokal.
- Slow push-in yang shimmer/judder: pre-downscale aset ≤2×, snap translate ke integer px.

## Perlu perhatian (bukan blocker)

- **template-tiktok + template-audiogram:** pola caption/audio-first-nya dipakai, tapi keduanya memakai `execSync` lokal untuk whisper (`sub.mjs`, `transcribe.ts`) dan mengunduh biner + model whisper.cpp (±1,5 GB, model "medium") dari GitHub releases saat setup. Itu **langkah manual satu kali, interaktif**, bukan bagian cron otomatis. Clone template-tiktok pernah memicu execution-risk check runtime — tidak ada kode repo yang dijalankan; pola diadopsi dari bacaan, bukan dari menjalankan skripnya.
- **onda:** CLEAN (MIT), tapi proyek muda (34★, push terakhir Agu 2026). Adopsi per-komponen via copy-paste.
- **agent-plugin vs remotion-dev/skills:** mirror resmi yang sama (14 skill top-level); skill mirror identik kecuali 5 file aset Cesium tambahan. Impor 14 skill top-level saja — jangan bundle beserta salinannya (duplikasi konten ~4×).

## Referensi

- Clone (read-only): `~/workspace/3d-video-studio/sources/agent-plugin/` (plugin resmi Remotion v4.0.548, MIT), `~/workspace/3d-video-studio/sources/remotion-skills/` (mirror resmi, CLEAN, +5 file aset Cesium), `~/workspace/3d-video-studio/sources/remotion-killer-skill/` (MIT — `remotion-rendering`, `remotion-video-qa`, `remotion-audio-sync`), `~/workspace/3d-video-studio/sources/remotion/` (template-three, MIT — `src/Root.tsx`, `src/Scene.tsx`, `src/Phone.tsx`), `~/workspace/3d-video-studio/sources/template-tiktok/` dan `~/workspace/3d-video-studio/sources/template-audiogram/` (template resmi, PERLU PERHATIAN — lihat di atas), `~/workspace/3d-video-studio/sources/onda/` (MIT, 34★), `~/workspace/3d-video-studio/sources/mediabunny/` (MPL-2.0).
- Repo: https://github.com/remotion-dev/remotion, https://github.com/remotion-dev/skills, https://github.com/remotion-dev/template-tiktok, https://github.com/remotion-dev/template-audiogram, https://github.com/degueba/onda, https://github.com/Vanilagy/mediabunny, https://github.com/Gang-of-Beads/remotion-killer-skill
- Dokumen: `~/workspace/3d-video-studio/audit-report-2026-12-05.md` §4.2, §4.3, §4.4, §5.1 (skill 3), §5.2; `~/workspace/3d-video-studio/research-notes-remotion-2026-12-05.md` §C, §G, Ekstra.
- File pendukung: `~/workspace/3d-video-studio/shared/presets-9x16-16x9.md`, `~/workspace/3d-video-studio/shared/render-qa-checklist.md`

## Arah animasi — perintah Reza 8 Des 2026 (The Money Future)

- **Animasi frame-per-frame, bukan gambar statis di-zoom in/out.** Setiap shot harus punya gerakan nyata yang digerakkan `useCurrentFrame()`: objek bergerak, karakter beraksi, elemen masuk/keluar, kamera mengikuti aksi — bukan satu still image yang di-Ken-Burns.
- **Jeda/freeze frame BOLEH, tapi hanya saat angka penting muncul** (misalnya $700 miliar, bailout $2.100/orang) — supaya penonton sempat membaca dan angkanya nempel. Di luar momen angka, gambar harus hidup.
- **Tes penonton (viewer test) sebelum ACC:** tonton preview 20 detik dan tanya: "Kalau gue penonton awam yang scroll YouTube, apakah gue lanjut nonton atau gue skip?" Kalau jawabannya skip → revisi shotnya, bukan lanjut render. Yang dinilai: ada aksi di layar dalam 3 detik pertama tiap shot, ada perubahan visual tiap 3–5 detik, dan setiap kalimat narasi punya visual baru yang mendukungnya.
- **Larangan:** slideshow foto + zoom pelan, satu gambar diam lebih dari 5 detik tanpa gerakan internal, transisi yang sama berulang-ulang.

## Tambahan 8 Des 2026 — dari studi official Remotion Agent Skills v4.0.549

Laporan lengkap: `~/workspace/muse-produktif/studi-remotion-official-skills-2026-12-08.md`.
Repo dibaca sebagai teks saja (raw.githubusercontent.com); tidak ada yang
di-clone/di-instal/dijalankan. Upstream saat dibaca 4.0.549, studio 4.0.548 —
upgrade satu patch BUTUH ACC Reza dulu (cek changelog, re-apply override `ws`
8.23.1, jangan `npm audit fix --force`). Aturan di bawah ini ditulis ulang
dengan kata-kata sendiri; bukan salinan kode repo.

### Foto real — grading & komponen gambar (P0, untuk v3 + Adegan 2–8)

- Foto pakai **`<CanvasImage>`** dari `remotion` + `staticFile()`, bukan
  `<Img>` biasa. Video/audio dari `@remotion/media`.
- **House grade malam hari di dalam Remotion, bukan FFmpeg pasca-render:**
  pasang `effects` inline di tiap layer foto — SATU resep yang sama di semua
  adegan supaya foto dari generator berbeda terasa satu film:
  `colorCorrection()` (temperature dingin, shadows/highlights, contrast
  ~1.1, saturation, vibrance) + `vignette()`; `lut()` dengan file `.cube`
  3D LUT bila sudah dibuat (file `.cube` disimpan di `public/`, isi file
  sebagai string, tanpa parameter strength — bypass pakai `disabled: true`).
  Urutan efek = urutan array; primary correction dulu, `lut()` terakhir.
  `levels()` (black/white point, gamma) dan `curves()` (2–32 titik,
  per-channel RGB) untuk tone mapping bila perlu.
- Elemen HTML biasa / `<AbsoluteFill>` / `<Sequence>` TIDAK menerima
  `effects` — bungkus grup dengan `<HtmlInCanvas>` bila perlu efek pada grup.
- **Push-in foto (Magnates-style):** properti CSS `scale` (bukan string
  `transform`), `interpolate()` INLINE di style prop dengan
  `output: 'perceptual-scale'`, easing `Easing.bezier(0.16, 1, 0.3, 1)`
  atau `Easing.spring({damping: 200})`, rentang pelan 1.00 → 1.04–1.08,
  selalu dipasangkan parallax antar layer. Jangan hitung nilai animasi di
  variabel di luar style prop.
- Ukuran foto yang beda-beda: `getImageDimensions()` dari
  `@remotion/media-utils` di `calculateMetadata`. Image sequence
  frame-by-frame: path dinamis ``staticFile(`frames/frame${frame}.png`)``.
- **Jangan timpa edit manual (preserve user changes):** bila file scene
  sudah diedit tangan di luar percakapan, anggap disengaja — tanya dulu
  sebelum menulis ulang.

### Performa & struktur komponen

- **`useCurrentFrame()` di komponen sekecil mungkin.** Ekstrak volume
  audio, judul, overlay teks/angka yang tergantung frame ke komponen
  sendiri — scene utama tidak boleh re-render tiap frame. Berlaku untuk
  `SceneOne.tsx` (satu file besar) dan semua adegan berikutnya.
- **`fps` selalu dari `useVideoConfig()`** untuk konversi detik→frame;
  jangan hardcode 30 di logika animasi (sudah ada di kontrak — ditegaskan
  upstream).

### Struktur timeline — Track vs TransitionSeries

- **`Track` (named)** untuk klip non-overlapping dengan start time
  independen — cocok untuk foto inserts Magnates yang ditempel di atas
  narasi. **`TransitionSeries`** untuk adegan berurutan yang harus tetap
  menempel saat durasi berubah. Pilih dengan sadar per adegan.
- `from`/`trimBefore`/`durationInFrames`/`playbackRate` inline di node JSX;
  ekspresi detik→frame pakai `fps` (`trimBefore={4 * fps}`).
- **Tiap adegan = komponen sendiri**; connected composition bila adegan
  butuh timeline sendiri; validasi standalone + parent.
- **`TransitionSeries.Overlay`** (mis. light leak) di titik cut TANPA
  memendekkan timeline — beda dengan Transition yang memendekkan durasi
  total (total = jumlah sequence − tiap transisi). Overlay dan Transition
  harus dipisah satu scene.
- Motion blur pada transisi: `motionBlur={{shutterAngle: 180, samples:
  16}}` — seperlunya saja (biaya render naik).
- Cutaway di track `Cutaways` sendiri; musik di track bersama; overlay
  ikut scope yang dicakupnya (HUD di dalam shot, stiker lintas-cut di scene
  induk).

### Caption — satu komponen per sumber, timestamp relatif ke sumber

- Caption JSON tipe `Caption` (`text`, `startMs`, `endMs`, `timestampMs`,
  `confidence`, `pageBreakAfter?`).
- **Transkrip tiap file VO adegan SENDIRI; timestamp relatif ke awal file
  VO adegan itu** (termasuk bagian ter-trim); JANGAN tambah offset komposisi,
  JANGAN ratakan beberapa transkrip jadi timestamp komposisi-wide. Untuk
  Video #1: caption per adegan, bukan satu file global.
- Satu komponen per sumber ber-caption (`Interactive.create`,
  `layout: 'absolute-fill'`): video + transkrip inline + overlay tersinkron
  dalam satu komponen; trim/retime/delete grup memengaruhi semua layernya.
- Spasi di depan tiap kata wajib dipertahankan di `text` (whitespace
  sensitive). Import `.srt` via `parseSrt` + `staticFile`, gate
  `delayRender`.
- Basic Captions Element (resmi) hanya bila diputuskan ada burned captions:
  instal dari URL resmi Remotion, dry-run dulu, jangan edit
  `basic-captions.element.tsx`, pindahkan ke `<Sequence>` klipnya.
- **Keputusan gaya (terbuka):** Magnates tidak membakar caption
  kata-per-kata. Default long-form = tanpa burned captions (SRT terpisah
  untuk YouTube); TikTok captions tetap untuk Shorts.

### Render — tambahan resmi

- Test/preview render selalu **`--is-production=false`**.
- Selalu sertakan composition id (`npx remotion compositions` untuk daftar).
- Tambah paket Remotion hanya via **`npx remotion add`** (bukan `npm i`
  manual) supaya versi `@remotion/*` selaras — berlaku untuk
  `@remotion/effects`, `@remotion/captions`, `@remotion/media`.
- Cari docs resmi via Algolia + fetch `.md` sebelum implementasi API yang
  belum dipakai (lihat `remotion-agent-skills` § docs).

### DITOLAK dari upstream (konflik — aturan studio menang)

- **Whisper WebGPU** (butuh GPU) — tetap whisper.cpp lokal.
- **Video matting** `@remotion/video-matting` (butuh GPU + fp16) —
  pengganti: pisah foreground/background SAAT generate foto, susun di
  Remotion seperti pola matting (teks di belakang subjek).
- **Google Fonts saat render** — font wajib self-host.
- **Remote URL aset** di contoh upstream — semua aset di `public/`.
- **Lambda / SaaS / Cloudflare render, license key / MCP checkout** —
  berbayar / tidak relevan ($0).
- **`npx remotion skills add` / `npx skills update`** — menduplikasi skill
  kustom studio; tidak dijalankan tanpa keputusan Reza.
- **Maps ber-key (Mapbox/MapTiler/Cesium)** — tidak ada adegan peta di
  Video #1; static plate bila suatu hari perlu.
