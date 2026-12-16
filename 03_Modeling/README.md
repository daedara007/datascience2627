# 🤖 Bab 4 & 5 - Pemodelan, Evaluasi & Hasil Asistensi Klasifikasi Risiko Gangguan Tidur

Direktori ini berisi implementasi lengkap tahap **Modeling (Bab 4)**, **Evaluation (Bab 5)**, **Tindak Lanjut Asistensi** (*balancing* train & test, *save/load* model, pengujian 5 pasien baru, serta audit *Feature Importance* & *What-If*), dan **Inference (Bab 6)** sesuai metodologi CRISP-DM untuk Proyek Akhir Sains Data (IF2515403).

---

## 🌿 Konteks Branch & Perubahan (Untuk Anggota Kelompok)

Agar seluruh anggota kelompok paham posisi masing-masing branch sebelum finalisasi laporan:

| Branch | Basis & Isi Utama | Status Data Prep | Catatan |
|---|---|---|---|
| `feature/modeling` | Baseline modeling 3 skenario × 3 model + tuning (`commit 708ae79`), perbaikan bug sintaks & eksekusi bersih. | **Tidak diubah** (Cell 0–74 identik) | Baseline sebelum masukan asistensi. |
| **`feature/modeling-asistensi`** *(branch ini)* | Berangkat langsung dari `feature/modeling` lalu menambahkan **seluruh masukan asistensi** (Test Balanced SMOTE-NC, Save/Load model, Uji 5 Data Baru + Audit Feature Importance & What-If, dan Perbandingan Train Asli vs Train SMOTE-NC vs `class_weight='balanced'`). | **Tidak diubah** (Cell 0–74 100% identik dengan `708ae79`) | **Semua sel sudah dieksekusi & terverifikasi `0` error.** Siap dijadikan sumber tabel, grafik, dan angka laporan akhir. |
| `fix/modeling-revision` | Branch revisi terpisah untuk eksperimen *clean CV* tanpa *SMOTE-before-CV leakage*. | Terpisah | Catatan metodologi perbedaannya dijelaskan di bagian Audit Kritis di bawah. |

---

## 📂 Berkas Modul, Notebook & Artefak

| Berkas | Deskripsi |
|---|---|
| `Data_Sains_Kel_2_Final.ipynb` | Notebook komprehensif *end-to-end* (**102 sel**, seluruh output terisi & `0` error): Business Understanding, Data Understanding, Data Preparation (Cell 0–74 utuh), Modeling 3 Skenario + Tuning (Cell 77–92), **Test Asli vs Balanced** (Cell 93–94), **Save & Load Model** (Cell 95–96), **Uji 5 Pasien Baru + Audit Feature Importance & What-If** (Cell 97–98), **Train Asli vs Train Balanced** (Cell 99–100), dan **Kesimpulan Akhir** (Cell 101). |
| `modeling_classification.ipynb` | Notebook modular khusus Bab 4–6 (**29 sel**, disinkronkan identik dengan Cell 75–101 `Data_Sains_Kel_2_Final.ipynb`). |
| `best_model_hgb_s2.joblib` | Bundel model terbaik hasil pipeline SMOTE-NC (`HistGradientBoostingClassifier Tuned` Skenario 2, **4,51 MB**) lengkap bersama `pre_smote`, `encoder`, `selected_indices`, dan `selected_features` untuk prediksi langsung dari data mentah. |
| `model_comparison_results.csv` | Komparasi 9 model baseline ($3 \text{ Model} \times 3 \text{ Skenario}$) pada Test Asli (20.000). |
| `test_imbalanced_vs_balanced_comparison.csv` | Komparasi 10 eksperimen (9 baseline + HGB Tuned) pada **Test Asli (20.000)** vs **Test Balanced SMOTE-NC (43.324)**. |
| `train_original_vs_balanced_comparison.csv` | Komparasi *apple-to-apple* **Train Asli (80.000)** vs **Train Balanced SMOTE-NC (173.300)** vs **`Train Asli + class_weight='balanced'`** pada Skenario 2 (49 fitur). |

> **Catatan Penting saat Load Model**: Modul `knn_imputation.py` (di root repositori) **wajib di-import** sebelum memanggil `joblib.load('best_model_hgb_s2.joblib')` karena class kustom `ScaledKNNImputer` tersimpan di dalam pipeline `pre_smote`.

---

## 🎯 Ringkasan 3 Skenario & 3 Algoritma Utama

