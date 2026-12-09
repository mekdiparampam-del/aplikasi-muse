---
name: 3d-animation-motion-graphics
description: Deterministic 3D animation and motion graphics for Remotion — spring/interpolate/stagger, frameClock/spring3d/seeded noise, kinetic type, mask-reveal, 3D mograph, seeded particles, shader time, postprocessing, audio-first timing, and optional deterministic physics with @react-three/rapier. Use when animating any element of a 3D video, building motion-graphics scenes, or adding physics to a scene.
---

# 3D Animation & Motion Graphics

## Kontrak deterministik (berlaku di semua skill studio)

Semua animasi adalah fungsi murni `frame` + `fps` via `useCurrentFrame()`.
**Dilarang:** `Math.random()` (pakai `random(seed)` dari Remotion atau seeded noise), `Date.now()`, `requestAnimationFrame()`, `THREE.Clock`, `setTimeout`, CSS transition/animation, `useFrame()` untuk apa pun yang harus frame-exact. Aset async digate `delayRender`/`continueRender`; tidak ada network fetch saat render; environment map self-hosted.

## Kapan dipakai

- Menganimasikan objek, kamera, teks, atau material apa pun di video 3D.
- Membangun motion graphics: bar chart 3D, kartu kaca mengambang, kinetic type, mask-reveal.
- Menambah partikel, shader, atau postprocessing ke scene.
- Menambah fisika (jatuh, tabrakan, tumpukan) ke scene.
- Menentukan durasi scene dari audio/narasi (audio-first timing).

## Primitif animasi: `spring()`, `interpolate()`, stagger

Semua animasi dibangun dari tiga primitif Remotion. Tidak ada yang lain.

```tsx
import { useCurrentFrame, useVideoConfig, spring, interpolate, Easing } from 'remotion';

const frame = useCurrentFrame();
const { fps, durationInFrames } = useVideoConfig();

// Entrance: spring dengan konfigurasi eksplisit (damping/stiffness/mass).
const enter = spring({ frame, fps, config: { damping: 200, mass: 3 } });

// Gerakan linear per sumbu: satu interpolate per sumbu, bukan satu transform string.
const y = interpolate(frame, [0, 60], [-4, 0], { easing: Easing.bezier(0.2, 0.8, 0.2, 1) });

// Stagger: tiap elemen mulai N frame setelah sebelumnya.
const items = [0, 1, 2, 3, 4];
const delays = items.map((i) =>
  spring({ frame: frame - i * 6, fps, config: { damping: 200 } }),
);
```

Aturan: pakai properti CSS `scale`/`translate`/`rotate` terpisah, bukan string `transform`. Durasi transisi antar scene 12–24 frame. Satu gerakan kamera per scene.

## Helper deterministik: `frameClock`, `spring3d`, `proceduralNoise`

Pola dari remotion-3d-skill (`core/animation/`), ditulis ulang di proyek sebagai util lokal:

- **`frameClock(frame, fps)`** — jam deterministik: `{ t: frame / fps, progress: frame / durationInFrames }`. Satu-satunya sumber "waktu" di scene.
- **`spring3d`** — spring Remotion yang diterapkan per sumbu posisi/rotasi/skala (tiga `spring()` independen, bukan satu objek).
- **`proceduralNoise`** — noise seeded (hash MurmurHash) sebagai pengganti `Math.random()` untuk goyangan, drift, dan variasi. Urutan pilihan noise di studio:
  1. `@remotion/noise` — `noise2D/3D/4D(seed)` (kanonis, untuk nilai per-frame).
  2. `simplex-noise` 4.0.3 — `createNoise3D(mulberry32(seed))`, parameter `random` bisa di-inject (untuk noise di shader/TS; lib kecil yang sudah selesai, bukan terbengkalai).
  3. `maath/easing` `damp*` dengan `delta = 1/fps` (tetap per frame).
  4. Hash seeded ala `proceduralNoise.ts` remotion-3d-skill.

