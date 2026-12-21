---
name: animasi-horror-skill
description: Playbook profesional membuat video storytelling horror animasi 7-10 menit sekelas demo 30 detik di README — karakter full-body jelas, sendi bergerak, ekspresi terbaca, sosok horror jelas, kamera sinematik, lighting/shadow/fog — plus riset topik horror dunia, cerita orisinal, naskah, scene padat, animasi kode lokal (Three.js/WebGL), audio bersih + ambient, subtitle karaoke, thumbnail custom, QC frame, dan upload YouTube. Gunakan saat diminta membuat episode horror animasi, cerita horror narasi, mengupload episode ke YouTube, atau mengembangkan pipeline konten horror.
---

# Animasi Horror Skill

Playbook lengkap produksi video storytelling horror animasi. Ikuti tahapannya berurutan; jangan melompat ke render sebelum naskah dan scene list selesai, dan jangan upload sebelum QC lolos.

Skill ini generik dan terbuka untuk dikembangkan: sesuaikan gaya visual, bahasa, suara, dan pipeline dengan kebutuhan kreator, selama prinsip intinya dipertahankan (cerita orisinal, scene padat, audio bersih, subtitle sinkron, thumbnail custom, QC).

## Patokan Kualitas Minimum: Demo 30 Detik

Video demo 30 detik di README repo ini adalah **patokan kualitas minimum**, bukan contoh asal jadi. **Demo itu bukan durasi target** — durasi episode tetap **7–10 menit**; yang ditiru dari demo adalah kualitas animasi dan kejelasan karakternya, dipertahankan sepanjang episode penuh. Setiap episode yang dibuat dengan skill ini wajib **sekelas atau lebih baik** dari demo itu:

- Karakter utama **full-body terbaca jelas**: kepala, wajah, rambut, badan, tangan, kaki, pakaian, dan sepatu terlihat utuh.
- Karakter **bergerak hidup**: jalan, berhenti, menoleh, mundur, lari, dan bereaksi takut — bukan figur diam yang digeser.
- **Ekspresi wajah terbaca** dari jarak kamera normal (takut, kaget, curiga).
- **Sosok horror jelas**: siluet, wajah, dan geraknya terbaca, bukan sekadar bayangan buram.
- Kamera sinematik (tracking, push-in, shake ringan), lighting terarah, shadow, fog, dan vignette.
- Subtitle karaoke sinkron dan ambient mendukung narasi.

Bila hasil render di bawah patokan ini — karakter kecil/buram/kaku, pose aneh, badan terpotong, wajah tidak terbaca — **tolak dan iterasi ulang** sampai lolos. Jangan upload hasil di bawah standar demo.

## Prinsip Inti

1. **Cerita orisinal selalu.** Terinspirasi folklor/legenda umum boleh; menyalin creepypasta, naskah, atau karya kreator lain tidak.
2. **Visual tidak pernah kosong.** Setiap beat narasi punya figur, anomali, atau perubahan di layar.
3. **Karakter jelas dan hidup.** Full-body terbaca, proporsi manusia wajar, sendi bergerak, ekspresi terbaca — sekelas demo 30 detik, tidak kurang.
4. **Audio adalah separuh horror.** Narasi bersih dan dekat; ambient mendukung, tidak menutupi.
5. **Sinkronisasi dari audio final.** Subtitle dan timing scene mengikuti audio yang benar-benar dipakai.
6. **QC sebelum upload, bukan sesudah.** Thumbnail, judul, deskripsi, dan label konten dicek sebelum publikasi.

## 1. Riset & Rotasi Topik

- Ambil horror dari seluruh dunia: folklor, legenda urban, makhluk mitologi, tempat angker, ritual, dan ketakutan modern.
- Rotasikan **negara dan tema** tiap episode; jangan mengulang kombinasi yang sama berurutan.
- Simpan log rotasi sederhana (tanggal, negara, tema, judul) dan baca sebelum memilih topik baru.
- Riset secukupnya untuk akurasi budaya: nama makhluk, asal-usul, pantangan, dan detail khas. Jangan mengarang klaim faktual; bingkai sebagai cerita.
- Hindari topik yang mengeksploitasi tragedi nyata yang masih segar atau menyerang kelompok tertentu.

Contoh rotasi: Jepang (yokai) → Thailand (roh melayang) → Meksiko (tangisan sungai) → Indonesia (hantu lokal) → Eropa Timur (vampir folklor) → Korea (legenda urban).

## 2. Cerita Orisinal

