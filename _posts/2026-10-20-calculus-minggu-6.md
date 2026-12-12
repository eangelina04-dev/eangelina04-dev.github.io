---
title: "Week 6 - Teknik Turunan dan Aturan Rantai"
author: "Elvina Angelina"
date: 2026-10-20 08:00:00 +0800
categories: [Calculus]
description: Catatan minggu keenam Kalkulus tentang teknik turunan fungsi aljabar, meliputi aturan perkalian, aturan pembagian, dan aturan rantai beserta contohnya.
tags: [calculus, turunan, aturan rantai]
---

## 1. Aturan Dasar yang Perlu Diingat

| Fungsi | Turunan |
|--------|---------|
| `c` | `0` |
| `x^n` | `n x^(n-1)` |
| `c x^n` | `c · n x^(n-1)` |
| `f(x) ± g(x)` | `f'(x) ± g'(x)` |

**Contoh:** `f(x) = 3x⁴ - 2x² + 7`, maka `f'(x) = 12x³ - 4x`.

---

## 2. Aturan Perkalian

Jika `y = f(x) g(x)`, maka:

`y' = f'(x) g(x) + f(x) g'(x)`

**Contoh:** `y = (x² + 1)(3x + 2)`

Misalkan `u = x² + 1` dan `v = 3x + 2`, sehingga `u' = 2x` dan `v' = 3`.

`y' = 2x(3x + 2) + 3(x² + 1) = 9x² + 4x + 3`

---

## 3. Aturan Pembagian

Jika `y = f(x) / g(x)`, maka:

`y' = [f'(x) g(x) - f(x) g'(x)] / [g(x)]²`

**Contoh:** `y = (x² + 3) / (x + 1)`

Misalkan `f = x² + 3` dan `g = x + 1`, sehingga `f' = 2x` dan `g' = 1`.

`y' = [2x(x + 1) - (x² + 3)] / (x + 1)² = (x² + 2x - 3) / (x + 1)²`

---

## 4. Aturan Rantai

Aturan rantai dipakai ketika suatu fungsi berada **di dalam** fungsi lain, misalnya `(x² + 1)⁵`, dengan bagian dalam `x² + 1` dan bagian luar `(·)⁵`.

Jika `y = f(g(x))`, maka:

`y' = f'(g(x)) · g'(x)`

Singkatnya: **turunan luar × turunan dalam**.

Langkah pengerjaan:

1. Tentukan fungsi luar dan fungsi dalam.
2. Turunkan fungsi luar (bagian dalam dibiarkan seperti semula).
3. Turunkan fungsi dalam.
4. Kalikan keduanya.

**Contoh:** `y = (2x³ + x)⁸`

- Turunan luar: `8(2x³ + x)⁷`
- Turunan dalam: `6x² + 1`

`y' = 8(2x³ + x)⁷ (6x² + 1)`

### Aturan Rantai Bertingkat

Jika ada lebih dari dua lapisan, turunkan lapisan demi lapisan dari luar ke dalam, lalu kalikan semuanya.

**Contoh:** `y = ((x² + 1)³ + 5)²`

`y' = 2((x² + 1)³ + 5) · 3(x² + 1)² · 2x = 12x(x² + 1)²((x² + 1)³ + 5)`

---

## 5. Memilih Teknik yang Tepat

| Bentuk | Teknik |
|--------|--------|
| `x⁵` | Pangkat |
| `3x⁴ - 2x` | Penjumlahan |
| `(x² + 1)(x - 3)` | Perkalian |
| `(x² + 1) / (x - 1)` | Pembagian |
| `(x² + 1)⁴` | Rantai |

---

## 6. Kesalahan Umum

- **Lupa mengalikan turunan bagian dalam.** `(x² + 1)⁵` tidak diturunkan menjadi `5(x² + 1)⁴`, tetapi menjadi `10x(x² + 1)⁴`.
- **Menurunkan pembilang dan penyebut secara terpisah** pada bentuk pecahan. Gunakan aturan pembagian.

---
