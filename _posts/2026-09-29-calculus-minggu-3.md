---
title: "Week 3 - Persiapan AFL 1"
author: "Elvina Angelina"
date: 2026-09-29 08:00:00 +0800
categories: [Calculus]
description: Catatan minggu ketiga Kalkulus tentang domain fungsi komposisi, invers fungsi, limit aljabar, dan limit fungsi bersyarat, lengkap dengan contoh penyelesaian.
tags: [calculus, AFL, komposisi fungsi, invers fungsi, limit]
---

## 1. Domain Fungsi Komposisi

Domain komposisi dibatasi oleh **dua syarat sekaligus**:

`D_(f∘g) = {x ∈ D_g | g(x) ∈ D_f}`

Langkah pengerjaan:

1. Tentukan `D_g` (syarat akar dan penyebut pada `g`).
2. Tentukan nilai `g(x)` yang **dilarang** oleh `D_f` (misalnya yang membuat penyebut `f` menjadi nol).
3. Gabungkan kedua syarat, lalu tulis dalam bentuk interval.

**Contoh:** `f(x) = 1 / (x - 3)` dan `g(x) = √(x + 1)`.

- Syarat `g`: `x + 1 ≥ 0`, sehingga `x ≥ -1`.
- Syarat `f`: `g(x) ≠ 3`, sehingga `√(x + 1) ≠ 3`, yaitu `x ≠ 8`.

Domain: `D_(f∘g) = [-1, 8) ∪ (8, ∞)`

---

## 2. Invers Fungsi

Fungsi hanya punya invers jika **satu-satu**. Cara mencari invers:

1. Tulis `y = f(x)`.
2. Selesaikan untuk `x` dalam bentuk `y`.
3. Tukar nama peubahnya, sehingga `x = f⁻¹(y)` menjadi `f⁻¹(x)`.

Untuk fungsi pecahan linear, ada pola yang bisa dipakai sebagai pengecekan:

`f(x) = (ax + b) / (cx + d)` → `f⁻¹(x) = (-dx + b) / (cx - a)`

### A. Invers Fungsi Komposisi

`(f ∘ g)⁻¹ = g⁻¹ ∘ f⁻¹`

Urutannya **terbalik**. Namun, untuk mencari **satu nilai** `h⁻¹(k)` dengan `h = f ∘ g`, cara yang lebih singkat adalah menyelesaikan persamaan `h(x) = k`.

**Contoh:** `f(x) = 2x + 1`, `g(x) = x - 3`, `h = f ∘ g`. Tentukan `h⁻¹(7)`.

- `h(x) = 2(x - 3) + 1 = 2x - 5`
- Selesaikan `h(x) = 7`, yaitu `2x - 5 = 7`, sehingga `x = 6`.
- Jadi `h⁻¹(7) = 6`.

### B. Mencari `f⁻¹` dari `g` dan `g ∘ f`

Jika `g` dan `(g ∘ f)` diketahui, maka:

`f⁻¹(k) = a ⇔ f(a) = k ⇔ (g ∘ f)(a) = g(k)`

Jadi cukup hitung `g(k)`, lalu selesaikan `(g ∘ f)(a) = g(k)` untuk `a`. Tidak perlu mencari rumus `f(x)` secara lengkap.

**Contoh:** `g(x) = x + 2` dan `(g ∘ f)(x) = 3x + 1`. Tentukan `f⁻¹(5)`.

- `g(5) = 7`.
- Selesaikan `3a + 1 = 7`, sehingga `a = 2`.
- Jadi `f⁻¹(5) = 2`.

Pengecekan: `f(x) = 3x - 1`, sehingga `f(2) = 5`. Benar.

---

## 3. Limit Fungsi Aljabar

Substitusi langsung yang menghasilkan `0/0` berarti fungsi harus disederhanakan dulu.

- **Faktorisasi** untuk bentuk polinom: faktorkan, coret faktor yang sama, lalu substitusi ulang.
- **Rasionalisasi** untuk bentuk akar: kalikan pembilang **dan** penyebut dengan sekawannya.

Jika limit berbentuk jumlah, tiap suku boleh diselesaikan sendiri-sendiri asalkan masing-masing limitnya ada:

`lim (x→a) [f(x) + g(x)] = lim (x→a) f(x) + lim (x→a) g(x)`

**Contoh:** `lim (x→9) [(x² - 81) / (x - 9) + (√x - 3) / (x - 9)]`

Suku pertama (faktorisasi):

`(x² - 81) / (x - 9) = (x - 9)(x + 9) / (x - 9) = x + 9 → 18`

Suku kedua (rasionalisasi):

`(√x - 3) / (x - 9) · (√x + 3) / (√x + 3) = (x - 9) / [(x - 9)(√x + 3)] = 1 / (√x + 3) → 1/6`

Hasilnya: `18 + 1/6 = 109/6`

---

## 4. Limit Fungsi Bersyarat

