# YouTube Comment Sentiment Analysis

Analisis sentimen komentar YouTube menggunakan **TF-IDF** dan **Logistic Regression** untuk mengklasifikasikan komentar ke dalam dua kategori: positive dan negative.

## Deskripsi Proyek

Proyek ini menganalisis sentimen komentar pada video YouTube:

**THE ONE PIECE | Official Trailer | Netflix**

Tujuan proyek adalah mengidentifikasi kecenderungan sentimen penonton terhadap trailer melalui tahapan pengumpulan data, preprocessing, pelabelan sentimen otomatis, pelatihan model, evaluasi, dan visualisasi.

## Tujuan

- Mengumpulkan komentar YouTube sebagai dataset penelitian.
- Melakukan preprocessing untuk membersihkan data teks.
- Memberikan label sentimen menggunakan pretrained model.
- Melatih model klasifikasi menggunakan TF-IDF dan Logistic Regression.
- Mengevaluasi performa model.
- Memvisualisasikan kata yang sering muncul pada masing-masing kelas sentimen.

## Dataset

| Informasi                  | Keterangan                                   |
| -------------------------- | -------------------------------------------- |
| Sumber                     | YouTube                                      |
| Video                      | THE ONE PIECE \| Official Trailer \| Netflix |
| Target pengumpulan         | 3.000 komentar                               |
| Data mentah                | 3.000 komentar                               |
| Data setelah preprocessing | 2.974 komentar                               |
| Data berlabel              | 2.011 komentar                               |
| Kategori sentimen          | Positive dan Negative                        |
| Pembagian data             | 80% Training, 20% Testing                    |

Distribusi dataset berlabel:

| Sentimen  |    Jumlah | Persentase |
| --------- | --------: | ---------: |
| Negative  |     1.480 |     73,60% |
| Positive  |       531 |     26,40% |
| **Total** | **2.011** |   **100%** |

## Metodologi

Proyek menggunakan tahapan berikut:

1. **Data Collection**  
   Mengumpulkan komentar menggunakan `youtube-comment-downloader`. Pengumpulan dibatasi pada komentar utama dan menggunakan pengurutan terbaru.

2. **Data Exploration**  
   Memeriksa karakteristik dataset, panjang komentar, jumlah kata, nilai kosong, dan duplikasi.

3. **Data Preprocessing**  
   Melakukan deteksi bahasa, pemeriksaan komentar, penghapusan emoji, penghapusan komentar kosong, dan penghapusan duplikasi berdasarkan teks serta penulis.

4. **Sentiment Labeling**  
   Menggunakan CardiffNLP RoBERTa sebagai model utama untuk menghasilkan pseudo-label. VADER digunakan sebagai pembanding dan validasi.

   Prediksi neutral dari RoBERTa tidak digunakan karena penelitian berfokus pada klasifikasi biner.

5. **Model Training**  
   Menggunakan TF-IDF untuk ekstraksi fitur teks dan Logistic Regression untuk klasifikasi sentimen.

6. **Model Evaluation**  
   Mengevaluasi model menggunakan Accuracy, Precision, Recall, F1-Score, dan Confusion Matrix.

7. **Word Cloud Visualization**  
   Membuat visualisasi kata yang sering muncul secara terpisah untuk komentar positive dan negative.

## Teknologi

| Teknologi                  | Kegunaan                                  |
| -------------------------- | ----------------------------------------- |
| Python                     | Bahasa pemrograman                        |
| Jupyter Notebook           | Lingkungan pengembangan                   |
| Pandas                     | Pengolahan dataset                        |
| Matplotlib                 | Visualisasi                               |
| scikit-learn               | TF-IDF, Logistic Regression, dan evaluasi |
| Transformers               | Pretrained sentiment model                |
| CardiffNLP RoBERTa         | Pelabelan sentimen otomatis               |
| VADER                      | Pembanding pelabelan sentimen             |
| langdetect                 | Deteksi bahasa                            |
| WordCloud                  | Visualisasi frekuensi kata                |
| youtube-comment-downloader | Pengumpulan komentar YouTube              |

## Model

### Sentiment Labeling

Model pretrained yang digunakan:

`cardiffnlp/twitter-roberta-base-sentiment-latest`

Model menghasilkan tiga kategori:

- Negative
- Neutral
- Positive

VADER digunakan sebagai pembanding. Tingkat kesepakatan VADER dan RoBERTa pada dataset mencapai **53,87%**.

Untuk dataset akhir, label negative dan positive menggunakan prediksi RoBERTa sebagai sumber utama.

### Model Classification

Algoritma klasifikasi menggunakan Logistic Regression dengan konfigurasi:

