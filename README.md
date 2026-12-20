# klasifikasi-sentimen-ecommerce
Analisis prepocessing dan klasifikasi ulasan e-commerce
ANALISIS DAN KLASIFIKASI SENTIMEN ULASAN E-COMMERCE

Nama: Raisul Ambia
NIM: 25146005

Deskripsi

Proyek ini merupakan tugas analisis teks ulasan e-commerce berbahasa Indonesia. Penelitian ini bertujuan melakukan preprocessing teks dan klasifikasi sentimen menggunakan tiga algoritma machine learning.

Dataset

Dataset yang digunakan adalah dataset ulasan produk e-commerce berbahasa Indonesia dari Hugging Face.

Link dataset:
https://huggingface.co/datasets/dipawidia/ecommerce-product-reviews-sentiment

Kolom dataset:

- "review": teks ulasan produk.
- "sentimen": label sentimen.
- 0 = Negatif.
- 1 = Positif.

Tahapan Preprocessing

1. Case Folding.
2. Cleaning.
3. Tokenisasi.
4. Stopword Removal.
5. Stemming menggunakan Sastrawi.

Metode Ekstraksi Fitur

TF-IDF (Term Frequency-Inverse Document Frequency).

Metode Klasifikasi

1. Multinomial Naive Bayes.
2. Logistic Regression.
3. Support Vector Machine (SVM).

Pembagian Dataset

- Data Training: 80%.
- Data Testing: 20%.

Hasil Evaluasi

Model| Accuracy
Naive Bayes| 86,42%
Logistic Regression| 86,89%
SVM| 86,76%

Model terbaik adalah Logistic Regression dengan Accuracy 86,89%, Precision 86,95%, Recall 86,89%, dan F1-Score 86,89%.

File Proyek

- Analisis_Preprocessing_Ulasan_Ecommerce.ipynb
- Tugas3_Klasifikasi_Sentimen_Ecommerce.ipynb
- README.md

Kesimpulan

Berdasarkan hasil pengujian, Logistic Regression menghasilkan performa terbaik dibandingkan Naive Bayes dan SVM dalam klasifikasi sentimen ulasan e-commerce pada dataset yang digunakan.
