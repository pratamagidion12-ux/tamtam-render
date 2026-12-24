---
name: kling_ai_create_editing_pro
description: Create/edit anime battle video ala Kling AI terbaru (2.x/3.0/4.0/4.5 Preview): Elements/Omni Reference, Multi-Shot, Keyframes start-end, Motion Brush/Control, camera control, lip sync Jepang, extend, effects, prompt+negative, konsistensi karakter, QC anti-kaku.
---
# Kling AI Create & Editing Pro (anime battle)

Ditulis ulang orisinal 24 Des 2026 dari riset Kling resmi + skill GitHub (lihat katalog). Fitur/harga/kredit berubah cepat: verifikasi di UI sebelum generate. Jangan janji hasil/monetisasi. Fan-made karakter berhak cipta = risiko klaim; suara generik, bukan clone seiyuu.

## Peta model (pilih sadar biaya)
- Draft/uji gerak: tier Flash/Draft 480p, 5 dtk, 1 beat. Lolos gerak baru naik resolusi/durasi.
- 2.x: image-to-video stabil, Elements, Motion Brush, start/end frame, extend per ±4-5 dtk.
- 3.0: Multi-Shot AI Director (s.d. 6 shot terhubung), Motion Control, lip sync multibahasa incl. Jepang, audio native.
- 4.0/Flash: native s.d. 30 dtk, Omni Reference (s.d. 15 aset: gambar/video/subjek+suara), s.d. 10 keyframe, edit presisi (ekspresi/gerak/kamera/style/background sambil sisanya stabil), stereo, extend s.d. 2 menit (cek ketersediaan).
- 4.5 Preview (teramati di akun Gidion): Keyframes 9:16, draft 480p hemat kredit; nama karakter/serangan bisa kena moderasi hak cipta -> pakai deskripsi generik visual.

## Formula prompt (urutan = prioritas)
`[Shot/kamera] + [subjek terkunci + aksi persis + emosi + fisika] + [elemen sekunder bereaksi: rambut/kain/senjata] + [arena hidup: debu/angin/partikel] + [1 gerakan kamera + kecepatan] + [cahaya/atmosfer berubah] + [style: 2D cel anime, sakuga] + [dialog 1 pembicara] + [audio/SFX]`
- I2V standar 40-90 kata; jangan ulang mendeskripsikan semua isi gambar, fokus yang BERGERAK.
- Anti-kaku wajib: START IN MOTION (frame pertama sudah mid-action, bukan pose diam), anticipation 2 frame -> smear frame -> impact frame terbalik 1 frame -> settle; squash-stretch; cloth/hair follow-through; tanah retak/debu/shockwave; chromatic aberration hanya saat kontak; speed lines hanya saat dash; afterimage pudar 3 frame; 12fps on-twos untuk rasa sakuga bila model nurut.
- Maks 2 action beat per 5-10 dtk; 1 gerakan kamera per klip (orbit ATAU push-in ATAU tracking, jangan semua).
- Dialog: 1 pembicara/klip, pendek, bahasa eksplisit: `He shouts in Japanese, once only: "Ikuzo!"` Subtitle Indonesia ditambah di editing, jangan generate teks di video.
- Negative (field terpisah bila ada): `stiff, frozen pose, standing still, morphing, extra limbs/fingers, deformed face/hands, character drift, costume change, duplicate character, watermark, text, logo, blurry, flicker, warping, 3d render, photorealistic` (sesuaikan; untuk anime jangan masukkan `cartoon`).

## Konsistensi karakter
1. Sanmenzu: sheet 3-view (depan/samping/belakang) latar putih polos #FFFFFF, flat-lit 1 bayangan, pose netral -> kurangi distorsi wajah 180°.
2. Elements: upload 1-4 gambar subjek (orang/objek/scene), beri nama elemen, deskripsikan aksi per elemen. Omni Reference: pisahkan aset karakter vs arena vs style vs suara.
3. Character lock verbatim tiap prompt: rambut, mata, tanda wajah, kostum persis, senjata. Contoh kunci: Asta = ash-grey hair, plain black fabric headband NO metal plate/symbol, no Konoha protector, no katana, huge black broadsword; Ichigo = spiky orange hair, loose black shihakusho, oversized cleaver sword; Bankai = slim black blade + long black coat.
4. Headcount lock: `exactly two characters, no duplicates, no extra people`.
5. First frame = 1 adegan battle utuh lebih baik daripada character sheet gabungan (sheet bikin crop/artefak panel).

