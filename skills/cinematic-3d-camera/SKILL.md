---
name: cinematic-3d-camera
description: Cinematic camera language for narrative 3D video in Remotion — shot list, one camera move per scene, keyframe paths via interpolate, parameterized rigs, and 9:16 framing. Use whenever a scene needs camera choreography, a shot list, a dolly/arc/push-in/rack-focus, or handheld drift in the 3D Video Production Studio.
---

# Cinematic 3D Camera

## Kontrak deterministik (berlaku di setiap file skill studio — baca dulu)

- Semua animasi = fungsi murni `frame` + `fps` via `useCurrentFrame()`.
- **DILARANG:** `Math.random()` (pakai `random(seed)` dari Remotion atau seeded noise), `Date.now()`, `requestAnimationFrame()`, `THREE.Clock`, `setTimeout`, CSS transition/animation, `useFrame()` untuk apa pun yang harus frame-exact.
- Aset async digate `delayRender`/`continueRender`; tidak ada network fetch saat render; environment map self-hosted.
- Render ulang 2× harus menghasilkan file identik (cek di `render-qa-checklist.md`).

## Stack kanonis

Remotion 4.0.548 + three 0.187.0 + @react-three/fiber 9.8.2 + React 19 + TypeScript + ffmpeg 8.1.2. VM: 1,5 core, RAM cell 6.144 MB, **tanpa GPU** (SwiftShader saja). Tanpa layanan berbayar. Render berat hanya bila gate "Jalur Ringan" terbuka (PSI <0,5, swap rate 0, RSS <512 MB, oom 0), `--concurrency` 1–2, `--gl=swiftshader`.

## Kapan dipakai

- Menulis storyboard (langkah 2 pipeline) dan menentukan gerakan kamera tiap scene.
- Membangun rig kamera, keyframe path, tracking/orbit shot, rack focus, atau handheld drift.
- Memperbaiki judder/shimmer pada gerakan kamera lambat, atau framing 9:16 yang terasa salah.
- Bila tugasnya render/komposisi, pakai `remotion-video-production`; bila lighting/material, pakai `professional-lighting-materials`.

## Yang penting diketahui dulu: gap ini ditulis sendiri

Tidak ada satu pun repo yang diteliti mengajarkan bahasa kamera naratif. Yang ada hanya *verb* (dolly/truck/rotate) dan *moves* (push-in, orbit, handheld drift) — di `remotion-3d-skill` (`CinematicCamera.tsx`, `references/camera-recipes.md`), killer-skill (`remotion-3d`, `remotion-transitions`), `camera-controls`, dan `threejs-skills` (`threejs-camera`, `threejs-controls`). Shot list, durasi tiap shot, dan aturan "satu gerakan per scene" di bawah ini adalah bahasa studio sendiri, disusun dari pola-pola itu. Jangan mencari shot list di repo sumber — tidak ada.

## Workflow langkah-demi-langkah

### 1. Tulis shot list dulu (sebelum satu baris kode kamera)

Satu scene = satu shot = **satu gerakan kamera**. Jangan gabungkan dolly + orbit + rack focus dalam satu scene; penonton kehilangan jangkar.

| Shot | Kapan dipakai | Durasi | Gerakan |
|---|---|---|---|
| Establishing | Buka video / perkenalkan dunia | 60–90 frame (2–3 dtk) | Static high-angle isometrik, atau arcing reveal 30–60° yang lambat |
| Dolly-in / push-in | Perkenalkan subjek / bangun ketegangan | 60–120 frame | Kamera maju lurus ke subjek, target tetap |
| Arcing reveal | Mengungkap ruang di sekitar subjek | 90–150 frame | Orbit 30–60° mengelilingi subjek, radius tetap |
| Orbit / turntable | Showcase produk dari semua sisi | 120–180 frame | Orbit penuh atau setengah, kecepatan konstan |
| Tracking | Mengikuti subjek yang bergerak | sepanjang gerakan subjek | Kamera menjaga jarak tetap dari subjek |
| Push-in + rack focus | Alih perhatian antar dua subjek | 60–90 frame | Push-in pelan + fokus pindah dari subjek A ke B (satu rack focus per scene) |
| Handheld drift | Suasana hidup / dokumenter | 60–120 frame | Micro-shake deterministik (noise seeded), amplitudo kecil |
| Static / locked-off | Dialog, teks, momen tenang | berapa pun | Kamera diam — gerakan datang dari subjek, bukan kamera |

