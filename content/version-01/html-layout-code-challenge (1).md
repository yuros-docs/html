---
date: 2026-12-30T21:30:00+07:00
title: "html layout code challenge"
group: "html"
sorts: 231
terms: "programing"
owner: muhammad hafidz rahman hakim
description: "terjemahan dan parafrasa tantangan html untuk membangun tata letak halaman web menggunakan elemen struktur html."
---

## general

html layout code challenge merupakan latihan untuk menguji pemahaman tentang cara menyusun tata letak halaman web menggunakan elemen html. pada tantangan ini, peserta diminta membangun sebuah struktur halaman yang memiliki bagian-bagian seperti kepala halaman, navigasi, konten utama, bagian samping, dan kaki halaman.

html menyediakan elemen semantik yang membantu menjelaskan fungsi setiap bagian halaman. elemen tersebut tidak hanya membentuk struktur dokumen, tetapi juga membuat susunan konten lebih mudah dipahami oleh browser, pengembang, dan teknologi bantu.

contoh elemen yang umum digunakan untuk menyusun layout adalah:

- `<header>`: bagian pengenal atau kepala halaman.
- `<nav>`: tempat kumpulan tautan navigasi.
- `<main>`: bagian yang memuat konten utama.
- `<section>`: kelompok konten yang memiliki tema tertentu.
- `<article>`: konten mandiri, seperti artikel atau berita.
- `<aside>`: konten tambahan yang berkaitan dengan isi utama.
- `<footer>`: bagian penutup halaman.
- `<div>`: wadah umum untuk mengelompokkan elemen ketika tidak ada elemen semantik yang lebih sesuai.

halaman sumber w3schools berisi tantangan praktik berjudul *build a page layout*. karena halaman tersebut merupakan tantangan interaktif, bukan uraian tutorial panjang, penjelasan dan contoh di bawah ini disusun sebagai panduan belajar dengan contoh buatan sendiri.

## attribute

atribut berikut sering digunakan bersama elemen html untuk membantu menyusun layout. sebagian besar pengaturan tampilan dilakukan menggunakan css.

| elemen atau atribut | fungsi |
|---|---|
| `<header>` | menandai bagian kepala halaman atau bagian pengantar suatu konten. |
| `<nav>` | menandai area navigasi yang berisi tautan. |
| `<main>` | menunjukkan konten utama dokumen. |
| `<section>` | mengelompokkan konten berdasarkan topik. |
| `<article>` | membungkus konten mandiri yang dapat dipahami secara terpisah. |
| `<aside>` | menampilkan informasi tambahan atau konten pendukung. |
| `<footer>` | menandai bagian penutup halaman atau bagian konten. |
| `<div>` | mengelompokkan elemen tanpa memberikan makna semantik khusus. |
| `class` | memberi nama kelompok pada elemen agar dapat dipilih dan diatur melalui css. |
| `id` | memberi identitas unik pada sebuah elemen dalam satu dokumen. |

## example

lima contoh berikut menggunakan skenario berbeda dan dibuat sederhana untuk memperlihatkan cara membentuk layout halaman. simpan kode sebagai file `.html`, lalu buka file tersebut melalui browser. css ditulis di dalam elemen `<style>` agar contoh dapat langsung dicoba.

### code snipet 1

**layout halaman profil**

