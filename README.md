# Animasi Horror Skill

Skill profesional untuk membuat video **storytelling horror animasi** berdurasi 7–10 menit dengan bantuan AI agent (misalnya Muse) — dari riset topik, penulisan cerita orisinal, animasi berbasis kode lokal, narasi, subtitle karaoke, thumbnail, quality control, sampai **upload ke YouTube** (manual via YouTube Studio atau otomatis via API OAuth milikmu sendiri).

> **Tools ini terbuka untuk dikembangkan.** Kamu bebas memodifikasi, memperluas, dan menyesuaikannya dengan gaya channel, bahasa, karakter, maupun pipeline produksimu sendiri. Lihat bagian [Kustomisasi & Pengembangan](#kustomisasi--pengembangan).

## Demo 30 Detik

Tonton contoh hasil animasi horror, narasi TTS Muse, ambient, dan subtitle karaoke langsung di GitHub. **Demo 30 detik ini adalah patokan kualitas minimum** — karakter full-body jelas, sendi bergerak, ekspresi terbaca, sosok horror jelas. Durasi episode tetap **7–10 menit**; demo bukan durasi target, yang ditiru adalah kualitas animasinya.



https://github.com/user-attachments/assets/d5642a2d-ed5f-47c4-baaf-fe7dfdfb4054



## Fitur

- **Rotasi topik dunia** — horror dari berbagai negara dan tema, dirotasi agar tidak berulang.
- **Cerita orisinal** — naskah ditulis dari nol, bukan menyalin creepypasta atau karya orang lain.
- **Format teruji** — naskah 950–1.350 kata, durasi 7–10 menit, tempo narasi tenang 130–140 kata/menit.
- **Scene padat** — setiap beat narasi punya visual: figur, anomali, atau perubahan suasana di layar.
- **Animasi profesional sekelas demo** — karakter full-body terbaca (kepala/wajah/rambut/badan/tangan/kaki/pakaian/sepatu), proporsi wajar, sendi bahu–siku–pergelangan dan pinggul–lutut–ankle bergerak, animasi jalan/menoleh/mundur/lari/reaksi takut, ekspresi wajah, sosok horror jelas, kamera tracking/push-in/shake ringan, lighting/shadow/fog/vignette. Dirender dari kode lokal (Three.js/WebGL), tanpa biaya generate video per episode. Hasil di bawah standar demo ditolak dan diiterasi ulang.
- **Audio bersih** — narasi memakai **TTS bawaan Muse** (fitur sudah tersedia, tanpa layanan TTS eksternal/API key terpisah), suara jernih tanpa echo/reverb, ambient horror bassy di bawah suara.
- **Subtitle karaoke** — kata yang sedang diucapkan tersorot, sinkron dengan audio final.
- **Thumbnail custom wajib** — satu figur/anomali besar, teks judul singkat terbaca di ukuran kecil.
- **Checklist QC & channel** — gerbang kualitas sebelum upload dan checklist kesiapan channel profesional.
- **Upload YouTube** — persiapan metadata lengkap (judul, deskripsi, tag, thumbnail custom, label konten AI/sintetis, kategori, audiens, privasi/jadwal), dua jalur upload (YouTube Studio manual atau YouTube Data API dengan OAuth milik pengguna sendiri + re-auth berkala bila token kedaluwarsa), verifikasi setelah upload, dan aturan anti-duplikat bila status upload tidak pasti. Generik untuk channel pengguna mana pun.

## Cara Pakai

### Dengan Muse / AI agent

1. Clone atau unduh repo ini.
2. Berikan folder ini ke AI agent kamu sebagai skill (salin ke folder skills agent, atau tunjukkan file `SKILL.md` sebagai instruksi).
3. Minta agent membuat episode, contoh prompt:

```text
Buatkan episode storytelling horror animasi baru mengikuti SKILL.md di repo ini.
Tema negara: Jepang. Durasi target 8 menit. Narator perempuan, tempo tenang.
Sertakan naskah, daftar scene, thumbnail, dan checklist QC sebelum upload.
```

4. Agent akan mengikuti alur produksi di `SKILL.md`: riset → cerita → naskah → scene → animasi → audio → subtitle → thumbnail → QC.

### Manual / tanpa agent

Gunakan `SKILL.md` sebagai playbook produksi dan template di folder `examples/` sebagai titik awal naskah dan daftar scene.

## Struktur Repo

```text
animasi-horror-skill/
├── README.md                  # dokumen ini
├── SKILL.md                   # playbook utama untuk AI agent / kreator
├── references/
│   ├── animasi-karakter.md    # standar rig, gerak, ekspresi, QC frame
│   ├── audio-mixing.md        # resep audio: narasi bersih + ambient
│   └── thumbnail.md           # panduan thumbnail custom
└── examples/
    ├── template-naskah.md     # template naskah episode
    └── template-scene-list.md # template daftar scene per beat
```

## Alur Produksi (ringkas)

1. **Riset & topik** — pilih negara/tema yang belum dipakai, catat di log rotasi.
2. **Cerita orisinal** — premis, tokoh, eskalasi, twist/akhir yang menggantung.
3. **Naskah** — 950–1.350 kata, kalimat pendek, jeda antar kalimat wajar.
4. **Scene list** — pecah naskah per beat; tiap beat ada figur/anomali visual.
5. **Animasi** — render scene dari kode lokal sekelas demo 30 detik (karakter full-body jelas, sendi bergerak, ekspresi terbaca); QC frame awal/tengah/akhir, tolak hasil kecil/buram/kaku/pose aneh/badan terpotong dan iterasi sampai lolos.
6. **Audio** — narasi digenerate dengan TTS bawaan Muse (satu suara narator tetap, tempo 130–140 kata/menit, durasi diukur setelah generate) + ambient horror ±8 dB di bawah suara.
7. **Subtitle karaoke** — sinkron ke audio final, bukan ke draf.
8. **Thumbnail** — custom, satu fokus visual, teks besar.
9. **QC** — jalankan checklist di `SKILL.md` sampai lolos semua.
10. **Upload YouTube** — siapkan judul, deskripsi, tag, thumbnail custom, label konten AI/sintetis, kategori, audiens (umumnya bukan dibuat untuk anak-anak), dan privasi/jadwal; upload lewat YouTube Studio atau API OAuth milikmu sendiri; verifikasi video tampil, thumbnail terpasang, dan label benar; jangan upload ulang bila status tidak pasti (cek Studio dulu agar tidak duplikat).

Detail lengkap tiap tahap ada di [`SKILL.md`](SKILL.md).

## Kustomisasi & Pengembangan

Skill ini dirancang sebagai fondasi, bukan aturan kaku. Kamu bisa mengembangkan misalnya:

- Mengganti gaya animasi (2D, pixel art, siluet, gaya lain) selama scene tetap padat.
- Mengganti bahasa narasi, gender/karakter suara, atau tempo bicara.
- Menambah generator scene, preset karakter, atau library ambient sendiri.
- Menghubungkan pipeline upload otomatis ke platform pilihanmu.
- Membuat varian format: Shorts teaser, episode 15 menit, seri bersambung, dan sebagainya.
- Menambah referensi folklor negara lain ke rotasi topik.

Fork repo ini, ubah sesuai kebutuhan, dan bagikan kembali perbaikanmu lewat pull request bila berkenan.

## Kontribusi

Kontribusi terbuka: perbaikan playbook, template baru, preset audio/thumbnail, contoh scene, atau terjemahan. Buat issue untuk usulan besar, dan pull request untuk perubahan langsung. Pastikan kontribusi tidak menyertakan kredensial, token, atau materi berhak cipta milik pihak lain.

## Lisensi

MIT — bebas dipakai, dimodifikasi, dan dikembangkan, termasuk untuk keperluan komersial, dengan menyertakan pemberitahuan lisensi. Lihat file `LICENSE` bila tersedia di repo ini; bila belum ada, anggap ketentuan MIT berlaku untuk kode dan dokumen di repo ini.