## Fitur create/edit & kapan pakai
- Start/End Frame (Keyframes): 2 gambar semirip mungkin (pose/arena sama, aksi beda); beda terlalu jauh = shot switch/morph. Keyframe banyak = storyboard dalam 1 generate: tandai beat (clash -> ultimate -> handshake).
- Multi-Shot: tulis shot list bernomor dengan durasi, shot size, aksi, dialog; jaga kostum/arena sama antar shot; cocok 15-30 dtk tanpa stitch manual.
- Motion Brush: kuas area yang bergerak + gambar jalur gerak + teks gerak; s.d. 6 elemen; Static Brush untuk latar/tokoh yang harus diam. Pakai untuk pedang/aura saja bila badan kaku.
- Motion Control: transfer gerak dari video referensi/library ke 1 karakter di gambar; referensi gerak harus jelas, full-body, 1 orang.
- Camera Control: 6 gerak dasar (horizontal, vertical, zoom, pan, tilt, roll) + preset (orbit, crane, tracking, dolly, handheld shake). Tulis arah+kecepatan+motivasi: `camera recoils backward along blade momentum, then snap push-in`.
- Lip Sync: wajah utuh menghadap kamera, dialog pendek; upload VO/TTS bersih atau TTS bawaan; 2D anime bisa, hewan tidak. Avatar terpisah untuk talking head.
- Extend: sambung dari frame akhir klip bagus, prompt beat berikutnya saja (jangan ulang beat lama), per ±5 dtk; rantai extend >3x rawan drift -> kunci ulang Elements.
- Effects/Style: style lewat prompt (`cel-shaded 2D anime, bold lineart, vibrant, satsuei glow`) + cfg/creativity menengah-tinggi untuk patuh prompt; efek preset hanya bila cocok adegan.
- Video edit presisi (4.0): instruksi bedah 1 hal: `change only camera to low-angle orbit, keep characters, action, background identical`.

## Workflow battle 60 dtk hemat kredit
1. Storyboard 6 beat x 10 dtk (atau Multi-Shot 2x30 dtk bila kredit cukup): meet-clash, tukar skill, transformasi, ultimate, ledakan seimbang, handshake.
2. Buat first frame mid-slash + last frame handshake; sanmenzu/Elements tiap tokoh.
3. Draft 480p 5 dtk beat tersulit dulu (ultimate). QC: gerak luwes? wajah/kostum stabil? dialog sekali & jelas? Gagal = perbaiki prompt/frame, jangan naik resolusi.
4. Generate final per beat, generic description bila nama ditolak moderasi.
5. Editing studio: cut on action, speed-ramp ke impact, flash 1 frame, shake terarah, SFX berlapis (whoosh+transient+sub+tail), hening sebelum klimaks, musik ducking, subtitle ASS karaoke Indonesia, loudnorm -14 LUFS, export 720x1280/1080x1920 H.264 AAC faststart.
6. Editing TIDAK menyelamatkan gerak dasar kaku (terbukti di tes Gidion) -> regenerate, bukan tambal efek.

## QC jujur sebelum klaim bagus
Gerakan luwes bukan pose bergeser; kontak pedang terbaca; tidak ada anggota ekstra/morph; kostum+rambut konsisten; kamera 1 arah jelas; dialog Jepang sekali, tidak dobel/Inggris; tidak ada watermark mengganggu (free tier biasanya ada); wajah tidak terpotong. Laporkan kekurangan duluan ke Gidion, tunggu verdict sebelum upload Tamtam Creator.

## Sumber riset (lisensi dicek 24 Des 2026, verifikasi ulang)
- Kling resmi 4.0: https://kling.ai/blog/kling40-kling-visual-realism-creative-control-introducing-storytelling
- https://github.com/apimodels/kling-4-5-anime-skill (MIT) — sanmenzu, on-twos; script/API-nya TIDAK diinstall/dijalankan.
- https://github.com/hensend/kling-anime-director (lisensi cek repo) — directing scene terhubung; referensi saja.
- visionxlab kling-prompt, openclaw kling-video, claudifying klingai-pack (MIT di file) — formula prompt/cfg; ditulis ulang, kode/API key tidak dipakai.
