# Replikasi dan Analisis Sensitivitas Model Optimasi Lot Pemesanan Menggunakan Algoritma Wagner-Whitin

## Deskripsi Proyek

Proyek ini merupakan tugas akhir mata kuliah Teknik Optimasi, Program Studi S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya.

Penelitian ini berfokus pada replikasi dan analisis sensitivitas model optimasi lot pemesanan menggunakan algoritma Wagner-Whitin dengan mempertimbangkan potongan harga pembelian (*all-unit discount*) dan batasan kapasitas gudang.

Implementasi dilakukan menggunakan bahasa pemrograman Python dengan pendekatan Dynamic Programming.

## Identitas Kelompok

| Nama | NIM |
|---|---|
| Celine Nurhidayah Santoso | 24031554033 |
| Dewanggi Erchinta Dwi Putri | 24031554034 |
| Dessy Saputri | 24031554190 |

Kelas: 2024D

Program Studi S1 Sains Data  
Fakultas Matematika dan Ilmu Pengetahuan Alam  
Universitas Negeri Surabaya  
2026

Dosen Pengampu: Moh. Khoridatul Huda, S.Pd., M.Si., Ph.D.

## Tujuan Proyek

1. Menerapkan algoritma Wagner-Whitin untuk menentukan solusi optimal lot pemesanan.
2. Melakukan replikasi dan validasi hasil perhitungan berdasarkan artikel acuan.
3. Menganalisis pengaruh perubahan biaya pemesanan dan biaya penyimpanan terhadap hasil optimasi.
4. Menganalisis pengaruh perubahan kapasitas gudang terhadap kelayakan solusi dan total biaya persediaan.

## Metode dan Teknologi

- Algoritma: Wagner-Whitin
- Pendekatan: Dynamic Programming
- Bahasa pemrograman: Python
- Platform: Google Colab
- Library: NumPy, Pandas, Matplotlib

## Parameter Model

| Parameter | Nilai |
|---|---:|
| Jumlah periode | 12 periode |
| Total permintaan | 450 unit |
| Biaya pemesanan | Rp5.000 |
| Biaya penyimpanan | 1% |
| Kapasitas gudang | 250 unit |
| Harga pembelian tingkat 1 | Rp10.000/unit |
| Harga pembelian tingkat 2 | Rp9.500/unit |
| Harga pembelian tingkat 3 | Rp9.000/unit |

## Hasil Implementasi

Hasil optimasi menggunakan algoritma Wagner-Whitin menghasilkan tiga kali pemesanan optimal:

| Periode Pemesanan | Periode Pemenuhan | Jumlah Pesanan |
|---|---|---:|
| 1 | 1–1 | 8 unit |
| 2 | 2–8 | 238 unit |
| 9 | 9–12 | 204 unit |

Total biaya persediaan optimal yang diperoleh adalah **Rp4.152.740**, dengan rincian:

- Biaya pembelian: Rp4.058.000
- Biaya penyimpanan: Rp79.740
- Biaya pemesanan: Rp15.000

## Analisis Sensitivitas

Pengujian sensitivitas dilakukan terhadap empat kelompok skenario:

1. Perubahan biaya pemesanan.
2. Perubahan biaya penyimpanan.
3. Kombinasi perubahan biaya pemesanan dan biaya penyimpanan.
4. Perubahan kapasitas maksimum gudang.

Pengujian dilakukan untuk mengamati perubahan total biaya persediaan, frekuensi pemesanan, keputusan lot pemesanan, dan kelayakan solusi.

## Struktur Repository

- `kode/`: Notebook dan kode implementasi Python.
- `laporan/`: Laporan akhir proyek.
- `referensi/`: Artikel acuan dan informasi referensi.
- `hasil/`: Grafik dan visualisasi hasil analisis.

## Cara Menjalankan Program

1. Buka folder `kode/`.
2. Pilih file `proyek_wagner_whitin.ipynb`.
3. Buka notebook menggunakan Google Colab atau Jupyter Notebook.
4. Jalankan seluruh sel kode secara berurutan.

## Artikel Acuan

Utama, D. M. (2017). Model penentuan lot pemesanan dengan mempertimbangkan unit diskon dan batasan kapasitas gudang dengan program dinamis. *Jurnal Teknik Industri, 18*(1), 94–102.

https://doi.org/10.22219/JTIUMM.Vol18.No1.94-102
