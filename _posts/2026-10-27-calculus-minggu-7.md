---
title: "Week 7 - Teknik Turunan dan Aplikasinya"
author: "Elvina Angelina"
date: 2026-10-27 08:00:00 +0800
categories: [Calculus]
description: Catatan minggu ketujuh Kalkulus tentang turunan dengan definisi limit, turunan bentuk akar dan pecahan, aturan rantai tiga tingkat, serta aplikasi turunan pada nilai optimal dan gerak benda.
tags: [calculus, turunan, aturan rantai, aplikasi turunan]
---

## 1. Turunan dengan Definisi Limit

Jika soal meminta definisi, jangan langsung memakai aturan turunan. Pakai:

`f'(x) = lim (h→0) [f(x + h) - f(x)] / h`

Langkah pengerjaan: substitusikan `f(x + h)` dan `f(x)`, sederhanakan pecahan, lalu hitung limitnya.

**Soal 1.** Tentukan turunan pertama dari `g(x) = 1 / x²` dengan definisi turunan.

**Jawab:**

`g'(x) = lim (h→0) [1/(x + h)² - 1/x²] / h`

Samakan penyebut di pembilang:

`1/(x + h)² - 1/x² = [x² - (x + h)²] / [x²(x + h)²] = (-2xh - h²) / [x²(x + h)²]`

Substitusikan kembali, lalu sederhanakan dengan mencoret `h`:

`g'(x) = lim (h→0) (-2xh - h²) / (h · x²(x + h)²) = lim (h→0) (-2x - h) / [x²(x + h)²]`

Hitung limit dengan substitusi `h = 0`:

`g'(x) = -2x / (x² · x²) = -2/x³`

**Kesimpulan:** turunan pertama `g(x) = 1/x²` adalah `g'(x) = -2/x³`.

---

## 2. Turunan Bentuk Akar dan Pecahan

Ubah dulu setiap suku menjadi bentuk pangkat, baru gunakan aturan pangkat `d/dx x^n = n x^(n-1)`.

| Bentuk awal | Bentuk pangkat |
|-------------|----------------|
| `√x` | `x^(1/2)` |
| `∛x` | `x^(1/3)` |
| `1 / x^n` | `x^(-n)` |
| `1 / √x` | `x^(-1/2)` |

**Soal 2.** Tentukan turunan pertama dari `f(x) = 4√x + 3/x - 2/√x + 5`.

**Jawab:**

Ubah setiap suku ke bentuk pangkat:

`f(x) = 4x^(1/2) + 3x^(-1) - 2x^(-1/2) + 5`

Turunkan tiap suku dengan aturan pangkat:

- `d/dx [4x^(1/2)] = 4 · (1/2) x^(-1/2) = 2x^(-1/2)`
- `d/dx [3x^(-1)] = 3 · (-1) x^(-2) = -3x^(-2)`
- `d/dx [-2x^(-1/2)] = -2 · (-1/2) x^(-3/2) = x^(-3/2)`
- `d/dx [5] = 0`

Gabungkan:

`f'(x) = 2x^(-1/2) - 3x^(-2) + x^(-3/2)`

Dalam bentuk akar dan pecahan:

`f'(x) = 2/√x - 3/x² + 1/(x√x)`

**Kesimpulan:** turunan pertama fungsi tersebut adalah `f'(x) = 2/√x - 3/x² + 1/(x√x)`.

---

## 3. Aturan Rantai Tiga Tingkat

Untuk `y = f(v)`, `v = g(u)`, dan `u = h(x)`:

`dy/dx = dy/dv · dv/du · du/dx`

Tuliskan fungsi luar, fungsi antara, dan fungsi dalam secara eksplisit, lalu turunkan dari luar ke dalam.

**Soal 3.** Tentukan `dy/dx` dari `y = [2 + (x² + 1)⁵]⁵`.

**Jawab:**

- Fungsi dalam: `u = x² + 1`
- Fungsi antara: `v = 2 + u⁵`
- Fungsi luar: `y = v⁵`

Turunan tiap tingkat:

- `dy/dv = 5v⁴`
- `dv/du = 5u⁴`
- `du/dx = 2x`

Kalikan ketiganya:

`dy/dx = 5v⁴ · 5u⁴ · 2x = 50x · u⁴ · v⁴`

Kembalikan ke bentuk `x` dengan `u = x² + 1` dan `v = 2 + (x² + 1)⁵`:

