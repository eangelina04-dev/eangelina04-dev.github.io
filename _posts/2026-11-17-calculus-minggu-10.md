---
title: "Week 10 - Aturan Rantai Fungsi Multivariabel"
author: "Elvina Angelina"
date: 2026-11-17 08:00:00 +0800
categories: [Calculus]
description: Catatan minggu kesepuluh Kalkulus tentang aturan rantai (chain rule) untuk fungsi multivariabel, mulai dari fungsi dua variabel hingga tiga variabel dengan satu atau dua variabel bebas.
tags: [calculus, aturan rantai, turunan parsial, multivariabel]
---

## 1. Konsep Dasar

Aturan rantai dipakai untuk menurunkan fungsi yang variabelnya bergantung pada fungsi lain.

Misalkan `z = f(x, y)`, tetapi `x = g(t)` dan `y = h(t)`. Maka `z` juga bergantung pada `t`:

`t → (x, y) → z`

Istilah yang dipakai:

- **Fungsi utama:** `z = f(x, y)`, diturunkan dengan turunan parsial.
- **Variabel antara:** `x` dan `y`, diturunkan terhadap variabel bebas.
- **Variabel bebas:** `t` (atau `u` dan `v`).

Langkah umum pengerjaan:

1. Turunkan fungsi utama (turunan parsial).
2. Turunkan variabel antara terhadap variabel bebas.
3. Substitusikan ke rumus aturan rantai, lalu kembalikan `x` dan `y` ke bentuk `t` (atau `u` dan `v`).

---

## 2. Dua Variabel Antara, Satu Variabel Bebas

Jika `z = f(x, y)` dengan `x = g(t)` dan `y = h(t)`:

`dz/dt = ∂z/∂x · dx/dt + ∂z/∂y · dy/dt`

Bentuk singkatnya: `dz/dt = z_x · x'(t) + z_y · y'(t)`.

**Contoh 1:** `z = x² + 3xy + y²` dengan `x = 2t + 1` dan `y = t² - 1`. Tentukan `dz/dt`.

**Langkah 1.** Turunan parsial fungsi utama:

- `∂z/∂x = 2x + 3y`
- `∂z/∂y = 3x + 2y`

**Langkah 2.** Turunan variabel antara:

- `dx/dt = 2`
- `dy/dt = 2t`

**Langkah 3.** Substitusikan ke rumus:

`dz/dt = (2x + 3y)(2) + (3x + 2y)(2t)`

**Langkah 4.** Kembalikan `x` dan `y` ke bentuk `t`:

`dz/dt = [2(2t + 1) + 3(t² - 1)](2) + [3(2t + 1) + 2(t² - 1)](2t)`

`dz/dt = (3t² + 4t - 1)(2) + (2t² + 6t + 1)(2t)`

`dz/dt = 4t³ + 18t² + 10t - 2`

---

## 3. Dua Variabel Antara, Dua Variabel Bebas

Jika `z = f(x, y)` dengan `x = g(u, v)` dan `y = h(u, v)`:

- `∂z/∂u = ∂z/∂x · ∂x/∂u + ∂z/∂y · ∂y/∂u`
- `∂z/∂v = ∂z/∂x · ∂x/∂v + ∂z/∂y · ∂y/∂v`

**Contoh 2:** `z = x² + xy + 2y²` dengan `x = u² + v` dan `y = u - v²`. Tentukan `∂z/∂u` dan `∂z/∂v`.

**Langkah 1.** Turunan parsial fungsi utama:

- `z_x = 2x + y`
- `z_y = x + 4y`

**Langkah 2.** Turunan variabel antara:

- `x_u = 2u` dan `x_v = 1`
- `y_u = 1` dan `y_v = -2v`

**Langkah 3.** Turunan terhadap `u`:

`∂z/∂u = (2x + y)(2u) + (x + 4y)(1)`

`∂z/∂u = [2(u² + v) + (u - v²)](2u) + [u² + v + 4(u - v²)]`

`∂z/∂u = 4u³ + 3u² + 4uv + 4u - 2uv² + v - 4v²`

**Langkah 4.** Turunan terhadap `v`:

`∂z/∂v = (2x + y)(1) + (x + 4y)(-2v)`

`∂z/∂v = 2(u² + v) + (u - v²) - 2v[u² + v + 4(u - v²)]`

`∂z/∂v = 2u² + u + 2v - 3v² - 2u²v - 8uv + 8v³`

---

## 4. Tiga Variabel, Satu Variabel Bebas

