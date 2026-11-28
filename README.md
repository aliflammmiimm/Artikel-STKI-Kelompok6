# Pengaruh Normalisasi Kata Tidak Baku terhadap Kinerja dan Efisiensi NB, SVM, dan LR pada Klasifikasi Sentimen Ulasan Aplikasi Layanan Publik

Repositori ini berisi notebook eksperimen untuk artikel UAS mata kuliah Sistem Temu Kembali Informasi (STKI), Universitas Negeri Makassar. Dosen pengampu: Muhammad Fadhlullah Khalilullah Taqwal Qulub. Artikel ditulis mengikuti template jurnal JEPIN.

Penyusun: Muhammad Ali Asfar dan Wahyuni.

## Deskripsi

Penelitian ini membandingkan kinerja dan efisiensi tiga algoritma, yaitu Naive Bayes (NB), Support Vector Machine (SVM), dan Logistic Regression (LR), pada klasifikasi sentimen tiga kelas (negatif, netral, positif) untuk ulasan aplikasi layanan publik di Google Play. Fokusnya adalah pengaruh normalisasi kata tidak baku sebelum stopword dan stemming.

Empat kondisi pra-pemrosesan dibandingkan:

| Kode | Tahapan |
|---|---|
| P1 | stopword |
| P2 | stopword + stemming (baseline) |
| P3 | normalisasi + stopword + stemming (utama) |
| P4 | normalisasi + stopword (kontrol) |

Dengan tiga algoritma dan satu model hard voting (G1) terdapat 13 skenario (B1-B3, K1-K6, U1-U3, G1). Fitur yang dipakai adalah TF-IDF. Hiperparameter dicari dengan GridSearchCV 5 lipatan (skor F1-macro), lalu perbedaan antarskenario diuji dengan paired t-test pada 15 lipatan (RepeatedStratifiedKFold 5x3) disertai koreksi Nadeau-Bengio dan Holm.

## Dataset

- `ulasan_layanan_publik.csv`: 1.619 ulasan dari Super App Polri (1.431) dan Lapor PAM (188). Kolom: `id`, `aplikasi`, `at`, `content`, `score`, `label_bintang`, `label_final`.
- Label awal berasal dari skor bintang (1-2 negatif, 3 netral, 4-5 positif). Sebanyak 459 ulasan diperiksa manual dan 116 label diubah, hasilnya ada di kolom `label_final`. Distribusi akhir: negatif 923, positif 402, netral 294.
- `indo-collex/dict/inforformal-formal-Indonesian-dictionary.tsv`: kamus kata tidak baku ke baku dari IndoCollex (Wibowo dkk., 2021), diambil dari repositori IndoCollex. Kamus ini perlu diletakkan pada jalur tersebut sebelum notebook dijalankan.

## Struktur

```
.
├── EKSPERIMENGGG.ipynb          notebook eksperimen
├── ulasan_layanan_publik.csv    dataset
├── indo-collex/dict/            kamus IndoCollex
├── output/                      dibuat otomatis (tabel CSV dan gambar)
└── README.md
```

Notebook disusun dalam bagian A (setup), B (data), C (pembagian data), D (kamus normalisasi), E sampai F (pra-pemrosesan dan eksperimen), G (uji statistik), dan H (rekap hasil).

## Cara menjalankan

Python yang dipakai: 3.11.9. Pustaka utama: scikit-learn 1.9.0, pandas 3.0.5, NumPy 2.4.6, NLTK 3.10.3, Sastrawi, SciPy, matplotlib, seaborn, dan psutil (opsional, untuk membaca RAM).

```
pip install scikit-learn pandas numpy scipy nltk Sastrawi matplotlib seaborn psutil jupyter
jupyter notebook EKSPERIMENGGG.ipynb
```

Jalankan semua sel secara berurutan (Run All). Data stopword dan tokenizer NLTK diunduh otomatis pada sel pertama, jadi dibutuhkan koneksi internet saat pertama kali. Proses pra-pemrosesan dengan stemming memakan waktu sekitar satu sampai dua menit per kondisi, dan pencarian hiperparameter menambah waktu beberapa menit.

Seed acak yang dipakai adalah 42, dengan pembagian data latih dan uji 80/20 secara stratified (1.295 latih dan 324 uji). Hasil tiap skenario disimpan ke folder `output/`. Waktu latih dan waktu pra-pemrosesan bergantung pada perangkat, sehingga angka yang muncul bisa sedikit berbeda dari yang ada di artikel.

## Hasil ringkas

F1-macro pada data uji, kondisi utama (P3): NB 0,5833, SVM 0,6261, LR 0,6343, voting 0,6252. Model terbaik adalah LR pada kondisi P3. Kelas netral paling sulit diprediksi (F1 sekitar 0,17 sampai 0,32) karena jumlahnya kecil dan hampir seluruhnya berasal dari satu aplikasi. Rincian lengkap ada di artikel dan di notebook.

## Lisensi dan sumber

Ulasan diambil dari Google Play untuk keperluan akademik. Kamus IndoCollex mengikuti lisensi dari penyusunnya.