Agar limit ada di titik batas `x = c`, limit kiri harus sama dengan limit kanan:

`lim (x→c⁻) f(x) = lim (x→c⁺) f(x)`

Setiap titik batas menghasilkan **satu persamaan**. Jika ada dua parameter (misalnya `a` dan `b`) dan dua titik batas, selesaikan sebagai sistem dua persamaan.

**Contoh:** tentukan `a` agar `f` memiliki limit di `x = 3`, dengan:

- `f(x) = (x² - 9) / (x - 3)` untuk `x < 3`
- `f(x) = 2ax - 1` untuk `x ≥ 3`

Penyelesaian:

- Limit kiri: `(x² - 9) / (x - 3) = x + 3 → 6`.
- Limit kanan: `2a(3) - 1 = 6a - 1`.
- Samakan: `6a - 1 = 6`, sehingga `a = 7/6`.

---

## 5. Kesalahan yang Perlu Dihindari

- Lupa memeriksa syarat `g(x) ∈ D_f` saat menentukan domain komposisi.
- Menulis `(f ∘ g)⁻¹ = f⁻¹ ∘ g⁻¹`. Urutan yang benar adalah `g⁻¹ ∘ f⁻¹`.
- Saat merasionalkan, hanya mengalikan sekawan pada pembilang, padahal penyebut juga harus dikalikan.
- Pada limit bersyarat, hanya memakai satu titik batas padahal soal meminta limit ada di **dua** titik.
- Langkah penyelesaian tidak ditulis, padahal AFL meminta penyelesaian yang sistematis.

---

## 6. Latihan Soal AFL 1 dan Pembahasan

Berikut pembahasan Paket B dan Paket C dari kisi-kisi AFL 1. Kedua paket memiliki pola soal yang sama, sehingga langkahnya mirip dan angkanya saja yang berbeda.

### Paket B

**Soal 1 - Domain Fungsi Komposisi**

`f(x) = (x - 4) / (2x + 1)` dan `g(x) = √(3x + 6)`, tentukan domain `h(x) = (f ∘ g)(x)`.

- Syarat `g`: `3x + 6 ≥ 0`, sehingga `x ≥ -2`.
- Syarat `f`: `g(x) ≠ -1/2`. Karena `√(3x + 6) ≥ 0` untuk semua `x` yang terdefinisi, nilainya tidak pernah sama dengan `-1/2`, sehingga syarat ini tidak membatasi apa pun.

Domain: `D_h = [-2, ∞)`

**Soal 2 - Invers Fungsi Komposisi**

`f(x) = (2x + 5) / (x - 3)` dan `g(x) = 3x + 1`, tentukan `h⁻¹(2)` dengan `h = f ∘ g`.

- `h(x) = f(g(x)) = (2(3x + 1) + 5) / ((3x + 1) - 3) = (6x + 7) / (3x - 2)`
- Selesaikan `h(x) = 2`: `6x + 7 = 2(3x - 2) = 6x - 4`, sehingga `7 = -4`. Ini **tidak mungkin**.
- Cek dengan rumus invers umum: `h⁻¹(y) = (2y + 7) / (3y - 6)`. Untuk `y = 2`, penyebutnya menjadi `0`.

Jadi `h⁻¹(2)` **tidak terdefinisi**. Nilai `2` adalah asimtot datar `h`, yaitu `lim (x→∞) h(x) = 6/3 = 2`, sehingga `2` bukan anggota range `h`.

> Catatan: soal ini tampaknya bermasalah. Pada Paket C soal yang setara, nilai yang ditanyakan (`3`) bukan asimtot datar (`4`), sehingga jawabannya ada. Sebaiknya dikonfirmasi ke dosen.

**Soal 3 - Mencari `f⁻¹` dari `g` dan `g ∘ f`**

`g(x) = (2x - 1) / (x + 2)` dan `(g ∘ f)(x) = (x + 5) / (2x - 1)`, tentukan `f⁻¹(3)`.

Gunakan `f⁻¹(3) = a ⇔ f(a) = 3 ⇔ (g ∘ f)(a) = g(3)`.

- `g(3) = (6 - 1) / (3 + 2) = 1`
- Selesaikan `(a + 5) / (2a - 1) = 1`: `a + 5 = 2a - 1`, sehingga `a = 6`.

Pengecekan: `f(x) = (4x + 9) / (3x - 7)`, sehingga `f(6) = 33 / 11 = 3`. Benar.

Jadi `f⁻¹(3) = 6`

**Soal 4 - Limit Faktorisasi dan Rasionalisasi**

`lim (x→16) [(x² - 256) / (x - 16) + (√(x + 9) - 5) / (x - 16)]`

Suku pertama (faktorisasi):

`(x² - 256) / (x - 16) = (x - 16)(x + 16) / (x - 16) = x + 16 → 32`

Suku kedua (rasionalisasi):

