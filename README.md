# Klasifikasi Waktu Siaran TikTok LIVE Menggunakan k-NN

Repositori ini berisi *source code*, *dataset* pengolahan, dan naskah artikel untuk proyek **Klasifikasi Waktu Siaran TikTok LIVE Menggunakan k-Nearest Neighbors (k-NN)** pada mata kuliah Sistem Pendukung Keputusan (Politeknik Negeri Banyuwangi).

## Struktur Berkas
- `Colab_kNN_TikTok_LIVE.ipynb` — *Notebook* Python/Google Colab untuk pra-pemrosesan fitur, evaluasi *Leave-One-Out Cross-Validation* (LOOCV) pada nilai `k = 1, 3, 5, 7`, dan perhitungan metrik evaluasi.
- `Pengolahan_Data_TikTok_LIVE_kNN.xlsx` — *Workbook* data 16 sesi siaran TikTok LIVE (7–28 November 2026) beserta pembentukan fitur, batas tertil (`0,303780` dan `0,417455`), label kelas (*Optimal*, *Cukup Optimal*, *Kurang Optimal*), ringkasan waktu, dan hasil LOOCV.
- `Artikel_SESSION_kNN_TikTok_LIVE_Final_Baruna.docx` — Naskah artikel ilmiah lengkap beserta sub-bab **4.6 Sintaks Kode**.

## Ringkasan Evaluasi LOOCV
Konfigurasi terbaik diperoleh pada **`k = 1`** dengan jarak *Euclidean* dan *fitting* `MinMaxScaler` di dalam setiap *fold* LOOCV:
- **Accuracy:** 68,75% (11/16 prediksi sesuai)
- **Macro Precision:** 76,67%
- **Macro Recall:** 68,89%
- **Macro F1-score:** 69,76%

## Catatan Metodologis
- Label kelas dibentuk dari skor gabungan lima fitur ternormalisasi, sehingga hasil evaluasi mencerminkan kesesuaian terhadap aturan pelabelan operasional pada 16 sesi yang memiliki *screenshot* rinci (dari 17 sesi pada ekspor harian).
- Distribusi kategori waktu belum seimbang dan belum mencakup sesi *Larut Malam* (23.00–04.59), sehingga hasilnya bersifat eksploratif.