`dy/dx = 50x (x² + 1)⁴ [2 + (x² + 1)⁵]⁴`

**Kesimpulan:** `dy/dx = 50x (x² + 1)⁴ [2 + (x² + 1)⁵]⁴`.

---

## 4. Aplikasi: Nilai Optimal

Langkah pengerjaan:

1. Tulis fungsi yang akan dioptimalkan, lalu gunakan syarat soal untuk membuatnya hanya bergantung pada **satu variabel**.
2. Cari titik kritis dari `f'(x) = 0`.
3. Uji dengan turunan kedua: `f''(x) < 0` berarti maksimum, dan `f''(x) > 0` berarti minimum.
4. Hitung nilai optimalnya dan tulis kesimpulan sesuai pertanyaan.

**Soal 4.** Seorang petani memiliki pagar sepanjang 40 meter untuk membuat kandang berbentuk persegi panjang. Seluruh pagar dipakai untuk keempat sisi kandang. Jika panjang kandang `x` meter dan lebarnya `y` meter, hitung luas maksimum kandang tersebut.

**Jawab:**

Seluruh pagar dipakai untuk keempat sisi, sehingga keliling kandang adalah 40 meter:

`2x + 2y = 40` → `y = 20 - x`

Luas kandang dinyatakan dalam satu variabel:

`L(x) = x · y = x(20 - x) = 20x - x²`

Cari titik kritis:

`L'(x) = 20 - 2x = 0` → `x = 10`, sehingga `y = 20 - 10 = 10`

Uji dengan turunan kedua:

`L''(x) = -2 < 0`

Karena `L''(10) < 0`, maka `x = 10` memberi **luas maksimum**:

`L(10) = 20(10) - 10² = 200 - 100 = 100`

**Kesimpulan:** luas maksimum kandang adalah `100 m²`, dicapai ketika `x = y = 10` meter (kandang berbentuk persegi).

---

## 5. Aplikasi: Gerak Benda

Jika `s(t)` adalah posisi terhadap waktu:

- `v(t) = s'(t)`
- `a(t) = v'(t) = s''(t)`

Makna tanda:

- `v > 0`: bergerak ke arah positif, dan `v < 0`: bergerak ke arah negatif.
- `v = 0`: benda berhenti sesaat.
- `v` dan `a` **searah** (tanda sama): benda bertambah cepat.
- `v` dan `a` **berlawanan** (tanda beda): benda melambat.
- `a = 0`: kecepatan tidak sedang berubah pada saat itu.

**Soal 5.** Posisi sebuah robot pada lintasan lurus dinyatakan oleh `s(t) = t³ - 6t² + 9t + 2`, dengan `s` dalam meter dan `t` dalam sekon (`t ≥ 0`). Tentukan `v(t)` dan `a(t)`, nilai keduanya saat `t = 2` sekon, kapan robot berhenti sesaat, serta makna fisik tanda kecepatan dan percepatan pada `t = 2`.

**Jawab:**

Fungsi kecepatan (turunan pertama):

`v(t) = s'(t) = 3t² - 12t + 9 = 3(t - 1)(t - 3)`

Fungsi percepatan (turunan kedua):

`a(t) = v'(t) = s''(t) = 6t - 12`

Nilai saat `t = 2` sekon:

- `v(2) = 3(2)² - 12(2) + 9 = 12 - 24 + 9 = -3 m/s`
- `a(2) = 6(2) - 12 = 0 m/s²`

Robot berhenti sesaat ketika `v(t) = 0`:

`3(t - 1)(t - 3) = 0` → `t = 1` atau `t = 3`

Kedua nilai memenuhi `t ≥ 0`.

Makna fisik pada `t = 2` sekon:

- `v(2) = -3 < 0`: robot sedang bergerak ke arah **negatif** (berbalik arah atau mundur) dengan laju 3 m/s.
- `a(2) = 0`: pada saat itu kecepatan robot tidak sedang berubah. Karena `a(t) = 6(t - 2)` berganti tanda dari negatif ke positif di `t = 2`, kecepatan robot berada pada nilai terendahnya, yaitu `-3 m/s`.

**Kesimpulan:** `v(t) = 3t² - 12t + 9` dan `a(t) = 6t - 12`. Pada `t = 2` sekon, `v = -3 m/s` dan `a = 0 m/s²`. Robot berhenti sesaat pada `t = 1` sekon dan `t = 3` sekon.

---