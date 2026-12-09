---
name: remotion-distributed-render
description: Render Remotion video across the studio's three machines — VM Muse, InstaBox openclaw-hq, and SimularBox box main — including frame-split distributed rendering, per-machine lifecycle, credit accounting, and the ws security fix. Use whenever a render must run on a box instead of the VM, when a deadline needs frames split across machines, or when choosing which machine renders what.
---

# Remotion Distributed Render

Skill ke-7 studio 3D Video Production. Dibangun dari draf
`~/workspace/3d-video-studio/shared/distributed-render-skill-DRAFT.md`
(5 Des 2026, atas perintah Reza 18:57 WIB) + hasil render PoC yang
sudah lolos QC. Baca skill ini bersama `remotion-video-production`
(perintah render + QC) dan `shared/render-qa-checklist.md`.

## Status verifikasi tiap jalur (baca dulu — jangan samakan)

| Jalur | Status 5 Des 2026 |
|---|---|
| **SimularBox** | **TERVERIFIKASI LIVE.** Setup + stills + render penuh 270 frame + QC 7/7 + determinisme 2× hash identik. Semua angka di §3 terukur. |
| **InstaBox** | **SETUP TERVERIFIKASI, RENDER BELUM DIJALANKAN.** Mesin di-resume dan environment dicek (Node, ffmpeg, Remotion, Chromium terpasang); tidak ada satu frame pun yang di-render di InstaBox pada run ini. Prosedur §2 berasal dari setup terverifikasi itu + konektor InstaBox; langkah rendernya sendiri BELUM teruji live. |
| **VM Muse** | **BELUM DIUJI LIVE.** Scaffold ada, kode PoC ada di luar folder proyek, Chromium BELUM terinstal, dan instalasi di folder proyek masih menunggu jawaban YA Reza (flag execution-risk, ditanya 18:43 WIB 5 Des, belum dijawab). Prosedur §1 adalah rencana + prasyarat, bukan prosedur yang sudah jalan. |
| **Render terdistribusi (bagi frame)** | **DIDOKUMENTASIKAN SAJA, BELUM DIUJI LIVE.** Arsitektur §4 disetujui Reza untuk dibuat dan didokumentasikan (5 Des 19:18 WIB) dengan syarat eksplisit: JANGAN aktifkan sistem bagi-render 3 mesin sebelum PoC lolos. PoC kini lolos QC — tapi tidak ada satu pun uji/render terdistribusi yang dijalankan pada run ini. Uji pertama (§4.7) tetap wajib sebelum dipakai untuk deadline sungguhan. |

## Aturan keras (dari Reza)

- **Jangan klaim video berhasil sebelum file MP4 benar-benar ada di disk
  dan sudah diperiksa** (ffprobe + sampled frames + scdet + volumedetect
  + hash). Preview Studio bukan bukti; klaim instalasi/render tanpa bukti
  juga bukan bukti.
- **Jangan render via PIPE stdout** — pernah hang (frame-18, Muse +
  InstaBox, 22 Nov). Selalu tulis ke file.
- **Jangan expose layanan render ke publik.** Render hanya localhost /
  mesin pribadi; tidak ada endpoint publik, tidak ada WebSocketServer.
- **Tanpa layanan berbayar.** SimularBox memakai kredit free-tier yang
  sudah ada; InstaBox dan VM gratis.
- **Jangan hapus box/mesin tanpa perintah Reza.** SimularBox `main`
  di-hibernate, bukan dihapus. InstaBox `openclaw-hq` satu-satunya mesin
  free tier — jangan buat mesin kedua, jangan sentuh
  `/data/home/.openclaw`.

## 1. Inventaris mesin (angka terukur, bukan janji)

| Mesin | CPU / RAM terukur | GPU | Node / ffmpeg | Remotion | Chromium render | Biaya |
|---|---|---|---|---|---|---|
| **VM Muse** | 1,5 core shared / cell 6.144 MB | TIDAK ADA (SwiftShader saja; `lspci` tanpa VGA, `/dev/dri` tidak ada) | Node 24.22.1 / npm 10.9.4 / ffmpeg 8.1.2 | Scaffold `projects/cinematic-3d-world/` (Remotion 4.0.548, three 0.187.0, fiber 9.8.2) — src MASIH template blank; kode PoC ada di `cinematic-3d-world-src/` dan BELUM disalin ke proyek | Belum terinstal (butuh `browser ensure`, lihat §2.4) | $0 |
| **SimularBox `main`** | **4 CPU / 7.922 MB** terukur (dok konektor menyebut 2 vCPU/4 GB — laporkan apa adanya) | SwiftShader-on-ANGLE (`swangle`, lihat §3.5) | Node 24.21.0 / npm 11.19.0 / ffmpeg 6.1.1 (diinstal via apt, ~50 dtk) | `/workspace/cinematic-3d-world`, Remotion 4.0.548, three 0.187.0, fiber 9.8.2, @remotion/three/transitions/media-utils/noise, @types/three, TS 5.9.3 — semua terverifikasi di package.json + disk | Chrome Headless Shell **158.0.8127.2** (remotion-v3), executable, di `node_modules/.remotion/` (243 MB) | **100 kredit/jam** selama box hidup; saldo **4.889** (5 Des 19:27 WIB; 4.939 → 4.889 = 50 tersettle; sesi render ≈28) |
| **InstaBox `openclaw-hq`** | 4 vCPU / 8 GiB / 20 GiB (benchmark 22 Nov) | — (software GL; belum teruji render) | Node 22.23.3 / ffmpeg 7.1.5 | Remotion 4.0.548, three 0.187.0, fiber 9.8.2 — terpasang saat setup 5 Des | Chrome Headless Shell 158.0.8127.2 (sama) | $0 (Free tier, maks 1 mesin) |

