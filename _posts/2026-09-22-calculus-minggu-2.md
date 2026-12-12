---
title: "Week 2 - Teori Limit Fungsi"
author: "Elvina Angelina"
date: 2026-09-22 08:00:00 +0800
categories: [Calculus]
description: Catatan minggu kedua Kalkulus tentang teori limit fungsi, mencakup limit kiri dan kanan serta penyelesaian bentuk tak tentu dengan faktorisasi dan rasionalisasi.
tags: [calculus, limit]
---

## 1. Pengertian Limit

Limit menjelaskan nilai yang didekati oleh suatu fungsi `f(x)` ketika variabel `x` semakin mendekati suatu titik tertentu `a`, tanpa harus tepat berada pada titik tersebut.

`lim (x→a) f(x) = L`

---

## 2. Metode Penyelesaian Limit

### A. Substitusi Langsung (Limit Biasa)

Digunakan jika fungsi merupakan polinom atau kontinu pada titik yang didekati. Cukup masukkan nilai `x = a` langsung ke dalam fungsi.

### B. Limit Kiri dan Limit Kanan (Fungsi Potongan)

Digunakan untuk fungsi bercabang (*piecewise*).

- **Limit Kiri (`lim (x→a⁻) f(x)`):** Mendekati `a` dari arah kiri (`x < a`).
- **Limit Kanan (`lim (x→a⁺) f(x)`):** Mendekati `a` dari arah kanan (`x > a`).
- **Syarat Limit Ada:** Nilai limit kiri dan limit kanan harus sama, yaitu:

`lim (x→a⁻) f(x) = lim (x→a⁺) f(x)`

### C. Limit Aljabar (Bentuk Tak Tentu `0/0`)

Jika substitusi langsung menghasilkan bentuk tak tentu `0/0`, sederhanakan fungsi terlebih dahulu:

1. **Faktorisasi (untuk bentuk polinom):** Faktorkan pembilang dan/atau penyebut, lalu coret faktor yang sama sebelum melakukan substitusi ulang.
   - `a² - b² = (a - b)(a + b)`
   - `a³ - b³ = (a - b)(a² + ab + b²)`
2. **Merasionalkan (untuk bentuk akar):** Kalikan pembilang dan penyebut dengan bentuk sekawannya.
   - `(√A - √B)(√A + √B) = A - B`

---

## 3. Catatan Penting (Hal yang Harus Dihindari)

- Bentuk `0/0` **bukan** bernilai `0` ataupun tak hingga, melainkan bentuk tak tentu yang wajib disederhanakan.
- Saat merasionalkan bentuk akar, pastikan **pembilang dan penyebut** sama-sama dikalikan dengan bentuk sekawan.

---

## 4. Latihan Soal dan Jawaban

![Latihan Week 2 - Limit Substitusi, Limit Kiri, dan Limit Kanan](/assets/img/posts/calculus/week-2-latihan-1.png){: w="350" }
_Soal 1-3: Limit dengan substitusi langsung. Soal 4-7: Limit kiri dan limit kanan pada fungsi potongan (soal 7 berlanjut ke gambar berikutnya)_

![Latihan Week 2 - Limit Faktorisasi dan Rasionalisasi](/assets/img/posts/calculus/week-2-latihan-2.png){: w="350" }
_Lanjutan soal 7 (limit kanan). Soal 8-12: Limit bentuk 0/0 dengan faktorisasi. Soal 13-15: Limit bentuk akar dengan perkalian sekawan_