# Responsi UAS — Praktikum Matematika Komputasi 3 (2026/2027)

Repositori ini berisi kode sumber Python Notebook (`.ipynb`) untuk pengerjaan **Naskah Responsi / Ujian Akhir Semester Gasal Tahun Ajaran 2026–2027** mata kuliah **Praktikum Matematika Komputasi 3**, Program Studi S1 Matematika, Fakultas Sains dan Matematika, Universitas Diponegoro.

**Nama:** `Farrooq Neutron Putra A`

**NIM:** ` 24010124140131`

**Kelas:** `B`

**Dosen Pengampu:** Handika Lintang Saputra, M.Mat. & Dr. Sutrisno, S.Si., M.Sc.

## Deskripsi Proyek

Proyek ini menyelesaikan tugas **klasifikasi** untuk memprediksi status keselamatan penumpang kapal Titanic (`0 = Tidak Selamat`, `1 = Selamat`) menggunakan dataset sekunder **Titanic** (bersumber dari dataset klasik Kaggle *Titanic: Machine Learning from Disaster* yang dimuat melalui `seaborn.load_dataset('titanic')`).

## Alur Pengerjaan

1. **Data Preprocessing**

   * Pengecekan kelengkapan data (*missing values*), tipe data, duplikat, dan nilai tidak wajar.

   * Seleksi fitur untuk mencegah *data leakage* (menghapus kolom turunan/duplikat makna dan kolom `deck` yang memiliki >77% nilai kosong).

   * Imputasi nilai kosong (`age` dengan median, `embarked` dengan modus) dan *One-Hot Encoding* pada fitur kategorikal.

   * Standarisasi fitur numerik dengan `StandardScaler` setelah pemisahan data.

2. **Visualisasi Data**

   * Distribusi kelas target (`survived`), perbandingan keselamatan berdasarkan jenis kelamin dan kelas tiket, sebaran usia dan tarif (*boxplot*), serta *heatmap* korelasi fitur numerik.

3. **Pembagian Data (80% Training / 20% Testing)**

   * Menggunakan `train_test_split(..., test_size=0.20, stratify=y, random_state=42)` agar proporsi kelas tetap seimbang.

4. **Pemodelan Klasifikasi (3 Metode)**

   * **Logistic Regression**

   * **K-Nearest Neighbors (KNN)** dengan pencarian nilai $k$ optimal

   * **Random Forest Classifier** beserta analisis *Feature Importance*

5. **Evaluasi & Perbandingan Model**

   * Pengukuran **Accuracy**, **Precision**, **Recall**, **F1-Score**, **ROC-AUC**, *Confusion Matrix*, Kurva ROC, serta analisis perbandingan antar metode.

## Struktur Repositori

```
.
├── Farrooq Neutron_24010124140131.ipynb   # Notebook utama berisi kode, visualisasi, dan analisis
├── train.csv     # dataset yang dipakai
└── README.md                              


```

## Cara Menjalankan

1. **Melalui Google Colab (Direkomendasikan):**

   * Buka [Google Colab](https://www.google.com/search?q=https%3A%2F%2Fcolab.research.google.com%2F), pilih **File → Upload notebook** (atau buka langsung dari tab **GitHub**).

   * Jalankan seluruh sel melalui menu **Runtime → Run all**.

2. **Melalui Jupyter Notebook Lokal:**

   ```
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   jupyter notebook Responsi_PMK3_2026_Klasifikasi.ipynb
   
   ```