Kecepatan relatif antar-mesin untuk Remotion: SimularBox terukur
**~0,4 dtk/frame** (PoC 270 frame, §3.6). VM dan InstaBox BELUM
terukur untuk Remotion — jangan ekstrapolasi dari benchmark Blender
22 Nov (InstaBox ~6,3× VM, SimularBox ~2,4× di Cycles); ukur dari
render pertama di tiap mesin dan catat waktu nyata.

---

## 2. Jalur VM Muse — prosedur + prasyarat

**STATUS: BELUM DIUJI LIVE. Instalasi masih menunggu persetujuan
folder proyek (belum dijawab Reza). Jangan jalankan langkah di bawah
ini sebelum gate itu terbuka.**

### 2.1 Prasyarat (gate)

1. **Jawaban YA Reza** untuk instalasi lanjutan di dalam folder
   `~/workspace/3d-video-studio/projects/cinematic-3d-world/` —
   folder itu kena flag execution-risk runtime (isinya bisa menjalankan
   kode: script npm + git hooks; dibuat scaffolder resmi Remotion,
   BUKAN malware). Pertanyaan diajukan 18:43 WIB 5 Des 2026 dan
   **belum dijawab**. Tanpa YA ini, JANGAN instal apa pun di folder
   itu (Chromium, paket, audit). Kode scene PoC sengaja ditulis di
   `cinematic-3d-world-src/` di luar folder itu supaya pekerjaan
   lain tetap jalan.
2. **Gate "Jalur Ringan" terbuka** (2 sampel berurutan): PSI <0,5,
   swap rate 0, Muse RSS total <512 MB, oom 0. Idealnya shift malam
   00:00–02:00 WIB. Jangan paksa render saat mesin padat.
3. Proyek scaffold sudah ada (`projects/cinematic-3d-world/`,
   Remotion 4.0.548, three 0.187.0, fiber 9.8.2) tapi src masih
   template blank — salin dulu kode scene dari
   `cinematic-3d-world-src/src/` ke proyek (21 file, ikut
   `cinematic-3d-world-src/MANIFEST.md`).

### 2.2 Prosedur (rencana — belum dijalankan)

```bash
cd ~/workspace/3d-video-studio/projects/cinematic-3d-world
# 1. Salin kode scene (21 file) dari cinematic-3d-world-src/src/
#    — timpa Root.tsx bawaan, hapus HelloWorld.tsx + folder contoh.
# 2. Typecheck — harus lolos:
npx tsc --noEmit
# 3. Pasang Chromium milik Remotion (PERINTAH BENAR di 4.x):
npx remotion browser ensure
#    JANGAN pakai `npx remotion browser install` — di Remotion 4.0.548
#    itu BUKAN perintah valid (hanya mencetak help, exit 0 yang
#    menyesatkan, tidak menginstal apa pun). Terbukti di SimularBox.
# 4. Still gate dulu (frame 30, 92, 177) — cek visual vs storyboard:
npx remotion still CinematicWorld-9x16 --frame=30
# 5. Render penuh:
npx remotion render CinematicWorld-9x16 out/cinematic-3d-world-9x16.mp4 --crf 18 --gl=swiftshader --concurrency 1
```

### 2.3 Catatan VM

- `--gl=swiftshader` adalah default yang direncanakan di VM (sesuai
  skill `remotion-video-production`). **Perhatian:** di SimularBox,
  `--gl=swiftshader` GAGAL membuat WebGL context dan yang berhasil
  adalah `--gl=swangle` (lihat §3.5). Di VM belum teruji mana yang
  jalan — coba `swiftshader` dulu; bila gagal dengan error WebGL
  context, ganti ke `swangle` dan catat deviasinya.
- `--concurrency 1` (naik ke 2 hanya bila gate Jalur Ringan terbuka).
- Estimasi lama (audit 5 Des, BELUM terukur): scene sederhana 720p
  5–15 menit; 1080p 9:16 ~2,25× piksel dari 720p. **4K tidak
  realistis di VM ini — jangan dijanjikan.**
- Browser bawaan VM (`/opt/meta-chromium/chrome`, Muse Browser 158)
  menolak start headless karena kebijakan domain WebGL — jangan pakai
  `--browser-executable` kecuali diminta Reza.

---

## 3. Jalur SimularBox — TERVERIFIKASI LIVE

