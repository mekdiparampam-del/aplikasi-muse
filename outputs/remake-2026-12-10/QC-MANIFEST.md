# QC Manifest — Remake Video #1 EN (10 Des 2026, selesai ~01:18 WIB)

Full: `video1-2008-en-remake-full.mp4` — 314,63 dtk (5:15), 1920x1080, 30 fps,
H.264 + AAC, 171.540.411 byte, loudness terukur -14,02 LUFS / TP -2,39.
Per adegan (untuk QC Davina): scene1 23,6s · scene2 42,1s · scene3 41,6s ·
scene4 40,1s · scene5 40,1s · scene6 40,0s · scene7 40,8s · scene8 46,3s
(file `sceneN-remake.mp4`, semua 1920x1080/30fps/AAC).

Pipeline: deterministik frame-based (render_pilot.py + render_scenes.py),
plate fotoreal malam (generate + foto source v4.1 Davina dari repo
commit 45005ad), kamera push-in/arc tiap shot, kinetic type/angka sinkron
kalimat VO (timing dari silence-detect VO), chart/stamp/timeline animasi,
mist/vignette/grain seeded. Bukan slide, bukan patch versi gagal.
Musik: Mikael Hellman "Nexus"/"Strain" dari source Davina (CC BY 4.0 —
credit wajib di deskripsi), duck di bawah VO.

BLOCKER VO: take "And in the next five minutes, you will understand exactly
how that happened." BELUM ADA. Baris lama "ten minutes" (VO 20,81-25,96)
sudah DIBUANG, tidak di-bake. Kokoro tidak ter-install di mesin ini, tidak
ada connector box lokal, skill voiceover melarang install produksi Kokoro
di VM ini. Scene 1 saat ini melompat dari "...like yours." ke "And why it
could happen again." Take baru am_michael tinggal disisipkan di titik itu
(+~5 dtk durasi), lalu re-mux Scene 1 + full.

Catatan QC jujur: visual berbasis plate fotoreal + kamera bergerak +
motion graphics; domino 3D Scene 6 memakai plate domino v4.1 Davina
(bukan render 3D baru). Timing kata di dalam kalimat diperkirakan dari
batas kalimat VO, bukan word-timestamp. Belum di-post ke bridge, belum
di-push GitHub — menunggu QC Davina / arahan parent.
