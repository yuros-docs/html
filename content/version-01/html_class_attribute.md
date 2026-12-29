---
date: 2026-12-28T00:12:00+07:00
title: Atribut Class pada HTML (HTML class Attribute)
group: HTML
sorts: 10
terms: programming, html, class, css, selector, getelementsbyclassname
owner: Muhammad Syafiq Misy'al
description: A comprehensive guide on using the `class` attribute on HTML elements to apply CSS styles consistently or to manipulate elements using JavaScript.
---

## General

Atribut **`class`** dalam HTML digunakan untuk menetapkan satu atau lebih nama kelas pada suatu elemen HTML. Fungsi utamanya adalah sebagai penanda bagi *style sheet* (CSS) untuk memberikan tampilan gaya yang seragam ke sekelompok elemen, sekaligus sebagai pengenal bagi JavaScript untuk mengakses dan memanipulasi elemen-elemen tertentu secara dinamis.

Atribut `class` bersifat sangat fleksibel karena dapat dipasang pada **elemen HTML apa pun**. Selain itu, satu nama kelas yang sama dapat digunakan oleh banyak elemen berbeda secara bersamaan, dan satu elemen juga dapat memiliki beberapa nama kelas sekaligus. Perlu diingat bahwa penulisan nama kelas bersifat **case-sensitive** (membedakan huruf besar dan huruf kecil).

## Attribute

Berikut adalah konsep, sintaks, dan aturan utama dalam penggunaan atribut `class` di HTML:

* **Atribut `class="namaKelas"`**: Atribut global HTML yang dapat ditambahkan pada tag apa pun (`<div>`, `<span>`, `<h2>`, `<p>`, dll.).
* **Sintaks Selector CSS (`.namaKelas`)**: Untuk mendefinisikan gaya kelas di dalam CSS, tulis tanda titik (`.`) diikuti oleh nama kelas, lalu deklarasikan properti gayanya di dalam tanda kurung kurawal `{ }` (contoh: `.city { background-color: tomato; }`).
* **Multiple Classes (`class="kelas1 kelas2"`)**: Satu elemen HTML dapat memiliki lebih dari satu kelas dengan memisahkan setiap nama kelas menggunakan spasi. Elemen tersebut akan mewarisi kombinasi gaya dari seluruh kelas yang disebutkan.
* **Shared Class (Berbagi Kelas Antar Elemen Berbeda)**: Tag HTML yang berbeda jenis (misalnya `<h2>` dan `<p>`) dapat menggunakan atribut `class` dengan nilai yang sama agar memiliki gaya tampilan yang konsisten.
* **Integrasi JavaScript (`document.getElementsByClassName()`)**: Metode DOM JavaScript untuk mengambil seluruh kumpulan elemen (*HTMLCollection*) yang memiliki nama kelas tertentu guna dimanipulasi (misalnya menyembunyikan elemen dengan `style.display = "none"`).

## Example

Berikut adalah 5 contoh implementasi atribut `class` di HTML, CSS, dan JavaScript beserta output tampilannya.

### Code Snippet 1: Menggunakan `class="city"` pada Beberapa Elemen `<div>`

Menerapkan satu definisi gaya CSS `.city` secara seragam pada tiga elemen `<div>` yang berbeda.

```html
<!DOCTYPE html>
<html>
<head>
<style>
.city {
  background-color: tomato;
  color: white;
  border: 2px solid black;
  margin: 20px;
  padding: 20px;
}
</style>
</head>
<body>

<div class="city">
  <h2>London</h2>
  <p>London is the capital of England.</p>
</div>

<div class="city">
  <h2>Paris</h2>
  <p>Paris is the capital of France.</p>
</div>

<div class="city">
  <h2>Tokyo</h2>
  <p>Tokyo is the capital of Japan.</p>
</div>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
+------------------------------------------+
| London                                   |
| London is the capital of England.        |
+------------------------------------------+
(Kotak Latar Tomato, Teks Putih, Border Hitam)

+------------------------------------------+
| Paris                                    |
| Paris is the capital of France.          |
+------------------------------------------+
(Kotak Latar Tomato, Teks Putih, Border Hitam)

+------------------------------------------+
| Tokyo                                    |
| Tokyo is the capital of Japan.           |
+------------------------------------------+
(Kotak Latar Tomato, Teks Putih, Border Hitam)
```

### Code Snippet 2: Menggunakan `class="note"` pada Elemen Inline `<span>`

Menyoroti bagian teks tertentu di dalam elemen `<h1>` dan `<p>` menggunakan kelas `.note` agar berukuran lebih besar dan berwarna merah.

```html
<!DOCTYPE html>
<html>
<head>
<style>
.note {
  font-size: 120%;
  color: red;
}
</style>
</head>
<body>

<h1>My <span class="note">Important</span> Heading</h1>
<p>This is some <span class="note">important</span> text.</p>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
My Important (Merah, 120%) Heading
This is some important (Merah, 120%) text.
```

### Code Snippet 3: Multiple Classes (Menggabungkan Dua Kelas pada Satu Elemen)

Memberikan dua kelas sekaligus (`class="city main"`) pada elemen `<h2>` pertama sehingga ia mendapatkan gaya gabungan dari `.city` dan `.main`.