Konektor: `~/workspace/custom-connectors/custom.simularbox/`
(dok: `CONNECTOR.md`). Helper:
`~/workspace/custom-connectors/custom.simularbox/bin/mcp_client.py`.
Semua perintah di bawah memakai helper itu.

### 3.1 Lifecycle box

- **Box yang belum ada TIDAK dibuat oleh `box_ensure`.**
  `box_ensure '{"box":"main"}'` gagal: "You have no box \"main\"".
  Box baru dibuat dengan **`box_create`**:
  `tools/call box_create '{"name":"main","wait":true}'` (~1 detik,
  state `running`). Ini temuan setup 5 Des — jangan ulangi kesalahan
  memakai `box_ensure` untuk box yang belum ada.
- **Wake box yang sudah ada (hibernated):**
  `tools/call box_ensure '{"box":"main","wait":true}' 300`
  (wake dari hibernate ~1 detik, terverifikasi 5 Des).
  Alternatif: `box_wake`.
- **Hibernate setelah selesai (BUKAN hapus):**
  `tools/call box_hibernate '{"box":"main"}'` → verifikasi
  `tools/call box_status '{"box":"main"}'` harus `hibernated`.
  Selalu hibernate — box hidup membakar 100 kredit/jam walau idle.
- **Box dihapus otomatis setelah 14 hari hibernasi berturut-turut.**
  Terverifikasi 5 Des 19:27 WIB: `deletes_at_ms` = 19 Des 2026
  19:27 WIB. Jangan biarkan hibernasi melewati tanggal itu tanpa
  wake/save. `box_save` membuat snapshot (setup 5 Des: 1,02 GiB,
  ~18 detik; delta sebelum hibernate render: 3.413.389 byte) —
  snapshot membantu, tapi bukan pengganti box aktif bila pekerjaan
  tertunda lama. **Jangan `box_delete` tanpa perintah Reza**
  (butuh `confirm: true` dua langkah).
- Box: `main`, box_id `cb-ad9518c4cde1`, image `sbxdesk:v39`,
  view_url `https://box.simular.ai/box/cb-ad9518c4cde1/live`.
  Shell default di `/workspace`; `sudo` tanpa password.

### 3.2 Setup (terverifikasi 5 Des ~19:00–19:07 WIB, 8 menit)

```bash
# di box, /workspace
sudo apt-get update && sudo apt-get install -y ffmpeg   # ~50 dtk, ffmpeg 6.1.1
npx create-video@latest --yes --blank --no-tailwind cinematic-3d-world   # 24 dtk
cd cinematic-3d-world
npm i three @react-three/fiber @remotion/three @remotion/transitions @remotion/media-utils @remotion/noise
npm i -D @types/three
npx remotion browser ensure   # Chrome Headless Shell 158.0.8127.2, download 102,5 MB, ~3 dtk
#    Browser tersimpan di node_modules/.remotion/, BUKAN ~/.cache/remotion.
npx remotion versions         # semua paket Remotion 4.0.548, Node 24.21.0
```

Proyek di box: `/workspace/cinematic-3d-world` (621 MB total;
node_modules 378 MB, Chromium 243 MB). Disk box 40 GB, 38 GB bebas.

### 3.3 Menyalin kode scene ke box

Salin 21 file dari `cinematic-3d-world-src/src/` (VM) ke
`/workspace/cinematic-3d-world/src/` (box) — timpa `Root.tsx`
bawaan, hapus `HelloWorld.tsx` + folder contoh. Transfer via
`write_file` (teks) atau base64 untuk biner. Setelah salin,
**verifikasi SHA-256 tiap file** (box vs VM harus sama) lalu:

```bash
npx tsc --noEmit   # harus lolos — 5 perbaikan kode di §3.4 adalah syaratnya
```

### 3.4 Lima perbaikan kode yang wajib ada sebelum render

Ditemukan saat render PoC 5 Des (di box; 1–3 sudah disinkronkan ke
sumber lokal oleh pekerja paralel, 4–5 disinkronkan 5 Des 19:27+ WIB
oleh pekerja final — hash SHA-256 file lokal = file box):

1. **`src/transitions.ts` → `src/transitions.tsx`** — file berisi JSX
   tapi berekstensi `.ts`; tsc gagal 46 error. Rename saja; import
   extensionless tidak berubah.
2. **`noise2D` 2 argumen → 3 argumen** (4 lokasi) —
   `@remotion/noise` 4.0.548 mensyaratkan `noise2D(seed, x, y)`;
   tanpa `y` hasilnya NaN. Tambah `, 0`.
3. **`Easing.out` / `Easing.inOut` → `Easing.out(Easing.ease)` /
   `Easing.inOut(Easing.ease)`** (3 lokasi) — keduanya higher-order
   function; diteruskan mentah ke `interpolate` menghasilkan fungsi,
   bukan angka (bug runtime).
