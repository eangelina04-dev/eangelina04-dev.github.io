---
title: "Week 11 - Maksimum dan Minimum Fungsi Dua Peubah"
author: "Elvina Angelina"
date: 2026-11-24 08:00:00 +0800
categories: [Calculus]
description: Catatan minggu kesebelas Kalkulus tentang menentukan maksimum, minimum, dan titik pelana fungsi dua peubah dengan turunan parsial dan uji turunan kedua, beserta studi kasus optimasi keuntungan produksi.
tags: [calculus, turunan parsial, optimasi, titik kritis]
---

## 1. Titik Kritis

Untuk `z = f(x, y)`, **titik kritis** adalah titik ketika kedua turunan parsial pertama bernilai nol secara bersamaan:

- `f_x(x, y) = 0`
- `f_y(x, y) = 0`

Pasangan `(x, y)` yang memenuhi kedua persamaan itu adalah kandidat titik maksimum, minimum, atau titik pelana, sehingga masih perlu diuji.

**Contoh 1:** tentukan titik kritis dari `f(x, y) = x² + y² - 4x - 6y + 13`.

- Turunan terhadap `x`: `f_x = 2x - 4`
- Turunan terhadap `y`: `f_y = 2y - 6`

Samakan dengan nol:

- `2x - 4 = 0` → `x = 2`
- `2y - 6 = 0` → `y = 3`

Titik kritisnya adalah `(2, 3)`.

---

## 2. Turunan Parsial Kedua

Untuk mengklasifikasikan titik kritis, dibutuhkan turunan parsial kedua:

- `f_xx = ∂²f/∂x²`
- `f_yy = ∂²f/∂y²`
- `f_xy = ∂²f/∂y∂x` dan `f_yx = ∂²f/∂x∂y`

Jika turunan keduanya kontinu, berlaku `f_xy = f_yx`.

---

## 3. Uji Turunan Kedua

Hitung diskriminan pada titik kritis:

`D = f_xx · f_yy - (f_xy)²`

| Kondisi D | Kondisi f_xx | Kesimpulan |
|-----------|--------------|------------|
| `D > 0` | `f_xx > 0` | Minimum lokal |
| `D > 0` | `f_xx < 0` | Maksimum lokal |
| `D < 0` | bebas | Titik pelana (*saddle point*) |
| `D = 0` | bebas | Tidak dapat disimpulkan |

---

## 4. Contoh Penyelesaian

### A. Minimum Lokal

**Contoh 2:** lanjutan Contoh 1, `f(x, y) = x² + y² - 4x - 6y + 13` dengan titik kritis `(2, 3)`.

Turunan kedua:

`f_xx = 2`, `f_yy = 2`, `f_xy = 0`

Diskriminan:

`D = (2)(2) - (0)² = 4`

Karena `D > 0` dan `f_xx > 0`, titik `(2, 3)` adalah **minimum lokal**.

Nilai minimumnya:

`f(2, 3) = 2² + 3² - 4(2) - 6(3) + 13 = 4 + 9 - 8 - 18 + 13 = 0`

### B. Maksimum Lokal

**Contoh 3:** `f(x, y) = -x² - 2y² + 4x + 8y + 5`

Turunan pertama:

- `f_x = -2x + 4 = 0` → `x = 2`
- `f_y = -4y + 8 = 0` → `y = 2`

Titik kritis: `(2, 2)`.

Turunan kedua:

`f_xx = -2`, `f_yy = -4`, `f_xy = 0`

Diskriminan:

`D = (-2)(-4) - (0)² = 8`

Karena `D > 0` dan `f_xx < 0`, titik `(2, 2)` adalah **maksimum lokal**.

Nilai maksimumnya:

`f(2, 2) = -4 - 8 + 8 + 16 + 5 = 17`

### C. Titik Pelana

**Contoh 4:** `f(x, y) = x² - y² + 2x - 4y`

Turunan pertama:

- `f_x = 2x + 2 = 0` → `x = -1`
- `f_y = -2y - 4 = 0` → `y = -2`

Titik kritis: `(-1, -2)`.

Turunan kedua:

`f_xx = 2`, `f_yy = -2`, `f_xy = 0`

Diskriminan:

`D = (2)(-2) - (0)² = -4`

Karena `D < 0`, titik `(-1, -2)` adalah **titik pelana**, yaitu bukan maksimum maupun minimum lokal.

---

## 5. Studi Kasus: Optimasi Keuntungan Produksi

Sebuah perusahaan memproduksi Produk A dan Produk B, dengan `x` dan `y` sebagai jumlah produksi masing-masing. Fungsi keuntungannya:

`P(x, y) = 100x + 80y - 2x² - y² - xy`

Pertanyaan: berapa produksi A dan B yang memberi keuntungan maksimum, berapa keuntungan maksimumnya, dan mengapa hasil itu benar-benar maksimum?

**Langkah 1.** Turunan parsial pertama:

- `P_x = 100 - 4x - y`
- `P_y = 80 - 2y - x`

**Langkah 2.** Titik kritis. Samakan dengan nol, lalu susun sistem persamaan:

- `4x + y = 100`
- `x + 2y = 80`

Dari persamaan pertama, `y = 100 - 4x`. Substitusikan ke persamaan kedua:

`x + 2(100 - 4x) = 80`

`x + 200 - 8x = 80`

`-7x = -120` → `x = 120/7`

`y = 100 - 4(120/7) = 220/7`

Titik kritisnya adalah `(120/7, 220/7)`.

**Langkah 3.** Uji dengan turunan kedua:

`P_xx = -4`, `P_yy = -2`, `P_xy = -1`

`D = (-4)(-2) - (-1)² = 8 - 1 = 7`

Karena `D > 0` dan `P_xx < 0`, titik kritis adalah **maksimum lokal**.

**Langkah 4.** Keuntungan maksimum:

`P(120/7, 220/7) = 100(120/7) + 80(220/7) - 2(120/7)² - (220/7)² - (120/7)(220/7)`

`P = 29600/7 - 103600/49 = 14800/7 ≈ 2114,29`

**Interpretasi:**

- Keuntungan maksimum tercapai pada `x ≈ 17,14` satuan Produk A dan `y ≈ 31,43` satuan Produk B, dengan keuntungan sekitar `2114,29`.
- Hasil ini adalah maksimum **global** untuk model pada seluruh bidang real, karena `D > 0` dan `P_xx < 0` (fungsi kuadratik yang cekung ke bawah).
- Dalam praktik, jumlah produk harus bilangan bulat, sehingga perlu dicek kombinasi bilangan bulat terdekat.

---

## 6. Ringkasan Langkah

1. Hitung turunan parsial pertama terhadap setiap variabel.
2. Samakan semuanya dengan nol, lalu selesaikan sistem persamaannya untuk mendapat titik kritis.
3. Hitung turunan parsial kedua `f_xx`, `f_yy`, dan `f_xy`.
4. Hitung `D = f_xx · f_yy - (f_xy)²`.
5. Klasifikasikan titik kritis berdasarkan `D` dan `f_xx`.
6. Substitusikan titik kritis ke fungsi awal untuk mendapat nilai fungsinya.

---

