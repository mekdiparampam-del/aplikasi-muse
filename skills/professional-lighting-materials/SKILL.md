---
name: professional-lighting-materials
description: Professional lighting and materials for 3D video in Remotion — 3-point rig, DioramaSunlight, PBR presets, self-hosted env maps, ACES tone mapping, Bloom cost notes, HDR/PMREM, and two-layer color grading. Use whenever a scene needs lighting, materials, textures, env maps, tone mapping, post-processing, or color grading in the 3D Video Production Studio.
---

# Professional Lighting & Materials

## Kontrak deterministik (berlaku di setiap file skill studio — baca dulu)

- Semua animasi = fungsi murni `frame` + `fps` via `useCurrentFrame()`.
- **DILARANG:** `Math.random()` (pakai `random(seed)` dari Remotion atau seeded noise), `Date.now()`, `requestAnimationFrame()`, `THREE.Clock`, `setTimeout`, CSS transition/animation, `useFrame()` untuk apa pun yang harus frame-exact.
- Aset async digate `delayRender`/`continueRender`; tidak ada network fetch saat render; environment map self-hosted.
- Render ulang 2× harus menghasilkan file identik (cek di `render-qa-checklist.md`).

## Stack kanonis

Remotion 4.0.548 + three 0.187.0 + @react-three/fiber 9.8.2 + React 19 + TypeScript + ffmpeg 8.1.2. VM: 1,5 core, RAM cell 6.144 MB, **tanpa GPU** (SwiftShader saja). Tanpa layanan berbayar. Render berat hanya bila gate "Jalur Ringan" terbuka (PSI <0,5, swap rate 0, RSS <512 MB, oom 0), `--concurrency` 1–2, `--gl=swiftshader`.

## Kapan dipakai

- Membangun rig lighting scene (langkah 5 pipeline) atau memperbaiki scene yang terlihat datar/gelap/terlalu terang.
- Memilih material PBR, env map, tekstur (termasuk VideoTexture/CanvasTexture), atau tone mapping.
- Menambah Bloom/DOF/Vignette/Noise, atau grading warna (in-render atau pasca-render).
- Bila tugasnya kamera, pakai `cinematic-3d-camera`; bila render/komposisi, pakai `remotion-video-production`.

## Workflow langkah-demi-langkah

### 1. Pasang rig 3-point dulu, sebelum material apa pun

Satu rig untuk semua scene — key, fill, rim. Jangan menambah lampu satu per satu tanpa rencana; tiap lampu menambah biaya render di SwiftShader.

```tsx
// StudioLighting — rig 3-point (pola remotion-3d-skill studioRigs.tsx)
<ambientLight intensity={0.4} />                       {/* alas 0,3–0,5 */}
<directionalLight
  position={[5, 8, 5]}
  intensity={2.0}                                       {/* key 1,5–2,5 */}
  color="#fff1dd"                                       /* hangat */
  castShadow
  shadow-mapSize={[2048, 2048]}
/>
<directionalLight position={[-6, 3, -2]} intensity={0.6} color="#cfe4ff" />  {/* fill dingin */}
<pointLight position={[0, 2, -6]} intensity={1.2} color="#ffd9a0" />          {/* rim komplementer */}
```

- Key: directional hangat, intensitas 1,5–2,5 — sumber bayangan utama.
- Fill: intensitas lebih rendah, warna dingin/komplementer — mengisi bayangan tanpa menghilangkannya.
- Rim: point/directional dari belakang subjek, warna komplementer — memisahkan subjek dari latar.
- Ambient: 0,3–0,5. Jangan 0 (bayangan jadi hitam pekat) dan jangan >0,6 (scene jadi datar).

### 2. Untuk diorama, pakai `DioramaSunlight`

Pola dari remotion-3d-skill: satu directional hangat + ambient + hemisphere, shadow map 2048, PCFSoft.

```tsx
// DioramaSunlight — matahari diorama
<hemisphereLight args={["#bfd9ff", "#8a6f4d", 0.5]} />
<ambientLight intensity={0.35} />
<directionalLight
  position={[6, 10, 4]}
  intensity={2.2}
  color="#ffe7c2"
  castShadow
  shadow-mapSize={[2048, 2048]}
  shadow-camera-left={-12} shadow-camera-right={12}
  shadow-camera-top={12} shadow-camera-bottom={-12}
/>
```

