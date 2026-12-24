# UAS Teknik Optimasi – Kelompok 06

## Optimasi Komposisi Gizi Menu Makan Bergizi Gratis Siswa Sekolah Dasar dengan Metode Simpleks

Repository ini berisi hasil revisi Ujian Akhir Semester (UAS) mata kuliah **Teknik Optimasi**, yang mencakup laporan, implementasi Python, serta dokumentasi hasil perhitungan optimasi menggunakan metode Linear Programming.

Penelitian ini membahas penentuan komposisi bahan makanan untuk menu Makan Bergizi Gratis (MBG) bagi siswa sekolah dasar dengan tujuan memperoleh biaya minimum tanpa mengabaikan kebutuhan gizi dan batas anggaran.

## Identitas Kelompok

**Kelompok 06 – Kelas 2023C**  
Program Studi Sains Data  
Fakultas Matematika dan Ilmu Pengetahuan Alam  
Universitas Negeri Surabaya

| Nama | NIM |
|---|---|
| Shafira Nabila Noer Poerwanto | 23031554011 |
| Muhammad Rif'at Syarief | 23031554053 |
| Novia Djoend Lestari | 23031554220 |

## Deskripsi Permasalahan

Permasalahan yang dikaji adalah optimasi lima kombinasi menu MBG (K1–K5). Setiap kombinasi dimodelkan sebagai permasalahan Linear Programming untuk menentukan berat bahan makanan dalam gram per porsi dengan biaya minimum.

Model optimasi menggunakan:
- 5 kombinasi menu (K1–K5).
- 5 variabel keputusan berupa berat bahan makanan.
- 11 kendala minimum kandungan gizi.
- 1 kendala batas anggaran maksimal Rp10.000 per porsi.
- Kendala nonnegativitas variabel keputusan.

Penyelesaian dilakukan menggunakan dua pendekatan:

1. **Simpleks Dual HiGHS (Persamaan 2)** menggunakan `scipy.optimize.linprog` dengan metode `highs-ds`.
2. **Simpleks Primal Big M (Persamaan 7)** menggunakan implementasi algoritma Big M dengan penalti M secara simbolik.

## Metode dan Teknologi

- Linear Programming (LP)
- Simpleks Dual HiGHS
- Simpleks Primal Big M
- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Jupyter Notebook

## Struktur Repository

```text
UAS-Teknik-Optimasi-Kelompok-06/
│
├── UAS_TO_Kelompok06.pdf
│
├── UAS_TO_Kelompok06.ipynb
│
├── UAS_TO_Kelompok06.tex
│
├── Tabel/
│   ├── 01_Perbandingan_Persamaan_2_dan_7.csv
│   ├── 02_Takaran_25_Bahan.csv
│   ├── 03_Uji_Kelayakan.csv
│   ├── 04_Jumlah_Iterasi.csv
│   └── 05_Riwayat_Pivot.csv
│
└── README.md
```

## Penjelasan File

### 1. Laporan PDF

`UAS_TO_Kelompok06.pdf`

Berisi laporan hasil kajian yang mencakup formulasi model matematis, fungsi tujuan, kendala, penyelesaian menggunakan metode Simpleks, perhitungan pivot, perbandingan hasil, analisis sensitivitas, simulasi, dan kesimpulan.

### 2. Notebook Python

`UAS_TO_Kelompok06.ipynb`

Berisi implementasi dan proses perhitungan optimasi, meliputi:

- Pendefinisian parameter dan variabel keputusan.
- Penyusunan fungsi tujuan dan kendala.
- Penyelesaian menggunakan Simpleks Dual HiGHS.
- Penyelesaian menggunakan Simpleks Primal Big M.
- Pemeriksaan kelayakan dan variabel artifisial.
- Perbandingan hasil kedua metode.
- Perhitungan harga bayangan (*shadow price*) dan *reduced cost*.
- Simulasi perubahan batas porsi dan target gizi.
- Pengujian perubahan koefisien kandungan gizi bahan pangan.