- Tulis shot list di storyboard: nomor scene, shot, durasi dalam frame, posisi awal/akhir kamera, target. Durasi total video = jumlah frame semua scene.
- Aturan framing 9:16 (lihat §4) berlaku untuk setiap shot.

### 2. Pilih rig dan parameterisasi

Rig = komponen kamera dengan parameter yang bisa diubah dari props (dan dari Studio via Zod). Jangan hardcode posisi kamera di dalam scene.

```tsx
// Rig terparameterisasi — satu komponen untuk semua shot
type CameraRigProps = {
  fov: number;            // 35–50 untuk produk/diorama 9:16
  target: [number, number, number];
  orbitRadius: number;    // jarak kamera dari target
  pushInDistance: number; // seberapa jauh dolly-in mendekat
  height: number;         // ketinggian kamera
};

const CameraRig: React.FC<CameraRigProps & { children?: React.ReactNode }> = ({
  fov, target, orbitRadius, pushInDistance, height, children,
}) => {
  const frame = useCurrentFrame();
  const { durationInFrames } = useVideoConfig();
  const t = frame / durationInFrames; // 0 → 1, satu-satunya sumber waktu
  // ...hitung posisi dari t (lihat §3), lalu:
  return (
    <PerspectiveCamera
      makeDefault
      fov={fov}
      position={cameraPosition}
      onUpdate={(cam) => cam.lookAt(target[0], target[1], target[2])}
    />
  );
};
```

- `fov` 35–50 untuk produk/diorama 9:16. FOV lebar mendistorsi tepi vertikal — di 9:16 lebih terasa daripada di 16:9.
- `near` 0,2; `far` cukup besar untuk scene (template-three memakai `far = max(5000, 5)` — tiru polanya, sesuaikan skala scene).
- Empat mode rig dari remotion-3d-skill (`CinematicCamera.tsx`) — pakai sebagai kosakata, bukan salin mentah:
  - `static` — isometrik high-angle, kamera diam.
  - `orbit` — turntable mengelilingi target.
  - `pushIn` — dolly maju ke subjek.
  - `handheldDrift` — micro-shake via deterministic noise (lihat §3).
- Resep tiap mode ada di `references/camera-recipes.md` (clone remotion-3d-skill) — baca sebelum menulis rig baru.

### 3. Gerakkan kamera hanya dari `frame`

Ada dua cara yang diizinkan — pilih satu per scene, jangan campur:

**Cara A — `interpolate()` per sumbu (paling sederhana, paling mudah dibaca).**

```tsx
import { useCurrentFrame, useVideoConfig, interpolate } from "remotion";

const frame = useCurrentFrame();
const { durationInFrames } = useVideoConfig();

// Push-in: kamera maju dari z=6 ke z=3,5, target tetap di (0, 1, 0)
const cameraZ = interpolate(frame, [0, durationInFrames], [6, 3.5], {
  extrapolateLeft: "clamp",
  extrapolateRight: "clamp",
});
// Easing: interpolate menerima easing — pakai Easing.bezier / Easing.inOut
// untuk awal-akhir yang halus, bukan gerakan linear yang terasa robotik.
```

**Cara B — `lerpLookAt` dari `camera-controls` 3.1.2 (CLEAN, nol dependensi).**

`camera-controls` memberi bahasa dolly/truck/rotate + `setLookAt` / `lerpLookAt` / `fitToBox`. Tapi transisinya waktu-nyata (`smoothTime` 0,25 dtk, `update(delta)`) — **jangan pakai transisi waktu-nyata di render**. Ganti dengan parameter `t` dari frame:

```tsx
// t = frame / durationInFrames; enableTransition = false
controls.lerpLookAt(
  startPos.x, startPos.y, startPos.z,   // posisi awal
  startTarget.x, startTarget.y, startTarget.z,
  endPos.x, endPos.y, endPos.z,         // posisi akhir
  endTarget.x, endTarget.y, endTarget.z,
  t,          // 0 → 1 dari frame, bukan dari jam
  false,      // enableTransition = false — tanpa transisi waktu-nyata
);
```

- `normalizeRotations()` wajib sebelum `setLookAt`/`lerpLookAt` di camera-controls v3.
- **JANGAN** transisi waktu-nyata camera-controls/drei di render — `smoothTime`, `update(delta)`, dan animasi bawaan `CameraControls`/`OrbitControls` adalah untuk preview interaktif, bukan video.

**Camera path (curve) — untuk tracking dan arc yang kompleks:**