4. **CameraRig: `makeDefault` → `useThree((s) => s.set)` + ref +
   `useLayoutEffect`** — `makeDefault` TIDAK ADA di
   @react-three/fiber 9.8.2 (grep `node_modules/@react-three/fiber/dist`
   kosong: types maupun runtime). Prop itu diabaikan diam-diam dan
   ThreeCanvas memakai kamera default-nya sendiri (framing salah).
   Kamera dijadikan default secara imperatif saat mount.
5. **FloatingGlassCard posisi `[-1.7, 0.85, 2.3]` → `[0.9, 2.4, 2.2]`**
   (di `SceneThree.tsx:83`) — posisi awal sepenuhnya di luar frame
   Scene 3 (pusat kartu di NDC x ≈ −2,84; tidak terlihat di still
   180/225/269). Posisi baru: kartu terlihat jelas di kanan menara.

### 3.5 Perintah render (terverifikasi live)

```bash
npx remotion render CinematicWorld-9x16 out/cinematic-3d-world-9x16.mp4 --crf 18 --gl=swangle --concurrency 1
```

- **DEVIASI TERDOKUMENTASI: `--gl=swiftshader` GAGAL** membuat WebGL
  context di Chrome Headless Shell box ini (begitu juga `angle`).
  Yang berhasil **`--gl=swangle`** (SwiftShader-on-ANGLE, default
  Remotion Lambda sejak v3.0.8). Tetap software rendering, tanpa GPU;
  spesifikasi output tidak berubah.
- **Stills gate dulu** (sebelum render penuh): frame 30, 92, 177 —
  `npx remotion still CinematicWorld-9x16 --frame=30` (10 frame
  @ scale 0.5 ≈ 32,6 dtk total). Periksa komposisi, visual,
  lighting, animasi, framing 9:16, konsistensi scene; perbaiki dulu
  bila ada masalah (PoC butuh 2 iterasi still untuk posisi kartu kaca).
- **Deviasi three 0.187:** `PCFSoftShadowMap` dihapus — log render:
  `THREE.WebGLShadowMap: PCFSoftShadowMap has been removed. Using
  PCFShadowMap instead.` `shadows="soft"` jatuh diam-diam ke
  PCFShadowMap; bayangan tetap terlihat benar di semua still.

### 3.6 Hasil render PoC (terukur 5 Des 19:09–19:27 WIB)

- Render master 270 frame: **~1 mnt 45 dtk–2 mnt (~0,4 dtk/frame)**.
  Jauh lebih cepat dari estimasi storyboard (11–34 menit, pesimis
  1,5–5,5 jam) — scene ini ringan di box 4 vCPU.
- MP4: `~/workspace/3d-video-studio/output/cinematic-3d-world-1080x1920-simularbox.mp4`,
  4.522.998 byte, SHA-256
  `715b6e5deb03923828210b47b6d3e36dd4ebd112c7cfdbcc80b3334e3eb8d4a2`.
  ffprobe: h264, 1080×1920, yuv420p, 30/1 fps, 270 frame,
  9.000000 dtk, 1 stream video, tanpa audio.
- **Determinisme terverifikasi:** render ulang ke-2 hash IDENTIK.
- **scdet tepat 2 transisi** (frame 86 + 171).
- **QC 7/7 PASS** (rubrik storyboard §4). Laporan:
  `~/workspace/3d-video-studio/output/qc-report-cinematic-3d-world-simularbox.md`.

### 3.7 Akuntansi kredit

- Tarif: **100 kredit/jam** (2 vCPU/4 GB; 200/jam bila 4 vCPU/8 GB —
  box ini terukur 4 CPU/7.922 MB tapi ditagih tier free 100/jam;
  laporkan apa adanya bila billing menunjukkan lain).
- Saldo: **4.939 → 4.889** (50 tersettle selama setup + render;
  sesi render ≈28 kredit untuk ~17 menit box hidup).
- `usage` API (today/month) menunjukkan 0 — settlement delay;
  angka yang bisa dipercaya adalah `billing` (`balance_credits`).
  Cek `tools/call billing '{}'` sebelum render panjang.
- Total kredit free tier: 5.000 sekali, berlaku 90 hari. Sisa 4.889
  ≈ 48 jam box hidup. **Hibernate segera setelah render + unduh**
  selesai; jangan biarkan box idle menyala.

### 3.8 Unduh hasil

Unduh MP4 + stills dari box ke VM; verifikasi ukuran + SHA-256
di VM **SAMA** dengan box sebelum box di-hibernate. Simpan di
`~/workspace/3d-video-studio/output/`. Download render frames
keluar dari box secara berkala — box yang terhapus (14 hari
hibernasi) membawa serta filenya.

---

## 4. Jalur InstaBox — setup terverifikasi, render BELUM dijalankan

**STATUS: prosedur setup dari verifikasi live 5 Des; langkah render
(§4.4) BELUM teruji live. Jangan jadikan InstaBox jalur utama
sebelum satu render lolos di sana.**

Konektor: `~/workspace/custom-connectors/custom.instabox/`
(dok: `CONNECTOR.md`).

### 4.1 Lifecycle mesin