1. **Skenario 1 (All Features - 66 Kolom)**: Seluruh fitur hasil One-Hot Encoding (7 fitur teks), Yeo-Johnson, dan RobustScaler.
2. **Skenario 2 (Feature Selection - 49 Kolom Terpilih)** *(Terbaik)*: Fitur terpilih hasil seleksi ANOVA (numerik) + Chi-Square (kategorikal/biner) persentil 75%.
3. **Skenario 3 (PCA 95% Variansi - 31 Komponen)**: Reduksi dimensi ortogonal berbasis Principal Component Analysis.

Algoritma yang dibandingkan pada setiap skenario:
- **Model A**: `LogisticRegression` (Linear Baseline)
- **Model B**: `RandomForestClassifier` (Bagging Ensemble, `max_depth=16`)
- **Model C**: `HistGradientBoostingClassifier` (Boosting Ensemble) + *Hyperparameter Tuning* (`RandomizedSearchCV` pada Skenario 2: `max_iter=200`, `learning_rate=0.1`, `max_leaf_nodes=31`, `min_samples_leaf=20`, `l2_regularization=0.5`).

---

## 📊 Rekap Hasil Tindak Lanjut Asistensi (Siap Pakai untuk Laporan Akhir)

### 1. Perbandingan Test Asli (*Imbalanced*, 20.000) vs Test Balanced (*SMOTE-NC Terpisah*, 43.324)
*(Cell 93–94 `Data_Sains_Kel_2_Final.ipynb` / `test_imbalanced_vs_balanced_comparison.csv`)*

SMOTE-NC pada data uji diterapkan **terpisah hanya pada `X_test_ready`** (memakai parameter preprocessing dari train, **tanpa *train-to-test leakage***) sehingga setiap kelas uji berjumlah `10.831` baris (`43.324` total).

| Skenario | Model (Train SMOTE-NC) | Acc (Test Asli) | Acc (Test Bal) | Δ Acc | Macro F1 (Asli) | Macro F1 (Bal) | Δ Macro F1 | Recall Severe (Asli) | Recall Severe (Bal) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Skenario 1 (All - 66) | Logistic Regression | 76,95% | 74,65% | -2,29% | 0,6756 | 0,7479 | +0,0722 | 72,69% | 77,13% |
| Skenario 1 (All - 66) | Random Forest | 81,10% | 77,51% | -3,59% | 0,7173 | 0,7770 | +0,0597 | 66,67% | 74,71% |
| Skenario 1 (All - 66) | HistGradientBoosting | 85,53% | 80,98% | -4,55% | 0,7565 | 0,8105 | +0,0540 | 71,09% | 78,28% |
| Skenario 2 (FS - 49) | Logistic Regression | 76,93% | 74,57% | -2,35% | 0,6742 | 0,7470 | +0,0728 | 72,45% | 77,34% |
| Skenario 2 (FS - 49) | Random Forest | 81,94% | 78,01% | -3,93% | 0,7295 | 0,7819 | +0,0524 | 69,00% | 75,29% |
| Skenario 2 (FS - 49) | HistGradientBoosting (Base) | 85,55% | 80,96% | -4,59% | 0,7590 | 0,8103 | +0,0514 | 72,45% | 78,33% |
| **Skenario 2 (FS - 49)** | **HistGradientBoosting (Tuned)** | **86,43%** | **81,39%** | **-5,04%** | **0,7617** | **0,8144** | **+0,0527** | **70,73%** | **77,43%** |
| Skenario 3 (PCA - 31) | Logistic Regression | 75,88% | 73,50% | -2,38% | 0,6618 | 0,7358 | +0,0740 | 73,92% | 78,00% |
| Skenario 3 (PCA - 31) | Random Forest | 76,60% | 73,61% | -2,99% | 0,6686 | 0,7379 | +0,0694 | 66,54% | 74,39% |
| Skenario 3 (PCA - 31) | HistGradientBoosting | 78,10% | 75,09% | -3,01% | 0,6819 | 0,7520 | +0,0701 | 70,97% | 77,00% |

**Inti Temuan**: Pada seluruh 10 eksperimen, saat test diseimbangkan **Accuracy turun** (`-2,29%` s.d. `-5,04%`) karena proporsi kelas sulit (`Moderate` & `Severe`) naik menjadi 25% per kelas, sedangkan **Macro F1 & Recall Severe naik signifikan** (`+0,0514` s.d. `+0,0740`).

---

### 2. Perbandingan Train Asli (*Imbalanced*, 80.000) vs Train Balanced (*SMOTE-NC*, 173.300) vs `class_weight='balanced'`
*(Cell 99–100 `Data_Sains_Kel_2_Final.ipynb` / `train_original_vs_balanced_comparison.csv` — Skenario 2, 49 Fitur)*

