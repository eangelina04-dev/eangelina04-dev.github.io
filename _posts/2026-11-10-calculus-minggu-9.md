---
title: "Week 9 - Fungsi Peubah Banyak dan Turunan Parsial"
author: "Elvina Angelina"
date: 2026-11-10 08:00:00 +0800
categories: [Calculus]
description: Catatan minggu kesembilan Kalkulus tentang fungsi peubah banyak, domain dan range fungsi dua variabel, turunan parsial orde pertama dan kedua, serta interpretasinya pada kasus produktivitas dan loss function.
tags: [calculus, fungsi peubah banyak, turunan parsial]
---

## 1. Fungsi Peubah Banyak

Fungsi peubah banyak memiliki dua atau lebih variabel bebas. Untuk fungsi dua variabel:

`z = f(x, y)`

- `x` dan `y` adalah **variabel bebas** (input).
- `z` adalah **variabel terikat** (output).

**Contoh:** `f(x, y) = x² + 2y²` dengan `x = 2` dan `y = 3`.

`f(2, 3) = 2² + 2(3)² = 4 + 18 = 22`

**Contoh dalam kasus nyata:** fungsi produktivitas `P(x, y) = 20x + 30y`, dengan `x` jumlah tenaga kerja dan `y` jam operasional mesin.

`P(5, 4) = 20(5) + 30(4) = 100 + 120 = 220`

---

## 2. Domain dan Range

- **Domain** adalah himpunan semua pasangan `(x, y)` yang boleh dimasukkan ke fungsi.
- **Range** adalah himpunan semua nilai output yang dapat dihasilkan.

Syarat domain sama seperti fungsi satu variabel: penyebut tidak boleh nol, dan isi akar kuadrat harus `≥ 0`.

### A. Domain

| Fungsi | Syarat | Domain |
|--------|--------|--------|
| `x² + y²` | tidak ada | semua `(x, y)` di `R²` |
| `√(9 - x² - y²)` | `9 - x² - y² ≥ 0` | `x² + y² ≤ 9` |
| `1 / (x² + y² - 4)` | `x² + y² - 4 ≠ 0` | `x² + y² ≠ 4` |

### B. Range

- `f(x, y) = x² + y²`: karena `x² + y² ≥ 0`, nilai minimumnya `0` di `(0, 0)`, sehingga `R_f = {z ∈ R | z ≥ 0}`.
- `f(x, y) = 5 - x² - y²`: karena `x² + y² ≥ 0`, nilai maksimumnya `5` di `(0, 0)`, sehingga `R_f = {z ∈ R | z ≤ 5}`.

---

## 3. Turunan Parsial

Turunan parsial mengukur perubahan output terhadap **satu variabel**, sementara variabel lainnya dianggap **konstanta**.

- `∂f/∂x`: turunkan terhadap `x`, anggap `y` konstanta.
- `∂f/∂y`: turunkan terhadap `y`, anggap `x` konstanta.

Definisi limitnya:

- `∂f/∂x = lim (h→0) [f(x + h, y) - f(x, y)] / h`
- `∂f/∂y = lim (h→0) [f(x, y + h) - f(x, y)] / h`

Aturan dasarnya sama dengan turunan biasa. Perhatikan bahwa `∂/∂x (yⁿ) = 0` dan `∂/∂x (xy) = y`.

### A. Dengan Definisi Limit

**Contoh:** `f(x, y) = x² + 3xy + 2y²`, tentukan `∂f/∂x`.

`f(x + h, y) - f(x, y) = 2xh + h² + 3hy`

`∂f/∂x = lim (h→0) (2xh + h² + 3hy) / h = lim (h→0) (2x + h + 3y) = 2x + 3y`

### B. Dengan Aturan Turunan

| Fungsi | Turunan terhadap x | Turunan terhadap y |
|--------|------|------|
| `3x² + 2xy + 4y²` | `6x + 2y` | `2x + 8y` |
| `x³y² + 5x²y - 3y³` | `3x²y² + 10xy` | `2x³y + 5x² - 9y²` |
| `e^(2x + 3y)` | `2e^(2x + 3y)` | `3e^(2x + 3y)` |
| `x²/y + 3xy` | `2x/y + 3y` | `-x²/y² + 3x` |

Pada `e^(2x + 3y)`, aturan rantai dipakai: turunan bagian dalam terhadap `x` adalah `2` dan terhadap `y` adalah `3`.

---

## 4. Turunan Parsial Orde Kedua

Ada empat turunan parsial orde kedua:

- `f_xx = ∂²f/∂x²` dan `f_yy = ∂²f/∂y²`
- `f_xy = ∂²f/∂y∂x` (turunkan terhadap `x` dulu, lalu `y`)
- `f_yx = ∂²f/∂x∂y` (turunkan terhadap `y` dulu, lalu `x`)

Jika turunan keduanya kontinu, berlaku `f_xy = f_yx`.

**Contoh:** `f(x, y) = x³y² + 2x²y + 4y³`

Turunan pertama:

- `f_x = 3x²y² + 4xy`
- `f_y = 2x³y + 2x² + 12y²`

Turunan kedua:

- `f_xx = 6xy² + 4y`
- `f_yy = 2x³ + 24y`
- `f_xy = f_yx = 6x²y + 4x`

---

## 5. Interpretasi dan Kaitan dengan Machine Learning

Turunan parsial `∂f/∂x` menunjukkan perkiraan perubahan output ketika `x` berubah sedikit dan variabel lain **dijaga tetap**. Interpretasi ini berlaku untuk perubahan lokal yang kecil.

**Contoh:** `P(x, y) = 20x + 30y - 2x² - y²`

- `∂P/∂x = 20 - 4x`
- `∂P/∂y = 30 - 2y`

Pada kondisi `x = 3` dan `y = 5`:

- `∂P/∂x = 20 - 4(3) = 8`: perubahan kecil pada `x` mengubah `P` sekitar 8 kali perubahan `x` (dengan `y` tetap).
- `∂P/∂y = 30 - 2(5) = 20`: perubahan kecil pada `y` mengubah `P` sekitar 20 kali perubahan `y` (dengan `x` tetap).

### Kaitan dengan Machine Learning

Model sederhana `ŷ = w₁x₁ + w₂x₂ + b` memiliki parameter `w₁`, `w₂`, dan `b`. Kesalahan prediksi dinyatakan dengan **loss function**, misalnya:

`L(w₁, w₂) = (w₁ - 3)² + (w₂ - 2)²`

- `∂L/∂w₁ = 2(w₁ - 3)`
- `∂L/∂w₂ = 2(w₂ - 2)`

Turunan parsial menunjukkan bagaimana nilai loss berubah ketika tiap parameter berubah. Karena itulah turunan parsial menjadi konsep penting dalam Machine Learning.

---