Struktur yang bekerja untuk 7–10 menit:

1. **Hook (0:00–0:30)** — satu kalimat/kejadian aneh yang memancing rasa penasaran.
2. **Perkenalan** — tokoh, tempat, dan rutinitas normalnya.
3. **Tanda pertama** — detail kecil yang salah; tokoh mengabaikannya.
4. **Eskalasi** — anomali makin dekat/berani; aturan main mulai jelas.
5. **Pelanggaran aturan** — tokoh (atau orang lain) melanggar pantangan.
6. **Klimaks** — pertemuan langsung dengan figur/anomali.
7. **Akhir menggantung** — selamat tapi berubah, atau ancaman belum selesai.

Aturan menulis:

- Satu tokoh utama yang mudah diikuti; nama dan detail konkret (pekerjaan, kota, kebiasaan).
- Aturan horror yang jelas dan konsisten (mis. "jangan menoleh saat dipanggil namamu tiga kali").
- Tunjukkan, jangan jelaskan berlebihan; biarkan detail visual yang menakutkan.
- Akhir tidak harus menjelaskan semua misteri — sisa pertanyaan membuat penonton berkomentar.

## 3. Naskah Narasi

- **Panjang:** 950–1.350 kata untuk 7–10 menit.
- **Tempo:** 130–140 kata/menit, tenang khas storytelling; jangan dipercepat dengan time-stretch.
- **Kalimat:** pendek–sedang, satu gagasan per kalimat, jeda antar kalimat wajar.
- **Bahasa:** lisan dan mengalir saat dibaca keras; hindari kalimat bertumpuk anak kalimat.
- Tulis angka dan nama asing dalam bentuk yang mudah diucapkan TTS bila perlu.
- Baca ulang naskah dengan suara keras (atau TTS draf) untuk menangkap kalimat yang janggal.

Gunakan `examples/template-naskah.md` sebagai kerangka.

## 4. Scene List (Beat per Beat)

Pecah naskah menjadi beat ±3–6 detik. Untuk tiap beat tentukan:

| Kolom | Isi |
|---|---|
| Beat | Nomor urut |
| Narasi | Potongan kalimat yang diucapkan |
| Visual | Lokasi, figur/anomali, aksi |
| Kamera | Statis, dorong perlahan, geser, close-up |
| Suasana | Cahaya, kabut, warna dominan |
| SFX | Suara pendukung bila ada (ketukan, bisikan, langkah) |

Aturan scene padat:

- Tidak ada beat dengan layar kosong/statis tanpa perubahan.
- Figur atau anomali muncul berkala sejak awal (bayangan, pantulan, sosok jauh), bukan hanya di klimaks.
- Variasikan jarak kamera: wide untuk tempat, medium untuk tokoh, close-up untuk detail menyeramkan.
- Setiap perubahan lokasi ditandai visual yang jelas agar penonton tidak bingung.

Template siap pakai: `examples/template-scene-list.md`.

## 5. Animasi Kode Lokal — Standar Profesional (Wajib)

Render visual dari kode lokal (Three.js/WebGL atau canvas 3D) agar biaya per episode mendekati nol, gaya konsisten, dan tidak tergantung kuota generate video. Detail teknis: `references/animasi-karakter.md`.

Standar berikut **wajib**, bukan saran. Hasil di bawah ini ditolak dan diiterasi ulang:

### Karakter utama full-body jelas

- Karakter terbaca **full-body** di mayoritas shot: kepala, wajah, rambut, badan, kedua tangan, kedua kaki, pakaian, dan sepatu terlihat utuh, tidak terpotong frame tanpa alasan sinematik yang jelas.
- **Proporsi manusia wajar** (gaya stylized boleh, tapi kepala/badan/tangan/kaki seimbang); tidak ada anggota badan melayang, menyatu, atau berbalik arah.
- Identitas visual konsisten antar scene: wajah, gaya rambut, warna/model pakaian, tas/aksesori, dan sepatu sama sepanjang episode.
- Karakter cukup besar di frame agar wajah dan bahasa tubuh terbaca di layar HP; jangan menaruh tokoh kecil jauh di latar sebagai shot utama.

### Sendi dan gerakan hidup

