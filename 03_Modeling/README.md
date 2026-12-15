# 🤖 Bab 4 & 5 - Pemodelan & Evaluasi Klasifikasi Risiko Gangguan Tidur

Direktori ini berisi implementasi pipeline **Modeling (Bab 4)**, **Evaluation (Bab 5)**, dan **Inference (Bab 6)** sesuai metodologi CRISP-DM dan rubrik penilaian Proyek Akhir Sains Data (IF2515403), telah direvisi agar **bebas *holdout leakage***, **bebas *SMOTE-NC CV leakage***, dan **bebas *test-set peeking***.

---

## 📂 Berkas Modul & Notebook

- **`Data_Sains_Kel_2_Final.ipynb`**: Notebook komprehensif tunggal (*end-to-end*) menggabungkan Business Understanding, Data Understanding, Data Preparation, Modeling 3 Skenario (dengan 3-Fold Stratified CV), Audit Strategi Imbalanced, Evaluasi, Hyperparameter Tuning bebas leakage, Feature Importance, dan Uji Inferensi Data Baru.
- **`modeling_classification.ipynb`**: Notebook modular khusus tahap modeling dan evaluasi yang langsung memuat artefak pra-proses dari `02_Data_Preparation`.
- **`model_comparison_results.csv`**: Tabel metrik komparasi lengkap (3-Fold CV & Holdout Test) dari 9 kombinasi eksperimen ($3 \text{ Model} \times 3 \text{ Skenario}$).

---

## 🎯 3 Skenario Pemodelan & Validasi Bebas Leakage

Seluruh pemilihan model, pemilihan skenario, dan *hyperparameter tuning* dilakukan melalui **3-Fold Stratified Cross-Validation pada 80.000 data latih asli (pra-SMOTE-NC)** menggunakan **`class_weight='balanced'`** (dengan catatan praproses imputasi, Yeo-Johnson, RobustScaler, OHE, seleksi fitur, dan PCA telah di-*fit* pada 80.000 data latih asli di Bab 3; data uji holdout **20.000 sampel murni** dikunci penuh hingga evaluasi final).

1. **Skenario 1 (Pembersihan Dasar / All Features - 66 Kolom)**:
   Seluruh fitur setelah imputasi KNN/modus, transformasi Yeo-Johnson, RobustScaler, dan One-Hot Encoding 7 fitur teks.
2. **Skenario 2 (Feature Selection - 49 Kolom Terpilih)**:
   Fitur terpilih hasil seleksi statistik ANOVA (numerik) dan Chi-Square (kategorikal/biner) pada persentil 75% terbaik.
3. **Skenario 3 (Dimensionality Reduction - PCA 95% Variansi - 31 Komponen)**:
   Komponen utama ortogonal hasil Principal Component Analysis (mempertahankan 95,05% variansi train).

---

## 🧠 3 Algoritma Machine Learning (`class_weight='balanced'`)

- **Model A**: **Logistic Regression** (*Baseline Linear Model*)
- **Model B**: **Random Forest Classifier** (*Ensemble Bagging*, `n_estimators=100`, `max_depth=16`)
- **Model C**: **HistGradientBoosting Classifier** (*Ensemble Boosting / LightGBM-based*)

---

## 📊 Hasil Evaluasi Komparatif (3-Fold Stratified CV & Holdout 20.000 Sampel)

| Skenario | Model | CV Macro F1 | CV Bal. Acc | Test Accuracy | Test Bal. Acc | Test Macro F1 | Recall `Severe` | Recall `Moderate` | Waktu Fit |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Skenario 1 (All - 66)** | Logistic Regression | 0.6777 | 71.82% | 77.05% | 71.66% | 0.6780 | 74.54% | 58.55% | 2.10 s |
| Skenario 1 (All - 66) | Random Forest | 0.7368 | 73.58% | 82.70% | 73.98% | 0.7393 | 64.08% | 63.31% | 19.98 s |
| Skenario 1 (All - 66) | HistGradientBoosting | 0.7707 | 78.70% | 86.15% | 79.34% | 0.7769 | 74.66% | 69.04% | 10.06 s |
| **Skenario 2 (FS - 49)** | Logistic Regression | 0.6776 | 71.83% | 77.17% | 71.94% | 0.6804 | 75.28% | 58.80% | 1.62 s |
| Skenario 2 (FS - 49) | Random Forest | 0.7456 | 74.55% | 83.59% | 74.98% | 0.7485 | 64.70% | 65.06% | 17.48 s |
| **Skenario 2 (FS - 49)** | **HistGradientBoosting (Best CV)** | **0.7716** | **78.91%** | **85.87%** | **79.09%** | **0.7717** | **74.91%** | **68.49%** | **7.04 s** |
| **Skenario 3 (PCA - 31)** | Logistic Regression | 0.6552 | 69.87% | 75.86% | 70.05% | 0.6598 | 74.42% | 54.34% | 1.95 s |
| Skenario 3 (PCA - 31) | Random Forest | 0.6789 | 67.39% | 78.06% | 67.84% | 0.6813 | 59.04% | 52.23% | 6.24 s |
| Skenario 3 (PCA - 31) | HistGradientBoosting | 0.6870 | 70.81% | 78.50% | 70.94% | 0.6863 | 69.50% | 55.66% | 11.95 s |

