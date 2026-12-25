# PRD: SPK Pemeringkatan Kinerja Karyawan Metode ELECTRE

## 1. Ringkasan
Aplikasi web untuk memeringkat 20 karyawan Divisi Sales PT. Rizky Rijaya Karya dengan metode ELECTRE, berdasarkan 9 kriteria dan 3 periode penilaian tahun 2023. Pengguna: Kepala HRD, Manager Sales, Direktur. Aplikasi hanya alat bantu; keputusan akhir ada di manajemen.

## 2. Tujuan
1. Menghasilkan pemeringkatan ELECTRE yang lebih objektif dibanding rata-rata manual.
2. Membandingkan hasil ELECTRE dengan peringkat HRD 2023, termasuk kasus nilai sama.
3. Menentukan karyawan yang direkomendasikan sebagai prioritas utama.

## 3. Teknologi dan batasan
- Satu file `index.html` berisi HTML, CSS, dan JavaScript murni. Bisa dibuka langsung di browser.
- Tanpa server, database, login, dan library eksternal.
- Antarmuka berbahasa Indonesia, nyaman di layar laptop.
- Data awal ditanam di kode.

## 4. Halaman dan fitur input
1. **Data Karyawan**: tambah, ubah, hapus, dan cari karyawan (kode unik dan nama). Hapus harus pakai konfirmasi.
2. **Input Nilai**: form nilai C1–C9 per karyawan untuk tiap periode (Jan–Apr, Mei–Agu, Sep–Des). Hanya menerima angka 1–5; semua wajib diisi sebelum disimpan.
3. **Bobot Kriteria**: skala tiap kriteria bisa diubah (lebih dari 0); bobot ternormalisasi dihitung otomatis.
4. **Perhitungan**: tombol "Hitung ELECTRE", lalu tiap tahap pada bagian 6 tampil sebagai tabel berurutan.
5. **Hasil**: ranking terurut, rekomendasi, kartu 3 karyawan teratas, perbandingan dengan HRD, dan tombol unduh hasil (CSV).

Aturan tambahan:
- Data disimpan di localStorage; sediakan tombol "Reset ke data awal".
- Jumlah karyawan boleh berubah (minimal 2). Pasangan = N × (N − 1), dan rata-rata ambang mengikuti jumlah itu.
- Kategori untuk N selain 20: aturan 1–3, 4–10, 11–13, dan 14 tetap; urutan 15 ke atas "Pembinaan", dua terbawah "Pembinaan prioritas" jika N ≥ 15.
- Nilai dan rank HRD bersifat pembanding. Tabel perbandingan dan korelasi hanya ditampilkan untuk data awal yang belum diubah daftar karyawannya.

## 5. Data

### Bobot kriteria
| Kode | Kriteria | Jenis | Skala | Bobot (skala/5,8) |
|---|---|---|---|---|
| C1 | Kualitas Kerja | Benefit | 0.8 | 0.1379 |
| C2 | Kedisiplinan | Benefit | 0.7 | 0.1207 |
| C3 | Etika dan Perilaku | Benefit | 0.6 | 0.1034 |
| C4 | Inisiatif | Benefit | 0.6 | 0.1034 |
| C5 | Target Kerja | Benefit | 0.9 | 0.1552 |
| C6 | Tanggung Jawab | Benefit | 0.8 | 0.1379 |
| C7 | Motivasi | Benefit | 0.4 | 0.0690 |
| C8 | Kerja Sama | Benefit | 0.5 | 0.0862 |
| C9 | Pemahaman Terhadap Tugas | Benefit | 0.5 | 0.0862 |

