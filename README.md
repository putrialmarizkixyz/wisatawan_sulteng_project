# Prediksi Jumlah Perjalanan Wisatawan Nusantara
## Berdasarkan Kabupaten/Kota di Provinsi Sulawesi Tengah  
### Menggunakan Metode Regresi Linear

---

### Informasi Tugas

Mata Kuliah : Statistika & Probabilitas  
Mahasiswa : Putri Alma Rizki  
NIM : F5512520077  

---

## Deskripsi

Project ini merupakan tugas akhir mata kuliah Statistika & Probabilitas yang bertujuan untuk memprediksi jumlah perjalanan wisatawan nusantara berdasarkan kabupaten/kota tujuan di Provinsi Sulawesi Tengah menggunakan metode **Regresi Linear**. Analisis mencakup eksplorasi data, pembersihan, transformasi, pemodelan, dan evaluasi model.

---

## Dataset

Dataset yang digunakan dalam penelitian ini berasal dari Badan Pusat Statistik (BPS) Provinsi Sulawesi Tengah, yaitu data "Jumlah Perjalanan Wisatawan Nusantara Berdasarkan Kabupaten/Kota Tujuan di Provinsi Sulawesi Tengah". Data diperoleh melalui publikasi statistik resmi BPS dan kemudian dilakukan proses penggabungan, transformasi, serta pembersihan data untuk keperluan analisis dan pemodelan regresi linear.

| Atribut | Nilai |
|---|---|
| Instansi | Badan Pusat Statistik (BPS) Provinsi Sulawesi Tengah |
| Nama Dataset | Jumlah Perjalanan Wisatawan Nusantara Berdasarkan Kabupaten/Kota Tujuan di Provinsi Sulawesi Tengah |
| Sumber Data | https://sulteng.bps.go.id/id/statistics-table/2/MzE2IzI=/jumlah-perjalanan-wisatawan-nusantara-berdasarkan-kabupaten-kota-tujuan-di-provinsi-sulawesi-tengah.html |
| Cakupan Waktu | Januari 2024 – April 2026 |
| Jumlah Kabupaten/Kota | 13 |
| Total Observasi (Long Format) | 351 |
| Format Asli Data | Wide (bulan sebagai kolom) |

**Variabel utama:**
- `Kabupaten_Kota` — Nama daerah tujuan wisata
- `Tahun` — Tahun pencatatan
- `Bulan` — Nama bulan
- `Nomor_Bulan` — Representasi numerik bulan (1–12)
- `Jumlah_Wisatawan` — Jumlah perjalanan wisatawan nusantara

---

## Library yang Digunakan

```
pandas
numpy
matplotlib
seaborn
scikit-learn
scipy
openpyxl
```

---

## Cara Menjalankan

```bash
# 1. Install library yang diperlukan
pip install pandas numpy matplotlib seaborn scikit-learn scipy openpyxl

# 2. Buka Jupyter Notebook
jupyter notebook analysis.ipynb

# 3. Jalankan semua sel (Run All)
```

---

## Struktur Project

```
wisatawan_sulteng_project/
├── analysis.ipynb                    # Notebook utama analisis
├── README.md                         # Dokumentasi project
├── wisatawan_sulteng/                # File dan data pendukung analisis
├── Gabungan_1Sheet_Wisatawan_Sulteng_2024_2026.xlsx  # Dataset
└── grafik/
    ├── 01_histogram_distribusi.png
    ├── 02_boxplot_per_kabupaten.png
    ├── 03_lineplot_tren.png
    ├── 04_scatterplot_bulan.png
    ├── 05_heatmap_korelasi.png
    ├── 06_barchart_ratarata.png
    ├── 07_distribusi_per_tahun.png
    ├── 08_trend_bulanan.png
    ├── 09_scatter_actual_vs_pred.png
    ├── 10_line_actual_vs_pred.png
    ├── 11_residual_plot.png
    └── 12_error_distribution.png
```

---

## Hasil Evaluasi Model

| Metrik | Nilai |
|---|---|
| R² Score | 0.1099 |
| MAE | 144.035 |
| MSE | 102.534.922.946 |
| RMSE | 320.211 |
| Ukuran training | 280 observasi (80%) |
| Ukuran testing | 71 observasi (20%) |

---

## Kesimpulan Singkat

Model regresi linear dengan fitur Tahun, Nomor Bulan, dan Kabupaten/Kota (Label Encoding) menghasilkan nilai R² sebesar 0.1099. Hasil ini menunjukkan bahwa model masih memiliki kemampuan prediksi yang terbatas dalam menjelaskan variasi jumlah perjalanan wisatawan nusantara. Meskipun demikian, model dapat digunakan sebagai analisis awal untuk melihat pola dan tren data wisatawan di Provinsi Sulawesi Tengah, namun perlu ditingkatkan dengan metode non-linear dan penambahan fitur untuk prediksi yang lebih akurat. Kota Palu mendominasi kunjungan wisatawan, sementara tren pertumbuhan dari 2024 ke 2025 menunjukkan pemulihan sektor pariwisata Sulawesi Tengah.

---

## Referensi

Badan Pusat Statistik Provinsi Sulawesi Tengah. (2026). Jumlah Perjalanan Wisatawan Nusantara Berdasarkan Kabupaten/Kota Tujuan di Provinsi Sulawesi Tengah. Diakses dari:
https://sulteng.bps.go.id/id/statistics-table/2/MzE2IzI=/jumlah-perjalanan-wisatawan-nusantara-berdasarkan-kabupaten-kota-tujuan-di-provinsi-sulawesi-tengah.html

---