---
date: 2026-12-29T19:00:00+07:00
title: HTML Responsive Code Challenge
group: html
sorts: 83
terms: programing
owner: Ammadhita Aurelia Putri
description: An explanation of the HTML Responsive Code Challenge—a challenge designed to test a user's understanding of how to create responsive web page designs.
---

## General

HTML Responsive Code Challenge merupakan tantangan coding dari W3Schools yang digunakan untuk menguji pemahaman pengguna mengenai desain web responsif (*responsive web design*).

Melalui tantangan ini, pengguna diminta menyelesaikan latihan pemrograman yang berkaitan dengan pembuatan halaman web responsif. Tujuannya adalah membantu pengguna menguji kemampuan dalam menerapkan konsep desain responsif melalui praktik langsung.

Halaman ini menyediakan tantangan dengan judul **Make It Responsive**. Pengguna dapat mengerjakan tantangan tersebut untuk menguji pemahaman mengenai desain web responsif.

## Attribute

Beberapa informasi penting yang terdapat pada halaman HTML Responsive Code Challenge adalah:

- **Make It Responsive:** Judul tantangan yang meminta pengguna membuat halaman web menjadi responsif.
- **Coding Challenge:** Latihan berbentuk tantangan pemrograman untuk menguji kemampuan pengguna.
- **Responsive Web Design:** Konsep desain web yang menjadi fokus utama tantangan.
- **Test Your Understanding:** Tantangan digunakan untuk mengetahui sejauh mana pengguna memahami desain web responsif.
- **Track Your Progress:** Pengguna dapat masuk ke akun W3Schools untuk melacak perkembangan pengerjaan tantangan.
- **Check Code:** Fitur untuk memeriksa kode dan melihat hasil pengerjaan pada bagian hasil yang tersedia.

### Tujuan Responsive Code Challenge

Tantangan ini bertujuan memberikan kesempatan kepada pengguna untuk mempraktikkan pemahaman mengenai desain responsif. Dengan menyelesaikan tantangan, pengguna dapat menguji kemampuan dalam menyesuaikan tampilan halaman web agar dapat digunakan pada berbagai ukuran layar.

### Fitur pada Halaman Tantangan

Halaman HTML Responsive Code Challenge menyediakan beberapa bagian, yaitu:

1. **Challenge:** Menampilkan latihan coding yang harus diselesaikan pengguna.
2. **Check Code:** Digunakan untuk memeriksa kode dan melihat hasilnya.
3. **Track Progress:** Memungkinkan pengguna melacak perkembangan belajar melalui akun W3Schools.
4. **Previous dan Next:** Digunakan untuk berpindah ke halaman tantangan sebelumnya atau materi berikutnya.

## Example

Berikut lima contoh latihan penerapan konsep desain responsif sebagai bentuk praktik dari tantangan Make It Responsive.

### Code Snippet 1 – Membuat Halaman HTML dengan Viewport

Elemen `meta viewport` digunakan untuk mengatur tampilan halaman agar mengikuti ukuran layar perangkat yang digunakan.

```html
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport"
        content="width=device-width, initial-scale=1.0">
  <title>Halaman Responsif</title>
</head>
<body>

  <h1>Website Responsif</h1>
  <p>Halaman ini menyesuaikan ukuran layar.</p>

</body>
</html>
```

**Output:**

```text
Website Responsif

Halaman ini menyesuaikan ukuran layar.
```

Halaman memiliki pengaturan viewport sehingga ukuran tampilannya mengikuti lebar perangkat.

### Code Snippet 2 – Membuat Gambar Responsif

Gambar dapat dibuat menyesuaikan lebar elemen yang menampungnya menggunakan CSS `max-width` dan `height`.

```html
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport"
        content="width=device-width, initial-scale=1.0">

  <style>
    img {
      max-width: 100%;
      height: auto;
    }
  </style>
</head>
<body>

  <h1>Gambar Responsif</h1>
  <img src="gambar.jpg" alt="Contoh gambar">

</body>
</html>
```

**Output:**

```text
Gambar Responsif

[Gambar ditampilkan dan menyesuaikan
lebar layar perangkat]
```

Gambar tidak akan melebihi lebar elemen yang menampungnya.

### Code Snippet 3 – Membuat Layout dengan Media Query

Media query dapat digunakan untuk mengubah tampilan halaman berdasarkan ukuran layar.