Jika `w = f(x, y, z)` dengan `x = x(t)`, `y = y(t)`, dan `z = z(t)`:

`dw/dt = ∂w/∂x · dx/dt + ∂w/∂y · dy/dt + ∂w/∂z · dz/dt`

Prinsipnya sama seperti dua variabel. Bedanya hanya pada jumlah variabel yang terlibat.

**Contoh 3:** `w = x²y + yz² + 3xz` dengan `x = t + 1`, `y = 2t`, dan `z = t²`. Tentukan `dw/dt`.

**Langkah 1.** Turunan parsial fungsi utama:

- `w_x = 2xy + 3z`
- `w_y = x² + z²`
- `w_z = 2yz + 3x`

**Langkah 2.** Turunan variabel antara:

- `dx/dt = 1`
- `dy/dt = 2`
- `dz/dt = 2t`

**Langkah 3.** Terapkan aturan rantai:

`dw/dt = (2xy + 3z)(1) + (x² + z²)(2) + (2yz + 3x)(2t)`

**Langkah 4.** Substitusikan semua variabel:

`dw/dt = [2(t + 1)(2t) + 3t²] + 2[(t + 1)² + t⁴] + 2t[4t³ + 3(t + 1)]`

`dw/dt = 10t⁴ + 15t² + 14t + 2`

---

## 5. Tiga Variabel, Dua Variabel Bebas

Jika `w = f(x, y, z)` dengan `x`, `y`, dan `z` masing-masing fungsi dari `u` dan `v`:

- `∂w/∂u = w_x · x_u + w_y · y_u + w_z · z_u`
- `∂w/∂v = w_x · x_v + w_y · y_v + w_z · z_v`

**Contoh 4:** `w = x² + y² + z²` dengan `x = u + v`, `y = u² - v`, dan `z = uv`. Tentukan `∂w/∂u` dan `∂w/∂v`.

**Langkah 1.** Turunan parsial fungsi utama:

`w_x = 2x`, `w_y = 2y`, `w_z = 2z`

**Langkah 2.** Turunan variabel antara:

- `x_u = 1` dan `x_v = 1`
- `y_u = 2u` dan `y_v = -1`
- `z_u = v` dan `z_v = u`

**Langkah 3.** Turunan terhadap `u`:

`w_u = 2x(1) + 2y(2u) + 2z(v)`

`w_u = 2(u + v) + 4u(u² - v) + 2uv²`

`w_u = 4u³ + 2u + 2v - 4uv + 2uv²`

**Langkah 4.** Turunan terhadap `v`:

`w_v = 2x(1) + 2y(-1) + 2z(u)`

`w_v = 2(u + v) - 2(u² - v) + 2u²v`

`w_v = 2u + 4v - 2u² + 2u²v`

---

## 6. Ringkasan Rumus

| Bentuk fungsi | Rumus |
|---------------|-------|
| `z = f(x, y)`, dengan `x` dan `y` fungsi dari `t` | `z' = z_x · x' + z_y · y'` |
| `z = f(x, y)`, dengan `x` dan `y` fungsi dari `u` dan `v` | `z_u = z_x · x_u + z_y · y_u` dan `z_v = z_x · x_v + z_y · y_v` |
| `w = f(x, y, z)`, dengan `x`, `y`, `z` fungsi dari `t` | `w' = w_x · x' + w_y · y' + w_z · z'` |
| `w = f(x, y, z)`, dengan `x`, `y`, `z` fungsi dari `u` dan `v` | `w_u = w_x · x_u + w_y · y_u + w_z · z_u` dan `w_v = w_x · x_v + w_y · y_v + w_z · z_v` |

---

## 7. Kesalahan yang Sering Terjadi

- Tidak menghitung seluruh turunan parsial dari fungsi utama.
- Keliru menentukan variabel yang dianggap konstan.
- Lupa mengalikan turunan parsial fungsi utama dengan turunan variabel antara.
- Salah melakukan substitusi variabel antara.
- Mencampuradukkan turunan biasa (`d`) dengan turunan parsial (`∂`).

**Tips:** pisahkan pekerjaan menjadi tiga tahap, yaitu turunkan fungsi utama, turunkan variabel antara, lalu substitusikan ke rumus aturan rantai.

**Cara mengecek hasil:** substitusikan `x` dan `y` ke dalam `z` sehingga `z` menjadi fungsi `t` saja, lalu turunkan langsung. Hasilnya harus sama dengan hasil aturan rantai.

---
