# Prediksi Jumlah Perjalanan Wisatawan Nusantara
## Berdasarkan Kabupaten/Kota di Provinsi Sulawesi Tengah  
### Menggunakan Metode Regresi Linear

---

## Deskripsi

Project ini merupakan tugas akhir mata kuliah Statistika & Probabilitas yang bertujuan untuk memprediksi jumlah perjalanan wisatawan nusantara berdasarkan kabupaten/kota tujuan di Provinsi Sulawesi Tengah menggunakan metode **Regresi Linear**. Analisis mencakup eksplorasi data, pembersihan, transformasi, pemodelan, dan evaluasi model.

---

## Dataset

| Atribut | Nilai |
|---|---|
| Sumber | Data resmi gabungan 2024–2026 |
| Cakupan waktu | Januari 2024 – April 2026 |
| Jumlah kabupaten/kota | 13 |
| Total observasi (long format) | 351 |
| Format asli | Wide (bulan sebagai kolom) |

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
python-docx
```

---

## Cara Menjalankan

```bash
# 1. Install dependensi
pip install -r requirements.txt

# 2. Salin file Excel ke folder project
cp "Gabungan_1Sheet_Wisatawan_Sulteng_2024_2026.xlsx" wisatawan_sulteng/

# 3. Masuk ke folder project
cd wisatawan_sulteng

# 4. Buka Jupyter Notebook
jupyter notebook analysis.ipynb

# 5. Jalankan semua sel (Run All)
```

---

## Struktur Project

```
wisatawan_sulteng/
├── analysis.ipynb                    # Notebook utama analisis
├── README.md                         # Dokumentasi project
├── requirements.txt                  # Daftar library
├── CARA_PENGGUNAAN.txt               # Panduan penggunaan
├── Laporan_Regresi_Wisatawan_Sulteng.docx  # Laporan ilmiah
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

Model regresi linear dengan fitur Tahun, Nomor Bulan, dan Kabupaten/Kota (label encoded) menghasilkan R² = 0.1099. Model ini memberikan gambaran awal tren pertumbuhan wisatawan, namun perlu ditingkatkan dengan metode non-linear dan penambahan fitur untuk prediksi yang lebih akurat. Kota Palu mendominasi kunjungan wisatawan, sementara tren pertumbuhan dari 2024 ke 2025 menunjukkan pemulihan sektor pariwisata Sulawesi Tengah.

---

*Mata Kuliah: Statistika & Probabilitas*
