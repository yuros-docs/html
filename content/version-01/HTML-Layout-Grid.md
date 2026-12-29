---
date: 2026-12-28T10:21:00+07:00
title: "HTML Layout - Using CSS Grid"
group: "HTML & CSS"
sorts: 60
terms: "programing"
owner: Aisha Kamila
description: "Documentation on the use of CSS Grid for two-dimensional web page layouts (rows and columns), including its advantages, disadvantages, and implementation examples."
---

## General
**CSS Grid** adalah metode tata letak (*layout*) pada CSS yang dirancang untuk mengatur elemen dalam dua arah sekaligus, yaitu **baris** (*rows*) dan **kolom** (*columns*). Fitur ini diaktifkan dengan menetapkan properti `display: grid;` pada elemen wadah (*container*). CSS Grid sangat ideal untuk tata letak halaman web secara keseluruhan—seperti *header*, *nav*, *main*, *sidebar*, dan *footer*—serta untuk galeri atau *card grid*. Pendekatan yang umum digunakan adalah memakai Grid untuk struktur halaman utama dan Flexbox untuk komponen di dalamnya seperti menu dan tombol[cite: 20].

## Attribute
Berikut adalah atribut, properti utama, serta kelebihan dan kekurangan dari CSS Grid:

- **Properti & Konsep Utama**
  - `display: grid`: Mengaktifkan tata letak Grid pada elemen *container*.
  - `grid-template-areas`: Memungkinkan pengembang "menggambar" tata letak langsung di dalam CSS sehingga lebih mudah dibaca.
  - Unit `fr`, `repeat()`, dan `minmax()`: Membagi ruang kosong secara proporsional serta memudahkan pembuatan kolom responsif (misal `repeat(auto-fit, minmax(200px, 1fr))`).
  - `gap`: Menambahkan jarak di antara baris dan kolom.
  - `place-items: center`: Memusatkan konten secara vertikal dan horizontal dalam satu baris kode.
- **Kelebihan (*Pros*)**
  - Mengontrol baris dan kolom secara bersamaan untuk tata letak halaman penuh.
  - Struktur mudah dibaca dan rapi karena elemen menempel sejajar pada kolom/baris yang sama.
  - Responsif dengan sedikit kode tanpa selalu bergantung pada *media queries*.
  - HTML lebih sederhana karena membutuhkan lebih sedikit elemen pembungkus `<div>`.
  - Didukung di semua browser modern.
- **Kekurangan (*Cons*)**
  - Lebih banyak properti dan konsep baru yang perlu dipelajari (*grid lines*, *tracks*, *areas*, unit `fr`).
  - Bisa terasa berlebihan untuk komponen kecil seperti satu baris tombol atau *nav bar* (Flexbox sering kali lebih mudah).
  - Kurang fleksibel untuk konten dengan ukuran yang tidak diketahui sebelumnya.
  - Urutan visual yang berbeda dari urutan HTML dapat membingungkan pengguna *keyboard* dan *screen reader*[cite: 20].

## Example

### code snipet 1
**Tata Letak Halaman Penuh dengan `grid-template-areas`**
```html
<!DOCTYPE html>
<html>
<head>
<style>
  .page {
    display: grid;
    grid-template-areas:
      "header header"
      "sidebar main"
      "footer footer";
    grid-template-columns: 220px 1fr;
    gap: 10px;
  }
  header { grid-area: header; background: #4a5568; color: white; padding: 20px; text-align: center; }
  nav    { grid-area: sidebar; background: #e2e8f0; padding: 15px; }
  main   { grid-area: main; background: #f7fafc; padding: 15px; }
  footer { grid-area: footer; background: #718096; color: white; padding: 10px; text-align: center; }
</style>
</head>
<body>
  <div class="page">
    <header><h1>Portal Kota</h1></header>
    <nav>
      <a href="#">Jakarta</a><br>
      <a href="#">Bandung</a><br>
      <a href="#">Surabaya</a>
    </nav>
    <main>
      <h2>Jakarta</h2>
      <p>Jakarta adalah pusat kegiatan ekonomi dan pemerintahan di Indonesia.</p>
    </main>
    <footer>Copyright 2026</footer>
  </div>
</body>
</html>
```

### code snipet 2
**Galeri Kartu Responsif Tanpa Media Queries (`auto-fit` & `minmax`)**
```html
<!DOCTYPE html>
<html>
<head>
<style>
  .gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 16px;
    padding: 16px;
  }
  .card {
    background: #edf2f7;
    border: 1px solid #cbd5e0;
    padding: 20px;
    border-radius: 6px;
    text-align: center;
  }
</style>
</head>
<body>
  <div class="gallery">
    <div class="card">Produk 1</div>
    <div class="card">Produk 2</div>
    <div class="card">Produk 3</div>
    <div class="card">Produk 4</div>
  </div>
</body>
</html>
```

