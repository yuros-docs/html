---
date: 2026-12-28T00:05:00+07:00
title: Proyek HTML 1: Membangun Halaman Utama Kai's Café (HTML Project 1: Open Kai's Café)
group: HTML
sorts: 75
terms: programming, html, project, webpage, landing page, headings, paragraphs, images, colors
owner: Muhammad Syafiq Misy'al
description: The first practical project guide involves building the front page of a simple café website (Kai's Café), which includes a main heading, a short story, a photo, and the application of basic colors.
---

## General
Materi ini merupakan proyek praktis pertama (*Project 1 of 8*) dalam rangkaian pembelajaran membangun situs web bertahap di W3Schools. Pada proyek bertajuk **Open Kai's Café** ini, Anda diajak untuk merancang halaman depan (*front page / index.html*) sebuah kafe kecil dengan tingkat kesulitan mudah (*Easy level*) yang terbagi dalam 4 langkah utama.

Tujuan utama proyek ini adalah mengaplikasikan elemen-elemen dasar HTML untuk menampilkan nama besar kafe, deskripsi cerita singkat (*story*), penyisipan foto suasana atau produk kafe, serta penerapan skema warna pertama (*colors*) pada halaman web. Proyek ini juga menjadi fondasi awal sebelum melangkah ke seri lanjutan seperti bagian menu, ulasan pelanggan, tata letak responsif, hingga formulir pemesanan meja.

## Attribute
Berikut adalah komponen utama serta struktur tahapan proyek pada halaman materi **HTML Project 1: Open Kai's Café**:

* **Judul Besar (*Big Name* - `<h1>`)**: Elemen tajuk utama untuk menampilkan identitas merek kafe secara menonjol di bagian atas halaman (misalnya `<h1>Kai's Café</h1>`).
* **Subjudul & Cerita (*Story* - `<h2>`, `<p>`)**: Bagian narasi singkat (seperti bagian *Our Story*) yang menjelaskan sejarah berdiri dan keunggulan produk kafe menggunakan tag paragraf.
* **Penyisipan Foto (*Photo* - `<img>`)**: Menampilkan gambar visual kafe atau hidangan unggulan menggunakan atribut sumber `src` dan teks alternatif `alt`.
* **Skema Warna Awal (*Colors* - atribut `style` / CSS dasar)**: Mengatur warna latar belakang (`background-color`) dan warna teks (`color`) agar halaman memiliki identitas visual yang hangat dan menarik.
* **Rangkaian Proyek Bertahap (*8-Part Roadmap*)**:
  1. *Open Kai's Café* (Gratis - 4 langkah): Fondasi halaman utama.
  2. *Specials and Reviews* (Gratis - 4 langkah): Menu spesial dan testimoni pengunjung.
  3. *Menu, Photos and Hours* (Gratis - 5 langkah): Daftar menu lengkap, galeri foto, dan jam operasional.
  4. *Hero and Cards* (Berbayar - 7 langkah): Bagian *hero banner* dan kartu konten.
  5. *Menu Bar, Grid and Phones* (Berbayar - 9 langkah): Bilah navigasi, tata letak *grid*, dan tampilan *mobile*.
  6. *Structure, Blog and FAQ* (Berbayar - 7 langkah): Struktur semantik, artikel blog, dan tanya jawab.
  7. *Book a Table* (Berbayar - 5 langkah): Formulir reservasi meja interaktif.
  8. *Logo, Stars and Video* (Berbayar - 5 langkah): Penyematan logo kustom, ikon rating bintang, dan video promosi.

## Example
Berikut adalah 5 contoh kode HTML yang merepresentasikan tahapan pembangunan halaman utama proyek **Open Kai's Café** beserta simulasi output tampilannya.

### Code Snippet 1: Kerangka Dasar & Nama Besar Kafe (*Big Name*)
Langkah awal membuat struktur dokumen `index.html` dengan judul besar kafe dan slogan singkat di bagian atas.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Kai's Café</title>
</head>
<body>

  <h1>Kai's Café</h1>
  <p>Fresh coffee, warm croissants, and the best pancakes in town.</p>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
Kai's Café
Fresh coffee, warm croissants, and the best pancakes in town.
```

### Code Snippet 2: Menambahkan Bagian Cerita Kafe (*Our Story*)
Melengkapi halaman depan dengan subjudul `<h2>` dan paragraf cerita mengenai latar belakang berdirinya kafe.

```html
<!DOCTYPE html>
<html lang="en">
<body>

  <h1>Kai's Café</h1>
  <p>Fresh coffee, warm croissants, and the best pancakes in town.</p>

  <h2>Our Story</h2>
  <p>We opened this little café in 2020 with one coffee machine and a big dream.</p>
  <p>Today we bake everything fresh every morning, right here in our own kitchen.</p>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
Kai's Café
Fresh coffee, warm croissants, and the best pancakes in town.

Our Story
We opened this little café in 2020 with one coffee machine and a big dream.
Today we bake everything fresh every morning, right here in our own kitchen.
```

### Code Snippet 3: Menyisipkan Foto Kafe dengan Atribut `alt` dan Dimensi
Menambahkan elemen gambar `<img>` untuk menampilkan foto suasana kafe di bawah bagian cerita.

```html
<!DOCTYPE html>
<html lang="en">
<body>

  <h2>Our Story</h2>
  <p>We opened this little café in 2020 with one coffee machine and a big dream.</p>

  <img src="cafe-interior.jpg" alt="Suasana hangat di dalam Kai's Café" width="500" height="300">

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
Our Story
We opened this little café in 2020 with one coffee machine and a big dream.

[ Gambar: Suasana hangat di dalam Kai's Café (500x300 px) ]
```

### Code Snippet 4: Menerapkan Warna Pertama (*Colors*) pada Halaman dan Tombol Aksi
Memberikan warna latar belakang krem hangat (`#f5f2eb`), teks gelap (`#1c1c1c`), serta aksen tombol oranye (`#e65c00`) menggunakan gaya CSS dasar.

```html
<!DOCTYPE html>
<html lang="en">
<body style="background-color: #f5f2eb; color: #1c1c1c; font-family: Arial, sans-serif; text-align: center;">

  <h1>Kai's Café</h1>
  <p>Fresh coffee, warm croissants, and the best pancakes in town.</p>

  <button style="background-color: #e65c00; color: white; border: none; padding: 10px 20px; border-radius: 20px;">
    Order now
  </button>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
(Latar Belakang Krem Hangat #f5f2eb, Teks Rata Tengah)

                     Kai's Café
  Fresh coffee, warm croissants, and the best pancakes in town.

                   [ Order now ] (Tombol Oranye)
```

### Code Snippet 5: Gabungan Lengkap Proyek 1 (`index.html` Open Kai's Café)
Integrasi utuh seluruh elemen Proyek 1 yang mencakup *header* nama kafe, tombol aksi, bagian *Our Story*, foto kafe, dan pewarnaan harmonis.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Kai's Café - Front Page</title>
</head>
<body style="background-color: #f7f5f0; color: #222222; font-family: sans-serif; margin: 40px;">

  <header style="text-align: center; padding: 20px;">
    <h1 style="font-size: 42px; margin-bottom: 10px;">Kai's Café</h1>
    <p>Fresh coffee, warm croissants, and the best pancakes in town.</p>
    <span style="background-color: #e8f5e9; color: #2e7d32; padding: 5px 12px; border-radius: 12px; font-size: 14px;">
      We are open now!
    </span>
    <button style="background-color: #ea580c; color: #ffffff; border: none; padding: 8px 18px; border-radius: 16px; margin-left: 8px;">
      Order now
    </button>
  </header>

  <section style="max-width: 650px; margin: 30px auto;">
    <h2>Our Story</h2>
    <p>We opened this little café in 2020 with one coffee machine and a big dream.</p>
    <p>Today we bake everything fresh every morning, right here in our own kitchen.</p>
    <img src="cafe-photo.jpg" alt="Interior Kai's Café" style="width: 100%; border-radius: 12px; margin-top: 15px;">
  </section>

</body>
</html>
```

**Output (Tampilan di Browser):**
```text
                         Kai's Café
   Fresh coffee, warm croissants, and the best pancakes in town.
            ( We are open now! )   [ Order now ]

  ------------------------------------------------------------
  Our Story
  We opened this little café in 2020 with one coffee machine
  and a big dream.
  Today we bake everything fresh every morning, right here
  in our own kitchen.

  [ Foto Interior Kai's Café Lebar Penuh dengan Sudut Membulat ]
  ------------------------------------------------------------
```

## Security and Privacy
* **Aksesibilitas & Keamanan Atribut Gambar (`alt` & Sumber Terpercaya)**: Selalu sertakan atribut `alt` yang deskriptif pada elemen `<img>` untuk mendukung pembaca layar (*screen reader*) bagi pengguna tunanetra. Selain itu, pastikan URL gambar pada atribut `src` berasal dari penyimpanan lokal proyek atau sumber CDN tepercaya melalui protokol HTTPS guna mencegah *Mixed Content Warning* maupun pelacakan pihak ketiga yang tidak diinginkan.
* **Kontras Warna (*Color Contrast Accessibility*)**: Saat memilih warna latar belakang dan warna teks pada tahap pewarnaan halaman, pastikan rasio kontras memenuhi standar aksesibilitas web (WCAG AA minimal 4.5:1) agar teks tetap terbaca jelas oleh semua pengunjung.

## Technical Summary
* **Hierarki Heading (`<h1>` - `<h6>`)**: Dokumen halaman depan sebaiknya hanya memiliki satu elemen `<h1>` sebagai judul utama untuk mengoptimalkan struktur semantik dokumen dan pengindeksan mesin pencari (*SEO*).
* **Inline Styling vs External CSS**: Pada tahap proyek pemula, penggunaan atribut `style="..."` mempermudah pemahaman langsung terhadap properti warna (`color`, `background-color`), sebelum nantinya dipindahkan ke tag `<style>` atau file `.css` terpisah pada proyek tingkat lanjut.
* **Zero-Setup Browser Environment**: Seluruh kode proyek berbasis HTML/CSS murni dan dapat dijalankan langsung di peramban web mana pun tanpa memerlukan kompilasi atau instalasi dependensi eksternal.

## Specifications
| Komponen Teknis | Spesifikasi |
| :--- | :--- |
| **Standar Dokumen** | HTML5 (`<!DOCTYPE html>`) |
| **Nama File Utama** | `index.html` |
| **Elemen Inti Digunakan** | `<h1>`, `<h2>`, `<p>`, `<img>`, `<button>`, `<header>`, `<section>` |
| **Properti Warna Dasar** | `background-color` dan `color` (format HEX, RGB, atau nama warna) |
| **Tingkat Kesulitan Proyek** | Pemula (*Easy level* - 4 langkah, +40 XP) |

## Compatibility
Tabel berikut merangkum kompatibilitas proyek halaman web HTML5 **Open Kai's Café** terhadap berbagai peramban web dan perangkat:

| Peramban / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge / Firefox / Safari / Opera** | Kompatibel Penuh | Seluruh tag HTML5 dan properti warna CSS dasar dirender secara konsisten. |
| **Perangkat Mobile (Android & iOS)** | Kompatibel Penuh | Dapat ditampilkan dengan baik di layar ponsel (tata letak responsif lanjutan diperdalam pada Proyek 5). |
| **Offline / Local File (`file://`)** | Kompatibel Penuh | File `index.html` beserta aset gambar lokal dapat dibuka langsung tanpa server web. |
| **W3Schools Spaces / Code Editor** | Kompatibel Penuh | Dirancang khusus untuk dijalankan langsung di editor web W3Schools tanpa instalasi lokal. |

## Reference
- Refsnes Data. (2026). *HTML Project 1: Open Kai's Café*. W3Schools. https://www.w3schools.com/html/html_project_webpage.php