- Mesin: **`openclaw-hq`**, id `m_agraexrlp66vv7yrywchwdqrsi`,
  4 vCPU / 8192 MiB / 20 GiB. Free tier **hanya boleh 1 mesin** —
  JANGAN buat mesin kedua, JANGAN hapus tanpa perintah Reza.
- State 5 Des ~18:57 WIB: **suspended sejak 29 Nov**; reconnect
  API SELESAI dan terverifikasi (HTTP 200; org free/personal
  `mekdiparampam@gmail.com`). Mesin di-**resume** saat setup render
  5 Des (RUNNING saat setup).
- **Max run 480 menit (8 jam)** per sesi; **auto-suspend setelah
  30 menit idle**. Jangan tinggalkan render tanpa sesi yang
  memantaunya — resume via API bila tersuspend di tengah jalan.
- **Persistensi: `/data`.** Pakai folder terpisah di `/data` untuk
  render (bukan folder OpenClaw). **JANGAN sentuh
  `/data/home/.openclaw`** — itu konfigurasi OpenClaw (Presiden
  Direktur HQ) yang sedang berjalan; merusaknya mematikan gateway
  Telegram HQ.
- Riwayat: Adobe mengembalikan 403 + CAPTCHA pada IP InstaBox
  (29 Nov) — relevan bila mesin itu dipakai untuk Adobe, TIDAK
  relevan untuk render Remotion. Jangan campur kedua jalur itu.

### 4.2 Setup (terverifikasi 5 Des)

- Node **22.23.3**, ffmpeg **7.1.5**, Remotion **4.0.548**,
  three 0.187.0, @react-three/fiber 9.8.2, Chromium Headless Shell
  **158.0.8127.2** via `npx remotion browser ensure` (perintah yang
  sama seperti §3.2 — `browser install` tidak valid di 4.x).
- Proyek Remotion di folder terpisah di `/data`
  (bukan di folder OpenClaw).
- Tidak ada file laporan setup InstaBox terpisah di
  `~/workspace/3d-video-studio/` — fakta environment di atas berasal
  dari verifikasi setup 5 Des (handoff pekerja setup + entri
  `~/memory/2026-12-05.md` 18:56–18:57 WIB). Bila ada yang meragukan
  angka di sini, cek ulang via konektor sebelum render, dan tulis
  laporan setupnya saat itu juga.

### 4.3 Menyalin kode scene

Sama seperti §3.3: salin 21 file dari
`cinematic-3d-world-src/src/` ke proyek di `/data`, terapkan kelima
perbaikan §3.4 (semuanya sudah ada di sumber lokal — verifikasi
dengan grep `makeDefault` = 0 pemakaian prop dan posisi kartu
`[0.9, 2.4, 2.2]` di `SceneThree.tsx`), lalu `npx tsc --noEmit`.

### 4.4 Render (BELUM TERUJI — jalankan sebagai uji pertama)

```bash
npx remotion still CinematicWorld-9x16 --frame=30   # gate still dulu
npx remotion render CinematicWorld-9x16 out/cinematic-3d-world-9x16.mp4 --crf 18 --gl=swangle --concurrency 1
```

- Mulai dari `--gl=swangle` (yang terbukti di SimularBox), bukan
  `swiftshader` — tapi catat bila `swiftshader` ternyata jalan di
  InstaBox; tiap mesin boleh berbeda.
- `--concurrency 1` dulu; naik hanya setelah satu render lolos.
- Catat waktu nyata render (menit + rentang frame + crf +
  concurrency) — angka inilah yang nanti dipakai §6 untuk memilih
  target. Bandingkan dengan SimularBox (~0,4 dtk/frame).
- QC hasil dengan checklist yang sama seperti SimularBox
  (`shared/render-qa-checklist.md` + QC report PoC sebagai contoh).

---

## 5. Kerja sama / render terdistribusi (bagi frame)

**STATUS: DIDOKUMENTASIKAN SAJA, BELUM DIUJI LIVE. Tidak ada
uji/render terdistribusi pada run ini.** Spesifikasi dari Reza
(5 Des 19:18 WIB): siapkan arsitektur pembagian frame; setiap mesin
bisa mengerjakan bagian frame yang berbeda; hasil bisa digabung
tanpa frame hilang, duplikat, atau perbedaan timing; buat mekanisme
retry jika salah satu mesin gagal. Reza menyetujui penyusunan skill
ini, dengan syarat JANGAN aktifkan sistem bagi-render 3 mesin
sebelum PoC lolos — PoC kini lolos QC, tapi aktivasi tetap butuh
uji pertama (§5.7) sebelum dipakai untuk deadline sungguhan.

### 5.1 Prasyarat (wajib di semua mesin sebelum bagi frame)

1. **Kode scene IDENTIK** di tiap mesin (salin dari sumber yang sama,
   `cinematic-3d-world-src/src/`; verifikasi SHA-256 per file).
2. **Versi paket identik** (Remotion 4.0.548, three 0.187.0,
   fiber 9.8.2) — bila satu mesin beda versi, hasil bisa beda.
