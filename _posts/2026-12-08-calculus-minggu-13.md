---
title: "Week 13 - Gradient dan Gradient Descent"
author: "Elvina Angelina"
date: 2026-12-08 08:00:00 +0800
categories: [Calculus]
description: Catatan minggu ketiga belas Kalkulus tentang gradient vector, turunan arah, titik kritis dan matriks Hessian, serta metode Gradient Descent untuk fungsi satu dan dua variabel beserta kriteria penghentiannya.
tags: [calculus, gradient, gradient descent, optimasi, multivariabel]
---

## 1. Pendahuluan

Untuk fungsi satu variabel, titik kritis dicari dari `f'(x) = 0`. Untuk fungsi dua variabel atau lebih, turunan parsial dihimpun menjadi **gradient vector**, lalu dicari titik yang memenuhi:

`∇f(x₁, x₂, …, xₙ) = 0`

Pada banyak masalah nyata, persamaan ini sulit atau tidak mungkin diselesaikan secara analitik. Salah satu pendekatan numeriknya adalah **Gradient Descent**, yaitu metode iteratif yang memakai gradient untuk bergerak sedikit demi sedikit menuju titik minimum. Metode ini menjadi fondasi komputasi numerik dan *Machine Learning*.

Materi ini terdiri dari dua bagian:

1. **Bagian I - Gradient:** turunan, turunan parsial, gradient vector, turunan arah, titik kritis, dan matriks Hessian.
2. **Bagian II - Gradient Descent:** aturan pembaruan, peran *learning rate*, contoh satu dan dua variabel, serta kriteria penghentian.

Fungsi contoh utama yang dipakai di seluruh catatan ini:

`f(x, y) = x² + 2y² - 4x - 8y + 20`

---

> **BAGIAN I - GRADIENT**
> Turunan, turunan parsial, gradient vector, turunan arah, dan Hessian
{: .prompt-info }

## 2. Turunan sebagai Laju dan Arah Perubahan

### A. Turunan Pertama Fungsi Satu Variabel

Turunan `f'(x) = dy/dx` menyatakan kemiringan garis singgung kurva di titik `x`.

- Jika `f'(x) > 0`, fungsi sedang **naik**.
- Jika `f'(x) < 0`, fungsi sedang **turun**.
- Jika `f'(x) = 0`, titik tersebut adalah **titik kritis** (stasioner).

Untuk menurunkan nilai fungsi, `x` digeser ke arah yang **berlawanan dengan tanda** `f'(x)`. Gagasan sederhana inilah yang menjadi inti Gradient Descent.

### B. Turunan Parsial

Untuk `z = f(x, y)`, laju perubahan diukur terhadap masing-masing variabel dengan menganggap variabel lain konstan:

`f_x = ∂f/∂x` dan `f_y = ∂f/∂y`

---

## 3. Gradient Vector

### A. Definisi

Turunan-turunan parsial suatu fungsi dihimpun menjadi satu vektor yang disebut **gradient vector**.

- Dua variabel, `f(x, y)`: `∇f = [∂f/∂x, ∂f/∂y]ᵀ`
- Tiga variabel, `f(x, y, z)`: `∇f = [∂f/∂x, ∂f/∂y, ∂f/∂z]ᵀ`
- `n` variabel, `f(x)` dengan `x = [x₁, x₂, …, xₙ]ᵀ`: `∇f = [∂f/∂x₁, ∂f/∂x₂, …, ∂f/∂xₙ]ᵀ`

Untuk fungsi satu variabel, gradient tidak lain adalah turunan biasa `f'(x)`.

**Contoh A:** tentukan gradient dari `f(x, y) = x² + 2y² - 4x - 8y + 20`, lalu evaluasi di titik `(0, 0)`.

Turunan parsial:

- `∂f/∂x = 2x - 4`
- `∂f/∂y = 4y - 8`

Jadi `∇f(x, y) = [2x - 4, 4y - 8]ᵀ`.

Evaluasi di `(0, 0)`:

- `∇f(0, 0) = [-4, -8]ᵀ`
- `‖∇f(0, 0)‖ = √((-4)² + (-8)²) = √80 = 4√5`