```tsx
import { noise3D } from '@remotion/noise';

// Handheld drift deterministik: goyangan kamera mikro dari noise seeded.
const driftX = noise3D('camera-drift', frame * 0.02, 0, 0) * 0.06;
const driftY = noise3D('camera-drift', 0, frame * 0.02, 0) * 0.04;
```

**Perhatian maath:** fungsi `random` maath memakai `Math.random()` bila tidak diberi PRNG seeded — selalu inject PRNG seeded (atau pakai `@remotion/noise` / `simplex-noise`). Fungsi `damp*` memakai `delta` — di Remotion ganti dengan `1/fps`.

## Kinetic type & mask-reveal

- **Kinetic type:** tiap kata/huruf adalah elemen dengan `spring()` + stagger (6 frame antar kata, pola template-tiktok). Kata aktif diskalakan/diwarnai dari `frame`; kata lain redup. Caption di bottom-third, safe margin 8–10%.
- **Mask-reveal:** elemen muncul dari balik masker — animasikan `clipPath`/`translate` dari `frame`, bukan CSS animation. Pola: teks `translateY` dari 110% → 0 dengan `spring`, di dalam container `overflow: hidden`.
- **Typewriter:** satu karakter per N frame dari `frame`, bukan interval timer.
- **3D card flip / orbit rings:** rotasi `interpolate` per sumbu; cincin orbit CSS-3D digerakkan dari `frame`.

## Motion graphics 3D (mograph)

Pola yang sudah ada di remotion-3d-skill, dipakai ulang:

- **Bar chart 3D** (`Animated3DBarChart`): tinggi tiap bar = `interpolate(frame, [start, start + 30], [0, value])` dengan stagger 4–6 frame antar bar; label sebagai overlay 2D Remotion.
- **Kartu kaca mengambang** (`FloatingGlassCard`): posisi Y = `noise3D(seed, frame * 0.01, 0, 0)` (amplitudo kecil) + rotasi slow `interpolate`; material kaca = `meshPhysicalMaterial` dengan transmission — maksimal 1 objek kaca per scene (mahal di SwiftShader).
- **Token/koin 3D** (`CryptoToken3D`): rotasi Y konstan dari `frame`, kilau emissive dari `interpolate`.
- **Partikel seeded 200–1000 points:** posisi dihitung sekali dari seed tetap (`random(seed)` / `maath/random` `inSphere` + seed), animasi hanya lewat transform grup atau atribut `uTime` — jangan regenerasi posisi per frame:

```tsx
import { random } from 'remotion';
const COUNT = 400;
const seeds = Array.from({ length: COUNT }, (_, i) => ({
  x: (random(`px-${i}`) - 0.5) * 12,
  y: random(`py-${i}`) * 8,
  z: (random(`pz-${i}`) - 0.5) * 12,
  size: 0.02 + random(`ps-${i}`) * 0.05,
}));
// Di render: <points> dengan BufferGeometry dari seeds; gerak = rotasi grup dari frame.
```

## Shader: `uTime = frame / fps`

```tsx
const material = new THREE.ShaderMaterial({
  uniforms: { uTime: { value: frame / fps } }, // SELALU dari frame, bukan jam
  vertexShader: `...`,
  fragmentShader: `uniform float uTime; ...`,
});
```

Jangan pernah menulis `uTime += delta` atau `uTime = clock.getElapsedTime()`.

## Postprocessing — NANTI, bukan PoC

`@react-three/postprocessing` 3.2.2 (+ `postprocessing` 6.39.6) menyediakan `EffectComposer`, `Bloom`, `DepthOfField`, `Vignette`, `Noise`, `N8AO`, `LUT` sebagai JSX. Aturan:

- **Postprocessing adalah fase 2, bukan PoC.** Bloom/DOF mahal di SwiftShader (software GL); PoC jalan dulu tanpa postprocessing, dievaluasi setelah waktu render PoC terukur.
- Bila dipakai: `<EffectComposer multisampling={0}>` (hindari konflik MSAA); Bloom `luminanceThreshold` 0,4–0,8; pass DOF `height={480}` (turunkan resolusi pass); Vignette/Noise murah, DOF mahal, Bloom menengah.
- **Alternatif murah yang didahulukan:** grading pasca-render dengan FFmpeg (`lut3d=file=look.cube,noise=alls=3:allf=t,vignette=PI/5`) atau `@remotion/effects` `lut()` dengan file `.cube` self-hosted — tanpa biaya render ulang Remotion. Jangan pakai grading in-render dan pasca-render sekaligus secara berlebihan.

## Audio-first timing

Durasi scene ditentukan oleh audio, bukan tebakan:

1. TTS/audio per scene (offline, tanpa layanan berbayar — PoC senyap atau SFX lokal).
2. Ukur durasi: `getAudioData(staticFile('vo.wav'))` dari `@remotion/media-utils`, atau mediabunny `computeDuration()`, atau `ffprobe`.
3. Tulis manifest JSON → `durationInFrames = ceil((durasiVO + buffer 0,3–0,8 dtk) × fps)`.
4. Beat sync: `framesPerBeat = fps × 60 / bpm`; ducking BGM 0,16 → 0,06 saat VO; target −14 LUFS; caption word-level via `@remotion/captions` + whisper.cpp manual (langkah satu kali, bukan cron).

## Fisika: @react-three/rapier — keputusan final dua peneliti

**Konteks perbedaan pendapat.** Peneliti bidang B menolak rapier untuk PoC (fisika WASM + risiko nondeterminisme frame). Peneliti bidang D memverifikasi rapier **deterministik bila di-step manual** (fixed timestep + manual stepping + snapshot world). Keduanya benar pada bagiannya masing-masing — kesimpulannya:

- **Rapier deterministik HANYA dengan stepping manual.** Tanpa itu, stepping mengikuti jam nyata dan video tidak frame-exact.
- **Rapier OPSIONAL pasca-PoC, TIDAK diinstal untuk PoC.** Video sinematik 8–10 detik tidak butuh fisika; PoC membuktikan render dulu, fisika kemudian.
- **`@react-three/cannon` DITOLAK** — tidak dirawat (rilis mayor terakhir 2023, repo tidak disentuh sejak Feb 2024, tanpa dukungan React 19/fiber 9).

**Resep deterministik (bila rapier dipakai pasca-PoC):**

```tsx
import { Physics } from '@react-three/rapier';

// Fixed timestep + stepping manual: majukan world tepat 1 langkah per frame render,
// dipanggil dari logika frame — BUKAN dari useFrame dengan delta variabel.
<Physics timeStep={1 / 30} paused interpolation={false}>
  {/* world.step() dipanggil sekali per frame dari luar */}
</Physics>
```

Aturan: `timeStep={1/30}` tetap (atau `1/fps`); `interpolation={false}` saat render (interpolasi antar-langkah merusak frame-exactness); `colliders="hull"`/`"trimesh"` eksplisit; untuk karakter pakai `KinematicCharacterController` bawaan Rapier (bukan ecctrl — ecctrl input-driven dan melawan kontrak deterministik). Rapier 2.2.0 kompatibel penuh dengan stack kanonis (peer fiber ^9.0.4, React ^19, three ≥0.159; dependensi `@dimforge/rapier3d-compat 0.19.2` WASM). Catatan instalasi: `postinstall: preconstruct dev` berjalan saat install — catat untuk `npm audit` + review lockfile di Fase 0.

**Yang ditolak di fisika:** `@react-three/cannon` (tidak dirawat), `ecctrl` (game controller input-driven), Ammo.js/Jolt (setup lebih berat, tanpa wrapper R3F deklaratif sematang rapier; soft-body/kendaraan skala besar tidak dibutuhkan).

## Animasi karakter GLTF & rig