3. **`npx tsc --noEmit` lolos di tiap mesin** sebelum render.
4. **Determinisme kode:** semua animasi fungsi murni `frame` —
   tanpa `Math.random`, `Date.now`, `useFrame`, fetch remote.
   Kode PoC memenuhi ini (grep bersih, BUILD_NOTES.md §8).
   Bila satu mesin memakai seed/waktu yang berbeda, sambungan
   antar-segmen akan patah.
5. **Smoke test satu frame per mesin** sebelum bagi:
   `npx remotion still CinematicWorld-9x16 --frame=30` — frame harus
   tampil benar, bukan hitam. Cek juga frame tengah transisi
   (92, 177) bila rentang mesin mencakup transisi.

### 5.2 Cara bagi frame (prosedur kanonis)

Bagi rentang frame **tanpa overlap, tanpa celah**. Perintah Remotion:

```bash
npx remotion render CinematicWorld-9x16 out/part-<mesin>.mp4 --frames=START-END --crf 18 --gl=swangle --concurrency 1
```

Contoh — PoC 270 frame ke 3 mesin:

| Mesin | Rentang | Output |
|---|---|---|
| VM | `--frames=0-89` | `out/part-vm.mp4` (90 frame) |
| SimularBox | `--frames=90-179` | `out/part-simular.mp4` (90 frame) |
| InstaBox | `--frames=180-269` | `out/part-insta.mp4` (90 frame) |

Contoh — 270 frame ke 2 mesin (bila satu mesin mati):

| Mesin | Rentang | Output |
|---|---|---|
| SimularBox | `--frames=0-134` | `out/part-simular.mp4` (135 frame) |
| InstaBox | `--frames=135-269` | `out/part-insta.mp4` (135 frame) |

Satu mesin saja (kasus PoC sekarang): render penuh tanpa
`--frames` (lihat §2.2 / §3.5 / §4.4).

### 5.3 Kumpulkan + gabung

1. Unduh semua segmen ke satu tempat (VM), verifikasi ukuran +
   SHA-256 tiap segmen sama dengan di mesin asalnya.
2. Gabung dengan **ffmpeg concat demuxer, re-encode sekali**
   (crf 18, yuv420p) — JANGAN gabung mentah (stream copy) bila
   parameter encode antar-mesin berbeda:

```bash
# concat.txt — satu baris per segmen, URUT:
#   file 'part-vm.mp4'
#   file 'part-simular.mp4'
#   file 'part-insta.mp4'
ffmpeg -f concat -safe 0 -i concat.txt -c:v libx264 -crf 18 -pix_fmt yuv420p -r 30 -movflags +faststart out/merged.mp4
```

Re-encode sekali menyeragamkan parameter antar-mesin; biaya
waktunya kecil dibanding render 3D-nya.

### 5.4 Verifikasi gabungan (wajib — gabungan yang tidak dicek = belum selesai)

Ikut `shared/render-qa-checklist.md` + rubrik 7 poin, dengan
tambahan khusus sambungan:

1. **Jumlah frame = total** — `ffprobe` gabungan harus tepat
   270 frame (untuk PoC), durasi 9,0 dtk, 1080×1920, 30 fps,
   h264/yuv420p.
2. **Tanpa frame hilang/duplikat** — hitung frame tiap segmen
   (`ffprobe -count_frames`) dan pastikan
   `90 + 90 + 90 = 270`; cek frame di titik sambung (89/90,
   179/180) secara visual — tidak boleh ada lompatan atau
   pengulangan gerakan.
3. **scdet di titik sambung** — selain 2 transisi storyboard
   (frame 86, 171), tidak boleh ada puncak scdet liar di
   frame 90 atau 180. Puncak di titik sambung = segmen tidak
   menyambung (biasanya rentang salah atau kode beda versi).
4. **Determinisme per segmen** — render ulang 2× hash identik
   berlaku PER RENTANG (tiap mesin me-render ulang rentangnya
   sendiri). **File gabungan TIDAK diharapkan hash-identik
   dengan render tunggal** — itu normal (re-encode concat),
   bukan gagal.
5. **Audio** (bila ada): samakan per segmen; PoC senyap —
   gabungan harus tetap tanpa audio stream.

### 5.5 Retry bila satu mesin gagal

- **Deteksi:** mesin tidak merespons / render error / segmen
  tidak sampai / QC segmen gagal (frame hitam, jumlah frame
  salah). Jangan tunggu tanpa batas — tetapkan timeout per
  segmen dari estimasi §6 (mis. 3× estimasi).
- **Alihkan rentangnya ke mesin lain** yang masih hidup:
  mesin pengganti me-render ulang rentang itu PENUH dari awal
  (bukan melanjutkan dari frame yang sempat jadi — melanjutkan
  berisiko duplikat/celah). Contoh: InstaBox mati di 180–269 →
  SimularBox mengambil 180–269 setelah menyelesaikan 90–179-nya
  sendiri (atau VM, bila gate terbuka).
- **Bila mesin pengganti tidak ada / semua gagal:** render penuh
  di satu mesin yang tersisa (paling cepat yang terverifikasi:
  SimularBox) — deadline bergeser sebesar waktu render penuh,
  laporkan ke Reza segera, jangan diam.