- Shadow map 2048 + `PCFSoftShadowMap` adalah default yang bagus; turunkan ke 1024 bila render lambat. Bila scene statis, pertimbangkan `BakeShadows` (drei) — bayangan dikunci, tidak dihitung ulang per frame.
- `ContactShadows` / `AccumulativeShadows` (drei) adalah pengganti shadow map penuh yang lebih murah. Perhatian: `AccumulativeShadows` butuh frame akumulasi — di Remotion pakai `frames` tetap + `temporal` dimatikan agar deterministik.

### 3. Material hero: preset PBR

Satu material hero per scene, sisanya sederhana. Material transmisi/refraksi mahal — maksimal 1 objek kaca per scene di SwiftShader.

```tsx
// Preset PBR hero (pola killer-skill + presetMaterials.ts)
<meshStandardMaterial
  color="#c9a86a"
  metalness={0.7}      // hero: 0,6–0,8
  roughness={0.22}     // hero: 0,15–0,3
  emissive="#332211"
  emissiveIntensity={0.15}  // tint 0,1–0,2
  flatShading={false}
/>
```

- Preset yang sudah ada di remotion-3d-skill (`presetMaterials.ts`): flat-shading (low-poly), frosted glass (kaca buram), gold metallic (emas). Pakai preset itu dulu sebelum menulis material baru.
- `MeshStandardMaterial` + `MeshPhysicalMaterial` secukupnya; `MeshPhongMaterial` hanya untuk objek sederhana (template-three memakai phong `shininess: 30` untuk bodi ponsel — cukup untuk itu).
- PBR set lengkap (map + normal + roughness + AO) dari Poly Haven/ambientCG, resolusi 1K cukup untuk 1080×1920. `colorSpace = SRGBColorSpace` untuk map warna, `NoColorSpace` untuk normal/roughness/AO — kesalahan umum yang didiagnosis skill `threejs-debugging`.
- `MeshTransmissionMaterial` / `MeshReflectorMaterial` / `MeshDistortMaterial` (drei): mahal di SwiftShader, maksimal 1 per scene, uji waktu render.

### 4. Env map — SELALU self-hosted

Aturan keras, tanpa pengecualian: **jangan pernah `preset="..."`**.

- `Environment preset` drei mengunduh HDRI dari CDN (`raw.githack.com/pmndrs/drei-assets`, `cdn.jsdelivr.net`) **saat render** — itu network fetch saat render dan melanggar kontrak deterministik. Hal yang sama berlaku untuk `MatcapTexture` dan `NormalTexture` drei (fetch daftar dari `cdn.jsdelivr.net` saat render) — **hindari ketiganya**.
- Cara benar: unduh 1 file HDRI 1K dari Poly Haven (CC0, `studio_small_03` / `venice_sunset` — nama yang sama dengan preset drei, tapi file diunduh sendiri) → simpan di `public/hdri/` → pakai `files` lokal:

```tsx
import { Environment } from "@react-three/drei";

// files lokal — tidak ada fetch saat render
<Environment files="/hdri/studio_small_03_1k.hdr" />
```

- Alternatif tanpa file HDRI: `RoomEnvironment` (three-stdlib) — environment prosedural, tanpa file eksternal.
- Aturan unduh Poly Haven: pakai API publik `api.polyhaven.com` (tanpa key, wajib User-Agent bernama aplikasi); dilarang scraping situs. Simpan lisensi + tanggal unduh bersama aset.
- Decoder Draco untuk GLB terkompresi: salin decoder dari paket npm `three` (`examples/jsm/libs/draco/`) ke `public/draco/` dan set decoder path lokal — jangan pakai decoder CDN `gstatic.com` (default `useGLTF`).

### 5. Tone mapping + shadow

- Tone mapping: `ACESFilmicToneMapping` di `ThreeCanvasContainer` (pola remotion-3d-skill). Jangan `flat` (tanpa tone mapping) kecuali grading dilakukan pasca-render.
- Shadow: `PCFSoftShadowMap`, map 1024–2048. Turunkan resolusi atau matikan `castShadow` pada objek non-hero bila render lambat.
- `dpr={[1, 1]}` — jangan adaptif; determinisme lebih penting daripada ketajaman adaptif. `gl={{ antialias: true, powerPreference: 'high-performance' }}`.

### 6. Tekstur: HDR/PMREM, VideoTexture, CanvasTexture

