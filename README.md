# 📘 JUDUL PROYEK: PREDIKSI TINGKAT LITERASI SEKOLAH INDONESIA TAHUN 2025 MENNGUNAKAN METODE RANDOM FOREST DAN XGBOOST
---
📌DESKRIPSI PROYEK:
---
Proyek ini dikembangkan untuk menganalisis serta memprediksi tingkat capaian literasi sekolah di Indonesia berdasarkan Data Rapor Pendidikan 2025. Dengan memanfaatkan pendekatan CRISP-DM (Cross Industry Standard Process for Data Mining), proyek ini menerapkan algoritma machine learning untuk menghasilkan model klasifikasi yang mampu memberikan prediksi kategori capaian sekolah seperti Sangat Rendah, Rendah, Sedang, Tinggi, dan Sangat Tinggi.
Proyek ini juga dilengkapi Dashboard Prediksi berbasis Gradio sebagai media deploy sehingga dapat digunakan langsung oleh pengguna non-teknis.

🧠METODOLOGI CRSIP-DM:
---
Proyek ini mengikuti kerangka CRISP-DM melalui enam fase berikut:

#Business Understanding

Permasalahan yang diidentifikasi adalah perlunya sistem untuk memprediksi capaian literasi sekolah secara otomatis berdasarkan indikator capaian. Hal ini mendukung keputusan pemerintah atau instansi pendidikan dalam pemetaan mutu belajar.

#Data Understanding

Dataset yang digunakan merupakan data resmi Rapor Pendidikan Tahun 2025, dengan 13.501 baris dan 275 fitur.
Beberapa variabel penting meliputi: Provinsi, Kabupaten/Kota, Jenis & Status Satuan Pendidikan, 271 indikator capaian (Label Capaian 2025.x)

Kategori capaian menggunakan angka:

0 = Tidak Tersedia

1 = Kurang

2 = Sedang

3 = Baik

#Data Preparation

Meliputi beberapa langkah utama yakni menggabungkan seluruh sheet dari file Excel Rapor Pendidikan, membersihkan data kosong dan duplikasi, mengubah data kategorik menjadi numerik (One-Hot Encoding), melakukan scaling jika dibutuhkan, menyimpan dataset siap pakai ke file .csv.

#Modeling

Dua algoritma klasifikasi diuji yaitu Random Forest Classifier, XGBoost Classifier. Model dilatih menggunakan indikator-indikator kinerja pendidikan dan dievaluasi menggunakan metrik akurasi, precision, recall, dan f1-score.

Hasil terbaik:

Random Forest: 89.93%

XGBoost: 91.04% (Model Terbaik)

Model XGBoost digunakan sebagai model final.

#Evaluiation

Model dievaluasi menggunakan akurasi, F1-Score tiap kelas, Confusion Matrix, Validasi kesesuaian fitur terhadap dataset.

#Deployment

Model diterapkan menggunakan Gradio, menghasilkan antarmuka web yang sederhana dan mudah digunakan.
Pengguna hanya perlu memasukkan Provinsi, Kabupaten, Jenis Satuan Pendidikan, Status Satuan Pendidikan, Rata-rata indikator, Lalu sistem menampilkan prediksi tingkat literasi sekolah.

🛠 LIBRARY YANG DIGUNAKAN
---

Python 3.10, Pandas, NumPy → Olah data, Scikit-Learn, XGBoost → Machine Learning, Matplotlib/Seaborn → Visualisasi, Gradio → Deployment, Joblib → Simpan model.

🚀 CARA MENJALANKAN PROYEK
---

Install Library, Siapkan Dataset, Jalankan Aplikasi, Akses Dashboard jika dashboardnya berhasil akan tampil link http://127.0.0.1:7860 untuk menampilkan UI-Nya.

📂 STRUKTUR FOLDER
---

TugasBesar_AppliedML/

│

├── app.py

├── analisis_iterasi.ipynb

├── README.md

├── requirements.txt

│

├── data/

│   ├── dataset_literasi_2025_raw.csv

│   ├── dataset_literasi_2025_clean.csv

│

├── training_model/

│   ├── model_literasi_2025.pkl

│

└── gradio/

  └── interface assets

📊 HASIL KLASTER OUTPUT MODEL
---

Model klasifikasi menghasilkan kategori literasi sebagai berikut:

Tidak Tersedia, kurang, Sedang, baik. Model telah diuji menggunakan data validasi untuk memastikan stabilitas prediksi.

🎯 KONTRIBUSI
---

Proyek ini disusun untuk memenuhi Tugas Besar Mata Kuliah Applied Machine Learning

Nama : Endang Adiningsih

Nim  : 105841117723

Kelas: 5AI-A