Artinya, dari titik `(0, 0)` fungsi naik paling cepat ke arah `[-4, -8]ᵀ` dan turun paling cepat ke arah sebaliknya, `[4, 8]ᵀ`.

### B. Interpretasi Geometris

Grafik `z = f(x, y)` membentuk permukaan di ruang tiga dimensi, sedangkan himpunan titik dengan `f(x, y) = c` membentuk **kurva ketinggian** (*level curve*) pada bidang `xy`. Sifat gradient vector `∇f`:

1. `∇f` menunjuk ke arah kenaikan permukaan paling curam.
2. `-∇f` menunjuk ke arah penurunan paling curam.
3. `‖∇f‖` menyatakan besar kecuraman; makin dekat ke titik stasioner, makin kecil nilainya.
4. `∇f` selalu tegak lurus terhadap kurva ketinggian yang melalui titik tersebut (pada titik reguler, yaitu `∇f ≠ 0`).

---

## 4. Turunan Arah dan Arah Perubahan Tercepat

### A. Definisi Turunan Arah

Misalkan `u = [u₁, u₂]ᵀ` adalah vektor satuan (`‖u‖ = 1`). **Turunan arah** `f` pada arah `u` adalah:

`D_u f = ∇f · u = (∂f/∂x) u₁ + (∂f/∂y) u₂`

Besaran ini mengukur laju perubahan nilai fungsi ketika bergerak tepat ke arah `u`.

### B. Mengapa `-∇f` adalah Arah Penurunan Tercepat

Jika `θ` adalah sudut antara `∇f` dan `u`:

`D_u f = ‖∇f‖ ‖u‖ cos θ = ‖∇f‖ cos θ`

Karena `-1 ≤ cos θ ≤ 1`:

- `D_u f` maksimum, yaitu `+‖∇f‖`, saat `θ = 0°` (`u` searah dengan `∇f`).
- `D_u f` minimum, yaitu `-‖∇f‖`, saat `θ = 180°` (`u` berlawanan arah dengan `∇f`).
- `D_u f = 0` saat `θ = 90°` (`u` menyinggung kurva ketinggian, sehingga nilai fungsi tidak berubah).

Kesimpulannya: **arah kenaikan tercepat = `∇f`**, dan **arah penurunan tercepat = `-∇f`**.

**Contoh B:** untuk `f(x, y) = x² + 2y² - 4x - 8y + 20` di titik `(0, 0)` diketahui `∇f(0, 0) = [-4, -8]ᵀ`.

Arah penurunan tercepat (dinormalkan menjadi vektor satuan):

`u = -∇f(0, 0) / ‖∇f(0, 0)‖ = (1 / 4√5) · [4, 8]ᵀ = (1 / √5) · [1, 2]ᵀ`

Laju penurunan pada arah tersebut:

`D_u f = (-4)(1/√5) + (-8)(2/√5) = -20/√5 = -4√5 = -‖∇f(0, 0)‖`

Tidak ada arah lain dari `(0, 0)` yang menurunkan `f` lebih cepat dari ini.

---

## 5. Titik Kritis dan Matriks Hessian

### A. Titik Kritis

Titik `(x₀, y₀)` disebut titik kritis jika `∇f(x₀, y₀) = 0`. Titik ini adalah **kandidat** titik ekstrem: minimum, maksimum, atau titik pelana.

### B. Matriks Hessian dan Uji Turunan Kedua

Jenis titik kritis ditentukan oleh kelengkungan permukaan, yang dirangkum dalam **matriks Hessian**:

`H_f = [[f_xx, f_xy], [f_yx, f_yy]]`, dengan `D = det(H_f) = f_xx · f_yy - (f_xy)²`

Pada titik kritis:

| Kondisi | Kesimpulan |
|---------|------------|
| `D > 0` dan `f_xx > 0` | Minimum lokal (permukaan cekung ke atas) |
| `D > 0` dan `f_xx < 0` | Maksimum lokal (permukaan cekung ke bawah) |
| `D < 0` | Titik pelana (*saddle point*) |
| `D = 0` | Uji turunan kedua tidak konklusif |

**Contoh C:** titik kritis dan uji Hessian untuk `f(x, y) = x² + 2y² - 4x - 8y + 20`.

Titik kritis, dari `∇f = 0`:

- `2x - 4 = 0` → `x = 2`
- `4y - 8 = 0` → `y = 2`

Titik kritisnya `(2, 2)`, dengan nilai fungsi `f(2, 2) = 4 + 8 - 8 - 16 + 20 = 8`.

Uji Hessian: `f_xx = 2`, `f_yy = 4`, dan `f_xy = f_yx = 0`.

`D = (2)(4) - 0² = 8`

Karena `D > 0` dan `f_xx = 2 > 0`, titik `(2, 2)` adalah **minimum lokal**. Karena `H_f` definit positif di seluruh domain (fungsinya konveks), titik ini juga **minimum global** dengan nilai minimum `f(2, 2) = 8`.

Pada contoh ini titik kritis mudah dicari secara analitik. Pada fungsi yang rumit hal itu tidak selalu mungkin, dan di situlah Gradient Descent berperan.

### Ringkasan Bagian I

- Turunan dan turunan parsial mengukur laju perubahan fungsi.
- Gradient vector `∇f` menghimpun semua turunan parsial dan menunjuk ke arah kenaikan tercepat.
- `-∇f` adalah arah penurunan tercepat, dengan laju `-‖∇f‖`.
- Titik kritis memenuhi `∇f = 0`; jenisnya ditentukan oleh matriks Hessian.

---

> **BAGIAN II - GRADIENT DESCENT**
> Memanfaatkan gradient untuk mencari titik minimum secara iteratif
{: .prompt-info }

## 6. Konsep Dasar Gradient Descent

Bagian I menunjukkan bahwa `-∇f` adalah arah penurunan tercepat. Gradient Descent memanfaatkan fakta ini berulang kali: dari posisi sekarang, ambil langkah kecil ke arah `-∇f`, hitung ulang gradient di posisi baru, lalu ulangi sampai mendekati titik minimum.

**Aturan pembaruan** untuk fungsi `n` variabel:

`x_(k+1) = x_k - α ∇f(x_k)`

- `x_k`: posisi pada iterasi ke-`k`, dengan `x₀` sebagai titik awal.
- `∇f(x_k)`: gradient vector yang dievaluasi di posisi `x_k`.
- `α > 0`: *learning rate* atau ukuran langkah (*step size*). `α` adalah **hiperparameter** yang dipilih sebelum iterasi dimulai, bukan turunan dan bukan nilai minimum fungsi.

Pengaruh `α`: terlalu kecil membuat konvergensi sangat lambat, sedangkan terlalu besar membuat langkah melompati minimum sehingga iterasi berosilasi atau divergen.

---

## 7. Gradient Descent untuk Fungsi Satu Variabel

Untuk satu variabel, gradient adalah turunan biasa: `x_(k+1) = x_k - α f'(x_k)`.

**Contoh 1:** `f(x) = x² - 6x + 13` dengan titik awal `x₀ = 0` dan `α = 0,1`.

**Langkah 1.** Turunan pertama: `f'(x) = 2x - 6`, sehingga `x_(k+1) = x_k - 0,1(2x_k - 6)`.

**Langkah 2.** Tiga iterasi pertama:

- `x₁ = 0 - 0,1(2(0) - 6) = 0,6`
- `x₂ = 0,6 - 0,1(2(0,6) - 6) = 1,08`
- `x₃ = 1,08 - 0,1(2(1,08) - 6) = 1,464`

| Iterasi `k` | `x_k` | `f'(x_k)` | `f(x_k)` |
|:-----------:|:-----:|:---------:|:--------:|
| 0 | 0,0000 | -6,0000 | 13,0000 |
| 1 | 0,6000 | -4,8000 | 9,7600 |
| 2 | 1,0800 | -3,8400 | 7,6864 |
| 3 | 1,4640 | -3,0720 | 6,3593 |

**Langkah 3.** Bandingkan dengan solusi analitik. Dari `f'(x) = 2x - 6 = 0` diperoleh `x = 3` dengan `f(3) = 4`. Tabel menunjukkan `x_k` terus mendekati `3` dan `f(x_k)` terus menurun menuju `4`.

