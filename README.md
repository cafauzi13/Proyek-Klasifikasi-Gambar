# Proyek Akhir: Klasifikasi Citra Pemandangan - Intel Image Classification

### 1. Informasi Proyek
* **Judul Proyek:** Intel Image Classification
* **Tujuan:** Mengklasifikasikan citra pemandangan alam dan buatan menjadi 6 kategori (Buildings, Forest, Glacier, Mountain, Sea, Street).
* **Arsitektur Model:** **Hybrid CNN (Transfer Learning: MobileNetV2)**. Arsitektur menggunakan **Sequential** dan terdiri dari: 
    1. Lapisan Feature Extraction (**MobileNetV2** yang dibekukan). 
    2. Lapisan Klasifikasi yang ditambahkan secara mandiri, yang mencakup lapisan **Conv2D** dan **MaxPooling2D** eksplisit, diikuti oleh **GlobalAveragePooling2D**, **Dropout**, dan **Dense Layer**. (Memenuhi Kriteria Wajib Conv2D/Pooling).
* **Hasil Akhir (Akurasi Test Set):** **88.67%** (*Model ini lulus Kriteria Wajib 5 ($\ge 85\%$).*)

---

### 2. Sumber Dataset (WAJIB)
* **Nama Dataset:** Intel Image Classification
* **Jumlah Sampel:** Total sekitar 25.000 citra (Memenuhi kriteria >1000).
* **Tautan (Link) Sumber Dataset:** https://www.kaggle.com/datasets/puneet6060/intel-image-classification?resource=download-directory&select=seg_test 

---

### 3. Cara Menjalankan Proyek
1.  **Lingkungan:** Jalankan `notebook.ipynb` di Google Colab. Pastikan *runtime* menggunakan **GPU**.
2.  **Dataset:** Pastikan data sudah terunduh (atau di-*mount* dari Drive) ke dalam Colab.
3.  **Langkah-langkah:** Jalankan semua *cell* kode dari atas ke bawah secara berurutan. Notebook ini mencakup langkah **penggabungan** data `seg_train` dan `seg_test`, dan **pembagian mandiri** menjadi Train:Validation:Test (80:10:10) untuk memenuhi **Kriteria 3**. Semua *file* submission (SavedModel, TFLite, TFJS) akan otomatis dibuat di dalam *folder* `submission/`.