- HDR: muat via `RGBELoader` (three-stdlib) dari file lokal, lalu PMREM untuk env map yang halus. Jangan muat HDR dari URL remote.
- VideoTexture: `<Video headless muted onVideoFrame>` dari `@remotion/media` → gambar tiap frame ke `OffscreenCanvas` → `CanvasTexture`, lalu `texture.needsUpdate = true` + `invalidate()` (pola template-three — layar ponsel berputar).
- CanvasTexture: untuk tekstur yang digambar dari kode (label, layar, pola). Semua deterministik karena digambar dari `frame`, bukan dari jam.
- Jangan pakai `THREE.PointsMaterial` dengan texture eksternal tanpa self-host (pola partikel di skill animasi).

### 7. Post-processing — hemat, dan NANTI untuk DOF

Pakai `@react-three/postprocessing` 3.2.2 (CLEAN, MIT; peer fiber ≥9.7.0, `postprocessing` ^6.36, three ≥0.156 — kompatibel dengan stack kanonis). Aturan pakai:

```tsx
import { EffectComposer, Bloom, Vignette, Noise, DepthOfField } from "@react-three/postprocessing";

<EffectComposer multisampling={0}>   {/* multisampling={0} wajib — hindari konflik MSAA */}
  <Bloom luminanceThreshold={0.6} intensity={0.6} />   {/* threshold 0,4–0,8 */}
  <Vignette darkness={0.5} />
  <Noise opacity={0.03} />            {/* 0,02–0,05 */}
</EffectComposer>
```

- Biaya di SwiftShader: DOF **High**, Bloom **Medium**, Vignette/Noise **Low**.
- **DOF: NANTI.** Jangan pakai di PoC pertama — ukur waktu render dulu. Bila dipakai (shot hero saja): `<DepthOfField>` + `<Autofocus>`, `multisampling={0}`, `height={480}` untuk pass DOF (turunkan resolusi pass).
- `EffectComposer` menggabungkan efek ke sesedikit mungkin render pass — jangan buat composer ganda.
- Efek WebGPU **dihindari** (wolffe/three.js-skills ditolak karena WebGPU-only; jangan pakai efek yang butuh WebGPU di SwiftShader).

### 8. Grading dua lapis — pilih satu lapis utama, jangan keduanya berlebihan

**Lapis A — in-render:** `@remotion/effects` `lut()` dengan file `.cube` self-hosted di `public/` (+ `colorCorrection`/`curves`/`vignette`/`glow`) pada komponen yang mendukung `effects`. Hindari efek WebGPU (`cylinder`/`sphere`/`pageTurn`) di SwiftShader.

**Lapis B — pasca-render (murah, tanpa render ulang):** FFmpeg `lut3d` + grain 1–3% + vignette ringan. Ini lapis yang disarankan untuk iterasi look — ganti LUT tidak butuh render ulang Remotion:

```bash
ffmpeg -i raw.mp4 -vf "lut3d=file=look.cube,noise=alls=3:allf=t,vignette=PI/5" \
  -c:v libx264 -crf 18 graded.mp4
```

- Koreksi cepat tanpa LUT: `eq=brightness=0.02:contrast=1.08:saturation=1.12`.
- Grain `<Noise>` 0,03–0,08 di dalam Remotion juga anti-banding — pilih grain di satu tempat saja (in-render atau pasca-render), jangan dobel.
- Untuk DOF di dalam scene 3D pakai `@react-three/postprocessing`; untuk grade akhir video pakai `@remotion/effects`/FFmpeg — jangan keduanya sekaligus secara berlebihan.

## Pola kunci (ringkas)

| Kebutuhan | Pola |
|---|---|
| Rig umum | 3-point: key directional hangat 1,5–2,5 + fill dingin + rim komplementer + ambient 0,3–0,5 |
| Diorama | `DioramaSunlight`: directional hangat + ambient + hemisphere, shadow map 2048, PCFSoft |
| Material hero | `meshStandardMaterial`, metalness 0,6–0,8, roughness 0,15–0,3, emissive tint 0,1–0,2 |
| Env map | `<Environment files="/hdri/nama_1k.hdr" />` — file lokal; JANGAN `preset` |
| Tanpa file HDRI | `RoomEnvironment` (three-stdlib, prosedural) |
| Tone mapping | `ACESFilmicToneMapping` |
| Bloom | `<Bloom luminanceThreshold={0.6} />`, `multisampling={0}` |
| DOF | NANTI — bila dipakai: `multisampling={0}`, `height={480}`, shot hero saja |
| Grading murah | FFmpeg `lut3d` + `noise=alls=3:allf=t` (grain 1–3%) + `vignette` |
| Tekstur video | `<Video>` → `OffscreenCanvas` → `CanvasTexture` + `needsUpdate` + `invalidate()` |