- `useGLTF` + `AnimationMixer` + `AnimationClip` + `crossfade` antar-klip + `timeScale`/`weight`; mixer digerakkan `mixer.setTime(frame / fps)`, bukan `mixer.update(delta)`.
- State klip (IDLE/WALK/RUN) diputuskan dari **frame** (atau dari state fisik rapier), bukan dari input keyboard. Pola *animation-state resolver* ecctrl boleh ditiru logikanya, bukan librarinya.
- IK: `CCDIKSolver` dari three-stdlib untuk tangan/kaki bila perlu.
- Karakter organik tetap gap: karakter hanya low-poly prosedural atau GLB eksternal (lihat skill `threejs-3d-modeling`).

## Pitfalls

- **Slow push-in bergetar (judder) vs berkilau (shimmer).** Diagnosis killer-skill: pre-downscale aset ≤2x, snap translate ke integer px, dan pertimbangkan temporal supersampling (render 120 fps lalu `tblend=average` → 30 fps; biaya render 4×, hanya shot hero).
- **Satu gerakan kamera per scene.** Dua gerakan sekaligus (dolly + orbit) terlihat amatir dan menyulitkan QC.
- **Postprocessing di PoC** = waktu render membengkak 3–10× di SwiftShader sebelum PoC terukur. Tahan sampai fase 2.
- **Rack focus ganda dalam satu scene** — satu rack-focus per scene.
- **`Float`/`Sparkles` dari drei adalah `useFrame`-driven** — verifikasi determinisme dengan `remotion still` di 2 frame sebelum dipakai; bila tidak identik, ganti dengan noise seeded.
- **Partikel yang diregenerasi per frame** = tidak deterministik dan lambat. Hitung posisi sekali dari seed.
- **Whisper.cpp / TTS berbayar:** transkripsi whisper.cpp = langkah manual satu kali (model "medium" ±1,5 GB, interaktif), bukan otomatisasi; TTS ElevenLabs/Azure/Google ditolak (berbayar) — PoC senyap atau SFX lokal (`@remotion/sfx`, file `.wav` self-host di `public/`, karena paket menunjuk CDN `remotion.media`).

## Referensi

- Clone: `~/workspace/3d-video-studio/sources/remotion-killer-skill/` (MIT) — skill `remotion-2d` (spring/stagger/mask-reveal/kinetic type), `remotion-3d` (partikel seeded, shader `uTime`), `remotion-audio-sync` (audio-first, beat sync, ducking), `remotion-style-system` (tokens, grain)
- Clone: `~/workspace/3d-video-studio/sources/remotion-3d-skill/` (MIT) — `core/animation/` (`frameClock.ts`, `spring3d.ts`, `interpolations.ts`, `proceduralNoise.ts`), `FloatingGlassCard`, `Animated3DBarChart`, `CryptoToken3D`
- Clone: `~/workspace/3d-video-studio/sources/threejs-skills/` (Apache-2.0) — skill `threejs-animation` (keyframe, clip, crossfade, morph), `threejs-postprocessing` (EffectComposer, UnrealBloom, SSAO, SSR, Bokeh)
- Clone: `~/workspace/3d-video-studio/sources/agent-plugin/` (MIT) — animasi deterministik (`useCurrentFrame` + `interpolate`, `Easing.bezier`/`Easing.spring`)
- Rapier: https://github.com/pmndrs/react-three-rapier (MIT) — README seksi *"Configuring Time Step Size"*, *"Manual stepping"*, *"Snapshots"*
- maath/math: https://github.com/pmndrs/math (MIT) — `easing` (`damp/damp3/dampE/dampQ/dampC`), `random` (inject PRNG seeded), `geometry` (`RoundedPlaneGeometry`)
- simplex-noise: https://github.com/jwagner/simplex-noise.js (MIT) — `createNoise2D/3D/4D(random?)`
- three-stdlib: https://github.com/pmndrs/three-stdlib (MIT) — `CCDIKSolver`, loader GLTF/DRACO/KTX2
- @react-three/cannon: https://github.com/pmndrs/use-cannon — **DITOLAK** (tidak dirawat sejak 2023/2024)