### Periode Jan–Apr 2023
| Kode | Nama | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 | C9 |
|---|---|---|---|---|---|---|---|---|---|---|
| P1 | Atin Supriatin | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| P2 | Soni Sandra | 3 | 4 | 3 | 3 | 3 | 4 | 3 | 3 | 3 |
| P3 | Amir | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 2 | 3 |
| P4 | Siti Nurjanah | 4 | 3 | 3 | 4 | 3 | 3 | 4 | 3 | 3 |
| P5 | Anisa Nur Azizah | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 |
| P6 | Dana Iswara | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 3 |
| P7 | Eka Fitrio | 3 | 3 | 3 | 3 | 3 | 4 | 3 | 3 | 3 |
| P8 | Gina Sulistianti | 4 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 3 |
| P9 | Suandi Setiawan | 5 | 4 | 5 | 5 | 5 | 4 | 5 | 4 | 5 |
| P10 | Yogi Tri Saputra | 2 | 4 | 3 | 3 | 3 | 4 | 4 | 3 | 5 |
| P11 | Muhammat Aryianto | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| P12 | Adi Santoso | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 3 |
| P13 | Dika Reksa Aulia | 4 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| P14 | Yuni Dwi Lestari | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 3 |
| P15 | Aditya Rahman | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 4 | 3 |
| P16 | Muhammad Gatan | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| P17 | Adinda Putri | 5 | 4 | 5 | 4 | 4 | 4 | 4 | 4 | 4 |
| P18 | Risa Septiani | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| P19 | Erik Setiawan | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 3 | 3 |
| P20 | Ramadhan Fakhry | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |

### Periode Mei–Agu 2023
| Kode | Nama | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 | C9 |
|---|---|---|---|---|---|---|---|---|---|---|
| P1 | Atin Supriatin | 3 | 4 | 3 | 3 | 4 | 3 | 3 | 4 | 3 |
| P2 | Soni Sandra | 4 | 4 | 3 | 4 | 3 | 4 | 4 | 3 | 3 |
| P3 | Amir | 3 | 3 | 3 | 4 | 3 | 3 | 3 | 3 | 3 |
| P4 | Siti Nurjanah | 4 | 4 | 4 | 4 | 3 | 4 | 4 | 3 | 4 |
| P5 | Anisa Nur Azizah | 3 | 4 | 3 | 4 | 4 | 3 | 3 | 4 | 3 |
| P6 | Dana Iswara | 4 | 4 | 3 | 3 | 4 | 4 | 3 | 4 | 3 |
| P7 | Eka Fitrio | 3 | 4 | 3 | 4 | 3 | 4 | 3 | 4 | 3 |
| P8 | Gina Sulistianti | 4 | 4 | 4 | 4 | 4 | 3 | 4 | 4 | 3 |
| P9 | Suandi Setiawan | 5 | 4 | 5 | 5 | 5 | 4 | 5 | 4 | 5 |
| P10 | Yogi Tri Saputra | 3 | 4 | 3 | 4 | 3 | 4 | 4 | 3 | 3 |
| P11 | Muhammat Aryianto | 3 | 4 | 3 | 3 | 4 | 3 | 3 | 4 | 3 |
| P12 | Adi Santoso | 3 | 4 | 4 | 3 | 3 | 3 | 4 | 3 | 4 |
| P13 | Dika Reksa Aulia | 4 | 4 | 3 | 4 | 4 | 3 | 4 | 4 | 4 |
| P14 | Yuni Dwi Lestari | 3 | 4 | 3 | 4 | 4 | 3 | 3 | 4 | 4 |
| P15 | Aditya Rahman | 4 | 4 | 4 | 4 | 3 | 4 | 4 | 4 | 4 |
| P16 | Muhammad Gatan | 3 | 3 | 4 | 3 | 4 | 3 | 4 | 3 | 4 |
| P17 | Adinda Putri | 5 | 4 | 5 | 4 | 4 | 4 | 4 | 4 | 4 |
| P18 | Risa Septiani | 3 | 3 | 4 | 3 | 4 | 3 | 3 | 4 | 4 |
| P19 | Erik Setiawan | 3 | 4 | 4 | 3 | 4 | 3 | 4 | 3 | 4 |
| P20 | Ramadhan Fakhry | 3 | 3 | 3 | 4 | 3 | 3 | 4 | 3 | 4 |