## Pitfalls

- **DILARANG di render:** `Environment preset`, `MatcapTexture`, `NormalTexture` (fetch remote saat render). Selalu self-host.
- **DILARANG:** efek WebGPU di SwiftShader; `CameraShake`/`MotionPathControls` (useFrame-driven — lihat `cinematic-3d-camera`).
- Jangan pakai `THREE.PointsMaterial` dengan texture eksternal tanpa self-host.
- Jangan pasang material transmisi/refraksi lebih dari 1 objek per scene — biaya render melonjak di SwiftShader.
- Jangan pakai `colorSpace` yang salah pada tekstur PBR: map warna `SRGBColorSpace`, normal/roughness/AO `NoColorSpace`.
- Jangan pakai shadow map 2048 + Bloom + DOF sekaligus di scene pertama — ukur satu per satu; scene kompleks bisa 3–10× lebih lambat dari estimasi PoC (5–15 menit untuk 10 detik 720p sederhana).
- Jangan lupa `multisampling={0}` pada `<EffectComposer>` — MSAA ganda menimbulkan konflik.
- Jangan grading dobel (LUT in-render + LUT FFmpeg + grain di dua tempat) — hasilnya mudah over dan sulit didiagnosis.
- Jangan andalkan preset drei yang mengunduh HDRI dari CDN — unduh file `.hdr`-nya sekali ke `public/`, lalu pakai `files`.
- Jangan pakai `flat` (tanpa tone mapping) kecuali grading dilakukan pasca-render.
- Jangan klaim scene "terlihat profesional" dari preview Studio saja — bukti adalah still frame (`npx remotion still --frame=30`) yang dicek visual, lalu file MP4 hasil render.
- Versi referensi: cesartevisual `threejs-skills` diverifikasi terhadap three r185 / fiber 9 / drei 10 — satu minor di belakang kanonis (r187 / fiber 9.8.2 / drei 10.7.9). Cek ulang nama API terhadap docs resmi; jangan salin buta.

## Referensi

- Clone (read-only): `~/workspace/3d-video-studio/sources/remotion-3d-skill/` (MIT — `studioRigs.tsx`, `presetMaterials.ts`, `DioramaSunlight`, `ThreeCanvasContainer`), `~/workspace/3d-video-studio/sources/remotion-killer-skill/` (MIT — lighting preset, `remotion-3d`), `~/workspace/3d-video-studio/sources/threejs-skills/` (Apache-2.0 — `threejs-lights`, `threejs-materials`, `threejs-textures`, `threejs-node-tsl`, `threejs-postprocessing`), `~/workspace/3d-video-studio/sources/cesartevisual-threejs-skills/` (MIT — `threejs-lighting`, `threejs-materials`, `threejs-r3f`, `threejs-performance`, `threejs-debugging`; diverifikasi r185 — lihat pitfalls), `~/workspace/3d-video-studio/sources/drei/` (MIT, 10.7.9 — `Environment`, `Lightformer`, `Stage`, `ContactShadows`; PERLU PERHATIAN: preset/Matcap/Normal fetch remote), `~/workspace/3d-video-studio/sources/react-postprocessing/` (MIT, 3.2.2 — `Bloom`, `DepthOfField`, `Vignette`, `Noise`).
- Repo: https://github.com/yusqohid/remotion-3d-skill, https://github.com/Gang-of-Beads/remotion-killer-skill, https://github.com/full-stack-skills/threejs-skills, https://github.com/cesartevisual/threejs-skills, https://github.com/pmndrs/drei, https://github.com/pmndrs/react-postprocessing, https://polyhaven.com (HDRI CC0 — sumber utama, 1K)
- Dokumen: `~/workspace/3d-video-studio/audit-report-2026-12-05.md` §4.1, §4.2, §4.5, §4.6, §5.1 (skill 5), §5.2 langkah 5; `~/workspace/3d-video-studio/research-notes-threejs-2026-12-05.md` §1 (bidang A), §2 (bidang B — drei subset), §3 (bidang F — HDRI/PBR); `~/workspace/3d-video-studio/research-notes-remotion-2026-12-05.md` §E, §G.
