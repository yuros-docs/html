---
date: 2026-12-28T00:15:00+07:00
title: Tata Letak HTML Menggunakan CSS Flexbox (HTML Layout - Using CSS Flexbox)
group: HTML
sorts: 58
terms: programming, html, layout, css, flexbox, responsive, display flex
owner: Muhammad Syafiq Misy'al
description: A complete guide to using CSS Flexbox to layout one-way HTML pages (rows or columns), the advantages, disadvantages, and best practices for using it.
---

## General

**CSS Flexbox (Flexible Box Layout)** adalah metode tata letak modern di CSS yang dirancang khusus untuk mengatur susunan elemen dalam **satu arah** (*one-dimensional layout*), baik secara mendatar sebagai baris (*row*) maupun secara tegak sebagai kolom (*column*). Anda cukup mengaktifkannya dengan menetapkan properti `display: flex;` pada elemen wadah (*container*), dan seluruh elemen anak (*children*) di dalamnya akan otomatis berubah menjadi item fleksibel (*flex items*).

Dibandingkan teknik lama seperti `float`, Flexbox jauh lebih unggul karena memang diciptakan untuk tata letak kotak (*box layout*), mampu menyamakan tinggi kolom secara otomatis, mempermudah perataan tengah secara vertikal maupun horizontal, serta membuat tampilan responsif di berbagai ukuran layar tanpa trik `clearfix`.

## Attribute

Berikut adalah properti inti, kelebihan (*Pros*), serta kekurangan (*Cons*) dari penggunaan CSS Flexbox pada tata letak HTML:

* **Properti Aktivasi (`display: flex`)**: Diterapkan pada elemen induk (*flex container*) untuk mengaktifkan konteks tata letak fleksibel bagi seluruh elemen anak langsung di dalamnya.
* **Arah Susunan (`flex-direction`)**: Menentukan arah utama penempatan item, seperti `row` (mendatar dari kiri ke kanan) atau `column` (menumpuk dari atas ke bawah, sangat berguna pada layar ponsel).
* **Proporsi Ukuran (`flex`, `flex-grow`, `flex-shrink`, `flex-basis`)**: Mengatur bagaimana item membesar atau menyusut untuk mengisi ruang kosong yang tersedia tanpa harus menghitung ukuran lebar piksel secara kaku.
* **Perataan & Jarak (`justify-content`, `align-items`, `gap`)**: Memudahkan pemusatan elemen di tengah layar (`justify-content: center; align-items: center;`) serta memberi jarak antar-item menggunakan `gap` tanpa perlu trik margin.
* **Pembungkusan & Urutan (`flex-wrap`, `order`)**: `flex-wrap: wrap` memungkinkan item turun ke baris baru saat ruang menyempit, sedangkan `order` mengubah urutan tampilan visual item tanpa mengubah struktur HTML.
* **Kelebihan vs Kekurangan**:
  * *Kelebihan*: Kolom otomatis sama tinggi (*equal-height columns*), tidak butuh `clearfix`, sangat mudah dibuat responsif, dan didukung penuh di semua browser modern.
  * *Kekurangan*: Hanya bekerja satu arah dalam satu waktu (untuk tata letak dua dimensi baris-dan-kolom sekaligus, **CSS Grid** lebih disarankan), serta penggunaan `order` yang berlebihan dapat membingungkan pengguna navigasi keyboard dan *screen reader*.

## Example

Berikut adalah 5 contoh implementasi tata letak HTML menggunakan CSS Flexbox beserta simulasi output tampilannya.

### Code Snippet 1: Tata Letak Halaman Lengkap (Header, Sidebar Nav, Artikel, dan Footer)