- **Jangan** menambal segmen gagal dengan mengulang frame
  tetangga atau memotong durasi — itu mengubah timing dan
  merusak sinkronisasi audio/narasi.
- Catat setiap retry di laporan: mesin apa gagal, kenapa,
  rentang dialihkan ke mana, waktu tambahan berapa.

### 5.6 Yang tidak boleh

- Render via PIPE stdout (hang frame-18, 22 Nov) — selalu ke file.
- Klaim "render selesai" dari preview Studio.
- Bagi frame sebelum smoke test per mesin lolos.
- Gabung mentah bila parameter encode antar-mesin berbeda.
- Mengaktifkan bagi-render 3 mesin untuk deadline sungguhan
  sebelum uji pertama §5.7 lolos.

### 5.7 Uji pertama (wajib sebelum dipakai deadline)

1. Render PoC 270 frame di **2 mesin** (SimularBox + InstaBox,
   135 frame tiap mesin) — InstaBox sekaligus menjalani render
   pertamanya (§4.4).
2. Gabung + verifikasi §5.4 lengkap; bandingkan visual gabungan
   dengan MP4 PoC SimularBox (harus identik secara visual;
   hash boleh beda karena re-encode).
3. Uji retry: matikan satu mesin di tengah (hibernate InstaBox
   pura-pura gagal) → alihkan rentangnya ke SimularBox →
   verifikasi gabungan tetap 270 frame.
4. Bila ketiganya lolos, catat waktu nyata tiap mesin dan
   perbarui §1 + §6 dengan angka terukur; barulah bagi-render
   boleh dipakai untuk deadline. Bila gagal, laporkan penyebabnya
   dan jangan pakai dulu.

---

## 6. Memilih target render

### 6.1 Hitungan deadline

```
waktu ≈ (detik/frame terukur) × jumlah frame ÷ jumlah mesin
      + waktu setup/transfer (±5–10 menit) + waktu gabung + QC
```

- Satu-satunya angka detik/frame yang terukur: **SimularBox
  ~0,4 dtk/frame** (PoC 270 frame ≈ 2 menit render). VM dan
  InstaBox: BELUM terukur — jangan pakai angka Blender 22 Nov
  untuk estimasi Remotion; ukur dari render pertama.
- Contoh: video 270 frame, 1 mesin SimularBox ≈ 2 menit render +
  ~10 menit setup/transfer/QC. Video 2.700 frame (90 detik):
  SimularBox ≈ 18 menit render; bagi 3 mesin ≈ 6 menit render
  (bila dua mesin lain secepat SimularBox — belum terbukti).
- Selalu tambah buffer: estimasi bukan janji; catat waktu nyata
  di laporan.

### 6.2 Biaya

| Mesin | Biaya render |
|---|---|
| SimularBox | **100 kredit/jam** selama box hidup (idle pun dihitung). Sisa 4.889 kredit ≈ 48 jam box hidup. Hibernate segera setelah selesai. |
| InstaBox | $0 (free tier, 1 mesin). Batas: max run 480 menit, auto-suspend 30 menit idle. |
| VM | $0. Batas: gate Jalur Ringan + 1,5 core + RAM cell 6.144 MB. |

Aturan: jangan pakai SimularBox untuk render panjang tanpa
menghitung kredit dulu; untuk render rutin/non-deadline, utamakan
mesin gratis (VM/InstaBox) bila sudah terverifikasi; SimularBox
untuk deadline atau bila mesin gratis belum siap.

### 6.3 Fallback bila satu mesin mati

| Yang mati | Fallback |
|---|---|
| SimularBox (box hibernasi/habis kredit) | InstaBox (bila rendernya sudah terverifikasi) atau VM (bila gate + YA folder terbuka). Wake box butuh kredit; bila kredit habis, box tidak bisa jalan — pantau saldo. |
| InstaBox (suspend / API 401 lagi) | Resume via API; bila reconnect gagal (pernah 401, key kedaluwarsa — 5 Des pagi), butuh key baru dari Reza via secure page. Sementara itu pakai SimularBox/VM. |
| VM (gate tertutup / flag belum dijawab) | SimularBox atau InstaBox — keduanya tidak butuh jawaban folder VM. |
| Semua box mati | Render di VM bila gate terbuka; bila tidak, tunda dan laporkan ke Reza dengan estimasi waktu. Jangan paksa. |

---

## 7. Keamanan: kerentanan `ws` (belum di-patch — prosedur setelah PoC)

- **Temuan:** `npm audit` di SimularBox: **6 high severity,
  1 advisory** — `ws` 8.0.0–8.22.2, "Memory exhaustion DoS via
  unbounded automatic pong responses",
  **GHSA-37g9-w4hg-h9qr / CVE-2026-140009, High CVSS 7.5**,
  jalur `node_modules/ws` via `@remotion/renderer >=3.0.24`.
  Versi terinstal: **8.21.0** (pin eksak @remotion/renderer 4.0.548).
  Versi patch aman: **8.23.0** (terbaru 8.23.1).
