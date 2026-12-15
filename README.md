# Proyek Kecerdasan Buatan - Kelompok 31
# Analisis Keputusan Evaluasi Kendaraan Menggunakan KNN dan Decision Tree

## Dataset dan Petunjuk Data Preprocessing

### 1. Sumber Data

Dataset yang digunakan dalam proyek ini adalah Car Evaluation Dataset yang diperoleh dari UCI Machine Learning Repository.

Tautan dataset:
https://archive.ics.uci.edu/dataset/19/car+evaluation

Dataset terdiri atas 1.728 data dengan enam atribut fitur kategorikal dan satu atribut target klasifikasi.

### 2. Struktur Data

Dataset memiliki enam fitur masukan, yaitu:
- buying
- maint
- doors
- persons
- lug_boot
- safety

Atribut target:
- class

Target terdiri atas empat kelas, yaitu unacc, acc, good, dan vgood.

### 3. Persiapan Data

Tahapan persiapan data dilakukan menggunakan Python melalui Jupyter Notebook.

Tahapan preprocessing meliputi:
1. Membaca dataset.
2. Memeriksa kondisi dan kelengkapan data.
3. Memisahkan fitur dan target.
4. Membagi dataset menjadi 80% data training dan 20% data testing.
5. Menggunakan random_state=42 dan stratify=y.
6. Mengubah fitur kategorikal menggunakan One-Hot Encoding.
7. Menghasilkan 21 fitur hasil encoding.

Encoder dipelajari menggunakan data training dan kemudian diterapkan pada data testing untuk menghindari data leakage.

### 4. Menjalankan Eksperimen

1. Unduh dataset dari tautan UCI Machine Learning Repository.
2. Simpan dataset pada folder data.
3. Buka notebook Data_Preprocessing.ipynb.
4. Pastikan library yang diperlukan telah terpasang.
5. Jalankan seluruh sel notebook dari awal hingga akhir.

### 5. Reproduksibilitas

Pembagian data menggunakan random_state=42 agar hasil pembagian dapat direproduksi. Seluruh model menggunakan data training dan testing yang sama. Parameter dipilih berdasarkan validasi, sedangkan data testing hanya digunakan untuk evaluasi akhir agar perbandingan model tetap konsisten dan objektif.

## Pembagian Tugas

| Anggota | NIM | Tugas dan Tanggung Jawab |
|---|---|---|
| Safira Ayu Damayanti | M0403241010 | Formulasi masalah, tinjauan metode, dan perancangan eksperimen. |
| Muflichah Widi Wulandari | M0403241100 | Pengumpulan dan persiapan data serta representasi input. |
| Asty Athetha Loethan | M0403241089 | Implementasi algoritma utama, pengujian, dan reproduksibilitas. |
| Fatimah Puspa Jani | M0403241070 | Evaluasi, visualisasi, analisis hasil, dan integrasi dokumentasi. |