| Data Latih | Model | Acc (Test Asli) | Macro F1 (Test Asli) | Rec Moderate (Asli) | Rec Severe (Asli) | Acc (Test Bal) | Macro F1 (Test Bal) |
|---|---|---:|---:|---:|---:|---:|---:|
| Train Asli (Imbalanced) | Logistic Regression | 80,13% | 0,6855 | 40,30% | 58,18% | 65,85% | 0,6544 |
| Train Balanced (SMOTE-NC) | Logistic Regression | 76,93% | 0,6742 | 56,51% | 72,45% | 74,57% | 0,7470 |
| Train Asli (Imbalanced) | Random Forest | 84,86% | 0,7288 | 41,02% | 59,16% | 68,14% | 0,6738 |
| Train Balanced (SMOTE-NC) | Random Forest | 81,94% | 0,7295 | 64,10% | 69,00% | 78,01% | 0,7819 |
| Train Asli (Imbalanced) | HistGradientBoosting (Base) | 87,93% | 0,7781 | 55,12% | 66,42% | 72,66% | 0,7218 |
| Train Balanced (SMOTE-NC) | HistGradientBoosting (Base) | 85,55% | 0,7590 | 62,29% | 72,45% | 80,96% | 0,8103 |
| **Train Asli (Imbalanced)** | **HistGradientBoosting (Tuned)** | **88,20%** | **0,7823** | 56,63% | 66,30% | 73,24% | 0,7280 |
| **Train Asli + `class_weight='balanced'`** | **HistGradientBoosting (Tuned)** | 85,99% | 0,7720 | **68,92%** | **73,31%** | 77,28% | 0,7726 |
| **Train Balanced (SMOTE-NC)** | **HistGradientBoosting (Tuned)** | 86,43% | 0,7617 | 60,06% | 70,73% | **81,39%** | **0,8144** |

**Inti Temuan**:
- **Train Asli** unggul di metrik agregat Test Asli (`Acc 88,20%`, `Macro F1 0,7823`), tetapi paling lemah menangkap kelas minoritas (`Recall Severe 66,30%`, `Recall Moderate 56,63%`).
- **Train SMOTE-NC** konsisten meningkatkan sensitivitas minoritas pada semua arsitektur (`Δ Recall Severe` `+4,43%` s.d. `+14,27%`) dan unggul jauh pada Test Balanced (`Macro F1 0,8144`).
- **`Train Asli + class_weight='balanced'`** menawarkan kompromi terbaik untuk skrining pada distribusi nyata tanpa membuat data sintetis: **Macro Recall tertinggi (`0,7892`)**, **Recall `Moderate` tertinggi (`68,92%`)**, **Recall `Severe` tertinggi (`73,31%`)**, dan **Macro F1 Test Asli (`0,7720`)** melampaui SMOTE-NC (`0,7617`).

---

### 3. Save & Load Model + Pengujian 5 Data Baru & Audit *Feature Importance* (`Pasien_3`)
*(Cell 95–98 & Cell 100 `Data_Sains_Kel_2_Final.ipynb`)*

- **Verifikasi Save & Load**: `03_Modeling/best_model_hgb_s2.joblib` diverifikasi ulang dengan prediksi *end-to-end* dari fitur mentah (`predict_from_raw`) dan menghasilkan keluaran **100% identik** (`max abs diff = 0.0`, memakai casting `float32`).
- **Hasil Uji 5 Pasien Holdout Baru** (diambil deterministik `RandomState(42)`: 1 Healthy, 1 Mild, 1 Moderate, 2 Severe):

| Pasien (`source_index`) | Aktual | HGB Tuned (Train Asli) | HGB Tuned (`class_weight='balanced'`) | HGB Tuned (Train SMOTE-NC) |
|---|---|---|---|---|
| `Pasien_1` (`16366`) | `Healthy` | `Healthy` (99,99%) ✅ | `Healthy` (99,89%) ✅ | `Healthy` (99,70%) ✅ |
| `Pasien_2` (`1942`) | `Mild` | `Mild` (98,16%) ✅ | `Mild` (86,16%) ✅ | `Mild` (93,03%) ✅ |
| `Pasien_3` (`4100`) | `Moderate` | `Mild` (83,24%, `P=0,1459`) ❌ | **`Moderate` (50,16%)** ✅ | `Mild` (94,25%, `P=0,0542`) ❌ |
| `Pasien_4` (`98962`) | `Severe` | `Severe` (66,96%) ✅ | `Severe` (87,20%) ✅ | `Severe` (87,29%) ✅ |
| `Pasien_5` (`42308`) | `Severe` | `Severe` (63,01%) ✅ | `Severe` (62,52%) ✅ | `Severe` (56,31%) ✅ |
| **Total Tepat** | — | **4 / 5** | **5 / 5** | **4 / 5** |

