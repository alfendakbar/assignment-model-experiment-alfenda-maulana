# AI Model Experiment & Evaluation

Revisi ini mengikuti kode asli `starter_notebook.ipynb`. Yang dilengkapi hanya
bagian kosong dan TODO: Problem Statement, penjelasan prompt, normalisasi
prediksi LLM, tabel perbandingan, analisis, dan rekomendasi.

## Kode yang dipertahankan

Kode model mengikuti starter. Penyesuaian hanya pada path dataset menjadi
`../data/customer_reviews_sentiment.csv`, isian normalisasi pada posisi TODO,
dan satu cell baru untuk tabel Section 6.3.
`train_test_split(test_size=0.2, random_state=42, stratify=y)`,
`TfidfVectorizer()`, `LogisticRegression()`, `gemini-2.0-flash`, prompt,
`temperature=0.2`, dan kode evaluasi bawaan tidak diubah.

## Problem statement dan dataset

Tujuannya mengklasifikasikan sentimen ulasan e-commerce menjadi `positif` atau
`negatif`, lalu membandingkan model klasik dengan Gemini API.
Label diasumsikan benar; klasifikasi terbatas pada dua kelas.
Dataset asli dari tugas berisi 200 baris (110 positif dan 90 negatif), dengan
kolom `review_id`, `product_name`, `review_text`, dan `sentiment`.

Dataset asli hanya berada di `data/customer_reviews_sentiment.csv` dan tidak
dimodifikasi. Notebook membacanya melalui `../data/customer_reviews_sentiment.csv`.
Jalankan notebook dengan working directory folder `notebook/`, sesuai langkah di bawah.

## Ringkasan eksperimen dan evaluasi

Training/test mengikuti starter: 160/40 baris. Model klasik menggunakan TF-IDF
dan Logistic Regression dengan parameter default. Gemini memakai zero-shot,
model dan temperature yang sudah ditetapkan dalam starter.

| Model | Accuracy | Precision macro | Recall macro | F1 macro |
| --- | --- | --- | --- | --- |
| Model klasik | 1,00 | 1,00 | 1,00 | 1,00 |
| Gemini API | Belum tersedia | Belum tersedia | Belum tersedia | Belum tersedia |

Accuracy 1,00 berarti seluruh 40 ulasan test diprediksi benar. Precision macro
1,00 menunjukkan prediksi kedua kelas tepat; recall macro 1,00 menunjukkan semua
anggota kedua kelas dikenali. F1 macro 1,00 menggabungkan hasil precision dan
recall tersebut. Confusion matrix klasik berurutan negatif/positif adalah
`[[18, 0], [0, 22]]`; baris menunjukkan label sebenarnya, kolom menunjukkan prediksi.

**Keterbatasan:** 39 dari 40 baris test mengulang teks yang ada di training.
Skor tinggi ini belum membuktikan generalisasi. Split sengaja dipertahankan agar
kode tetap sama dengan starter, dan risiko kebocoran dicatat dalam analisis.

Model klasik memerlukan training dan komputasi lokal. Gemini tidak memerlukan
training lokal, tetapi membutuhkan akses layanan API, pengolahan respons,
serta kuota/biaya. Latensi dan biaya belum diukur oleh starter. Tidak ada
kesalahan klasik pada test ini; kesalahan Gemini belum dapat dianalisis.

**Rekomendasi:** gunakan model klasik sebagai baseline awal. Keputusan final
menunggu hasil Gemini pada test set yang sama dan evaluasi tambahan pada ulasan
baru. Jika kualitas setara, biaya dan kendali lokal dapat mendukung model klasik;
jika Gemini memberi peningkatan yang dibutuhkan, nilai juga latensi dan biayanya.

## Cara menjalankan

Gunakan Python 3.10+ dan jalankan dari root project:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Pada Windows PowerShell, gunakan `.venv\Scripts\Activate.ps1` untuk aktivasi.
Set environment variable `GEMINI_API_KEY` di komputer sendiri sebelum memulai
Jupyter/VS Code. Jangan menuliskan API key di notebook atau mengunggahnya ke GitHub.
Notebook starter tidak membaca `.env` otomatis.

```bash
cd notebook
python -m jupyterlab experiment_notebook.ipynb
```

Pilih kernel environment yang sudah dipasang dependensinya, lalu jalankan cell
secara berurutan. Evaluasi dan tabel Gemini membutuhkan `y_pred_llm` dari API.
Model tetap `gemini-2.0-flash` sesuai starter; keberhasilan akses model tersebut
belum diverifikasi melalui panggilan API. Jika akun tidak dapat mengaksesnya,
bagian Gemini belum bisa selesai tanpa penyesuaian model.

## Status verifikasi dan pengumpulan

Cell model klasik sudah dijalankan dan output aktual tersimpan. Cell Gemini dan
tabel perbandingan belum dijalankan karena API key tidak tersedia. Tidak ada
respons simulasi atau hasil Gemini buatan. Kode dan format notebook sudah diperiksa;
notebook belum diuji Run All dengan API aktif.

Gunakan paket ini sebagai pengganti paket sebelumnya. Struktur mengikuti brief:

- `data/customer_reviews_sentiment.csv`
- `notebook/experiment_notebook.ipynb`
- `documentation/model_comparison_summary.png`
- `README.md`
- `requirements.txt`

Gambar ringkasan memuat hasil klasik aktual dan status Gemini yang belum dijalankan.
Gambar tersebut merupakan ringkasan statis; perbarui setelah hasil Gemini tersedia.
Prediksi klasik dan hasil evaluasinya tersimpan dalam variabel/output notebook.
Tidak ada salinan dataset di folder notebook atau file tambahan dalam paket.
Setelah eksperimen Gemini selesai, perbarui analisis, rekomendasi, dan tabel README
menggunakan hasil aktual. Unggah ke repository
`assignment-model-experiment-nama-anda` yang dapat diakses mentor. Paket belum
memiliki tautan repository GitHub.
