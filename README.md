# FLUIDLAB V5 — Mekanika Fluida SIL2206

Website belajar interaktif untuk persiapan kuis, UTS, dan UAS. V5 dibangun ulang mengikuti urutan sumber kuliah yang diunggah, dengan fokus pada pemahaman konsep, pola jika-maka, pemilihan persamaan, arti simbol/satuan, dan latihan yang tidak berulang.

## Isi V5
- 13 modul disusun kronologis dari Pendahuluan sampai Sifat-Sifat Saluran Terbuka.
- 12 bagian penjelasan per modul pada materi utama (jumlah dapat berbeda mengikuti cakupan topik).
- 130 cek konsep dengan jawaban yang dapat dibuka setelah mencoba menjawab.
- 224 entri rumus lintas modul, dilengkapi simbol, satuan, dan kondisi penggunaan.
- 156 soal latihan unik: 12 per modul, terdiri dari pilihan tunggal, benar-salah, pilihan ganda kompleks, dan hitungan numerik.
- 6 model soal UTS dan 8 studi kasus integratif yang menggabungkan beberapa pertemuan.
- Bagian "Jika ... maka ..." dan daftar jebakan konsep pada setiap modul.
- Contoh kerja dengan alasan memilih pendekatan, langkah penyelesaian, dan pemeriksaan hasil.
- Pencarian rumus, filter modul, progres belajar, serta riwayat kuis.
- Soal multi-jawaban dinilai benar jika seluruh opsi yang tepat dipilih dan tidak ada opsi salah yang dipilih.

## Jalur materi dan sumber utama

| Modul | Materi | Sumber utama |
|---:|---|---|
| 1 | Pendahuluan dan Konsep Dasar | `Slide Kuliah_Minggu 1.pdf`, hlm. 1–57 |
| 2 | Sifat Fluida | `MFH - 2.pdf`, hlm. 1–49 |
| 3 | Tekanan dan Statika Fluida | `MFH - 3.pdf`, hlm. 1–56 |
| 4 | Kinematika Fluida | `MFH - 4.pdf`, hlm. 1–37 |
| 5 | Persamaan Massa, Bernoulli, dan Energi | `MFH - 5.pdf`, hlm. 1–67 |
| 6 | Analisis Momentum dalam Sistem Aliran | `MFH - 6.pdf`, hlm. 1–53 |
| 7 | Analisis Dimensional | `MFH - 7.pdf`, hlm. 1–41 |
| 8 | Aliran Internal | `MFH - 9.pdf`, hlm. 1–104 |
| 9 | Aliran Internal (2) | `MFH - 10.pdf`, hlm. 1–36 |
| 10 | Analisis Diferensial Aliran Fluida | `MFH - 11.pdf`, hlm. 1–68 |
| 11 | Aproksimasi Navier–Stokes | `Mekflud 12_2026.pdf`, hlm. 1–50 |
| 12 | Water Flow in Open Channels | `Mekflud - 13  14.pdf`, hlm. 1–80 |
| 13 | Sifat-Sifat Saluran Terbuka | `Mekflud - 15.pdf`, hlm. 1–22 |

## Catatan integritas sumber
1. Materi utama mengikuti isi dan istilah pada PDF kuliah yang diberikan. Penjelasan dengan bahasa sederhana adalah lapisan pedagogis untuk membantu memahami, bukan pengganti istilah atau asumsi sumber.
2. File `MFH - 9.pdf` dan `MFH - 10.pdf` pada halaman judul mencantumkan kode mata kuliah SIL1205, bukan SIL2206. Keduanya ditampilkan sebagai pendalaman aliran internal, bukan diam-diam dianggap sebagai slide inti SIL2206. Persamaan slurry flow dari MFH - 10 halaman 32 juga ditampilkan sebagai gambar sumber agar notasi kompleksnya tidak salah transkripsi.
3. Dua deck aliran internal memberi batas Reynolds yang berbeda. `MFH - 9.pdf` mencantumkan Re ≤ 2.300 laminar, 2.300–10.000 transisi, dan Re ≥ 10.000 turbulen. `MFH - 10.pdf` mencantumkan R ≤ 2.000 laminar, 2.000–4.000 transisi, dan R ≥ 4.000 turbulen. Website mempertahankan perbedaan ini dan mengingatkan pengguna untuk mengikuti ambang pada sumber/soal yang dipakai.
4. PDF Kuis 1–4 dan dua PDF screenshot digunakan untuk membaca pola asesmen (pilihan ganda, benar-salah, pilihan kompleks, dan numerik). Soal latihan disusun ulang sebagai soal baru, bukan klaim sebagai salinan soal resmi.
5. Untuk soal manometer yang bergantung pada diagram, pembahasan menekankan penelusuran tekanan dan proyeksi tinggi vertikal. Angka akhir tidak dikarang jika geometri pada gambar tidak dapat dipastikan.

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
├── README.md
└── CHANGELOG.md
```

## Catatan akademik
- Selalu tulis asumsi sebelum memilih persamaan.
- Periksa satuan SI, tekanan absolut/gauge, diameter dalam, datum elevasi, dan arah vektor.
- Bedakan Bernoulli ideal dengan persamaan energi umum yang memuat pompa, turbin, dan head loss.
- Bedakan faktor gesekan Darcy dan Fanning.
- Untuk saluran terbuka, P tidak memasukkan permukaan bebas; D=A/T berbeda dari R=A/P.
- Energi spesifik E diukur dari dasar saluran; energi total H juga memuat elevasi dasar z.
- Aproksimasi Navier–Stokes harus dibenarkan per wilayah, bukan hanya dari satu Reynolds global.
- Soal latihan adalah sarana penguasaan konsep, bukan prediksi pasti soal ujian.

## Referensi buku yang tercantum pada slide
Çengel, Y. A., & Cimbala, J. M. (2020). *Fluid Mechanics: Fundamentals and Applications* (4th ed.). McGraw-Hill.

Swamee, P. K., & Sharma, A. K. (2008). *Design of Water Supply Pipe Networks*. Wiley-Interscience.

Materi kuliah SIL2206/SIL1205 sebagaimana tercantum pada file sumber yang disediakan pengguna.