```tsx
import * as THREE from "three";

// Bangun curve sekali dari titik-titik kunci (di luar render loop)
const curve = new THREE.CatmullRomCurve3([
  new THREE.Vector3(-4, 2, 6),
  new THREE.Vector3(0, 2.5, 5),
  new THREE.Vector3(4, 2, 6),
]);

const t = frame / durationInFrames;
const pos = curve.getPointAt(t);          // posisi kamera
const tangent = curve.getTangentAt(t);    // arah gerak (bila perlu)
// Target = posisi subjek (interpolasi terpisah), kamera lookAt(target).
```

Ini matematika `MotionPathControls` drei tanpa `useFrame`-nya — curve-nya dipakai, kontrolnya tidak.

**Handheld drift deterministik — jangan `CameraShake`:**

```tsx
import { noise2D } from "@remotion/noise";

// Amplitudo kecil (±0,03–0,06 unit), frekuensi rendah — drift, bukan gempa.
const driftX = noise2D("cam-x", frame / 24) * 0.05;
const driftY = noise2D("cam-y", frame / 24) * 0.04;
const cameraPosition: [number, number, number] = [baseX + driftX, baseY + driftY, baseZ];
```

- `CameraShake` drei **DITOLAK di render** — `useFrame`-driven, determinismenya belum terbukti. Bila suatu saat mau memakainya, verifikasi dulu dengan `remotion still` pada 2 frame berbeda.
- Alternatif seeded noise lain: `simplex-noise` dengan PRNG seeded, atau hash MurmurHash ala `remotion-3d-skill/core/animation/proceduralNoise.ts`.

**Rack focus — satu kali per scene:**

- Animasikan `focusDistance`/`focalLength`/`bokehScale` pada `<DepthOfField>` (dari `@react-three/postprocessing`) per frame, atau FOV kamera untuk dolly-zoom.
- DOF biaya High di SwiftShader — pakai hanya di shot hero, dengan `multisampling={0}` dan `height={480}` (lihat `professional-lighting-materials`).

### 4. Framing 9:16

- Safe margin **8–10%** dari setiap tepi. Jangan letakkan subjek atau teks penting di luar area aman.
- Subjek utama di **tengah horizontal**. Di vertikal, mata penonton jatuh ke tengah frame — bukan ke sepertiga atas seperti di 16:9.
- Caption di **bottom-third** (lihat `remotion-video-production` §6).
- Jangan letakkan teks/info penting di 10% atas (notch/status bar) atau 12% bawah (UI TikTok/Reels).
- FOV vertikal lebih sempit — untuk framing yang sama dengan 16:9, naikkan `camera.position.z` atau turunkan FOV.
- Desain posisi relatif via `useVideoConfig()` + faktor skala `s = width/1920` (pola killer-skill) supaya satu scene bisa diskalakan; tapi perubahan aspek 16:9 → 9:16 tetap butuh komposisi terpisah/responsif.

### 5. Transisi antar-shot

- Antar-scene: `<TransitionSeries>` + `@remotion/transitions` (durasi 12–24 frame) atau presentasi kustom ~20 baris (punch-zoom, whip-pan, depth-push).
- Transisi adalah bagian dari bahasa kamera — pilih yang cocok dengan gerakan shot sebelumnya (mis. whip-pan setelah tracking cepat, fade setelah static yang tenang). Jangan pakai transisi yang sama untuk semua potongan.
- Perluasan pola transisi ada di killer-skill `remotion-transitions` dan komponen onda (18 transisi 2D).

### 6. Cek gerakan di preview, lalu still frame

- Cek gerakan kamera di `remotion studio` — harus halus, tanpa judder.
- Cek 3 frame berjauhan dengan `npx remotion still --frame=<n>` (awal/tengah/akhir gerakan): posisi kamera harus berada di jalur yang direncanakan, subjek tetap di frame aman.
- Bila gerakan lambat terlihat shimmer/judder: pre-downscale aset ≤2×, snap translate ke integer px, atau naikkan fps render lalu `tblend=average` ke 30 fps (hanya shot hero — biaya 4× frame).

## Pola kunci (ringkas)

