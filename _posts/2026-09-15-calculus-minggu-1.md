---
title: "Week 1 - Fungsi Real"
author: "Elvina Angelina"
date: 2026-09-15 08:00:00 +0800
categories: [Calculus]
description: Catatan minggu pertama Kalkulus tentang fungsi real, mulai dari domain dan range, fungsi genap dan ganjil, operasi aljabar, hingga fungsi komposisi.
tags: [calculus, fungsi real]
---

## 1. Pengertian Fungsi Real

Sebuah fungsi `f: A → B` adalah aturan yang memasangkan setiap elemen `x ∈ A` dengan **tepat satu** nilai `y = f(x) ∈ B`.

- **Domain (`D_f`):** Daerah asal (himpunan semua nilai masukan `x`). Jika tidak ditentukan, digunakan *daerah asal alami* di mana fungsi terdefinisi pada bilangan real `R`.
- **Ko-domain:** Daerah kawan (`B`).
- **Range (`R_f`):** Daerah hasil (himpunan semua nilai keluaran `f(x)`).

**Syarat umum menentukan Domain Alami (`D_f`):**

- Bentuk pecahan `u(x) / v(x)`: penyebut tidak boleh nol (`v(x) ≠ 0`).
- Bentuk akar genap `√u(x)`: nilai di dalam akar tidak boleh negatif (`u(x) ≥ 0`).

---

## 2. Fungsi Genap dan Fungsi Ganjil

- **Fungsi Genap:** Berlaku `f(-x) = f(x)` untuk setiap `x ∈ D_f`. Grafiknya simetris terhadap **sumbu-y**.
- **Fungsi Ganjil:** Berlaku `f(-x) = -f(x)` untuk setiap `x ∈ D_f`. Grafiknya simetris terhadap **titik asal (0, 0)**.

---

## 3. Operasi Aljabar pada Fungsi

Jika `f` dan `g` adalah dua fungsi dengan domain `D_f` dan `D_g`, maka:

1. **Penjumlahan:** `(f + g)(x) = f(x) + g(x)`, dengan `D_(f+g) = D_f ∩ D_g`
2. **Pengurangan:** `(f - g)(x) = f(x) - g(x)`, dengan `D_(f-g) = D_f ∩ D_g`
3. **Perkalian:** `(f · g)(x) = f(x) · g(x)`, dengan `D_(f·g) = D_f ∩ D_g`
4. **Pembagian:** `(f / g)(x) = f(x) / g(x)`, dengan `D_(f/g) = (D_f ∩ D_g) - {x ∈ R | g(x) = 0}`

---

## 4. Fungsi Komposisi

Fungsi komposisi menggabungkan dua fungsi secara berurutan (sifatnya tidak komutatif, sehingga `g ∘ f ≠ f ∘ g`).

- **`(g ∘ f)(x) = g(f(x))`** (fungsi `f` dikerjakan terlebih dahulu, lalu dilanjutkan oleh `g`).
  - Syarat terdefinisi: `R_f ∩ D_g ≠ ∅`
  - Domain: `D_(g∘f) = {x ∈ D_f | f(x) ∈ D_g}`
- **`(f ∘ g)(x) = f(g(x))`** (fungsi `g` dikerjakan terlebih dahulu, lalu dilanjutkan oleh `f`).
  - Syarat terdefinisi: `R_g ∩ D_f ≠ ∅`
  - Domain: `D_(f∘g) = {x ∈ D_g | g(x) ∈ D_f}`

---

## 5. Latihan Soal dan Jawaban

![Latihan Week 1 - Domain dan Range Fungsi](/assets/img/posts/calculus/week-1-latihan-1.png){: w="350" }
_Bagian A: Domain dan Range Fungsi_

![Latihan Week 1 - Invers Fungsi dan Fungsi Komposisi](/assets/img/posts/calculus/week-1-latihan-2.png){: w="350" }
_Bagian B: Invers Fungsi dan awal Bagian C: Fungsi Komposisi_

![Latihan Week 1 - Fungsi Komposisi dan Pemahaman Konsep](/assets/img/posts/calculus/week-1-latihan-3.png){: w="350" }
_Lanjutan Bagian C dan Bagian D: Pemahaman Konsep_