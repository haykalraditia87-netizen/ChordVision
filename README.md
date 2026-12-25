# CHORDVISION - Implementasi Machine Learning Berbasis Computer Vision untuk Pengenalan Gestur Jari Tangan sebagai Kendali Progresi Akor Musik Secara Real-Time


Proyek Tugas Besar Mata Kuliah Kecerdasan Buatan (Tahun Akademik 2026-2027) — Universitas Telkom.

## Anggota Kelompok
1. Haykal Ihsan Raditya - 101032430011 - Kontribusi: Merancang Computer Vision dan Deteksi Gestur Tangan & Laporan
2. Fito Meindita Hasan - 101032400099 - Kontribusi: Membuat Dataset dan Algoritma K-Nearest Neighbors (KNN) & Laporan
3. Danu Yoda Lingga - 101032400078 - Kontribusi: Mengintegrasikan Sistem dan Intesis Audio & Laporan

## Deskripsi Sistem
Aplikasi ini mendeteksi bentuk gestur jari tangan secara *real-time* melalui webcam dan menerjemahkannya menjadi nada akor piano berkelanjutan (*continuous sustain*).
* **Ekstraksi Fitur:** MediaPipe Hands mengekstrak 21 titik sendi (*landmarks*) tangan, lalu dinormalisasi terhadap titik pergelangan tangan (*wrist*) dan skala jarak terjauh sehingga tahan terhadap pergeseran posisi dan jarak kamera (*translation & scale invariant*), menghasilkan 42 fitur numerik $(x, y)$.
* **Klasifikasi AI:** Algoritma **K-Nearest Neighbors (KNN)** diimplementasikan secara langsung menggunakan perhitungan jarak **Euclidean** dan *majority voting* ($K=5$).
* **Sintesis Audio:** Menggunakan pembangkit gelombang harmonik *real-time* (`sounddevice`) untuk menghasilkan suara piano dengan transisi *fade-in/fade-out* halus.

## Daftar Gestur Jari (Mapping Chord)

* **Chord C:** ... (1 jari telunjuk)
* **Chord G:** ... (2 jari peace)
* **Chord Am:** ... (3 jari)
* **Chord F:** ... (4 jari)
* **Chord Em:** ... (mengepal)
* **Chord D:** ... (jari kelingking)
* **Netral:** Telapak tangan terbuka santai (menghentikan nada / posisi istirahat)

## Cara Menjalankan Proyek

Pastikan **Python 3.10 atau 3.11** sudah terpasang di komputer Anda.

1. **Unduh / Clone Repositori ini** (bisa juga lewat tombol hijau **Code > Download ZIP** di atas):
   ```bash
  git clone [https://github.com/haykalraditia87-netizen/tubes-ai-piano-chord-knn.git] (https://github.com/haykalraditia87-netizen/tubes-ai-piano-chord-knn.git)
   cd tubes-ai-piano-chord-knn
