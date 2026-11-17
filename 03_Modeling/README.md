# 🤖 Bab 4 & 5 - Pemodelan & Evaluasi Klasifikasi Risiko Gangguan Tidur

Direktori ini berisi implementasi pipeline **Modeling (Bab 4)**, **Evaluation (Bab 5)**, dan **Inference (Bab 6)** sesuai metodologi CRISP-DM dan rubrik penilaian Proyek Akhir Sains Data (IF2515403).

---

## 📂 Berkas Modul & Notebook

- **`Data_Sains_Kel_2_Final.ipynb`**: Notebook komprehensif tunggal (end-to-end) menggabungkan Business Understanding, Data Understanding, Data Preparation, Modeling 3 Skenario, Evaluasi, Hyperparameter Tuning, Feature Importance, dan Uji Inferensi Data Baru sesuai format template resmi.
- **`modeling_classification.ipynb`**: Notebook modular khusus tahap modeling dan evaluasi yang langsung memuat artefak pra-proses dari `02_Data_Preparation`.
- **`model_comparison_results.csv`**: Tabel metrik komparasi lengkap dari 9 kombinasi eksperimen ($3 \text{ Model} \times 3 \text{ Skenario}$).

---

## 🎯 3 Skenario Pemodelan (Sesuai Panduan & Rubrik)

1. **Skenario 1 (Pembersihan Dasar / All Features - 66 Kolom)**:
   Menggunakan seluruh fitur setelah One Hot Encoding 7 fitur teks, transformasi Yeo-Johnson, dan RobustScaler.
2. **Skenario 2 (Feature Selection - 49 Kolom Terpilih)**:
   Menggunakan fitur terpilih hasil seleksi statistik ANOVA (numerik) dan Chi-Square (kategorikal/biner) pada persentil 75% terbaik.
3. **Skenario 3 (Dimensionality Reduction - PCA 95% Variansi - 31 Komponen)**:
   Menggunakan komponen utama ortogonal hasil Principal Component Analysis.

---

## 🧠 3 Algoritma Machine Learning

- **Model A**: **Logistic Regression** (Baseline Linear Model)
- **Model B**: **Random Forest Classifier** (Ensemble Bagging)
- **Model C**: **HistGradientBoosting Classifier** (Ensemble Boosting / LightGBM-based)

---

## 📊 Hasil Evaluasi Komparatif (Data Uji Holdout 20.000 Sampel)

| Skenario | Model | Accuracy | Balanced Accuracy | Macro F1-Score | Macro Precision | Macro Recall | Recall (Severe) | Waktu Training |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| **Skenario 1 (All Features - 66)** | Logistic Regression | 76.95% | 70.79% | 0.6756 | 0.6539 | 0.7079 | 72.69% | 3.68 s |
| Skenario 1 (All Features - 66) | Random Forest | 81.10% | 73.23% | 0.7173 | 0.7080 | 0.7323 | 66.67% | 38.30 s |
| Skenario 1 (All Features - 66) | HistGradientBoosting | 85.53% | 76.75% | 0.7565 | 0.7476 | 0.7675 | 71.09% | 6.18 s |
| **Skenario 2 (Feature Selection - 49)** | Logistic Regression | 76.93% | 70.75% | 0.6742 | 0.6521 | 0.7075 | 72.45% | 4.38 s |
| Skenario 2 (Feature Selection - 49) | Random Forest | 81.94% | 74.64% | 0.7295 | 0.7187 | 0.7464 | 69.00% | 33.32 s |
| **Skenario 2 (Feature Selection - 49)** | **HistGradientBoosting (Best)** | **85.55%** | **77.12%** | **0.7590** | **0.7491** | **0.7712** | **72.45%** | **4.52 s** |
| **Skenario 3 (PCA 95% - 31)** | Logistic Regression | 75.88% | 69.91% | 0.6618 | 0.6373 | 0.6991 | 73.92% | 0.96 s |
| Skenario 3 (PCA 95% - 31) | Random Forest | 76.60% | 68.99% | 0.6686 | 0.6536 | 0.6899 | 66.54% | 8.43 s |
| Skenario 3 (PCA 95% - 31) | HistGradientBoosting | 78.10% | 70.67% | 0.6819 | 0.6634 | 0.7067 | 70.97% | 3.13 s |

### 🏆 Kesimpulan Model Terbaik:
- **HistGradientBoosting pada Skenario 2** adalah kombinasi terbaik dengan akurasi **85.55%** dan Macro F1 **0.7590**.
- **Skenario 3 (PCA)** menurunkan performa pada seluruh model karena variansi ortogonal tidak mempertahankan batas pemisah non-linear antarkelas seefektif ANOVA + Chi-Square.
- **Top 5 Fitur Paling Berpengaruh (Permutation Importance)**:
  1. `mental_health_condition` (Kondisi kesehatan mental: Healthy vs Anxiety/Depression)
  2. `bmi` (Indeks massa tubuh - risiko apnea tidur)
  3. `sleep_duration_hrs` (Durasi tidur harian)
  4. `cognitive_performance_score` (Skor performa kognitif)
  5. `wake_episodes_per_night` (Frekuensi terbangun di malam hari)