- Rig/struktur sendi minimal: **bahu–siku–pergelangan** dan **pinggul–lutut–ankle**, plus leher/kepala dan pinggang. Tangan dan kaki tidak boleh kaku seperti papan.
- Animasi gerak wajib dikuasai: **jalan** (ayunan tangan/kaki berlawanan, bobbing badan), **berhenti mendadak**, **menoleh ke belakang**, **mundur ketakutan** (tangan terangkat), **lari**, dan **reaksi takut** (tersentak, menutup mulut, gemetar halus).
- Gerakan sekunder: rambut dan pakaian/aksesori mengikuti gerak, napas terlihat saat diam, langkah kaki menyentuh lantai (tidak melayang/menembus lantai).
- Transisi antar aksi halus (easing), tidak patah/teleport antar pose.

### Ekspresi wajah

- Wajah punya fitur terbaca: mata, alis, mulut. Ekspresi berubah mengikuti beat: normal → curiga → takut → panik.
- Saat menoleh/reaksi, wajah diarahkan cukup ke kamera agar ekspresi terbaca; jangan menyembunyikan wajah di momen kunci.

### Sosok horror jelas

- Figur horror terbaca siluet dan detailnya: tinggi/bentuk tubuh, rambut/wajah, lengan, dan cara bergerak (mendekat, meraih, muncul di cermin/pintu).
- Kemunculan bertahap: bayangan/siluet samar → lebih jelas → pertemuan langsung di klimaks. Jangan hanya asap/bayangan buram sepanjang episode.
- Kontras visual dengan tokoh utama (warna, cahaya, ukuran) agar penonton langsung paham ancamannya.

### Scene padat, kamera, dan cahaya

- **Setiap beat ada visual**: tokoh beraksi, anomali berubah, atau kamera bergerak bermakna. Tidak ada layar kosong/statis.
- Kamera sinematik dan disengaja: **tracking** mengikuti tokoh, **push-in** perlahan saat tegang, **shake ringan** hanya di momen kaget/klimaks, variasi wide/medium/close-up.
- **Lighting terarah** (lampu gantung, cahaya bulan/jendela, senter), **shadow** yang menempel masuk akal, **fog** untuk kedalaman, **vignette** halus. Gelap boleh, tapi tokoh dan sosok horror tetap terbaca — gelap bukan alasan gambar buram.
- Lingkungan punya detail pendukung cerita (pintu, cermin, jendela, properti) dan berubah mengikuti eskalasi (lampu berkedip/padam satu per satu, pintu terbuka sendiri).

### Render dan QC frame

- Render resolusi target platform (1920×1080 untuk landscape; minimal 1280×720), frame rate konsisten (24/30 fps).
- Sebelum render penuh episode 7–10 menit, render dan periksa **frame QC di awal, tengah, dan akhir** tiap scene/beat kunci. Lihat gambarnya benar-benar, jangan hanya percaya kode.
- **Tolak dan iterasi** bila ditemukan: karakter kecil/buram/kaku, pose aneh, badan terpotong, wajah tidak terbaca, sendi menekuk salah, kaki melayang, sosok horror tidak jelas, atau pencahayaan menenggelamkan subjek.
- Simpan preset karakter/scene/lighting agar kualitas konsisten dan bisa dipakai ulang antar episode.

Pengembangan yang dianjurkan: library lokasi, variasi figur folklor per negara, sistem partikel cuaca, preset kamera, dan rig karakter yang makin ekspresif — selama standar minimum di atas tidak turun.

## 6. Audio

Resep lengkap: `references/audio-mixing.md`. Ringkasnya:

- **Narasi bersih:** tanpa echo/reverb, dekat dan jelas, level konsisten antar kalimat.
- **Ambient horror:** bassy dan gelap, sekitar **8 dB di bawah suara**; naikkan hanya di jeda narasi.
- **SFX hemat:** ketukan, derit, bisikan dipakai pada momen kunci, bukan terus-menerus.
- **Loudness akhir:** konsisten antar episode; periksa dengan headphone dan speaker HP.
- **TTS utama: bawaan Muse.** Fitur text-to-speech Muse sudah tersedia, jadi narasi digenerate langsung lewat Muse tanpa layanan TTS eksternal/API key terpisah.
- **Cara pakai:** berikan naskah final ke Muse, minta dibacakan/digenerate sebagai audio narasi dengan bahasa naskah (mis. Indonesia), satu suara narator tetap sebagai identitas channel, tempo tenang 130–140 kata/menit, jeda antar kalimat wajar, tanpa echo/reverb. Minta file audio hasilnya, lalu pakai file itu sebagai audio final.
- **Pilih suara:** pilih suara narator yang cocok dengan genre horror storytelling (tenang, jelas, tidak terburu-buru; perempuan atau laki-laki sesuai identitas channel), lalu konsisten memakai suara yang sama tiap episode dan catat nama suaranya di log episode.
- **Ukur durasi:** setelah generate, ukur durasi audio asli dan hitung kata/menit (jumlah kata ÷ menit). Target 130–140 wpm dan total 7–10 menit; bila meleset, revisi panjang naskah/jeda dan generate ulang — jangan time-stretch ekstrem.
- **Fallback:** bila suara pilihan tidak tersedia/gagal digenerate, pakai suara bawaan Muse lain yang paling dekat karakternya, generate ulang seluruh narasi dengan suara itu (jangan campur dua suara dalam satu episode), dan catat pergantiannya di log.

