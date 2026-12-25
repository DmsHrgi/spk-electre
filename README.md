# SPK Pemeringkatan Kinerja Karyawan (Metode ELECTRE)

Aplikasi Sistem Pendukung Keputusan (SPK) berbasis web untuk pemeringkatan kinerja karyawan Divisi Sales PT. Rizky Rijaya Karya (2023) menggunakan metode **ELECTRE** (*Elimination Et Choix Traduisant la Realite*).

## Fitur Utama

- **Hasil & Rekomendasi**: Ringkasan KPI (c-bar, d-bar, dominansi agregat, korelasi Pearson terhadap peringkat HRD), Top 3 karyawan terbaik, tabel peringkat akhir, serta ekspor hasil ke **CSV** dan **PDF**.
- **Data Karyawan**: Tambah, edit, hapus, dan cari data karyawan secara dinamis (minimal 2 karyawan).
- **Input Nilai (C1-C9)**: Input dan ubah nilai penilaian karyawan untuk 3 periode (Jan-Apr, Mei-Agu, Sep-Des 2023) pada skala 1 sampai 5.
- **Bobot Kriteria**: Pengaturan skala bobot 9 kriteria (C1-C9) dengan normalisasi bobot otomatis.
- **Perhitungan ELECTRE**: Visualisasi transparan seluruh 7 tahapan perhitungan metode ELECTRE (Matriks Keputusan X, Normalisasi R, Terbobot V, Concordance C & Discordance D, Ambang Batas & Matriks Dominan F/G, Aggregate Dominance E, hingga Eliminasi & Perankingan).
- **Penyimpanan Lokal**: Perubahan data tersimpan otomatis di `localStorage` browser, dilengkapi tombol reset ke data awal.

## Cara Menjalankan

Aplikasi ini berupa file HTML mandiri tanpa dependensi eksternal:

1. Unduh atau clone repository ini.
2. Buka file `index.html` langsung di browser (Chrome, Edge, Firefox, atau Safari).

## Struktur File

- `index.html`: Kode utama aplikasi SPK ELECTRE (HTML, CSS, dan JavaScript dalam satu file).
- `PRD_SPK_ELECTRE.md` & `PRD_SPK_ELECTRE (1).md`: Dokumen spesifikasi kebutuhan produk (PRD).
