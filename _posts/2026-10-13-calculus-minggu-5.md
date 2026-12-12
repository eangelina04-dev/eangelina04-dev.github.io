---
title: "Week 5 - Pengantar Turunan"
author: "Elvina Angelina"
date: 2026-10-13 08:00:00 +0800
categories: [Calculus]
description: Catatan minggu kelima Kalkulus yang memperkenalkan turunan, mulai dari definisi, aproksimasi linear, aturan dasar turunan, hingga turunan kedua.
tags: [calculus, turunan]
---

## 1. Definisi Turunan

Turunan adalah **laju perubahan sesaat** suatu fungsi, yaitu kemiringan garis singgung pada suatu titik.

`f'(x₀) = lim (x→x₀) [f(x) - f(x₀)] / (x - x₀)`

Dengan memisalkan `h = x - x₀`, bentuk yang sama dapat ditulis sebagai:

`f'(x) = lim (h→0) [f(x + h) - f(x)] / h`

Notasi lain untuk turunan adalah `d/dx f(x)`. Notasi ini bukan pecahan, jadi `d` tidak bisa dicoret.

---

## 2. Aproksimasi Linear

Untuk `x` yang dekat dengan `x₀`:

`f(x) ≈ f(x₀) + f'(x₀)(x - x₀)`

**Contoh:** hampiri `2,01²` dengan `f(x) = x²` dan `x₀ = 2`.

- `f(2) = 4` dan `f'(x) = 2x`, sehingga `f'(2) = 4`.
- `2,01² ≈ 4 + 4(0,01) = 4,04`.

Nilai sebenarnya adalah `4,0401`, jadi hampirannya sudah cukup dekat.

---

## 3. Aturan Dasar Turunan

| Aturan | Rumus |
|--------|-------|
| Konstanta | `d/dx c = 0` |
| Pangkat | `d/dx x^n = n x^(n-1)` |
| Kelipatan konstanta | `d/dx [c · f(x)] = c · f'(x)` |
| Jumlah dan selisih | `d/dx [f(x) ± g(x)] = f'(x) ± g'(x)` |

Aturan kelipatan konstanta dan aturan jumlah bersama-sama disebut **sifat linear** turunan. Aturan pangkat berlaku untuk semua bilangan real `n`, misalnya:

- `d/dx √x = 1 / (2√x)`
- `d/dx (1/x) = -1/x²`

**Contoh:** `f(x) = x⁷ - 4x³ + x + 2`

`f'(x) = 7x⁶ - 12x² + 1`

---

## 4. Turunan Kedua

Turunan kedua adalah turunan dari turunan:

`f''(x) = d/dx f'(x)`

Jika `f(t)` adalah posisi terhadap waktu, maka `f'(t)` adalah kecepatan dan `f''(t)` adalah percepatan.

**Contoh:** bola yang dilempar ke atas memiliki posisi `f(t) = -16t² + 48t + 4`.

- Kecepatan: `f'(t) = -32t + 48`, sehingga `f'(1) = 16`.
- Percepatan: `f''(t) = -32` (konstan ke bawah).

---