## 7. Subtitle Karaoke

- Subtitle mengikuti **audio final**, kata demi kata tersorot saat diucapkan (karaoke).
- Maksimal dua baris, font tebal terbaca di layar HP, kontras tinggi (mis. teks terang + outline gelap; kata aktif warna aksen).
- Posisi tidak menutupi figur/anomali utama di tengah layar.
- Periksa sinkronisasi di awal, tengah, dan akhir video sebelum render final.

## 8. Thumbnail Custom (Wajib)

Panduan: `references/thumbnail.md`. Ringkasnya:

- Satu figur/anomali besar sebagai fokus; latar gelap sederhana.
- Teks judul 2–4 kata, huruf sangat besar, terbaca pada ukuran kecil.
- Wajah/figur menghadap kamera atau mengintai dari kegelapan; hindari detail kecil.
- Thumbnail dibuat bersamaan dengan produksi, bukan tempelan setelah upload.

## 9. Judul, Deskripsi, Metadata

- Judul: spesifik dan memancing penasaran tanpa clickbait menipu (nama makhluk/tempat + kejadian).
- Deskripsi: ringkasan 2–3 kalimat, konteks folklor, ajakan berkomentar, hashtag relevan secukupnya.
- Labeli konten sintetis/AI sesuai kebijakan platform bila narasi/visual dihasilkan AI.
- Kategori, bahasa, dan pengaturan audiens diisi benar sebelum publikasi.

## 10. QC Sebelum Upload

Jalankan semua; satu gagal berarti perbaiki dulu:

- [ ] Naskah orisinal, tidak menyalin karya orang lain.
- [ ] Durasi 7–10 menit, tempo narasi tenang dan konsisten.
- [ ] Durasi episode 7–10 menit (demo 30 detik hanya patokan kualitas, bukan durasi target).
- [ ] Tidak ada beat visual kosong; figur/anomali muncul berkala.
- [ ] Kualitas animasi sekelas demo 30 detik: karakter full-body jelas, proporsi wajar, sendi bergerak, ekspresi terbaca.
- [ ] Frame QC awal/tengah/akhir sudah dilihat: tidak ada karakter kecil/buram/kaku, pose aneh, atau badan terpotong.
- [ ] Sosok horror jelas, kamera/lighting/shadow/fog mendukung dan subjek tetap terbaca.
- [ ] Narasi bersih tanpa echo; ambient tidak menutupi suara.
- [ ] Subtitle karaoke sinkron di awal/tengah/akhir.
- [ ] Thumbnail custom terpasang dan terbaca ukuran kecil.
- [ ] Judul/deskripsi sesuai isi; tidak ada typo mencolok.
- [ ] Label konten AI/sintetis sesuai kebijakan platform.
- [ ] Tonton sekali penuh tanpa skip sebelum publikasi.

## 11. Upload YouTube

Upload hanya setelah QC di bagian 10 lolos semua. Bagian ini generik untuk channel milik pengguna mana pun; selalu upload ke channel yang memang dimiliki/diizinkan pengguna.

### Persiapan sebelum upload

Siapkan dan periksa ulang semuanya sebelum menekan tombol upload:

