# Referensi Animasi Karakter Profesional

Standar teknis agar hasil sekelas demo 30 detik di README. Demo adalah patokan kualitas minimum; durasi episode tetap 7–10 menit.

## Stack yang dianjurkan

- **Three.js/WebGL** (atau canvas 3D setara) untuk scene, karakter, lighting, shadow, dan fog — semua dirender lokal dari kode, tanpa kuota generate video.
- Karakter dibangun sebagai hierarki sendi (group per sendi) agar tiap bagian bisa dirotasikan terpisah.
- Render frame demi frame pada fps tetap (24/30), lalu gabungkan dengan audio final dan subtitle karaoke.

## Rig karakter minimum

```text
pinggang
├── dada
│   ├── leher → kepala (wajah: mata, alis, mulut; rambut)
│   ├── bahu kiri → siku kiri → pergelangan/tangan kiri
│   └── bahu kanan → siku kanan → pergelangan/tangan kanan
├── pinggul kiri → lutut kiri → ankle/sepatu kiri
└── pinggul kanan → lutut kanan → ankle/sepatu kanan
```

- Proporsi manusia wajar walau stylized; pakaian, tas/aksesori, dan sepatu adalah bagian karakter, konsisten antar scene.
- Titik putar sendi di posisi anatomis (bahu di pangkal lengan, lutut di tengah kaki), bukan di tengah mesh.

## Library gerak wajib

| Gerak | Ciri yang harus terbaca |
|---|---|
| Jalan | Ayunan tangan/kaki berlawanan, bobbing badan, kaki menyentuh lantai |
| Berhenti mendadak | Badan condong sedikit, kepala waspada |
| Menoleh | Pinggang + bahu + kepala berputar bertahap, wajah terbaca kamera |
| Mundur takut | Langkah mundur kecil, tangan terangkat, bahu naik |
| Lari | Ayunan besar, badan condong ke depan, rambut/pakaian mengikuti |
| Reaksi takut | Tersentak, mata melebar, alis naik, mulut terbuka, gemetar halus |

Gunakan easing (ease-in/out) pada semua transisi; jangan teleport antar pose. Tambahkan gerakan sekunder: napas, ayunan rambut, tas/aksesori bergoyang.

## Ekspresi wajah

- Fitur minimum: mata, alis, mulut yang bisa berubah bentuk/posisi.
- Set ekspresi: normal, curiga, takut, panik. Ganti mengikuti beat narasi.
- Di momen reaksi, arahkan wajah cukup ke kamera agar terbaca di layar HP.

## Sosok horror

- Siluet khas dan konsisten (tinggi, rambut, lengan, pakaian) dengan kontras warna/cahaya terhadap tokoh utama.
- Eskalasi kemunculan: samar/jauh → jelas/mendekat → pertemuan langsung.
- Gerak khas: melayang perlahan, meraih, muncul di cermin/pintu, kepala miring tidak wajar — pilih satu-dua, konsisten.

## Kamera & cahaya

- Tracking mengikuti tokoh, push-in saat tegang, shake ringan hanya saat kaget/klimaks.
- Lighting terarah: sumber cahaya jelas (lampu, jendela, senter), shadow aktif, fog untuk kedalaman, vignette halus.
- Gelap ≠ buram: tokoh dan sosok horror wajib tetap terbaca di setiap frame kunci.

## QC frame (gerbang wajib)

1. Render frame contoh di awal, tengah, akhir tiap scene/beat kunci.
2. Lihat gambarnya; periksa: full-body utuh, proporsi wajar, sendi benar, kaki menapak, wajah/ekspresi terbaca, sosok horror jelas, subjek tidak tenggelam gelap.
3. Satu saja gagal → perbaiki kode/pose/kamera/cahaya, render ulang frame itu. Ulangi sampai lolos, baru render penuh.
4. Bandingkan dengan demo 30 detik: bila terasa di bawah kelasnya, belum boleh upload.