- **Kenapa `Pasien_3` Meleset pada Model SMOTE-NC? (Audit Feature Importance + Uji *What-If*)**:
  - **Bukan karena imputasi**: mengubah kolom `Pasien_3` yang semula `NaN` (`felt_rested` dan `occupation`) tetap membuat model memprediksi `Mild` dengan probabilitas `94,2%–98,7%`.
  - **Penyebab utama adalah *class overlap* + bobot besar pada Top-3 fitur**: `Pasien_3` memiliki fitur beban kerja ekstrem (`work_hours_that_day = 15,4` [peringkat di luar Top-22], `shift_work = 1` [#17], `rem_percentage = 11,4%` [#11]), tetapi **fitur #1 paling dominan** yaitu `mental_health_condition = Healthy`, `bmi = 25,6`, dan `wake_episodes_per_night = 3` sangat kuat menarik ke profil `Mild`.
  - **Bukti *What-If***: mengubah **satu fitur saja** (`mental_health_condition` dari `Healthy` → `Anxiety`) langsung menaikkan `P(Moderate)` dari **5,4% menjadi 48,6%** dan membalik prediksi menjadi **`Moderate`**.
- **Stabilitas Top Feature Importance**: Top-9 fitur pada Train Asli dan Train SMOTE-NC adalah **9 fitur yang persis sama** (`sleep_duration_hrs`, `mental_health_condition_Healthy`, `bmi`, `cognitive_performance_score`, `wake_episodes_per_night`, `sleep_latency_mins`, `stress_score`, `sleep_quality_score`, `mental_health_condition_Both`).

---

## 🔍 Catatan Kritis Metodologi (Untuk Bahan Laporan & Tanya Jawab)

Saat audit lanjutan terhadap hasil *balancing*, ditemukan 3 hal penting yang bagus dicantumkan di bagian **Pembahasan / Keterbatasan Laporan Akhir**:

1. **Bias Evaluasi Sintetis pada Test Balanced (*Home-Field Advantage* SMOTE-NC)**:
   - Meskipun SMOTE-NC di test set bebas *train-to-test leakage*, pemecahan `Test Balanced` (`43.324` baris) menjadi **`20.000` baris asli** vs **`23.324` baris sintetis** menunjukkan:
     - **Train Asli**: Akurasi Real 20k **88,20%** → Akurasi Sintetis 23,3k **60,41%**
     - **Train Asli + `class_weight`**: Akurasi Real 20k **85,99%** → Akurasi Sintetis 23,3k **69,81%**
     - **Train SMOTE-NC**: Akurasi Real 20k **86,43%** → Akurasi Sintetis 23,3k **77,06%**
   - Model `Train SMOTE-NC` unggul di Test Balanced terutama karena pola interpolasi *k-NN* sintetisnya cocok dengan pola titik buatan SMOTE-NC di test set. Oleh karena itu, **Test Asli (20.000 baris nyata) tetap menjadi acuan utama kelayakan produksi**, sedangkan Test Balanced hanya pelengkap diagnostik.
2. **Keterbatasan *Oversampling-before-CV* di Cell 88**:
   - Pada branch ini, `RandomizedSearchCV` di Cell 88 masih berjalan pada sampel data train yang sudah di-SMOTE-NC sebelumnya (*CV leakage*, namun **tidak** mencemari *holdout test set* 20.000 baris). Sebagai perbaikan lanjutan, *tuning* idealnya membungkus SMOTE-NC di dalam `imblearn.pipeline.Pipeline` pada setiap fold CV (lihat branch `fix/modeling-revision`).
3. **Pemakaian `best_params_` Bersama di Cell 100**:
   - `HGB Tuned (Train Asli)` dan `HGB Tuned (class_weight='balanced')` memakai `best_params_` hasil tuning SMOTE-NC. Meski demikian, pola kesimpulannya tetap konsisten dan tervalidasi oleh `HGB (Base)` tanpa tuning.

---

## 💡 Contoh Cepat Memuat & Menggunakan Model Tersimpan

```python
import sys
import joblib
import pandas as pd
from scipy import sparse
import numpy as np

sys.path.insert(0, ".")  # pastikan root repo ada di sys.path agar knn_imputation bisa diimpor
import knn_imputation

bundle = joblib.load("03_Modeling/best_model_hgb_s2.joblib")

# df_baru: DataFrame berisi 30 kolom fitur mentah (tanpa 'person_id' dan 'sleep_disorder_risk')
X_ready = bundle["pre_smote"].transform(df_baru)
X_enc = sparse.csr_matrix(bundle["encoder"].transform(X_ready), dtype=np.float32)
X_sel = X_enc[:, bundle["selected_indices"]].toarray()

preds = bundle["model"].predict(X_sel)
probas = bundle["model"].predict_proba(X_sel)
```