Contoh utama dari materi yang menyusun tata letak halaman "Cities" dengan menu navigasi di sisi kiri (`flex: 1`) dan konten utama di sisi kanan (`flex: 3`), serta responsif saat layar mengecil.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<style>
* { box-sizing: border-box; }
body { font-family: Arial, sans-serif; margin: 0; }
header, footer { background-color: #666; color: white; text-align: center; padding: 20px; }
section { display: flex; }
nav { flex: 1; background: #ccc; padding: 20px; }
nav ul { list-style-type: none; padding: 0; }
article { flex: 3; background-color: #f1f1f1; padding: 20px; }

@media (max-width: 600px) {
  section { flex-direction: column; }
}
</style>
</head>
<body>

<header><h2>Cities</h2></header>

<section>
  <nav>
    <ul>
      <li><a href="#">London</a></li>
      <li><a href="#">Paris</a></li>
      <li><a href="#">Tokyo</a></li>
    </ul>
  </nav>
  <article>
    <h1>London</h1>
    <p>London is the capital city of England. It is the most populous city in the United Kingdom.</p>
    <p>Standing on the River Thames, London has been a major settlement for two millennia.</p>
  </article>
</section>

<footer><p>Footer</p></footer>

</body>
</html>
```

**Output (Tampilan Desktop di Browser):**
```text
+-------------------------------------------------------------------+
|                              Cities                               |
+----------------+--------------------------------------------------+
| London         | London                                           |
| Paris          | London is the capital city of England. It is     |
| Tokyo          | the most populous city in the United Kingdom.    |
|                | Standing on the River Thames, London has been    |
|                | a major settlement for two millennia.            |
+----------------+--------------------------------------------------+
|                              Footer                               |
+-------------------------------------------------------------------+
```

### Code Snippet 2: Memusatkan Elemen Tepat di Tengah (*Perfect Centering*)

Menggunakan kombinasi `justify-content: center` dan `align-items: center` untuk meletakkan kotak tepat di tengah wadah secara horizontal maupun vertikal.

```html
<!DOCTYPE html>
<html>
<head>
<style>
.center-container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 200px;
  background-color: #2c3e50;
}
.box {
  background-color: #e67e22;
  color: white;
  padding: 20px 40px;
  font-weight: bold;
}
</style>
</head>
<body>

<div class="center-container">
  <div class="box">Tepat di Tengah!</div>
</div>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
+-------------------------------------------------------------------+
|                                                                   |
|                       [ Tepat di Tengah! ]                        |
|                                                                   |
+-------------------------------------------------------------------+
```

### Code Snippet 3: Baris Kartu dengan Tinggi Seragam (*Equal-Height Cards*) dan `gap`

Membuat tiga kartu konten berjajar dengan jarak rapi menggunakan `gap: 16px` yang tingginya otomatis menyesuaikan kartu paling panjang.

```html
<!DOCTYPE html>
<html>
<head>
<style>
.card-row {
  display: flex;
  gap: 16px;
}
.card {
  flex: 1;
  border: 1px solid #ccc;
  padding: 15px;
  background-color: #fafafa;
}
</style>
</head>
<body>

<div class="card-row">
  <div class="card"><h3>Paket Basic</h3><p>Fitur dasar.</p></div>
  <div class="card"><h3>Paket Pro</h3><p>Fitur lengkap dengan dukungan prioritas 24 jam nonstop untuk tim Anda.</p></div>
  <div class="card"><h3>Paket Enterprise</h3><p>Solusi kustom.</p></div>
</div>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
+--------------------+  +--------------------+  +--------------------+
| Paket Basic        |  | Paket Pro          |  | Paket Enterprise   |
| Fitur dasar.       |  | Fitur lengkap      |  | Solusi kustom.     |
|                    |  | dengan dukungan    |  |                    |
|                    |  | prioritas 24 jam.  |  |                    |
+--------------------+  +--------------------+  +--------------------+
```

### Code Snippet 4: Bilah Navigasi Horizontal (*Navbar*) dengan `justify-content: space-between`

Memisahkan logo di sisi kiri dan tautan menu di sisi kanan pada satu baris navigasi menggunakan `space-between`.

```html
<!DOCTYPE html>
<html>
<head>
<style>
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: #333;
  color: white;
  padding: 12px 20px;
}
.menu {
  display: flex;
  gap: 15px;
}
.menu a { color: white; text-decoration: none; }
</style>
</head>
<body>

<div class="navbar">
  <div class="logo"><strong>MyBrand</strong></div>
  <div class="menu">
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Contact</a>
  </div>
</div>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
+-------------------------------------------------------------------+
| MyBrand                                       Home  About  Contact |
+-------------------------------------------------------------------+
```

### Code Snippet 5: Galeri Responsif dengan `flex-wrap: wrap`

Mengatur item agar otomatis turun ke baris berikutnya ketika lebar wadah tidak lagi mencukupi.

```html
<!DOCTYPE html>
<html>
<head>
<style>
.wrap-container {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  max-width: 350px;
  border: 1px dashed #888;
  padding: 10px;
}
.item {
  width: 100px;
  background-color: #3498db;
  color: white;
  text-align: center;
  padding: 15px 0;
}
</style>
</head>
<body>

<div class="wrap-container">
  <div class="item">Item 1</div>
  <div class="item">Item 2</div>
  <div class="item">Item 3</div>
  <div class="item">Item 4</div>
  <div class="item">Item 5</div>
</div>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
+-----------------------------------+
| [ Item 1 ] [ Item 2 ] [ Item 3 ]  |
| [ Item 4 ] [ Item 5 ]             |
+-----------------------------------+
```

## Security and Privacy

* **Aksesibilitas & Navigasi Keyboard pada Properti `order`**: Meskipun properti CSS `order` dapat mengubah urutan visual elemen di layar dengan mudah, urutan fokus tombol `Tab` pada keyboard dan pembacaan oleh *screen reader* tetap mengikuti urutan asli di dalam kode HTML (*DOM order*). Memisahkan urutan visual dari urutan DOM secara ekstrem dapat membingungkan pengguna disabilitas atau menyebabkan salah klik pada elemen formulir sensitif.
* **Pencegahan Overflow Konten Dinamis (*Text & Image Overflow*)**: Item flex secara bawaan memiliki `min-width: auto`, yang dapat membuat elemen menyusut atau justru meluap keluar layar jika diisi teks panjang tanpa spasi (seperti tautan URL dari input pengguna). Terapkan `min-width: 0` atau `overflow-wrap: break-word` pada *flex item* agar tata letak tidak rusak dan tidak menutupi elemen interaktif lain.

## Technical Summary

* **Kombinasi Flexbox dan CSS Grid**: Flexbox paling ideal digunakan untuk komponen antarmuka satu dimensi seperti *navbar*, baris kartu, tombol, dan pemusatan konten. Untuk kerangka tata letak halaman makro yang membutuhkan penyelarasan baris dan kolom secara bersamaan, praktik terbaik adalah menggabungkan **CSS Grid** (untuk struktur halaman utama) dengan **CSS Flexbox** (untuk komponen di dalamnya).
* **Shorthand `flex`**: Penulisan `flex: 1` merupakan singkatan dari `flex-grow: 1; flex-shrink: 1; flex-basis: 0%;`, yang memerintahkan elemen untuk membagi sisa ruang kosong secara proporsional.
* **Main Axis vs Cross Axis**: `justify-content` selalu mengatur perataan sepanjang sumbu utama (*main axis*—horizontal pada `row`, vertikal pada `column`), sedangkan `align-items` mengatur sumbu silang (*cross axis*).

## Specifications

| Properti CSS Flexbox | Diterapkan Pada | Nilai Umum | Fungsi Utama |
| :--- | :--- | :--- | :--- |
| **`display`** | Flex Container | `flex`, `inline-flex` | Mengaktifkan konteks tata letak Flexbox |
| **`flex-direction`** | Flex Container | `row`, `column`, `row-reverse`, `column-reverse` | Menentukan arah aliran item |
| **`justify-content`** | Flex Container | `flex-start`, `center`, `space-between`, `space-around` | Perataan item pada sumbu utama (*main axis*) |
| **`align-items`** | Flex Container | `stretch`, `center`, `flex-start`, `flex-end` | Perataan item pada sumbu silang (*cross axis*) |
| **`flex-wrap`** | Flex Container | `nowrap`, `wrap`, `wrap-reverse` | Mengatur item agar turun baris saat ruang penuh |
| **`gap`** | Flex Container | `10px`, `1rem`, `16px 24px` | Memberi jarak antar-baris dan antar-kolom item |
| **`flex`** | Flex Item | `1`, `2`, `0 1 auto` | Shorthand untuk `flex-grow`, `flex-shrink`, `flex-basis` |
| **`order`** | Flex Item | Bilangan bulat (`-1`, `0`, `1`, `2`) | Mengubah urutan visual item |

## Compatibility

Tabel berikut merangkum kompatibilitas CSS Flexbox beserta properti `gap` modern terhadap berbagai peramban web:

| Peramban / Platform | Status CSS Flexbox Inti | Status Properti `gap` di Flexbox | Keterangan |
| :--- | :--- | :--- | :--- |
| **Google Chrome / Edge** | Kompatibel Penuh (Versi 29+) | Kompatibel Penuh (Versi 84+) | Didukung secara *native* tanpa *vendor prefix*. |
| **Mozilla Firefox** | Kompatibel Penuh (Versi 28+) | Kompatibel Penuh (Versi 63+) | Mendukung penuh seluruh spesifikasi Flexbox. |
| **Apple Safari (macOS & iOS)** | Kompatibel Penuh (Versi 9+) | Kompatibel Penuh (Versi 14.1+) | Kompatibel penuh pada perangkat desktop dan mobile Apple. |
| **Internet Explorer (IE 11)** | Kompatibel Sebagian | Tidak Didukung | Mendukung sintaks dasar Flexbox namun memiliki beberapa *bug* pada `flex-basis` dan `min-height`. |

## Reference

* Refsnes Data. (2026). *HTML Layout - Using CSS Flexbox*. W3Schools. https://www.w3schools.com/html/html_layout_flexbox.asp