```html
<!DOCTYPE html>
<html>
<head>
<style>
.city {
  background-color: tomato;
  color: white;
  padding: 10px;
}

.main {
  text-align: center;
  border-bottom: 4px solid black;
}
</style>
</head>
<body>

<h2 class="city main">London</h2>
<h2 class="city">Paris</h2>
<h2 class="city">Tokyo</h2>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
[                London                ] (Latar Tomato, Rata Tengah, Garis Bawah Hitam)
[ Paris                                ] (Latar Tomato, Rata Kiri)
[ Tokyo                                ] (Latar Tomato, Rata Kiri)
```

### Code Snippet 4: Berbagai Elemen Berbeda Berbagi Satu Kelas yang Sama

Menerapkan kelas `.city` yang sama pada elemen heading `<h2>` sekaligus pada elemen paragraf `<p>`.

```html
<!DOCTYPE html>
<html>
<head>
<style>
.city {
  background-color: tomato;
  color: white;
  padding: 10px;
}
</style>
</head>
<body>

<h2 class="city">Paris</h2>
<p class="city">Paris is the capital of France.</p>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
[ Paris                                ] (Heading berlatar Tomato, teks Putih)
[ Paris is the capital of France.      ] (Paragraf berlatar Tomato, teks Putih)
```

### Code Snippet 5: Mengakses dan Menyembunyikan Elemen Berdasarkan Class dengan JavaScript

Menggunakan `document.getElementsByClassName("city")` untuk menyembunyikan seluruh elemen berkelas `"city"` saat tombol diklik.

```html
<!DOCTYPE html>
<html>
<body>

<button onclick="myFunction()">Sembunyikan Kota</button>

<h2 class="city">London</h2>
<h2 class="city">Paris</h2>
<h2 class="city">Tokyo</h2>

<script>
function myFunction() {
  var x = document.getElementsByClassName("city");
  for (var i = 0; i < x.length; i++) {
    x[i].style.display = "none";
  }
}
</script>

</body>
</html>
```

**Output (Tampilan Setelah Tombol Diklik):**
```text
[ Sembunyikan Kota ]
(Seluruh elemen <h2> dengan class="city" menghilang dari layar)
```

## Security and Privacy

* **Sanitasi Nama Kelas Dinamis (*CSS Injection Prevention*)**: Jika aplikasi Anda menetapkan nilai atribut `class` berdasarkan input pengguna atau parameter URL, pastikan untuk memvalidasi dan membatasi nilai tersebut hanya pada daftar kelas yang diizinkan (*allowlist*). Penetapan kelas atau *stylesheet* sembarangan dapat dimanfaatkan dalam serangan *CSS Injection* untuk memanipulasi tampilan antarmuka (*UI Redressing* / *Clickjacking*).
* **Hindari Menyimpan Data Sensitif di Nama Kelas**: Atribut `class` bersifat publik dan mudah dibaca melalui *Inspect Element* maupun oleh skrip pihak ketiga di halaman web. Jangan menyisipkan informasi rahasia atau pengenal pribadi pengguna ke dalam nama kelas HTML.

## Technical Summary

* **Case Sensitivity**: Pada dokumen HTML5 standar (mode *standards mode*), pencocokan selektor kelas pada CSS (`.City` vs `.city`) dan metode JavaScript (`getElementsByClassName`) bersifat **peka huruf besar-kecil** (*case-sensitive*).
* **Live HTMLCollection**: Metode `document.getElementsByClassName()` mengembalikan objek *live* `HTMLCollection` (bukan Array murni), yang artinya daftar tersebut otomatis diperbarui ketika elemen di DOM bertambah atau berubah kelasnya. Untuk menggunakan metode array modern seperti `.forEach()`, konversikan terlebih dahulu dengan `Array.from()` atau gunakan `document.querySelectorAll('.namaKelas')`.
* **Perbedaan `class` vs `id`**: Satu `id` harus bersifat unik hanya untuk satu elemen di dalam satu halaman, sedangkan satu `class` dirancang khusus untuk digunakan berulang kali oleh banyak elemen.

## Specifications

| Komponen Teknis | Spesifikasi |
| :--- | :--- |
| **Atribut HTML** | `class` (Global Attribute di HTML4 & HTML5) |
| **Selektor CSS** | `.classname` (Class Selector) |
| **Selektor CSS Spesifik Elemen** | `p.classname` (Hanya menargetkan tag `<p>` dengan kelas tersebut) |
| **Metode DOM JavaScript** | `document.getElementsByClassName("classname")` & `element.classList` |
| **Pemisah Multi-Kelas** | Karakter spasi (`"class1 class2 class3"`) |

## Compatibility

Tabel berikut merangkum kompatibilitas atribut `class` HTML dan metode DOM terkait terhadap berbagai browser:

| Peramban / Lingkungan | Status Atribut `class` & CSS `.class` | Status `getElementsByClassName()` |
| :--- | :--- | :--- |
| **Google Chrome / Edge / Firefox / Safari / Opera** | Kompatibel Penuh | Kompatibel Penuh (Sejak versi awal browser modern) |
| **Internet Explorer (IE 9 - 11)** | Kompatibel Penuh | Kompatibel Penuh (IE9 ke atas; IE8 ke bawah tidak mendukung) |
| **Perangkat Mobile (Android & iOS)** | Kompatibel Penuh | Kompatibel Penuh |
| **Framework Frontend (React / Vue / Angular)** | Kompatibel (React menggunakan `className` pada JSX) | Kompatibel Penuh pada hasil render DOM |

## Reference

* Refsnes Data. (2026). *HTML class Attribute*. W3Schools. https://www.w3schools.com/html/html_classes.asp