| Parameter          | Nilai    |
| ------------------ | -------- |
| Feature Extraction | TF-IDF   |
| Max Features       | 5.000    |
| N-gram Range       | (1, 2)   |
| Stop Words         | English  |
| Class Weight       | balanced |
| Max Iterations     | 1.000    |
| Random State       | 42       |
| Train-Test Split   | 80:20    |
| Stratification     | Enabled  |

## Hasil Evaluasi

Evaluasi dilakukan menggunakan 403 data testing.

### Performance Metrics

| Metrik            |  Nilai |
| ----------------- | -----: |
| Accuracy          | 81,39% |
| Macro Precision   |   0,76 |
| Macro Recall      |   0,77 |
| Macro F1-Score    |   0,76 |
| Weighted F1-Score |   0,82 |

### Classification Report

| Sentimen | Precision | Recall | F1-Score | Support |
| -------- | --------: | -----: | -------: | ------: |
| Negative |      0,88 |   0,87 |     0,87 |     297 |
| Positive |      0,64 |   0,67 |     0,65 |     106 |

### Confusion Matrix

| Actual / Predicted | Negative | Positive |
| ------------------ | -------: | -------: |
| Negative           |      257 |       40 |
| Positive           |       35 |       71 |

Model memperoleh accuracy sebesar **81,39%**. Performa klasifikasi negative lebih tinggi dibandingkan positive.

## Visualisasi

Visualisasi hasil analisis disimpan dalam folder `outputs/figures/`.

- `confusion_matrix.png` — Confusion Matrix.
- `wordcloud_positive.png` — Word Cloud komentar positive.
- `wordcloud_negative.png` — Word Cloud komentar negative.

## Struktur Proyek

```text
the-one-piece-trailer-sentiment-analysis/
│
├── data/
│   ├── raw/
│   │   └── youtube_comments_raw.csv
│   │
│   └── processed/
│       ├── youtube_comments_preprocessed.csv
│       └── youtube_comments_labeled.csv
│
├── notebooks/
│   ├── 00_library_installation.ipynb
│   ├── 01_data_collection.ipynb
│   ├── 02_data_exploration.ipynb
│   ├── 03_data_preprocessing.ipynb
│   ├── 04_sentiment_labeling.ipynb
│   ├── 05_model_training.ipynb
│   ├── 06_model_evaluation.ipynb
│   └── 07_wordcloud_visualization.ipynb
│
├── outputs/
│   ├── figures/
│   │   ├── confusion_matrix.png
│   │   ├── wordcloud_positive.png
│   │   └── wordcloud_negative.png
│   │
│   └── results/
│
└── README.md
```

## Menjalankan Proyek

1. Clone repository:

   ```bash
   git clone https://github.com/nikamushi/the-one-piece-trailer-sentiment-analysis.git
   ```

2. Masuk ke direktori proyek:

   ```bash
   cd the-one-piece-trailer-sentiment-analysis
   ```

3. Siapkan Python dan install library yang digunakan:

   ```bash
   pip install pandas matplotlib scikit-learn transformers vaderSentiment langdetect wordcloud youtube-comment-downloader
   ```

   PyTorch juga diperlukan untuk menjalankan pretrained model Transformers. Sesuaikan instalasinya dengan lingkungan CPU atau GPU.

4. Jalankan Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Jalankan notebook secara berurutan mulai dari `00_library_installation.ipynb` hingga `07_wordcloud_visualization.ipynb`.

**Catatan:** Notebook pengumpulan data dapat mengambil komentar kembali dari YouTube. Notebook pelabelan memerlukan akses untuk mengunduh pretrained model jika model belum tersedia di cache lokal.

## Keterbatasan

- Label sentimen dihasilkan secara otomatis menggunakan pretrained model, bukan anotasi manual.
- Evaluasi model mengukur kesesuaian prediksi Logistic Regression terhadap pseudo-label RoBERTa, bukan akurasi terhadap ground truth manusia.
- CardiffNLP RoBERTa dikembangkan untuk teks media sosial, sehingga hasilnya dapat berbeda pada karakteristik komentar YouTube.
- Distribusi kelas tidak seimbang. `class_weight="balanced"` digunakan untuk membantu menangani kondisi tersebut.
- Model hanya mengklasifikasikan dua kategori sentimen, yaitu positive dan negative.

## Kesimpulan

Penelitian ini menghasilkan model klasifikasi sentimen komentar YouTube menggunakan TF-IDF dan Logistic Regression dengan accuracy sebesar **81,39%**.

Model menunjukkan performa lebih baik dalam mengklasifikasikan komentar negative dibandingkan positive. Hasil analisis juga divisualisasikan menggunakan Confusion Matrix dan Word Cloud untuk membantu memahami karakteristik komentar berdasarkan sentimennya.
