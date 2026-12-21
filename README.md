# Review Paper & GitHub: IndoNLU untuk Analisis Sentimen Bahasa Indonesia

**Nama:** Maulana Aziz Aryadinata  
**NPM:** 1052600030  
**Mata Kuliah:** Pertemuan 11 – Review Paper dan GitHub untuk Solusi AI  

---

## 1. Permasalahan
Teks berbahasa Indonesia di media sosial, ulasan produk, dan portal berita sangat melimpah, tetapi sulit dianalisis secara manual dalam skala besar. Selain itu, penelitian *Natural Language Processing* (NLP) bahasa Indonesia sebelumnya cenderung menggunakan dataset yang terpisah-pisah dan standar evaluasi yang berbeda, sehingga sulit membandingkan performa antar model secara adil.

Pada review ini, fokus tugas yang dipilih adalah **Analisis Sentimen** (*Sentiment Analysis*, khususnya dataset **SmSA** di dalam benchmark IndoNLU) untuk mengklasifikasikan opini teks bahasa Indonesia ke dalam kategori sentimen (positif, netral, negatif).

## 2. Referensi Utama
* **Paper:** Wilie, B., Vincentio, K., Winata, G. I., Cahyawijaya, S., Li, X., Lim, Z. Y., Soleman, S., Mahendra, R., Fung, P., Bahar, S., & Purwarianti, A. (2020). *IndoNLU: Benchmark and Resources for Evaluating Indonesian Natural Language Understanding*. arXiv:2009.05387. [Link Paper](https://arxiv.org/abs/2009.05387)
* **Repositori GitHub:** IndoNLP – IndoNLU. [Link GitHub](https://github.com/IndoNLP/indonlu)

## 3. Tujuan Penelitian
* Menyediakan *benchmark* standar (12 tugas NLU bahasa Indonesia) agar evaluasi model NLP bahasa Indonesia bisa dilakukan secara konsisten.
* Merilis kumpulan model *pre-trained* khusus bahasa Indonesia (**IndoBERT** dan **IndoBERT-lite**) yang dilatih pada korpus besar **Indo4B**.
* Mempermudah peneliti dan pengembang mereplikasi serta menerapkan model *Deep Learning* untuk tugas praktis seperti analisis sentimen.

## 4. Dataset
Dataset yang digunakan untuk tugas analisis sentimen adalah **SmSA** (*Sentence-level Sentiment Analysis*), salah satu subset di dalam IndoNLU.
* **Sumber data:** Kumpulan ulasan dan komentar berbahasa Indonesia dari berbagai platform daring.
* **Label kelas:** Positif, Netral, dan Negatif.
* **Pembagian data:** Sudah dipisahkan ke dalam *train*, *validation*, dan *test set* di repositori resmi IndoNLU.

## 5. Metode & Arsitektur Model
* **Pendekatan:** *Transfer Learning* menggunakan arsitektur **Transformer** (*Bidirectional Encoder Representations from Transformers* / BERT).
* **Model utama:** **IndoBERT**, yang melalui tahap *pre-training* pada korpus teks bahasa Indonesia berskala besar (**Indo4B**), lalu dilakukan *fine-tuning* pada dataset SmSA untuk klasifikasi sentimen.
* **Alur umum:**
  1. Pra-pemrosesan dan tokenisasi teks dengan *tokenizer* IndoBERT.
  2. *Fine-tuning* model pada data latih SmSA.
  3. Evaluasi performa menggunakan metrik klasifikasi pada data validasi dan uji.

## 6. Hasil Utama (Ringkasan Paper)
Paper menunjukkan bahwa model *pre-trained* khusus bahasa Indonesia (**IndoBERT**) secara konsisten mengungguli pendekatan *baseline* klasik (seperti *feature-based* dan *word embedding* statis) maupun model *multilingual* pada berbagai tugas pemahaman bahasa Indonesia, termasuk analisis sentimen.

## 7. Kelebihan & Kekurangan
* **Kelebihan:**
  * Dokumentasi, struktur kode, dan dataset terorganisasi dengan baik dan terbuka untuk umum.
  * Tersedia model *pre-trained* yang siap dipakai (*plug-and-play*) sehingga sangat membantu untuk pengembangan *mini project*.
* **Kekurangan:**
  * Beberapa dependensi/versi pustaka lama di repositori (tahun 2020) kadang membutuhkan penyesuaian saat dijalankan di lingkungan modern seperti Google Colab terbaru.
  * Membutuhkan sumber daya komputasi (GPU) yang memadai untuk proses *fine-tuning* penuh.

## 8. Uji Coba di Google Colab
*(Letakkan screenshot hasil eksekusi atau pesan error Colab di sini dengan cara seret/drag gambar ke editor GitHub)*
<img width="794" height="475" alt="image" src="https://github.com/user-attachments/assets/df4926a9-79ca-4f14-9951-e8ebc54bf272" />


* **Catatan Uji Coba:** [Tuliskan singkat apa yang berhasil dijalankan. Jika muncul error saat menjalankan notebook dari repo acuan, tuliskan pesan error-nya dan apa yang sudah kamu coba—misalnya penyesuaian versi library/GPU.]

## 9. Ide Pengembangan untuk Mini Project
Berdasarkan review ini, ide *mini project* yang bisa dikembangkan pada pertemuan berikutnya adalah membangun **aplikasi web sederhana analisis sentimen ulasan produk/komentar berbahasa Indonesia** menggunakan model IndoBERT yang sudah di-*fine-tune* pada tugas serupa.