### 🔬 Audit Strategi Penanganan Imbalanced (HGB — Skenario 2, 49 Fitur)

| Strategi | Baris Train | Test Accuracy | Test Bal. Acc | Test Macro F1 | Recall `Severe` | Recall `Moderate` | Waktu Fit |
|---|---:|---:|---:|---:|---:|---:|---:|
| 1. Tanpa Penyeimbangan (`class_weight=None`) | 80.000 | 87.93% | 75.83% | 0.7781 | 66.42% | 55.12% | 4.48 s |
| 2. Resampling SMOTE-NC (Artefak Balanced) | 173.300 | 85.55% | 77.12% | 0.7590 | 72.45% | 62.29% | 11.05 s |
| **3. `class_weight='balanced'` (Terpilih)** | **80.000** | **85.87%** | **79.09%** | **0.7717** | **74.91%** | **68.49%** | **7.04 s** |

> **Catatan Audit:** Meskipun strategi *Tanpa Penyeimbangan* memiliki Test Macro F1 sedikit lebih tinggi (`0.7781`), keunggulan tersebut hanya berasal dari kelas mayoritas (`Healthy` F1 `0.9494`, `Mild` F1 `0.8496`), sementara **melewatkan 44,9% kasus `Moderate` (Recall `55.12%`, F1 `0.5903`) dan 33,6% kasus `Severe` (Recall `66.42%`, F1 `0.7229`)**. Model final `class_weight='balanced'` justru unggul pada **F1 kedua kelas berisiko** (`Moderate` F1 `0.5996`, `Severe` F1 `0.7376`) serta menaikkan Recall `Moderate` **+13,31%** dan Recall `Severe` **+7,75%**, sehingga jauh lebih sesuai untuk tujuan deteksi dini preventif di Bab 1.

### 🏆 Kesimpulan Model Final (Setelah Hyperparameter Tuning Bebas SMOTE-NC & Holdout Leakage)
- **Model Terpilih (by 3-Fold CV)**: **HistGradientBoosting (`class_weight='balanced'`) pada Skenario 2 (49 fitur)**.
- **Hasil Tuning (`RandomizedSearchCV`, 3-Fold CV pada penuh 80.000 train asli)**:
  - Parameter optimal: `max_iter=200`, `learning_rate=0.08`, `max_leaf_nodes=45`, `min_samples_leaf=20`, `l2_regularization=0.5`.
  - Performa meningkat pada **CV Macro F1** (`0.7716` → **`0.7729`**), **Test Accuracy** (`85.87%` → **`86.02%`**), dan **Test Macro F1** (`0.7717` → **`0.7742`**; F1 `Severe` **0.7376**, F1 `Moderate` **0.5996**).
  - **Trade-off Jujur**: **Balanced Accuracy** (`79.09%` → `79.00%`) dan **Recall `Severe`** (`74.91%` → `74.17%`) turun tipis karena objektif optimasi adalah `f1_macro` menyeluruh (Precision `Severe` naik ke `73.36%`).
- **Top 5 Fitur Paling Berpengaruh (Permutation Importance pada 5.000 sampel holdout)**:
  1. `sleep_duration_hrs` (`0.1198`)
  2. `bmi` (`0.1191`)
  3. `mental_health_condition_Healthy` (`0.1051`)
  4. `sleep_latency_mins` (`0.0786`)
  5. `cognitive_performance_score` (`0.0605`)