- **File video final** — versi master yang sudah di-QC penuh, bukan draf/preview.
- **Judul** — spesifik, memancing penasaran tanpa clickbait menipu, tanpa typo.
- **Deskripsi** — ringkasan 2–3 kalimat, konteks folklor, ajakan berkomentar, hashtag relevan secukupnya.
- **Tag/kata kunci** — relevan dengan genre, makhluk/tema, dan bahasa target.
- **Thumbnail custom** — file thumbnail final siap pasang (lihat bagian 8); jangan mengandalkan frame otomatis YouTube.
- **Label konten AI/sintetis** — nyalakan pengungkapan konten yang diubah/dihasilkan AI bila narasi/visual dihasilkan AI, sesuai kebijakan YouTube yang berlaku.
- **Kategori** — pilih kategori yang sesuai isi (mis. Hiburan).
- **Audiens** — tetapkan apakah video dibuat untuk anak-anak atau bukan; untuk horror storytelling umumnya **bukan dibuat untuk anak-anak**, sesuaikan dengan isi sebenarnya dan aturan platform.
- **Privasi & jadwal** — tentukan publik langsung, tidak publik/unlisted untuk peninjauan dulu, atau terjadwal (premiere/jadwal tayang) dengan tanggal-jam dan zona waktu yang jelas.
- **Bahasa & subtitle** — isi bahasa video; unggah file subtitle terpisah bila tersedia selain subtitle yang sudah terbakar di video.

### Jalur upload

Pilih salah satu, sesuai kebutuhan:

1. **YouTube Studio (manual)** — masuk dengan akun pemilik channel, unggah file final, isi semua metadata di atas, pasang thumbnail custom, atur label AI, kategori, audiens, dan privasi/jadwal, lalu publikasikan atau jadwalkan.
2. **YouTube Data API (otomatis)** — gunakan proyek dan kredensial OAuth **milik pengguna sendiri**; simpan kredensial/token di tempat aman di luar repo (jangan pernah commit token, client secret, atau file kredensial ke Git). Minta izin (scope) seminimal mungkin, cukup untuk upload dan membaca status video sendiri.

Catatan API/OAuth:

- Token akses berumur pendek dan token refresh bisa kedaluwarsa/dicabut; bila upload gagal karena otorisasi, lakukan **re-auth berkala** oleh pemilik akun (login dan setujui ulang), lalu coba lagi sekali.
- Perhatikan kuota API harian proyekmu; upload video memakan kuota besar, jadi jadwalkan upload agar tidak menabrak batas.
- Jangan membagikan kredensial ke orang lain atau menempelkannya di chat/dokumen publik.

### Verifikasi setelah upload

Jangan menganggap selesai hanya dari pesan "upload berhasil". Periksa:

- [ ] Video benar-benar tampil di channel yang dituju (buka halaman video/profil channel).
- [ ] Thumbnail custom terpasang, bukan frame otomatis.
- [ ] Judul, deskripsi, dan tag tampil persis seperti disiapkan, tanpa typo.
- [ ] Label konten AI/sintetis tampil benar.
- [ ] Kategori dan pengaturan audiens sesuai.
- [ ] Privasi/jadwal benar: publik, unlisted, atau terjadwal pada jam yang dimaksud.
- [ ] Putar beberapa detik awal, tengah, dan akhir: gambar, narasi, ambient, dan subtitle normal.
- [ ] Catat tautan video di log episode (tanggal, negara, tema, judul, suara narator, tautan).

### Bila status tidak pasti

- Bila upload terputus, timeout, atau hasilnya tidak jelas, **jangan langsung upload ulang** — video pertama mungkin sudah masuk dan upload kedua menjadi duplikat.
- Periksa dulu daftar video/draf di YouTube Studio (atau status lewat API) untuk memastikan apakah video sudah ada, masih memproses, atau benar-benar gagal.
- Upload ulang hanya bila terbukti video belum ada/gagal total; bila duplikat terlanjur terjadi, hapus/privatkan salah satunya setelah memastikan mana yang benar.

## 12. Checklist Channel Profesional (Generik)

- Nama, banner, dan foto profil konsisten satu identitas visual.
- Bio/deskripsi channel menjelaskan genre secara luas (storytelling horror dunia), bukan terikat satu episode.
- Kata kunci channel relevan dengan genre dan bahasa target.
- Playlist per seri/negara agar penonton mudah maraton.
- Jadwal rilis konsisten dan realistis (mis. tiap 3 hari) daripada harian tapi sering bolong.
- Log episode: tanggal, negara, tema, judul, suara narator, tautan.

## Mengembangkan Skill Ini

Skill ini fondasi terbuka. Pengembangan yang disambut:

- Preset animasi baru (gaya visual, lokasi, figur folklor).
- Resep audio alternatif dan library ambient bebas lisensi.
- Template naskah bahasa lain atau format durasi lain.
- Otomasi: penjadwalan produksi, upload terjadwal, laporan performa.
- Varian Shorts/teaser dari episode utama.

Saat mengembangkan, jaga prinsip inti di atas dan dokumentasikan perubahanmu agar kreator lain bisa mengikutinya.
