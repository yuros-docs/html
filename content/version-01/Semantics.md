---
date: 2026-12-24T09:00:00+07:00
title: "Semantics"
group: "HTML"
sorts: 86
terms: "programming"
owner: Bella Safana Azzahra
description: "An overview of HTML semantic elements, their functions, examples, and benefits for accessibility, search engine optimization, and web development."
---

## General

HTML Semantic Elements merupakan elemen HTML yang memiliki arti atau fungsi khusus dalam menjelaskan bagian-bagian suatu halaman web. Elemen semantik membantu browser dan pengembang memahami jenis konten yang terdapat di dalam dokumen HTML.

Berbeda dengan elemen non-semantik seperti `<div>` dan `<span>` yang tidak menjelaskan jenis kontennya secara langsung, elemen semantik memiliki makna yang lebih jelas. Contohnya, `<header>` digunakan untuk bagian pengantar atau kepala halaman, sedangkan `<footer>` digunakan untuk bagian penutup.

Penggunaan elemen semantik membantu menyusun struktur halaman web agar lebih teratur dan mudah dipahami. Selain itu, elemen ini juga bermanfaat dalam meningkatkan aksesibilitas karena teknologi bantu, seperti screen reader, dapat mengenali bagian-bagian halaman dengan lebih baik.

Beberapa elemen semantik HTML yang umum digunakan adalah `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<figure>`, `<figcaption>`, `<details>`, `<summary>`, `<mark>`, dan `<time>`.

## Attribute

HTML Semantic Elements memiliki beberapa elemen dengan fungsi yang berbeda-beda untuk membentuk struktur halaman web.

Berikut elemen-elemen semantik beserta kegunaannya:

1. **`<header>`:** Digunakan sebagai bagian pengantar pada halaman atau bagian tertentu. Biasanya berisi judul, logo, nama situs, atau navigasi.
2. **`<nav>`:** Digunakan untuk mengelompokkan tautan navigasi utama, seperti menu halaman atau daftar isi.
3. **`<main>`:** Menandai bagian utama dari isi halaman web. Elemen ini digunakan untuk konten yang menjadi fokus utama dokumen.
4. **`<article>`:** Digunakan untuk menampilkan konten mandiri yang dapat dipahami tanpa bergantung pada bagian halaman lainnya, seperti artikel berita, postingan blog, atau komentar.
5. **`<section>`:** Digunakan untuk membagi dokumen menjadi beberapa bagian berdasarkan topik tertentu. Biasanya setiap bagian memiliki judul.
6. **`<aside>`:** Digunakan untuk menampilkan informasi tambahan yang berkaitan dengan konten utama, misalnya sidebar atau informasi pendukung.
7. **`<footer>`:** Digunakan sebagai bagian penutup halaman atau suatu bagian. Biasanya berisi informasi penulis, hak cipta, kontak, atau tautan terkait.
8. **`<figure>`:** Digunakan untuk mengelompokkan konten mandiri, seperti gambar, ilustrasi, diagram, atau contoh kode.
9. **`<figcaption>`:** Digunakan untuk memberikan keterangan atau judul pada konten yang berada di dalam elemen `<figure>`.
10. **`<details>`:** Digunakan untuk menampilkan informasi tambahan yang dapat dibuka dan ditutup oleh pengguna.
11. **`<summary>`:** Digunakan sebagai judul yang terlihat dan dapat diklik untuk membuka atau menyembunyikan isi dari elemen `<details>`.
12. **`<mark>`:** Digunakan untuk menandai atau menyoroti bagian teks tertentu.
13. **`<time>`:** Digunakan untuk memberikan informasi mengenai tanggal atau waktu.

Selain elemen tersebut, HTML juga memiliki elemen non-semantik seperti `<div>` dan `<span>`. Kedua elemen tersebut biasanya digunakan sebagai wadah umum untuk mengelompokkan konten tanpa memberikan makna khusus terhadap isinya.

## Example

### code snipet 1 – Menggunakan Header dan Footer

Contoh ini menunjukkan penggunaan elemen `<header>` sebagai bagian kepala halaman dan `<footer>` sebagai bagian penutup halaman.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<header>
    <h1>Perpustakaan Digital</h1>
    <p>Selamat datang di perpustakaan kami.</p>
</header>

<main>
    <p>Temukan berbagai koleksi buku digital.</p>
</main>

<footer>
    <p>Hak Cipta 2026 Perpustakaan Digital.</p>
</footer>

</body>
</html>
```

**Output:**

```text
Perpustakaan Digital
Selamat datang di perpustakaan kami.

Temukan berbagai koleksi buku digital.