- **Dampak pada render lokal: RENDAH.** `ws` dipakai sebagai
  client localhost ke Chromium DevTools saja — tanpa
  WebSocketServer, tanpa endpoint publik. Tidak ada penyerang
  remote yang bisa mencapai socket-nya selama layanan render
  tidak diekspos (lihat aturan keras di atas).
- **Solusi yang direkomendasikan (terapkan SETELAH PoC, bukan
  saat render jalan):** npm `overrides` + install + verifikasi.
  Diterapkan di SEMUA proyek render (VM, SimularBox, InstaBox)
  agar versi `ws` konsisten antar-mesin (penting untuk §5.1):

```bash
# di package.json proyek, tambah:
#   "overrides": { "ws": "8.23.1" }
npm install
npm ls ws        # harus menunjukkan 8.23.1 di semua jalur
npm audit        # advisory ws harus hilang
npx remotion still CinematicWorld-9x16 --frame=30   # re-test: still harus tampil benar
```

- **JANGAN** menjalankan `npm audit fix --force` — itu akan
  menginstal @remotion/cli@3.0.23 (DOWNGRADE Remotion, breaking
  change). **JANGAN** downgrade Remotion ke 3.0.23 dengan alasan
  apa pun. **JANGAN PERNAH** expose layanan render ke publik.
- Bila setelah overrides muncul error baru (mis. Remotion
  menolak `ws` 8.23.1), laporkan ke Reza sebelum mencoba solusi
  lain — jangan asal downgrade atau asal patch manual.

---

## 8. Perangkap yang sudah terbukti (jangan diulang)

1. `npx remotion browser install` TIDAK VALID di Remotion 4.0.548 —
   hanya mencetak help (exit 0 menyesatkan), tidak menginstal apa
   pun. Perintah benar: **`npx remotion browser ensure`** (§2.2, §3.2).
2. `box_ensure` TIDAK membuat box baru (SimularBox) — box yang
   sudah dihapus dibuat dengan **`box_create`** (§3.1).
3. Folder proyek VM kena flag execution-risk — instalasi di situ
   menunggu YA Reza (belum dijawab). Jalur box TIDAK butuh
   jawaban itu.
4. InstaBox auto-suspend setelah 30 menit idle, max run 8 jam —
   jangan tinggalkan render tanpa pemantauan (§4.1).
5. SimularBox: box dihapus setelah 14 hari hibernasi
   berturut-turut (deletes_at 19 Des 2026 19:27 WIB) — wake/save
   berkala (§3.1).
6. `ws` 6 high (GHSA-37g9-w4hg-h9qr) — jangan `audit fix --force`,
   jangan downgrade Remotion (§7).
7. Adobe 403 + captcha di IP InstaBox (29 Nov) — tidak relevan
   untuk render Remotion; jangan campur jalur itu.
8. `--gl=swiftshader` gagal di SimularBox (WebGL context) —
   yang jalan `--gl=swangle` (§3.5). Di tiap mesin baru, uji
   GL flag di still gate dulu.
9. three 0.187 menghapus PCFSoftShadowMap — `shadows="soft"`
   jatuh diam-diam ke PCFShadowMap (§3.5). Bayangan tetap benar.
10. Kredit SimularBox settle dengan delay — `usage` API
    menunjukkan 0; yang bisa dipercaya `billing`
    (`balance_credits`) (§3.7).

---

## 9. Sumber

- `~/workspace/3d-video-studio/simularbox-setup-report.md`
  (5 Des ~19:00–19:07 WIB)
- `~/workspace/3d-video-studio/output/qc-report-cinematic-3d-world-simularbox.md`
  (5 Des 19:09–19:27 WIB — QC PASS 7/7)
- `~/workspace/3d-video-studio/shared/distributed-render-skill-DRAFT.md`
  (draf skill ini, 5 Des ~19:15 WIB)
- `~/workspace/3d-video-studio/audit-report-2026-12-05.md`
  (§1, §3, §5.2, §6.2)
- `~/workspace/3d-video-studio/research-notes-2026-12-05.md`
  (PAKAI 38 / NANTI 23 / DITOLAK 14)
- `~/workspace/3d-video-studio/cinematic-3d-world-src/BUILD_NOTES.md`
  (§1–§8) dan `MANIFEST.md`
- `~/workspace/3d-video-studio/shared/render-qa-checklist.md`
- `~/workspace/custom-connectors/custom.simularbox/CONNECTOR.md`
  dan `~/workspace/custom-connectors/custom.instabox/CONNECTOR.md`
- `~/memory/2026-12-05.md` (18:56–18:57 WIB: arah render berubah,
  reconnect InstaBox; 19:18 WIB: GAS render + ACC skill)
- Perintah Reza 5 Des 18:56–18:57 WIB (render BUKAN di VM, tapi di
  InstaBox/SimularBox + skill render 3 mesin) dan 19:18 WIB
  (GAS render SimularBox; skill cukup dibuat + didokumentasikan,
  JANGAN aktifkan bagi-render 3 mesin sebelum PoC lolos).