### 3. Source LaTeX

`UAS_TO_Kelompok06.tex`

Merupakan file sumber LaTeX yang digunakan dalam penyusunan laporan PDF.

### 4. Hasil Perhitungan

Folder `Tabel/` berisi dokumentasi hasil optimasi dalam format CSV.

| File | Keterangan |
|---|---|
| `01_Perbandingan_Persamaan_2_dan_7.csv` | Perbandingan hasil optimasi kedua metode. |
| `02_Takaran_25_Bahan.csv` | Rincian takaran 25 bahan dari lima kombinasi menu. |
| `03_Uji_Kelayakan.csv` | Pemeriksaan pemenuhan kendala gizi dan anggaran. |
| `04_Jumlah_Iterasi.csv` | Perbandingan jumlah iterasi dan pivot. |
| `05_Riwayat_Pivot.csv` | Dokumentasi proses pertukaran basis pada metode Big M. |

## Cara Menjalankan Program

Program dapat dijalankan menggunakan Google Colab atau Jupyter Notebook.

**1. Install library**

```bash
pip install numpy pandas scipy matplotlib jupyter
```

**2. Buka notebook**

Gunakan file `UAS_TO_Kelompok06.ipynb` melalui Google Colab atau Jupyter Notebook.

**3. Jalankan program**

Jalankan seluruh cell secara berurutan dari awal hingga akhir.

Notebook telah memuat data dan parameter model sehingga tidak memerlukan dataset eksternal maupun akses Google Drive.

**4. Periksa hasil**

Hasil perhitungan ditampilkan dalam bentuk tabel dan visualisasi, meliputi biaya minimum, takaran bahan makanan, kelayakan kendala, harga bayangan, serta riwayat pivot.

## Hasil Optimasi

Berdasarkan hasil perhitungan, diperoleh biaya minimum untuk masing-masing kombinasi menu sebagai berikut:

| Kombinasi Menu | Biaya Minimum |
|---|---:|
| K1 | Rp5.947,22 |
| K2 | Rp6.577,22 |
| K3 | Rp7.577,35 |
| K4 | Rp6.696,92 |
| K5 | Rp8.113,74 |

Hasil pengujian menunjukkan bahwa:

- Kedua metode menghasilkan biaya dan takaran bahan yang sama dalam toleransi absolut \(10^{-7}\).
- Seluruh variabel artifisial pada solusi akhir Big M bernilai nol.
- Seluruh kendala gizi terpenuhi pada kelima kombinasi menu.
- Kendala kalsium dan vitamin A aktif pada seluruh kombinasi menu.
- Batas anggaran Rp10.000 tidak menjadi kendala aktif pada solusi dasar.

Kombinasi menu K1 menghasilkan biaya minimum terendah sebesar **Rp5.947,22 per porsi**.

## Kesimpulan

Penerapan Linear Programming dapat digunakan untuk menentukan komposisi bahan makanan dengan biaya minimum berdasarkan kebutuhan gizi dan batas anggaran.

Hasil penyelesaian menggunakan Simpleks Dual HiGHS dan Simpleks Primal Big M menunjukkan kesesuaian solusi pada kelima kombinasi menu. Selain itu, dilakukan pengujian kelayakan, analisis sensitivitas, serta simulasi untuk memahami pengaruh perubahan parameter terhadap hasil optimasi.

## Referensi

Bahri, S., Wibowo, V. R., Nisa, A. K., Razaqi, A., Khairunnisa, M., Zulkarman, R., & Hibatullah, A. N. (2025). Pemodelan matematika penentuan komposisi gizi menu Makan Bergizi Gratis untuk siswa sekolah dasar dengan metode simpleks. *Mandalika Mathematics and Education Journal, 7*(4), 1828–1839.

https://doi.org/10.29303/jm.v7i4.10667

---

**Kelompok 06 | Teknik Optimasi | Kelas 2023C**  
**Program Studi Sains Data – Universitas Negeri Surabaya**