Hak Cipta 2026 Perpustakaan Digital.
```

**Penjelasan:**

Elemen `<header>` digunakan untuk menampilkan judul dan informasi pengantar halaman. Elemen `<main>` berisi konten utama, sedangkan `<footer>` menampilkan informasi penutup berupa hak cipta.

### code snipet 2 – Menggunakan Navigation

Elemen `<nav>` digunakan untuk mengelompokkan tautan yang membantu pengguna berpindah dari satu halaman ke halaman lainnya.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<nav>
    <a href="#home">Beranda</a>
    <a href="#buku">Koleksi Buku</a>
    <a href="#kontak">Kontak</a>
</nav>

</body>
</html>
```

**Output:**

```text
Beranda   Koleksi Buku   Kontak
```

Ketiga teks tersebut ditampilkan sebagai tautan yang dapat diklik.

**Penjelasan:**

Elemen `<nav>` digunakan untuk membungkus beberapa tautan navigasi. Setiap elemen `<a>` mengarah ke bagian tertentu berdasarkan nilai `id` yang dituju. Contoh ini menggunakan tautan menuju bagian `home`, `buku`, dan `kontak`.

### code snipet 3 – Menggunakan Section dan Article

Elemen `<section>` digunakan untuk membagi halaman berdasarkan topik, sedangkan `<article>` digunakan untuk menampilkan konten mandiri seperti artikel atau berita.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<section>
    <h2>Berita Perpustakaan</h2>

    <article>
        <h3>Penambahan Koleksi Buku</h3>
        <p>Perpustakaan menambahkan koleksi buku terbaru.</p>
    </article>

    <article>
        <h3>Kegiatan Literasi</h3>
        <p>Perpustakaan mengadakan kegiatan membaca bersama.</p>
    </article>

</section>

</body>
</html>
```

**Output:**

```text
Berita Perpustakaan

Penambahan Koleksi Buku
Perpustakaan menambahkan koleksi buku terbaru.

Kegiatan Literasi
Perpustakaan mengadakan kegiatan membaca bersama.
```

**Penjelasan:**

Elemen `<section>` mengelompokkan konten yang memiliki topik sama, yaitu berita perpustakaan. Di dalamnya terdapat dua elemen `<article>` yang masing-masing berisi informasi mandiri mengenai penambahan koleksi buku dan kegiatan literasi.

### code snipet 4 – Menggunakan Figure dan Figcaption

Elemen `<figure>` digunakan untuk mengelompokkan gambar atau ilustrasi, sedangkan `<figcaption>` berfungsi memberikan keterangan pada gambar tersebut.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<figure>
    <img src="perpustakaan.jpg"
         alt="Ruang perpustakaan"
         width="300">

    <figcaption>
        Gambar 1. Ruang baca perpustakaan.
    </figcaption>
</figure>

</body>
</html>
```

**Output:**

Sebuah gambar ruang perpustakaan dengan lebar 300 piksel akan ditampilkan, kemudian di bawahnya terdapat keterangan:

```text
Gambar 1. Ruang baca perpustakaan.
```

**Penjelasan:**

Elemen `<figure>` digunakan sebagai wadah gambar, sedangkan `<img>` menampilkan gambar dari file `perpustakaan.jpg`. Elemen `<figcaption>` memberikan keterangan yang menjelaskan gambar tersebut. Gambar harus tersedia dengan nama file yang sesuai agar dapat ditampilkan.

### code snipet 5 – Menggunakan Details dan Summary

Elemen `<details>` dan `<summary>` digunakan untuk membuat informasi tambahan yang dapat dibuka atau disembunyikan ketika pengguna mengklik judulnya.

**Code:**

```html
<!DOCTYPE html>
<html>
<body>

<details>
    <summary>Informasi Perpustakaan</summary>

    <p>
        Perpustakaan menyediakan berbagai koleksi
        buku, jurnal, dan sumber informasi digital.
    </p>
</details>

</body>
</html>
```

**Output:**

Sebelum diklik:

```text
▶ Informasi Perpustakaan
```

Setelah diklik:

```text
▼ Informasi Perpustakaan

Perpustakaan menyediakan berbagai koleksi
buku, jurnal, dan sumber informasi digital.
```

**Penjelasan:**

Elemen `<summary>` menampilkan judul yang dapat diklik oleh pengguna. Sementara itu, `<details>` menyimpan informasi tambahan yang akan muncul ketika bagian tersebut dibuka. Fitur ini membantu menyajikan informasi tanpa memenuhi seluruh halaman sejak awal.

## Security and Privacy

Penggunaan HTML Semantic Elements perlu memperhatikan keamanan, privasi, dan aksesibilitas dalam penyusunan halaman web. Elemen semantik membantu memperjelas struktur dokumen, tetapi tidak secara otomatis menjamin keamanan suatu situs.

Beberapa hal yang perlu diperhatikan adalah:

1. **Aksesibilitas:** Gunakan elemen semantik sesuai fungsinya agar screen reader dan teknologi bantu lainnya dapat memahami struktur halaman.
2. **Informasi yang Jelas:** Pastikan setiap bagian halaman memiliki judul dan keterangan yang sesuai agar pengguna mudah memahami isi konten.
3. **Perlindungan Data:** Hindari menampilkan informasi pribadi pengguna pada halaman yang dapat diakses secara umum tanpa izin.
4. **Penggunaan Tautan:** Pastikan tautan navigasi mengarah ke halaman atau bagian yang benar dan tidak mengarahkan pengguna ke situs yang berbahaya.
5. **Keamanan Konten:** Periksa sumber gambar, tautan, dan konten yang dimasukkan ke dalam halaman agar tidak mengandung materi berbahaya.
6. **Teks Alternatif:** Gunakan atribut `alt` pada gambar untuk memberikan deskripsi kepada pengguna yang menggunakan screen reader atau ketika gambar tidak dapat ditampilkan.

Dengan memperhatikan hal-hal tersebut, halaman web dapat menjadi lebih mudah digunakan, terstruktur, dan aman bagi pengunjung.

## Technical Summary

Secara teknis, HTML Semantic Elements merupakan bagian dari HTML yang digunakan untuk memberikan makna pada struktur dokumen.

Beberapa hal teknis yang perlu diketahui:

- Elemen semantik menjelaskan fungsi dan jenis konten yang terdapat dalam halaman web.
- `<header>` digunakan untuk bagian pengantar atau kepala halaman.
- `<nav>` mengelompokkan tautan navigasi utama.
- `<main>` menandai konten utama dokumen.
- `<section>` membagi konten berdasarkan topik tertentu.
- `<article>` menampilkan konten mandiri yang dapat dipahami secara terpisah.
- `<aside>` menampilkan informasi tambahan yang berkaitan dengan konten utama.
- `<footer>` digunakan untuk bagian penutup halaman atau bagian tertentu.
- `<figure>` dan `<figcaption>` digunakan untuk mengelompokkan gambar atau ilustrasi beserta keterangannya.
- `<details>` dan `<summary>` digunakan untuk menampilkan informasi tambahan yang dapat dibuka dan ditutup.
- `<mark>` digunakan untuk menyoroti teks tertentu.
- `<time>` digunakan untuk menandai informasi tanggal atau waktu.
- Elemen semantik dapat membantu meningkatkan aksesibilitas, SEO, dan kemudahan pemeliharaan kode.

Penggunaan elemen semantik yang tepat membuat struktur HTML lebih mudah dibaca oleh pengembang, browser, mesin pencari, dan teknologi bantu.

## Specifications

Spesifikasi teknis HTML Semantic Elements meliputi:

1. **Nama Teknologi:** HTML Semantic Elements.
2. **Bahasa Markup:** HyperText Markup Language (HTML).
3. **Standar:** HTML Living Standard.
4. **Fungsi Utama:** Memberikan makna pada bagian-bagian dokumen HTML.
5. **Elemen Struktur:** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, dan `<footer>`.
6. **Elemen Pendukung:** `<figure>`, `<figcaption>`, `<details>`, `<summary>`, `<mark>`, dan `<time>`.
7. **Aksesibilitas:** Membantu teknologi bantu mengenali struktur dan bagian halaman.
8. **SEO:** Membantu mesin pencari memahami susunan dan jenis konten pada halaman.
9. **Integrasi:** Dapat digunakan bersama CSS untuk mengatur tampilan dan JavaScript untuk menambahkan interaksi.
10. **Penggunaan:** Diterapkan dalam pembuatan struktur halaman web agar lebih teratur dan mudah dipahami.

## Compability

HTML Semantic Elements didukung oleh browser modern yang dapat membaca dan menampilkan dokumen HTML. Elemen semantik juga dapat digunakan bersama teknologi lain, seperti CSS, JavaScript, dan teknologi bantu untuk aksesibilitas.

| Browser atau Teknologi | Kompatibilitas |
|---|---|
| Google Chrome | Mendukung elemen semantik HTML |
| Mozilla Firefox | Mendukung elemen semantik HTML |
| Microsoft Edge | Mendukung elemen semantik HTML |
| Safari | Mendukung elemen semantik HTML |
| Opera | Mendukung elemen semantik HTML |
| CSS | Dapat digunakan untuk mengatur tampilan elemen semantik |
| JavaScript | Dapat digunakan untuk menambahkan interaksi pada elemen semantik |
| Screen Reader | Dapat memanfaatkan struktur semantik untuk membantu navigasi dan memahami konten |

Elemen semantik dapat digunakan pada berbagai browser modern. Namun, tampilan dan cara penggunaannya tetap dapat dipengaruhi oleh CSS, JavaScript, serta dukungan teknologi bantu yang digunakan.

## Reference

W3Schools. (n.d.). *HTML semantic elements*. https://www.w3schools.com/html/html5_semantic_elements.asp