```html
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport"
        content="width=device-width, initial-scale=1.0">

  <style>
    .kotak {
      background-color: lightblue;
      padding: 20px;
    }

    @media screen and (max-width: 600px) {
      .kotak {
        background-color: lightgreen;
      }
    }
  </style>
</head>
<body>

  <div class="kotak">
    Tampilan Responsif
  </div>

</body>
</html>
```

**Output:**

```text
Jika lebar layar lebih dari 600px:
Kotak berwarna biru muda.

Jika lebar layar 600px atau kurang:
Kotak berwarna hijau muda.
```

Tampilan kotak berubah mengikuti ukuran layar melalui aturan media query.

### Code Snippet 4 – Membuat Dua Kolom Responsif

Dua kolom dapat disusun menggunakan CSS Grid dan diubah menjadi satu kolom ketika layar berukuran kecil.

```html
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport"
        content="width=device-width, initial-scale=1.0">

  <style>
    .container {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .kolom {
      background-color: lightblue;
      padding: 20px;
    }

    @media screen and (max-width: 600px) {
      .container {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

  <div class="container">
    <div class="kolom">Kolom Pertama</div>
    <div class="kolom">Kolom Kedua</div>
  </div>

</body>
</html>
```

**Output:**

```text
Layar besar:
[Kolom Pertama] [Kolom Kedua]

Layar kecil:
[Kolom Pertama]
[Kolom Kedua]
```

Susunan kolom berubah menjadi vertikal ketika ukuran layar mencapai 600 piksel atau kurang.

### Code Snippet 5 – Membuat Teks Responsif

Ukuran teks dapat disesuaikan dengan ukuran layar menggunakan media query.

```html
<!DOCTYPE html>
<html>
<head>
  <meta name="viewport"
        content="width=device-width, initial-scale=1.0">

  <style>
    h1 {
      font-size: 40px;
    }

    @media screen and (max-width: 600px) {
      h1 {
        font-size: 24px;
      }
    }
  </style>
</head>
<body>

  <h1>Belajar Desain Responsif</h1>

  <p>Ukuran teks menyesuaikan perangkat.</p>

</body>
</html>
```

**Output:**

```text
Layar besar:
Judul berukuran 40px.

Layar kecil:
Judul berukuran 24px.
```

Ukuran judul berubah berdasarkan lebar layar sehingga teks lebih sesuai dengan tampilan perangkat.

## Security and Privacy

Dalam membuat halaman web responsif, pastikan konten dan elemen halaman tetap dapat digunakan dengan baik pada berbagai ukuran layar tanpa menghilangkan informasi penting bagi pengguna.

## Technical Summary

HTML Responsive Code Challenge merupakan latihan dari W3Schools untuk menguji pemahaman mengenai desain web responsif. Tantangan utamanya berjudul Make It Responsive dan mengarahkan pengguna untuk mempraktikkan kemampuan dalam membuat halaman web yang dapat menyesuaikan tampilannya. Pengguna juga dapat memeriksa hasil kode dan melacak perkembangan belajar melalui fitur akun W3Schools.

## Spesifications

| Komponen | Keterangan |
|---|---|
| HTML Responsive Code Challenge | Tantangan coding untuk menguji pemahaman desain web responsif. |
| Make It Responsive | Judul tantangan pada halaman W3Schools. |
| Responsive Web Design | Konsep utama yang diuji dalam tantangan. |
| Check Code | Fitur untuk memeriksa kode dan melihat hasil pengerjaan. |
| Track Your Progress | Fitur untuk melacak perkembangan belajar. |
| Previous | Tautan menuju halaman sebelumnya. |
| Next | Tautan menuju materi atau halaman berikutnya. |

## Compability

| Fitur | Fungsi |
|---|---|
| Coding Challenge | Memberikan latihan untuk menguji pemahaman pengguna. |
| Check Code | Memungkinkan pengguna memeriksa hasil kode. |
| Track Progress | Membantu pengguna memantau perkembangan belajar melalui akun. |
| Previous dan Next | Memudahkan perpindahan antarhalaman. |

Tantangan ini dapat digunakan sebagai sarana latihan untuk memahami penerapan desain web responsif melalui praktik coding.

## Reference

W3Schools. (n.d.). *HTML responsive code challenge*. https://www.w3schools.com/html/html_challenges_responsive.asp
