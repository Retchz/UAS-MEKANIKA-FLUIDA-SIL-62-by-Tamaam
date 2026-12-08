# FLUIDLAB | Mekanika Fluida SIL2206

Versi pembaruan pembelajaran untuk GitHub Pages. Situs tetap berupa static site (HTML, CSS, JavaScript), tidak memerlukan server atau package tambahan.

## Pembaruan V3

- Mempertahankan 13 modul dan navigasi versi sebelumnya.
- Menambahkan panduan belajar lebih mendalam pada setiap modul: alasan materi penting, intuisi fisik, urutan pemecahan soal, asumsi/batas penggunaan, dan kesalahan yang sering terjadi.
- Bank latihan menyajikan 50 butir per modul dengan komposisi 15 mudah, 20 sedang, dan 15 sulit.
- Soal tidak lagi dibuat dengan menyalin pertanyaan yang sama lalu mengganti awalan kalimat. Setiap konsep diuji melalui lima bentuk asesmen: konsep inti, pemilihan prinsip, penerapan, diagnosis kesalahan, dan batas asumsi.
- Menampilkan tingkat kesulitan dan tipe asesmen pada setiap soal.
- Mempertahankan soal gabungan, pusat rumus, tema kontras, responsivitas, serta progres lokal.

## Cara menjalankan

1. Ekstrak ZIP.
2. Buka `index.html` di browser modern.
3. Tidak perlu instalasi dependency maupun backend.

## Cara memperbarui GitHub Pages

1. Buka repository GitHub Pages yang sudah digunakan.
2. Ganti file `index.html`, `style.css`, `app.js`, `favicon.svg`, `README.md`, dan `.nojekyll` dengan versi dalam paket ini.
3. Pastikan `index.html`, `app.js`, `style.css`, dan `.nojekyll` berada di root repository, bukan di dalam subfolder.
4. Commit perubahan ke branch `main`.
5. Tunggu GitHub Pages selesai melakukan deployment, lalu refresh situs dengan hard reload (`Ctrl+Shift+R`).

## Sumber dan batasan akademik

Struktur 13 modul dan materi inti dipertahankan dari versi FLUIDLAB sebelumnya yang disusun berdasarkan urutan bahan kuliah SIL2206 dan buku rujukan yang dicantumkan di versi sebelumnya. File kuliah yang dapat diperiksa kembali untuk pembaruan ini meliputi:

- MFH - 2: *Sifat Fluida*, SIL2206, 21 Agustus 2023; slide menyebut Çengel & Cimbala (2020), Bab 2 sebagai rujukan.
- MFH - 3: *Tekanan dan Statika Fluida*, SIL2206, 28 Agustus 2023; slide menyebut Çengel & Cimbala (2020), Bab 3 sebagai rujukan.
- MFH - 4: *Kinematika Fluida*, SIL2206, 4 September 2023; slide menyebut Çengel & Cimbala (2020), Bab 4 sebagai rujukan.
- Mekflud 12_2026: *Aproksimasi Navier–Stokes*, dengan fokus analisis skala dan bilangan Re, Fr, Eu, serta St.

Panduan belajar V3 adalah penjelasan pedagogis untuk membantu memahami materi, bukan pengganti slide dosen. Jika notasi, batas rezim, koefisien, atau asumsi pada soal berbeda, ikuti konvensi yang diberikan dosen. Soal latihan merupakan latihan mandiri, bukan prediksi pasti UAS.

## Fitur dan penyimpanan

- Progres dan riwayat kuis disimpan pada `localStorage` browser/perangkat.
- Progres tidak tersinkron otomatis antarperangkat.
- Tidak ada akun pengguna, database, atau pengiriman data ke server.