### Periode Sep–Des 2023
| Kode | Nama | C1 | C2 | C3 | C4 | C5 | C6 | C7 | C8 | C9 |
|---|---|---|---|---|---|---|---|---|---|---|
| P1 | Atin Supriatin | 4 | 4 | 4 | 3 | 4 | 4 | 4 | 4 | 3 |
| P2 | Soni Sandra | 3 | 4 | 4 | 4 | 4 | 4 | 4 | 3 | 4 |
| P3 | Amir | 3 | 3 | 4 | 3 | 3 | 3 | 4 | 3 | 4 |
| P4 | Siti Nurjanah | 4 | 4 | 4 | 4 | 4 | 3 | 4 | 4 | 4 |
| P5 | Anisa Nur Azizah | 3 | 4 | 4 | 4 | 4 | 3 | 4 | 4 | 3 |
| P6 | Dana Iswara | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 |
| P7 | Eka Fitrio | 3 | 4 | 4 | 3 | 4 | 4 | 4 | 4 | 4 |
| P8 | Gina Sulistianti | 4 | 4 | 4 | 4 | 3 | 4 | 4 | 4 | 4 |
| P9 | Suandi Setiawan | 5 | 5 | 5 | 5 | 5 | 4 | 5 | 5 | 5 |
| P10 | Yogi Tri Saputra | 3 | 4 | 4 | 3 | 4 | 4 | 4 | 3 | 4 |
| P11 | Muhammat Aryianto | 3 | 4 | 4 | 3 | 4 | 3 | 4 | 4 | 4 |
| P12 | Adi Santoso | 3 | 4 | 4 | 3 | 4 | 3 | 4 | 3 | 4 |
| P13 | Dika Reksa Aulia | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 |
| P14 | Yuni Dwi Lestari | 3 | 4 | 4 | 4 | 4 | 3 | 4 | 4 | 4 |
| P15 | Aditya Rahman | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 3 | 4 |
| P16 | Muhammad Gatan | 3 | 3 | 4 | 3 | 4 | 3 | 4 | 3 | 4 |
| P17 | Adinda Putri | 5 | 5 | 4 | 5 | 4 | 4 | 4 | 5 | 4 |
| P18 | Risa Septiani | 3 | 3 | 4 | 3 | 4 | 3 | 4 | 4 | 4 |
| P19 | Erik Setiawan | 3 | 4 | 4 | 4 | 4 | 3 | 4 | 3 | 4 |
| P20 | Ramadhan Fakhry | 3 | 3 | 4 | 3 | 3 | 3 | 4 | 3 | 4 |

### Peringkat HRD 2023 (pembanding, dipakai apa adanya)
| Kode | Nilai HRD 2023 | Rank HRD |
|---|---|---|
| P1 | 3.41 | 13 |
| P2 | 3.56 | 8 |
| P3 | 2.98 | 20 |
| P4 | 3.67 | 6 |
| P5 | 3.45 | 12 |
| P6 | 3.63 | 7 |
| P7 | 3.48 | 11 |
| P8 | 3.63 | 5 |
| P9 | 4.74 | 1 |
| P10 | 3.52 | 9 |
| P11 | 3.37 | 14 |
| P12 | 3.41 | 15 |
| P13 | 3.63 | 4 |
| P14 | 3.45 | 10 |
| P15 | 3.67 | 3 |
| P16 | 3.29 | 17 |
| P17 | 4.33 | 2 |
| P18 | 3.29 | 18 |
| P19 | 3.45 | 16 |
| P20 | 3.22 | 19 |