contoh ini membagi halaman profil menjadi bagian kepala, navigasi, konten utama, dan penutup.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <title>profil</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; }
    header, nav, main, footer { padding: 18px; }
    header { background: #dceeff; }
    nav { background: #eeeeee; }
    main { min-height: 180px; }
    footer { background: #dceeff; }
  </style>
</head>
<body>
  <header><h1>profil saya</h1></header>
  <nav><a href="#tentang">tentang</a> | <a href="#kontak">kontak</a></nav>
  <main id="tentang">
    <h2>tentang saya</h2>
    <p>saya sedang belajar membuat halaman web.</p>
  </main>
  <footer id="kontak">hubungi: belajar@example.com</footer>
</body>
</html>
```

### code snipet 2

**layout berita dengan area samping**

contoh ini menggunakan `<article>` untuk berita dan `<aside>` untuk informasi tambahan.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <title>berita sekolah</title>
  <style>
    body { font-family: Arial, sans-serif; }
    .wadah { display: flex; gap: 20px; }
    article { flex: 3; padding: 15px; background: #f2f2f2; }
    aside { flex: 1; padding: 15px; background: #e4f3e4; }
  </style>
</head>
<body>
  <header><h1>kabar sekolah</h1></header>
  <div class="wadah">
    <article>
      <h2>pameran karya siswa</h2>
      <p>sekolah mengadakan pameran hasil karya pada hari jumat.</p>
    </article>
    <aside>
      <h3>informasi</h3>
      <p>acara dimulai pukul 09.00.</p>
    </aside>
  </div>
</body>
</html>
```

### code snipet 3

**layout katalog produk**

contoh ini mengelompokkan beberapa produk menggunakan elemen `<section>` dan `<article>`.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <title>katalog</title>
  <style>
    body { font-family: Arial, sans-serif; }
    .produk { display: flex; gap: 12px; }
    article { padding: 15px; border: 1px solid #cccccc; }
  </style>
</head>
<body>
  <header><h1>katalog tanaman</h1></header>
  <main>
    <section class="produk">
      <article>
        <h2>kaktus</h2>
        <p>tanaman yang tidak membutuhkan banyak air.</p>
      </article>
      <article>
        <h2>lidah mertua</h2>
        <p>tanaman hias dengan daun yang tegak.</p>
      </article>
    </section>
  </main>
</body>
</html>
```

### code snipet 4

**layout dokumentasi dengan navigasi samping**

contoh ini menempatkan daftar bagian di sisi kiri dan isi dokumentasi di sisi kanan.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <title>panduan belajar</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; }
    .layout { display: flex; min-height: 250px; }
    nav { width: 160px; padding: 15px; background: #eeeeee; }
    main { padding: 15px; }
    nav a { display: block; margin-bottom: 10px; }
  </style>
</head>
<body>
  <header><h1>panduan html</h1></header>
  <div class="layout">
    <nav>
      <a href="#dasar">dasar</a>
      <a href="#elemen">elemen</a>
    </nav>
    <main>
      <section id="dasar">
        <h2>dasar html</h2>
        <p>html digunakan untuk menyusun struktur halaman web.</p>
      </section>
      <section id="elemen">
        <h2>elemen html</h2>
        <p>elemen membentuk bagian-bagian dokumen.</p>
      </section>
    </main>
  </div>
</body>
</html>
```

### code snipet 5

**layout halaman acara yang menyesuaikan layar**

contoh ini memakai grid untuk menata tiga bagian informasi. pada layar sempit, kolom akan berubah menjadi satu kolom.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <title>acara komunitas</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 20px; }
    .kartu { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; }
    section { padding: 15px; background: #f1f1f1; }
    @media (max-width: 600px) {
      .kartu { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <header><h1>acara komunitas</h1></header>
  <main class="kartu">
    <section><h2>lokasi</h2><p>balai warga</p></section>
    <section><h2>tanggal</h2><p>10 januari</p></section>
    <section><h2>kegiatan</h2><p>diskusi dan lokakarya</p></section>
  </main>
</body>
</html>
```

## security and privacy

penggunaan elemen layout html tidak secara langsung mengamankan data atau halaman web. beberapa hal yang perlu diperhatikan saat membangun halaman adalah:

- gunakan elemen semantik sesuai fungsinya agar struktur halaman mudah dipahami oleh browser dan teknologi bantu.
- jangan menampilkan informasi pribadi atau rahasia pada bagian halaman yang dapat diakses publik.
- pastikan tautan navigasi mengarah ke tujuan yang benar dan hindari tautan yang menyesatkan.
- jika halaman memuat formulir, lakukan validasi data dan pemeriksaan keamanan di sisi server. validasi html saja tidak cukup.
- gunakan css dan javascript dari sumber tepercaya serta perbarui dependensi yang digunakan.
- pastikan susunan halaman tetap dapat digunakan melalui keyboard dan pembaca layar.

## technical summary

html layout adalah penyusunan struktur konten ke dalam bagian-bagian halaman. html menentukan makna dan urutan konten, sedangkan css mengatur posisi, jarak, ukuran, warna, dan perilaku responsif.

| teknologi | peran |
|---|---|
| html | membentuk struktur halaman dan memberi makna pada setiap bagian. |
| css | mengatur tampilan dan tata letak menggunakan flexbox, grid, atau metode lainnya. |
| javascript | menambahkan interaksi atau mengubah konten halaman secara dinamis. |
| browser | membaca html, css, dan javascript lalu menampilkan halaman kepada pengguna. |

## spesifications

- **jenis materi:** tantangan praktik html.
- **topik utama:** membangun tata letak halaman web.
- **bahasa markup:** html.
- **teknologi pendukung:** css untuk mengatur tampilan layout.
- **elemen yang umum digunakan:** `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, dan `div`.
- **editor:** editor teks atau editor kode yang dapat menyimpan file dengan ekstensi `.html`.
- **hasil:** halaman web dengan struktur bagian yang tersusun sesuai kebutuhan.
- **cara mencoba:** simpan dokumen html, kemudian buka menggunakan browser.

## compability

| teknologi atau lingkungan | kompatibilitas | keterangan |
|---|---|---|
| google chrome | didukung | menampilkan elemen html dan layout css modern. |
| mozilla firefox | didukung | mendukung elemen semantik html serta flexbox dan grid. |
| microsoft edge | didukung | mendukung struktur html dan fitur layout css modern. |
| apple safari | didukung | mendukung elemen html semantik dan fitur layout css modern. |
| perangkat mobile | didukung | layout dapat menyesuaikan ukuran layar dengan css responsif. |
| editor kode | didukung | dapat dibuat menggunakan editor teks yang menyimpan dokumen html. |

## reference

W3Schools. (n.d.). *HTML layout code challenge*. https://www.w3schools.com/html/html_challenges_layout.asp