**Pengaruh learning rate:** aturan iterasi di atas dapat ditulis `x_(k+1) - 3 = (1 - 2α)(x_k - 3)`. Dengan `α = 0,1` jarak ke minimum menyusut 20% per iterasi. Dengan `α = 1` iterasi hanya melompat bolak-balik antara `x = 0` dan `x = 6`, dan dengan `α > 1` iterasi menjauh dari minimum. Jadi untuk fungsi ini, Gradient Descent konvergen jika dan hanya jika `0 < α < 1`.

---

## 8. Gradient Descent untuk Fungsi Dua Variabel

Kedua variabel diperbarui **secara bersamaan** (*simultaneous update*) menggunakan gradient yang dievaluasi di posisi lama `(x_k, y_k)`:

- `x_(k+1) = x_k - α f_x(x_k, y_k)`
- `y_(k+1) = y_k - α f_y(x_k, y_k)`

**Contoh 2:** `f(x, y) = x² + 2y² - 4x - 8y + 20` dengan titik awal `(0, 0)` dan `α = 0,1`.

**Langkah 1.** Gradient (dari Contoh A): `∇f = [2x - 4, 4y - 8]ᵀ`, sehingga:

- `x_(k+1) = x_k - 0,1(2x_k - 4)`
- `y_(k+1) = y_k - 0,1(4y_k - 8)`

**Langkah 2.** Tiga iterasi pertama:

- Iterasi 1 (`∇f = [-4, -8]ᵀ`): `x₁ = 0,4` dan `y₁ = 0,8`
- Iterasi 2 (`∇f = [-3,2; -4,8]ᵀ`): `x₂ = 0,72` dan `y₂ = 1,28`
- Iterasi 3 (`∇f = [-2,56; -2,88]ᵀ`): `x₃ = 0,976` dan `y₃ = 1,568`

| Iterasi `k` | `x_k` | `y_k` | `f(x_k, y_k)` |
|:-----------:|:-----:|:-----:|:-------------:|
| 0 | 0,0000 | 0,0000 | 20,0000 |
| 1 | 0,4000 | 0,8000 | 13,4400 |
| 2 | 0,7200 | 1,2800 | 10,6752 |
| 3 | 0,9760 | 1,5680 | 9,4218 |

**Langkah 3.** Bandingkan dengan solusi analitik. Dari Contoh C, minimum berada di `(2, 2)` dengan `f(2, 2) = 8`. Iterasi bergerak mendekati `(2, 2)` dan nilai fungsi turun menuju `8`. Variabel `y` mendekat lebih cepat karena kelengkungan pada arah `y` lebih besar (`f_yy = 4 > f_xx = 2`).

Untuk fungsi tiga variabel `f(x, y, z)`, caranya sama: tambahkan satu baris `z_(k+1) = z_k - α f_z(x_k, y_k, z_k)`.

---

## 9. Kriteria Penghentian

Karena bersifat iteratif, Gradient Descent memerlukan syarat berhenti. Dengan toleransi kecil `ε > 0` (misalnya `ε = 10⁻⁴`), kriteria yang umum dipakai:

1. **Norma gradient cukup kecil:** `‖∇f(x_k)‖ < ε`.
2. **Perubahan posisi sangat kecil:** `‖x_(k+1) - x_k‖ < ε`.
3. **Batas jumlah iterasi:** `k ≥ k_max`, sebagai pengaman jika kriteria lain tidak pernah terpenuhi (misalnya ketika `α` terlalu besar).

**Catatan:** kriteria ini menandakan konvergensi menuju **titik stasioner**, bukan jaminan minimum global. Pada fungsi non-konveks, hasilnya bergantung pada titik awal dan bisa berhenti di minimum lokal atau di dekat titik pelana.

---

## 10. Kesimpulan

Turunan parsial membentuk gradient vector, turunan arah membuktikan bahwa `-∇f` adalah arah penurunan tercepat, dan Gradient Descent memakai arah tersebut berulang kali. Untuk fungsi satu, dua, maupun `n` variabel, intinya terangkum dalam satu persamaan:

`x_(k+1) = x_k - α ∇f(x_k)`

Ketika titik kritis dapat dicari secara analitik, Gradient Descent memberikan hasil yang sama secara bertahap. Ketika tidak dapat, Gradient Descent tetap bisa dijalankan karena yang dibutuhkan hanyalah kemampuan menghitung gradient.

---