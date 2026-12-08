# FLUIDLAB — Mekanika Fluida SIL2206

Website belajar interaktif untuk persiapan kuis, UTS, dan UAS Mekanika Fluida. Revisi ini mengubah pendekatan belajar dari ringkasan singkat dan soal berulang menjadi pembelajaran berbasis konsep, hafalan logis, persamaan, dan latihan terkurasi.

## Isi revisi
- 13 modul mengikuti peta materi SIL2206.
- Penjelasan konsep dengan analogi sederhana dan bahasa pemula.
- Bagian "Jika ... maka ..." untuk membantu mengenali pola soal.
- Pusat rumus: persamaan, arti simbol, satuan, dan kondisi pemakaian.
- Catatan jebakan konsep dan kesalahan hitung.
- 104 soal pilihan ganda terkurasi (8 per modul), bukan 50 soal yang dibentuk dari pengulangan seed.
- 6 studi kasus yang mengikuti pola screenshot UTS: head loss dan daya pompa, heat exchanger dan Mach, manometer majemuk, manometer miring, rotasi-vortisitas, dan Pitot-statis.
- Pembahasan langkah demi langkah dan pengecekan satuan.
- Progres belajar tersimpan di browser melalui localStorage.
- Static site; tidak membutuhkan backend atau instalasi package.

## Cara menjalankan
1. Ekstrak ZIP.
2. Buka `index.html` di browser.
3. Untuk GitHub Pages, unggah seluruh isi folder ke root branch `main`.
4. Buka Settings → Pages → Deploy from a branch → `main` → `/ (root)`.

## Struktur
```text
FLUIDLAB/
├── index.html
├── app.js
├── study-guide.js
├── style.css
├── favicon.svg
├── .nojekyll
└── README.md
```

## Dasar materi dan batas cakupan sumber
- `MFH - 2.pdf`: Sifat Fluida.
- `MFH - 3.pdf`: Tekanan dan Statika Fluida.
- `MFH - 4.pdf`: Kinematika Fluida.
- `Cheatsheet_UAS_Mekanika_Fluida_A4.pdf`: ringkasan materi 1–13 dan peta rumus UAS.
- `Mekflud 12_2026.pdf`: pendalaman Aproksimasi Navier–Stokes (Bab 10).
- Enam screenshot UTS digunakan untuk mengenali pola asesmen dan menyusun studi kasus latihan.

**Batas sumber:** slide kuliah lengkap untuk seluruh pertemuan 1–14 tidak tersedia dalam kumpulan file yang diperiksa pada revisi ini. Karena itu, modul 1–13 disusun dari file kuliah yang tersedia, cheatsheet, dan peta modul pada website sebelumnya. Bagian yang membutuhkan geometri rinci dari gambar manometer UTS tidak diberi angka akhir spekulatif; pembahasannya menekankan penelusuran tekanan dan proyeksi tinggi vertikal. Jika slide pertemuan lainnya diberikan, konten dapat diselaraskan lagi secara rinci dengan notasi dan penekanan dosen.

## Catatan akademik
- Persamaan harus dipakai sesuai asumsi dan definisi pada soal. Periksa satuan, tekanan gauge/absolut, diameter dalam pipa, datum elevasi, serta arah vektor.
- Angka Mach, Reynolds, Froude, Euler, dan Strouhal tidak memiliki satuan.
- Pada pipa, bedakan faktor gesek Darcy dan Fanning.
- Pada saluran terbuka, keliling basah tidak memasukkan permukaan bebas; kedalaman hidraulik D=A/T berbeda dari jari-jari hidraulik R=A/P.
- Soal latihan adalah bahan penguasaan konsep, bukan prediksi pasti soal ujian.

## Referensi
Çengel, Y. A., & Cimbala, J. M. (2020). *Fluid Mechanics: Fundamentals and Applications* (4th ed.). McGraw-Hill.
Materi kuliah SIL2206 Mekanika Fluida dan cheatsheet UAS yang disediakan pengguna.