| Kebutuhan | Pola |
|---|---|
| Satu gerakan per scene | Shot list di storyboard; satu rig, satu `t` per scene |
| Posisi kamera dari frame | `interpolate(frame, [0, durationInFrames], [awal, akhir])` per sumbu |
| Dolly/truck/rotate dengan kosakata lengkap | `camera-controls` `lerpLookAt(…, t, false)` — `t = frame/durationInFrames` |
| Path melengkung / tracking | `THREE.CatmullRomCurve3.getPointAt(t)` + `getTangentAt(t)` |
| Handheld | `noise2D(seed, frame / 24) * amplitudo-kecil` |
| Rack focus | `focusDistance`/`focalLength` per frame, satu kali per scene |
| Orbit 30–60° | `angle = interpolate(frame, …, [0, Math.PI/3])` lalu `x = r·sin(angle)`, `z = r·cos(angle)` |
| Easing | `Easing.bezier()` / `Easing.inOut` di `interpolate`, atau `spring()` untuk entrance |

## Pitfalls

- **DILARANG di render:** `OrbitControls` / `ScrollControls` interaktif, `CameraShake`, `MotionPathControls` (keduanya `useFrame`-driven). `CameraControls` drei hanya untuk preview Studio — kamera video = keyframe dari `frame`.
- **DILARANG:** transisi waktu-nyata camera-controls (`smoothTime`, `update(delta)`) — ganti `t = frame/durationInFrames`.
- Jangan pakai `useFrame()` untuk menggerakkan kamera — akan flicker saat render. Kamera digerakkan dari `useCurrentFrame()`; `useFrame` hanya boleh jadi "penerjemah" bila benar-benar perlu, dan tidak pernah dengan `delta` yang terakumulasi bebas.
- Jangan gabungkan dua gerakan kamera dalam satu scene (dolly + orbit sekaligus) — kecuali satu gerakan itu sendiri adalah path curve yang direncanakan.
- Jangan hardcode posisi kamera di dalam komponen scene — parameterisasi lewat props (`fov`, `target`, `orbitRadius`, `pushInDistance`) supaya shot bisa diubah dari storyboard tanpa mengedit scene.
- Jangan lupa `normalizeRotations()` sebelum `setLookAt`/`lerpLookAt` (camera-controls v3).
- Jangan pakai FOV lebar (>55) untuk produk/diorama 9:16 — tepi vertikal terdistorsi.
- Jangan letakkan subjek di tepi frame 9:16 — safe margin 8–10% bukan hiasan; UI platform memotong tepi.
- Mode kamera `'tracking'` dideklarasikan di tipe `CinematicCamera.tsx` tapi **tidak ada implementasinya** (jatuh ke static) — jangan andalkan; tulis tracking sendiri via curve + target terpisah.
- `Float`/`Sparkles` drei: determinisme belum terverifikasi (keduanya `useFrame`-driven) — verifikasi dengan `remotion still` pada 2 frame sebelum dipakai di scene berkamera.
- Jangan klaim gerakan kamera halus dari preview Studio saja — bukti adalah still frame awal/tengah/akhir + file MP4 hasil render yang sudah dicek.

## Referensi

- Clone (read-only): `~/workspace/3d-video-studio/sources/remotion-3d-skill/` (MIT — `CinematicCamera.tsx`, `references/camera-recipes.md`, `core/animation/`), `~/workspace/3d-video-studio/sources/remotion-killer-skill/` (MIT — `remotion-3d`, `remotion-transitions`), `~/workspace/3d-video-studio/sources/camera-controls/` (MIT, 3.1.2 — `lerpLookAt`, `setLookAt`, `fitToBox`, nol dependensi), `~/workspace/3d-video-studio/sources/threejs-skills/` (Apache-2.0 — `threejs-camera`, `threejs-controls`), `~/workspace/3d-video-studio/sources/drei/` (MIT, 10.7.9 — `CameraControls`, `PerspectiveCamera`; PERLU PERHATIAN: preset Environment/Matcap/Normal fetch remote — lihat `professional-lighting-materials`).
- Repo: https://github.com/yusqohid/remotion-3d-skill, https://github.com/Gang-of-Beads/remotion-killer-skill, https://github.com/yomotsu/camera-controls, https://github.com/pmndrs/drei, https://github.com/full-stack-skills/threejs-skills
- Dokumen: `~/workspace/3d-video-studio/audit-report-2026-12-05.md` §4.1, §4.2, §4.5, §4.6, §5.1 (skill 4), §5.2 langkah 2 dan 4; `~/workspace/3d-video-studio/research-notes-threejs-2026-12-05.md` §2 (bidang B — kamera 9:16, drei subset); `~/workspace/3d-video-studio/research-notes-remotion-2026-12-05.md` §E.
- File pendukung: `~/workspace/3d-video-studio/shared/presets-9x16-16x9.md`
