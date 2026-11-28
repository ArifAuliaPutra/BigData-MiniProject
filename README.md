# Big Data Mini Project – Video Game Sales Prediction

## Deskripsi Proyek

Proyek ini merupakan Mini Project UTS dan UAS mata kuliah Big Data
yang membandingkan tiga algoritma Machine Learning untuk memprediksi
penjualan global video game menggunakan Apache Spark MLlib.

## Tujuan Penelitian

- Membangun pipeline pengolahan data menggunakan Apache Spark.
- Membandingkan performa tiga algoritma regresi.
- Mengevaluasi akurasi model dan waktu komputasi.
- Menganalisis skalabilitas pemrosesan data.

## Algoritma

1. Linear Regression
2. Decision Tree Regression
3. Random Forest Regression

## Dataset

- Nama: Video Game Sales
- Pengunggah: Anand Shaw
- Sumber: Kaggle
- Jumlah baris: 16.598
- Jumlah kolom: 11
- Format: CSV
- Target: Global_Sales

**Sumber asli dataset:**
https://www.kaggle.com/datasets/anandshaw2001/video-game-sales

## Teknologi yang Digunakan

- Google Colab
- Python
- Apache Spark / PySpark 4.0.1
- Spark MLlib
- Pandas
- Scikit-learn
- Matplotlib
- Apache Parquet

## Pipeline Pengolahan Data

- Data Acquisition
- Bronze Layer
- Data Profiling dan EDA
- Data Cleaning
- Silver Layer
- Quarantine Layer
- Gold Layer
- Feature Engineering
- Model Training
- Hyperparameter Tuning
- Model Evaluation
- Performance Benchmarking

## Metrik Evaluasi

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-Squared (R²)
- Training Time
- Standard Deviation

## Struktur Repository

| File | Keterangan |
|---|---|
| MiniProjectBD.ipynb | Notebook eksperimen UTS dan UAS |
| vgsales.csv | Dataset penelitian |
| README.md | Dokumentasi proyek |

## Cara Menjalankan Program

1. Buka file MiniProjectBD.ipynb menggunakan Google Colab.
2. Gunakan runtime CPU.
3. Pilih Runtime > Run all.
4. Dataset akan diunduh secara otomatis.
5. Tunggu hingga seluruh eksperimen selesai.

Program tidak memerlukan koneksi Google Drive.

Mekanisme akuisisi dataset:

1. Memeriksa dataset yang tersedia di storage Colab.
2. Mengunduh dataset dari GitHub.
3. Jika gagal, mengunduh dataset dari Kaggle.
4. Jika keduanya gagal, melakukan upload manual.

Validasi SHA-256 digunakan untuk memastikan dataset yang digunakan
sama dengan dataset eksperimen UTS.

Waktu komputasi dapat berbeda tergantung sumber daya runtime Colab.

## Jalankan di Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ArifAuliaPutra/BigData-MiniProjectUAS/blob/main/MiniProjectBD.ipynb)

## Informasi Akademik

- Mata Kuliah: Big Data
- Kelas: U6
- Kelompok: 01
- Program Studi: Teknologi Informasi
- Universitas: UIN Ar-Raniry Banda Aceh
- Tahun Akademik: 2026/2027
