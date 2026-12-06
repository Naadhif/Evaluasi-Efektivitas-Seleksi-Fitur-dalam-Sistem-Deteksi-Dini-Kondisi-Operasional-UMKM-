# 🏪 Sistem Klasifikasi & Prioritas UMKM — *Eksperimen Daming*

> Pipeline Machine Learning untuk mengklasifikasikan UMKM ke dalam 4 segmen kesehatan bisnis (**Critical → Struggling → Growth → Elite**), lengkap dengan seleksi fitur otomatis, perbandingan model, dan laporan Excel siap pakai untuk pengambilan keputusan.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/status-experimental-yellow)

---

## 📌 Daftar Isi

- [Tentang Proyek](#-tentang-proyek)
- [Fitur Utama](#-fitur-utama)
- [Struktur File](#-struktur-file)
- [Instalasi](#-instalasi)
- [Cara Pakai](#-cara-pakai)
- [Alur Kerja Pipeline](#-alur-kerja-pipeline)
- [Model yang Dibandingkan](#-model-yang-dibandingkan)
- [Output yang Dihasilkan](#-output-yang-dihasilkan)
- [Catatan Penting](#-catatan-penting)
- [Roadmap](#-roadmap)
- [Lisensi](#-lisensi)

---

## 🧭 Tentang Proyek

**Eksperimen Daming** adalah notebook eksperimen Machine Learning yang dibangun untuk menganalisis dan mengklasifikasikan data UMKM (Usaha Mikro, Kecil, dan Menengah) ke dalam empat kelas prioritas:

| Kelas | Arti |
|---|---|
| 🔴 **Critical** | UMKM dalam kondisi kritis, butuh intervensi segera |
| 🟠 **Struggling** | UMKM yang kesulitan bertahan, perlu pendampingan |
| 🟡 **Growth** | UMKM yang sedang bertumbuh, berpotensi naik kelas |
| 🟢 **Elite** | UMKM dengan performa terbaik |

Proyek ini tidak hanya melatih satu model, tapi membandingkan **3 skenario seleksi fitur** sekaligus untuk melihat mana yang memberi performa terbaik dengan fitur paling ringkas — sangat berguna untuk program pemberdayaan UMKM yang butuh dasar data agar bantuan tepat sasaran.

> ⚠️ Dataset yang digunakan bersifat **sintetis** (`synthetic_umkm_data.csv`), sehingga hasil model merupakan simulasi dan **belum merepresentasikan kondisi UMKM nyata**.

---

## ✨ Fitur Utama

- 🔍 **Exploratory Data Analysis (EDA)** otomatis: ringkasan tipe data, missing value, duplikat, dan distribusi kelas (bar chart + pie chart).
- ⚙️ **Preprocessing pipeline** modular menggunakan `ColumnTransformer` (imputasi + scaling untuk numerik, imputasi + one-hot encoding untuk kategorikal).
- 🌲 **Feature Selection ganda**:
  - Berdasarkan *Random Forest Importance* (cutoff kumulatif 90%).
  - Berdasarkan *Decision Tree Gini Importance* (cutoff rata-rata).
- 🤖 **4 skenario model** dibandingkan: Baseline (Logistic Regression, semua fitur), Random Forest + RF-selected features, Random Forest + DT-selected features, dan versi *class-balanced*.
- 📊 **Evaluasi lengkap**: Accuracy, Precision, Recall, F1 (weighted), AUC-ROC (One-vs-Rest), recall per kelas, confusion matrix, classification report.
- 📈 Visualisasi otomatis untuk setiap tahap (distribusi kelas, feature importance, perbandingan metrik antar skenario).
- 📁 **Ekspor hasil ke Excel multi-sheet** (`hasil_evaluasi_umkm.xlsx`) — mulai dari data quality, hasil clustering & prioritas UMKM, hingga seluruh metrik evaluasi — siap dibagikan ke tim non-teknis.
- ☁️ Kompatibel dijalankan di **Google Colab** maupun lokal (ada fallback otomatis untuk upload file & download hasil).

---

## 🗂️ Struktur File

```
eksperimen-daming/
│
├── Eksperimen_Daming.ipynb      # Notebook utama berisi seluruh pipeline
├── synthetic_umkm_data.csv      # Dataset input (sintetis, wajib ada/di-upload)
├── hasil_evaluasi_umkm.xlsx     # Output hasil evaluasi (dibuat otomatis setelah run)
├── requirements.txt             # Daftar dependensi Python
└── README.md                    # Dokumentasi ini
```

> 💡 File `hasil_evaluasi_umkm.xlsx` **tidak perlu dibuat manual** — notebook akan menghasilkannya secara otomatis di akhir eksekusi.

---

## 🛠️ Instalasi

### 1. Clone repository

```bash
git clone https://github.com/username/eksperimen-daming.git
cd eksperimen-daming
```

### 2. Buat virtual environment (opsional tapi disarankan)

```bash
python -m venv venv
source venv/bin/activate      # Linux/Mac
venv\Scripts\activate         # Windows
```

### 3. Install dependensi

```bash
pip install -r requirements.txt
```

Jika belum punya `requirements.txt`, berikut dependensi intinya:

```txt
numpy
pandas
matplotlib
scikit-learn
openpyxl
jupyter
```

---

## 🚀 Cara Pakai

### Opsi A — Lokal (Jupyter / VS Code)

1. Pastikan file `synthetic_umkm_data.csv` berada **satu folder** dengan notebook.
2. Jalankan Jupyter:
   ```bash
   jupyter notebook Eksperimen_Daming.ipynb
   ```
3. Jalankan seluruh sel secara berurutan (**Run All**).
4. Setelah selesai, file `hasil_evaluasi_umkm.xlsx` akan muncul otomatis di folder kerja.

### Opsi B — Google Colab

1. Upload `Eksperimen_Daming.ipynb` ke Google Colab.
2. Jalankan sel pertama. Jika `synthetic_umkm_data.csv` belum ada, notebook akan otomatis memunculkan dialog **upload file** — pilih dataset Anda.
3. Jalankan seluruh sel hingga akhir.
4. File Excel hasil evaluasi akan otomatis ter-*download* ke perangkat Anda.

> 📌 Jika ingin memakai dataset sendiri, pastikan kolom target bernama **`Class`** (berisi label `Critical`/`Struggling`/`Growth`/`Elite`) dan ada kolom **`ID`** sebagai identifier (opsional, akan di-*drop* otomatis saat training).

---

## 🔄 Alur Kerja Pipeline

```mermaid
flowchart TD
    A[📂 Load Dataset] --> B[🔍 EDA & Data Quality Check]
    B --> C[📊 Analisis Distribusi Kelas]
    C --> D[✂️ Train-Test Split - Stratified 80:20]
    D --> E[⚙️ Preprocessing - Impute + Scale + Encode]
    E --> F[🤖 Baseline: Logistic Regression]
    E --> G[🌲 Feature Importance - Random Forest]
    E --> H[🌳 Feature Importance - Decision Tree]
    G --> I[🎯 Training RF dengan fitur RF-selected]
    H --> J[🎯 Training RF dengan fitur DT-selected]
    I --> K[⚖️ Training RF Balanced]
    F --> L[📈 Evaluasi & Perbandingan Semua Skenario]
    J --> L
    K --> L
    L --> M[📥 Ekspor Laporan Lengkap ke Excel]
```

Tahapan detail:

1. **Load & EDA** — membaca CSV, mengecek bentuk data, tipe kolom, missing value, dan duplikat.
2. **Analisis Kelas** — menghitung jumlah & proporsi tiap kelas, divisualisasikan dalam bar dan pie chart.
3. **Split Data** — train-test split (80:20) dengan **stratifikasi** agar proporsi kelas tetap terjaga.
4. **Preprocessing** — median imputation + `StandardScaler` untuk numerik; most-frequent imputation + `OneHotEncoder` untuk kategorikal, dibungkus dalam `ColumnTransformer`.
5. **Feature Selection**:
   - **RF FS**: fitur dipilih berdasarkan kontribusi kumulatif *Random Forest importance* hingga 90%.
   - **DT FS**: fitur dipilih jika *Gini importance*-nya di atas rata-rata seluruh fitur.
6. **Training Model** — 4 skenario dilatih: Baseline LR, RF+RF-FS, RF+DT-FS, dan RF+RF-FS dengan `class_weight='balanced'`.
7. **Evaluasi** — dibandingkan dari sisi Accuracy, Precision, Recall, F1 (weighted), AUC-ROC (OvR), recall per kelas, serta confusion matrix.
8. **Ekspor Hasil** — seluruh tabel dan ranking prioritas UMKM diekspor ke satu file Excel multi-sheet.

---

## 🤖 Model yang Dibandingkan

| Skenario | Algoritma | Fitur yang Dipakai | Keterangan |
|---|---|---|---|
| **Baseline_LR** | Logistic Regression | Semua fitur | Titik acuan performa |
| **RF_FS_RF** | Random Forest | Fitur hasil seleksi RF (90% cumulative importance) | Lebih ringkas, performa tinggi |
| **DT_FS_RF** | Random Forest | Fitur hasil seleksi DT (di atas rata-rata Gini importance) | Alternatif seleksi fitur |
| **RF_FS_RF_balanced** | Random Forest (`class_weight=balanced`) | Sama seperti RF_FS_RF | Menangani ketidakseimbangan kelas |

Model terbaik dipilih otomatis berdasarkan **Weighted F1-Score** tertinggi di antara tiga skenario utama.

---

## 📥 Output yang Dihasilkan

File `hasil_evaluasi_umkm.xlsx` berisi banyak sheet, di antaranya:

- `UMKM_Cluster_Priority` — seluruh UMKM diurutkan berdasarkan prioritas penanganan (Critical → Elite).
- `Cluster_Summary` — ringkasan jumlah & persentase UMKM per kelas.
- `Metrics` — tabel perbandingan metrik semua skenario model.
- `Feature_Mapping`, `RF_Feature_Importance`, `DT_Feature_Importance` — detail hasil seleksi fitur.
- `Classification_Report`, `CM_<skenario>` — laporan klasifikasi & confusion matrix tiap skenario.
- `Test_Predictions` — hasil prediksi aktual vs prediksi pada data uji.
- `Data_Quality` — ringkasan kualitas data mentah (missing value, duplikat, tipe data).

Format ini dirancang agar bisa langsung dibuka dan dipahami oleh tim non-teknis (misalnya tim pendamping UMKM/lapangan), tanpa perlu membaca kode.

---

## ⚠️ Catatan Penting

- Dataset bersifat **sintetis** — hasil model **tidak boleh** dijadikan dasar keputusan nyata tanpa validasi ulang pada data UMKM asli.
- `SEED = 42` digunakan di seluruh proses untuk memastikan hasil **dapat direproduksi** (*reproducible*).
- Jika dataset Anda memiliki kolom target atau ID dengan nama berbeda, sesuaikan variabel `LABEL` dan `ID_COLS` di notebook.

---

## 🗺️ Roadmap

- [ ] Menambahkan hyperparameter tuning (GridSearch/Optuna) untuk tiap model.
- [ ] Menyediakan skrip `.py` terpisah (di luar notebook) untuk kebutuhan produksi.
- [ ] Menambahkan model lain (XGBoost, LightGBM) sebagai pembanding.
- [ ] Validasi menggunakan data UMKM riil.
- [ ] Dashboard visual (Streamlit) untuk eksplorasi hasil secara interaktif.

---

## 📄 Lisensi

Proyek ini bebas digunakan untuk tujuan riset dan pembelajaran. Tambahkan lisensi pilihan Anda (misalnya MIT License) di file `LICENSE` sebelum mempublikasikan repository secara resmi.

---

<p align="center">
  Dibuat dengan ❤️ untuk mendukung pemberdayaan UMKM berbasis data.
</p>
