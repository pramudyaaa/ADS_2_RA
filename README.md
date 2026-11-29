# Analisis Wilcoxon Signed-Rank: Penilaian Diri Mahasiswa terhadap Next.js

Repository ini berisi analisis statistik untuk mengidentifikasi perbedaan penilaian diri mahasiswa terhadap pengetahuan dan keterampilan dalam menggunakan **Next.js** sebelum dan setelah tes. Analisis dilakukan menggunakan metode **Wilcoxon Signed-Rank Test** dengan bahasa pemrograman R.

---

## 📘 Project Overview

Penelitian ini membandingkan penilaian diri mahasiswa berdasarkan survei sebelum dan setelah tes. Data berasal dari 52 mahasiswa yang sama, sehingga kedua pengukuran merupakan data berpasangan.

Penilaian dilakukan menggunakan 10 pernyataan (Q1–Q10) dengan skala Likert 1–5. Jawaban dari setiap responden digabungkan menjadi skor rata-rata sebelum dan sesudah tes.

### 🔹 Research Objective

- Mengetahui gambaran penilaian diri mahasiswa terhadap pengetahuan dan keterampilan Next.js sebelum dan setelah tes.
- Menguji apakah terdapat perbedaan penilaian diri mahasiswa antara kedua pengukuran.
- Mengetahui perubahan kepercayaan diri mahasiswa dalam menggunakan Next.js sebagai analisis tambahan.

---

## 📊 Statistical Method

Metode utama yang digunakan adalah **Wilcoxon Signed-Rank Test**, yaitu metode statistik nonparametrik untuk membandingkan dua pengukuran yang saling berpasangan.

Hipotesis penelitian:

- **H₀:** Median selisih skor penilaian diri sebelum dan sesudah tes sama dengan 0.
- **H₁:** Median selisih skor penilaian diri sebelum dan sesudah tes tidak sama dengan 0.

Taraf signifikansi yang digunakan adalah 5% (α = 0,05).

---

## 📈 Analysis Results

Berdasarkan hasil analisis yang tercantum dalam dokumen penelitian:

| Statistik | Sebelum Tes | Setelah Tes |
|---|---:|---:|
| Mean | 2.83 | 3.37 |
| Median | 3.00 | 3.45 |

Hasil pengujian Wilcoxon Signed-Rank:

- Mean difference: 0.53
- Standard deviation of differences: 0.97
- P-value: 0.000183
- Significance level: 0.05

Karena p-value lebih kecil dari 0.05, H₀ ditolak. Hasil tersebut menunjukkan adanya perbedaan yang signifikan secara statistik antara penilaian diri mahasiswa sebelum dan setelah tes.

---

## 🛠 Tools & Technologies

- **R Programming Language**
- **R Markdown (.Rmd)**
- Wilcoxon Signed-Rank Test
- Statistical Analysis
- Data Visualization

---

## 📂 Repository Contents

- `src/` — Source code untuk analisis menggunakan R.
- `plots/` — Visualisasi hasil analisis.
- `analysis.md` — Dokumentasi hasil dan interpretasi analisis.
- `poster.png` — Poster penelitian.

---

## 📄 Notes

Repository ini dikembangkan sebagai bagian dari proyek Tugas Besar Analisis Data Statistik (ADS), dengan fokus pada penerapan metode statistika nonparametrik untuk menganalisis data berpasangan.
