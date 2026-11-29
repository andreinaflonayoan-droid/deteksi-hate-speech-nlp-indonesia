# Deteksi Konten Ujaran Kebencian (Hate Speech) pada Teks Twitter Berbahasa Indonesia

Repository ini berisi implementasi **Project Akhir Mata Kuliah Text Mining dan Natural Language Processing** (Program Studi Teknik Informatika, Semester Ganjil 2026/2027).

## Anggota Kelompok
1. **Dealova Paseki** (24210021)
2. **Chelsea Moleong** (24210016)
3. **Iriando J. Lasut** (24210059)
4. **Andreina F. Nayoan** (24210113)

## Struktur Repository
- `Project_Akhir_NLP_Kelompok.ipynb` : Notebook Google Colab lengkap (EDA, Preprocessing, TF-IDF, NB vs SVM, NER, Transformer Comparison, & Live Demo).
- `dataset_clean.csv` : Dataset 1.000 cuitan Twitter berbahasa Indonesia hasil pembersihan dan normalisasi.
- `model_terbaik.pkl` : Model klasifikasi terbaik (`LinearSVC`) yang telah dilatih dan disimpan menggunakan `joblib`.
- `tfidf_vectorizer.pkl` : Objek `TfidfVectorizer` terlatih untuk transformasi teks baru saat inferensi.
- `requirements.txt` : Daftar pustaka Python yang dibutuhkan untuk menjalankan proyek.

## Cara Menjalankan
1. Instal seluruh dependensi melalui terminal atau Google Colab:
   ```bash
   pip install -r requirements.txt
   python -m spacy download xx_ent_wiki_sm