`(√(x + 9) - 5) / (x - 16) · (√(x + 9) + 5) / (√(x + 9) + 5) = ((x + 9) - 25) / [(x - 16)(√(x + 9) + 5)] = 1 / (√(x + 9) + 5) → 1/10`

Hasilnya: `32 + 1/10 = 321/10`

**Soal 5 - Limit Fungsi Bersyarat**

Agar limit ada di `x = 4` dan `x = 6`:

- Di `x = 4`: limit kiri `(x² - 16) / (x - 4) = x + 4 → 8`, limit kanan `4a + b`. Maka `4a + b = 8`.
- Di `x = 6`: limit kiri `6a + b`, limit kanan `(x² - 36) / (x - 6) + 5 = x + 6 + 5 → 17`. Maka `6a + b = 17`.

Kurangkan kedua persamaan: `2a = 9`, sehingga `a = 9/2`. Lalu `b = 8 - 4(9/2) = -10`.

Jadi `a + b = 9/2 - 10 = -11/2`

### Paket C

**Soal 1 - Domain Fungsi Komposisi**

`f(x) = (3x + 2) / (x - 4)` dan `g(x) = √(7 - 2x)`, tentukan domain `h(x) = (f ∘ g)(x)`.

- Syarat `g`: `7 - 2x ≥ 0`, sehingga `x ≤ 7/2`.
- Syarat `f`: `g(x) ≠ 4`, sehingga `√(7 - 2x) ≠ 4`, yaitu `7 - 2x ≠ 16` atau `x ≠ -9/2`.

Nilai `-9/2` berada di dalam `x ≤ 7/2`, sehingga harus dikeluarkan.

Domain: `D_h = (-∞, -9/2) ∪ (-9/2, 7/2]`

**Soal 2 - Invers Fungsi Komposisi**

`f(x) = (4x - 1) / (x + 2)` dan `g(x) = 2x + 3`, tentukan `h⁻¹(3)` dengan `h = f ∘ g`.

- `h(x) = (4(2x + 3) - 1) / ((2x + 3) + 2) = (8x + 11) / (2x + 5)`
- Selesaikan `h(x) = 3`: `8x + 11 = 3(2x + 5) = 6x + 15`, sehingga `2x = 4` dan `x = 2`.

Pengecekan: `h(2) = 27 / 9 = 3`. Benar.

Jadi `h⁻¹(3) = 2`

**Soal 3 - Mencari `f⁻¹` dari `g` dan `g ∘ f`**

`g(x) = (3x + 1) / (x - 1)` dan `(g ∘ f)(x) = (2x - 5) / (x + 3)`, tentukan `f⁻¹(2)`.

Gunakan `f⁻¹(2) = a ⇔ f(a) = 2 ⇔ (g ∘ f)(a) = g(2)`.

- `g(2) = (6 + 1) / (2 - 1) = 7`
- Selesaikan `(2a - 5) / (a + 3) = 7`: `2a - 5 = 7a + 21`, sehingga `-5a = 26` dan `a = -26/5`.

Pengecekan: `f(x) = (2 - 3x) / (x + 14)`, sehingga `f(-26/5) = (2 + 78/5) / (-26/5 + 14) = (88/5) / (44/5) = 2`. Benar.

Jadi `f⁻¹(2) = -26/5`

**Soal 4 - Limit Faktorisasi dan Rasionalisasi**

`lim (x→25) [(x² - 625) / (x - 25) + (√(x + 11) - 6) / (x - 25)]`

Suku pertama (faktorisasi):

`(x² - 625) / (x - 25) = (x - 25)(x + 25) / (x - 25) = x + 25 → 50`

Suku kedua (rasionalisasi):

`(√(x + 11) - 6) / (x - 25) · (√(x + 11) + 6) / (√(x + 11) + 6) = ((x + 11) - 36) / [(x - 25)(√(x + 11) + 6)] = 1 / (√(x + 11) + 6) → 1/12`

Hasilnya: `50 + 1/12 = 601/12`

**Soal 5 - Limit Fungsi Bersyarat**

Agar limit ada di `x = 5` dan `x = 7`:

- Di `x = 5`: limit kiri `(x² - 25) / (x - 5) = x + 5 → 10`, limit kanan `5a + b`. Maka `5a + b = 10`.
- Di `x = 7`: limit kiri `7a + b`, limit kanan `(x² - 49) / (x - 7) + 6 = x + 7 + 6 → 20`. Maka `7a + b = 20`.

Kurangkan kedua persamaan: `2a = 10`, sehingga `a = 5`. Lalu `b = 10 - 5(5) = -15`.

Jadi `a + b = 5 - 15 = -10`

### Ringkasan Jawaban

| Soal | Paket B | Paket C |
| :--- | :--- | :--- |
| 1 | `[-2, ∞)` | `(-∞, -9/2) ∪ (-9/2, 7/2]` |
| 2 | tidak terdefinisi | `2` |
| 3 | `6` | `-26/5` |
| 4 | `321/10` | `601/12` |
| 5 | `-11/2` | `-10` |