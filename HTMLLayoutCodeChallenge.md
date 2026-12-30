---
date: 2026-12-29T10:42:00+07:00
title: "HTML Layout Code Challenge"
group: ""
sorts: 1
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Dokumentasi tantangan HTML untuk membangun tata letak halaman menggunakan elemen struktur HTML."
---

## General

HTML Layout Code Challenge merupakan latihan praktik dari W3Schools yang digunakan untuk menguji pemahaman tentang cara menyusun tata letak halaman web menggunakan elemen-elemen HTML. Pada tantangan ini, peserta diminta membangun sebuah susunan halaman (*page layout*) dengan menerapkan elemen HTML yang sesuai.

Tata letak halaman membantu membagi konten menjadi bagian yang mudah dipahami, misalnya bagian kepala halaman, navigasi, konten utama, bagian samping, dan kaki halaman. Dalam HTML modern, elemen semantik seperti `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, dan `<footer>` dapat digunakan untuk menjelaskan fungsi setiap bagian.

Halaman W3Schools ini berjudul **“Challenge: Build a Page Layout”**. Tujuan utamanya adalah menguji kemampuan pengguna dalam menerapkan konsep layout HTML melalui sebuah tantangan pengodean.

## Attribute

Tantangan ini bukan elemen HTML atau atribut baru, melainkan latihan yang menggabungkan beberapa elemen struktur halaman. Elemen yang umum digunakan antara lain:

| Elemen | Fungsi |
|---|---|
| `<header>` | Menampung bagian pengantar atau kepala halaman. |
| `<nav>` | Menampung kumpulan tautan navigasi. |
| `<main>` | Menandai konten utama halaman. |
| `<section>` | Mengelompokkan konten berdasarkan tema tertentu. |
| `<article>` | Menampung konten mandiri, seperti berita atau artikel. |
| `<aside>` | Menampung informasi tambahan yang berkaitan dengan konten utama. |
| `<footer>` | Menampung informasi penutup halaman. |
| `<div>` | Mengelompokkan elemen ketika belum ada elemen semantik yang lebih tepat. |

## Example

Contoh berikut merupakan latihan mandiri dengan susunan dan tema yang berbeda. Setiap contoh memakai struktur sederhana agar mudah dipelajari. Simpan kode sebagai file `.html`, lalu buka melalui browser.

### code snipet 1

**Layout halaman profil**

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Profil Saya</title>
</head>
<body>
  <header>
    <h1>Profil Saya</h1>
  </header>
  <main>
    <section>
      <h2>Tentang Saya</h2>
      <p>Saya sedang belajar HTML.</p>
    </section>
  </main>
  <footer>
    <p>Halaman Profil</p>
  </footer>
</body>
</html>
```

### code snipet 2

**Layout halaman berita**

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Berita Hari Ini</title>
</head>
<body>
  <header><h1>Portal Berita</h1></header>
  <nav>
    <a href="#lokal">Lokal</a>
    <a href="#teknologi">Teknologi</a>
  </nav>
  <main>
    <article id="teknologi">
      <h2>Belajar Teknologi</h2>
      <p>Teknologi membantu kegiatan sehari-hari.</p>
    </article>
  </main>
  <footer><p>© 2026 Portal Berita</p></footer>
</body>
</html>
```

### code snipet 3

**Layout toko sederhana dengan bagian samping**

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Toko Mini</title>
</head>
<body>
  <header><h1>Toko Mini</h1></header>
  <main>
    <section>
      <h2>Produk</h2>
      <p>Buku catatan - Rp10.000</p>
    </section>
    <aside>
      <h2>Informasi</h2>
      <p>Gratis bungkus hadiah.</p>
    </aside>
  </main>
  <footer><p>Terima kasih telah berkunjung.</p></footer>
</body>
</html>
```

### code snipet 4

**Layout jadwal kegiatan**

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Jadwal Kegiatan</title>
</head>
<body>
  <header><h1>Jadwal Mingguan</h1></header>
  <main>
    <section>
      <h2>Senin</h2>
      <p>Belajar HTML pukul 09.00.</p>
    </section>
    <section>
      <h2>Selasa</h2>
      <p>Latihan CSS pukul 10.00.</p>
    </section>
  </main>
  <footer><p>Jadwal dapat berubah.</p></footer>
</body>
</html>
```

### code snipet 5

**Layout halaman dokumentasi**

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <title>Dokumentasi</title>
</head>
<body>
  <header><h1>Panduan HTML</h1></header>
  <nav>
    <a href="#dasar">Dasar</a>
    <a href="#contoh">Contoh</a>
  </nav>
  <main>
    <section id="dasar">
      <h2>Materi Dasar</h2>
      <p>HTML digunakan untuk menyusun struktur halaman web.</p>
    </section>
    <section id="contoh">
      <h2>Contoh</h2>
      <p>Gunakan elemen sesuai fungsi kontennya.</p>
    </section>
  </main>
  <footer><p>Akhir dokumentasi</p></footer>
</body>
</html>
```

## Security and Privacy

HTML layout pada dasarnya mengatur struktur dan pengelompokan konten, bukan menyediakan mekanisme keamanan. Walaupun demikian, beberapa kebiasaan berikut penting diterapkan:

- Gunakan elemen semantik agar struktur halaman lebih jelas dan mudah dipahami teknologi bantu.
- Jangan menaruh kata sandi, token, atau informasi rahasia di dalam kode HTML karena konten halaman dapat dilihat melalui browser.
- Validasi dan sanitasi data yang berasal dari pengguna di sisi server atau melalui mekanisme yang sesuai; struktur HTML saja tidak mencegah serangan seperti *cross-site scripting* (XSS).
- Gunakan tautan dan sumber daya eksternal yang tepercaya.
- Hindari menampilkan data pribadi yang tidak diperlukan.

## Technical Summary

- **Teknologi:** HTML (HyperText Markup Language).
- **Tujuan:** Menyusun struktur dan bagian-bagian halaman web.
- **Konsep utama:** Elemen semantik, pengelompokan konten, navigasi, dan hierarki dokumen.
- **Elemen yang sering digunakan:** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, dan `<div>`.
- **Cara menjalankan:** Simpan dokumen dengan ekstensi `.html`, kemudian buka menggunakan browser.
- **Tampilan visual:** Pengaturan kolom, jarak, warna, dan posisi biasanya dilengkapi dengan CSS.

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Jenis materi | HTML Code Challenge |
| Nama tantangan | Build a Page Layout |
| Bahasa | HTML |
| Format dokumen | HTML5 |
| Elemen struktur | Elemen semantik dan elemen pengelompokan |
| Editor | Editor teks atau editor kode |
| Hasil | Halaman web dengan susunan konten yang terstruktur |
| Penataan visual | Dapat dikombinasikan dengan CSS |

## Compability

| Teknologi | Kompatibilitas | Keterangan |
|---|---|---|
| HTML5 | Sangat sesuai | Menyediakan elemen semantik untuk menyusun layout halaman. |
| CSS | Sesuai | Mengatur tampilan, posisi, jarak, dan responsivitas layout. |
| JavaScript | Sesuai | Menambahkan interaksi dan perubahan konten secara dinamis. |
| Browser modern | Didukung | Chrome, Firefox, Edge, dan Safari dapat menampilkan struktur HTML. |
| Perangkat mobile | Didukung | Struktur HTML dapat ditampilkan di ponsel; desain responsif perlu diatur dengan CSS. |

## Reference

- https://www.w3schools.com/html/html_challenges_layout.asp