### code snipet 3
**Memusatkan Konten dengan Satu Baris (`place-items: center`)**
```html
<!DOCTYPE html>
<html>
<head>
<style>
  .hero-box {
    display: grid;
    place-items: center;
    height: 200px;
    background: #2b6cb0;
    color: white;
    border-radius: 8px;
  }
</style>
</head>
<body>
  <div class="hero-box">
    <h2>Konten Tepat di Tengah</h2>
  </div>
</body>
</html>
```

### code snipet 4
**Menggabungkan Grid (Halaman Utama) dan Flexbox (Menu Navigasi)**
```html
<!DOCTYPE html>
<html>
<head>
<style>
  .layout {
    display: grid;
    grid-template-rows: auto 1fr;
    gap: 12px;
  }
  .navbar {
    display: flex;
    gap: 15px;
    background: #1a202c;
    padding: 12px 20px;
  }
  .navbar a { color: white; text-decoration: none; }
  .content { padding: 16px; background: #f1f5f9; }
</style>
</head>
<body>
  <div class="layout">
    <nav class="navbar">
      <a href="#">Beranda</a>
      <a href="#">Artikel</a>
      <a href="#">Kontak</a>
    </nav>
    <div class="content">
      <p>Grid mengatur struktur halaman, Flexbox merapikan item menu.</p>
    </div>
  </div>
</body>
</html>
```

### code snipet 5
**Mengubah Tata Letak Mobile dengan *Media Query* pada `grid-template-areas`**
```html
<!DOCTYPE html>
<html>
<head>
<style>
  .wrapper {
    display: grid;
    grid-template-areas: "left right";
    grid-template-columns: 1fr 2fr;
    gap: 10px;
  }
  .left  { grid-area: left; background: #cbd5e0; padding: 15px; }
  .right { grid-area: right; background: #e2e8f0; padding: 15px; }

  @media (max-width: 600px) {
    .wrapper {
      grid-template-areas:
        "left"
        "right";
      grid-template-columns: 1fr;
    }
  }
</style>
</head>
<body>
  <div class="wrapper">
    <div class="left">Panel Kiri</div>
    <div class="right">Konten Utama</div>
  </div>
</body>
</html>
```

## Security and Privacy
- **Aksesibilitas & Navigasi Pengguna**: Mengubah urutan visual item Grid secara berbeda dari urutan aslinya di dokumen HTML dapat membingungkan pengguna *keyboard* maupun pembaca layar (*screen reader*). Pastikan urutan DOM tetap logis demi kenyamanan dan kesetaraan akses.
- **Keamanan & Privasi**: CSS Grid adalah teknologi *layouting* murni di sisi tampilan (*client-side*) yang tidak memproses data pengguna, tidak mengeksekusi skrip, dan tidak mengirimkan informasi ke server eksternal[cite: 20].

## Technical Summary
CSS Grid memperkenalkan sistem tata letak dua dimensi berbasis *grid lines*, *tracks* (baris/kolom), dan *areas* yang diproses langsung oleh *rendering engine* browser. Dengan memanfaatkan unit pecahan (`fr`), fungsi `repeat()`, dan `minmax()`, perhitungan ukuran elemen dilakukan secara otomatis dan efisien oleh browser tanpa perlu manipulasi JavaScript atau tumpukan elemen pembungkus `<div>` yang berlebihan[cite: 20].

## Spesifications
- **Teknologi**: HTML5 & CSS Grid Layout
- **Aktivasi Container**: `display: grid;`
- **Dimensi Tata Letak**: Dua dimensi (baris dan kolom secara bersamaan)
- **Properti Kunci**: `grid-template-areas`, `grid-template-columns`, `grid-template-rows`, `gap`, `place-items`, unit `fr`, `repeat()`, `minmax()`[cite: 20]

## Compability

| Teknologi / Platform | Tingkat Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Browser Modern (Chrome, Edge, Firefox, Safari, Opera)** | Penuh (100%) | Mendukung seluruh fitur CSS Grid modern secara native. |
| **CSS Flexbox** | Penuh (100%) | Sangat direkomendasikan untuk dikombinasikan (Grid untuk halaman, Flexbox untuk komponen internal). |
| **HTML5 Semantik** | Penuh (100%) | Memudahkan penataan `<header>`, `<nav>`, `<main>`, `<aside>`, dan `<footer>` dengan sedikit `<div>`. |
| **Screen Reader / Navigasi Keyboard** | Perlu Perhatian | Urutan visual Grid yang diubah tidak mengubah urutan baca DOM; jaga keselarasan urutan HTML. |

## Reference
- Mozilla Developer Network (MDN). (n.d.). *CSS grid layout*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout
- W3Schools. (n.d.). *HTML Layout - Using CSS Grid*. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_layout.asp