## 6. Algoritma (ikuti persis, tanpa pembulatan di tengah hitungan)
1. **Matriks keputusan**: x_ij = rata-rata nilai karyawan i pada kriteria j dari 3 periode.
2. **Normalisasi**: r_ij = x_ij / akar(jumlah x_ij² satu kolom).
3. **Terbobot**: v_ij = r_ij × w_j, dengan w_j = skala_j / jumlah skala.
4. **Concordance** untuk tiap pasangan k ≠ l: c_kl = jumlah w_j untuk kriteria dengan v_kj ≥ v_lj.
5. **Discordance**: d_kl = max(0, v_lj − v_kj untuk semua j) / max(|v_kj − v_lj| untuk semua j). Jika penyebut 0, d_kl = 0.
6. **Ambang**: c̄ = rata-rata 380 nilai c_kl; d̄ = rata-rata 380 nilai d_kl (diagonal tidak ikut).
7. **Dominan**: f_kl = 1 jika c_kl ≥ c̄; g_kl = 1 jika d_kl ≤ d̄; selain itu 0.
8. **Agregat**: e_kl = f_kl × g_kl.
9. **Ranking**: Menang = jumlah baris e; Kalah = jumlah kolom e; M−K = Menang − Kalah. Rank ELECTRE diurutkan dari M−K terbesar; nilai sama mendapat rank sama (1,2,3,4,4,4,4,8, dst).
10. **Urutan rekomendasi**: urut M−K turun, lalu rata-rata terbobot Σ(w_j × x_ij) turun (pemutus seri, di luar ELECTRE baku).
11. **Kategori** menurut nomor urutan: 1–3 "Terbaik + bonus"; 4–10 "Bonus"; 11–13 "Evaluasi berkala"; 14 "Penguatan"; 15–18 "Pembinaan"; 19–20 "Pembinaan prioritas".
12. **Perbandingan HRD**: Selisih = Rank HRD − Rank ELECTRE; korelasi = korelasi Pearson antara kedua kolom rank.

## 7. Kriteria penerimaan
Dengan data awal, hasil harus sama dengan ini:
- c̄ ≈ 0,6387 dan d̄ ≈ 0,6878.
- Jumlah nilai 1 pada F = 212, G = 151, E = 139.
- Korelasi peringkat ≈ 0,951.
- Urutan akhir:

| Urutan | Kode | M−K | Rank ELECTRE | Rata terbobot | Rekomendasi |
|---|---|---|---|---|---|
| 1 | P9 | 19 | 1 | 4.7241 | Terbaik + bonus |
| 2 | P17 | 17 | 2 | 4.3103 | Terbaik + bonus |
| 3 | P13 | 10 | 3 | 3.6322 | Terbaik + bonus |
| 4 | P15 | 8 | 4 | 3.6552 | Bonus |
| 5 | P4 | 8 | 4 | 3.6437 | Bonus |
| 6 | P8 | 8 | 4 | 3.6207 | Bonus |
| 7 | P6 | 8 | 4 | 3.6149 | Bonus |
| 8 | P2 | 5 | 8 | 3.5345 | Bonus |
| 9 | P14 | 0 | 9 | 3.4598 | Bonus |
| 10 | P7 | 0 | 9 | 3.4483 | Bonus |
| 11 | P5 | 0 | 9 | 3.4195 | Evaluasi berkala |
| 12 | P10 | -3 | 12 | 3.4885 | Evaluasi berkala |
| 13 | P19 | -3 | 12 | 3.4253 | Evaluasi berkala |
| 14 | P1 | -6 | 14 | 3.3908 | Penguatan |
| 15 | P18 | -7 | 15 | 3.3103 | Pembinaan |
| 16 | P11 | -8 | 16 | 3.3276 | Pembinaan |
| 17 | P12 | -9 | 17 | 3.3391 | Pembinaan |
| 18 | P16 | -11 | 18 | 3.2759 | Pembinaan |
| 19 | P20 | -17 | 19 | 3.1724 | Pembinaan prioritas |
| 20 | P3 | -19 | 20 | 3.0920 | Pembinaan prioritas |
