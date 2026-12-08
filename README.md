# FLUIDLAB - Mekanika Fluida

Website belajar interaktif untuk persiapan UAS Mekanika Fluida (SIL2206), dirancang sebagai static site yang dapat dipublikasikan melalui GitHub Pages.

## Fitur
- 13 modul mengikuti urutan materi kuliah.
- Ringkasan materi, rumus, contoh soal, dan pokok bahasan.
- Bank latihan 50 butir per modul (15 mudah, 20 sedang, 15 sulit).
- Kuis interaktif dengan umpan balik dan penjelasan jawaban.
- Lima studi kasus soal gabungan antarmodul.
- Pusat rumus dengan pencarian dan filter modul.
- Checklist progres dan riwayat kuis tersimpan di `localStorage`.
- Tampilan responsif untuk laptop dan ponsel.
- Tema gelap kontras tinggi dan tema terang.

## Cara menjalankan lokal
1. Ekstrak ZIP.
2. Buka `index.html` di browser.
3. Tidak perlu instalasi package atau backend.

## Cara menerbitkan ke GitHub Pages
1. Buat repository baru di GitHub, misalnya `fluidlab-mekanika-fluida`.
2. Unggah seluruh isi folder ini ke root repository. Pastikan `index.html` berada di root.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses deployment. GitHub akan menampilkan alamat website di bagian Pages.

## Struktur file
```text
fluidlab-github/
├── index.html
├── README.md
└── assets/
    ├── app.js
    ├── style.css
    └── favicon.svg
```

## Catatan akademik
- Urutan 13 modul dan pokok bahasan disusun berdasarkan materi gabungan kuliah yang diberikan.
- Ringkasan Modul 1 dibuat lebih terperinci sebagai titik awal belajar. Modul lain berisi peta konsep dan ringkasan inti untuk memandu belajar.
- Rumus mengikuti bentuk umum mekanika fluida. Periksa kembali asumsi, notasi, koefisien koreksi, dan konvensi yang digunakan dosen pada slide dan buku rujukan.
- Bank soal interaktif pada versi awal menguji konsep inti berulang dalam variasi tingkat kesulitan. Gunakan sebagai latihan diagnostik, bukan sebagai prediksi pasti soal UAS.
- Progres tersimpan pada browser/perangkat yang digunakan, bukan tersinkron otomatis antarperangkat.

## Referensi utama
Çengel, Y. A. & Cimbala, J. M. (2020). *Fluid Mechanics: Fundamentals and Applications*, 4th edition. McGraw-Hill.
Materi kuliah SIL2206 Mekanika Fluida yang diberikan pengguna.
