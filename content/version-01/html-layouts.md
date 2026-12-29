---
date: 2026-12-27T16:11:00+07:00
title: "HTML Layouts"
group: "HTML"
sorts: 61
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of HTML5 semantic layout elements (<header>, <nav>, <section>, <article>, <aside>, <footer>, <details>, <summary>) and layout techniques including CSS frameworks, Float, Flexbox, and Grid with 5 custom code examples."
---

## General

**HTML Layouts** digunakan untuk membagi halaman web menjadi bagian-bagian yang terstruktur dengan jelas: bagian atas (*header*), menu navigasi (*nav*), konten utama (*section*/*article*), bilah samping (*aside*), dan bagian bawah (*footer*). Pembagian ini memudahkan pengguna memindai halaman, membantu mesin pencari memahami struktur konten (SEO), meningkatkan aksesibilitas, serta menjaga kerapian kode.

Untuk membangun tata letak multi-kolom, terdapat empat teknik utama yang dapat digunakan di HTML dan CSS:
1. **CSS Frameworks** (seperti Bootstrap atau W3.CSS) untuk pembuatan layout yang cepat.
2. **CSS Float** untuk tata letak klasik berbasis pengambangan elemen.
3. **CSS Flexbox** untuk tata letak satu dimensi (baris atau kolom) yang fleksibel.
4. **CSS Grid** untuk tata letak dua dimensi (baris dan kolom sekaligus) yang kompleks dan presisi.

## Attribute

| Elemen Semantik | Deskripsi |
| :--- | :--- |
| `<header>` | Mendefinisikan bagian kepala (*header*) untuk sebuah dokumen atau bagian (*section*). |
| `<nav>` | Mendefinisikan sekumpulan tautan navigasi utama. |
| `<section>` | Mendefinisikan suatu bagian/kelompok konten bertema di dalam dokumen. |
| `<article>` | Mendefinisikan konten mandiri (*self-contained*) yang tetap bermakna jika berdiri sendiri. |
| `<aside>` | Mendefinisikan konten sampingan yang terkait dengan konten utama (seperti *sidebar*). |
| `<footer>` | Mendefinisikan bagian kaki (*footer*) untuk dokumen atau suatu bagian. |
| `<details>` | Mendefinisikan detail tambahan yang dapat dibuka dan ditutup sesuai kebutuhan pengguna. |
| `<summary>` | Mendefinisikan judul/ringkasan yang terlihat untuk elemen `<details>`. |

## Example

Berikut adalah 5 contoh kode orisinal implementasi **HTML Layouts** di luar contoh bawaan W3Schools (*Cities / London / Paris / Tokyo*).

#### code snipet 1 — Struktur Semantik Dasar Halaman Web
Menggunakan elemen `<header>`, `<nav>`, `<section>`, `<article>`, `<aside>`, dan `<footer>`:
```html
<header>
  <h1>Portal Belajar Web</h1>
</header>
<nav>
  <a href="#beranda">Beranda</a> |
  <a href="#materi">Materi</a> |
  <a href="#kontak">Kontak</a>
</nav>
<section>
  <article>
    <h2>Pengantar HTML5</h2>
    <p>HTML5 memperkenalkan elemen semantik agar struktur dokumen lebih mudah dibaca.</p>
  </article>
  <aside>
    <p>Tips: Gunakan satu elemen utama per bagian halaman.</p>
  </aside>
</section>
<footer>
  <p>&copy; 2026 Portal Belajar Web</p>
</footer>
```

#### code snipet 2 — Elemen Interaktif `<details>` dan `<summary>`
Membuat panel informasi yang dapat diperluas/dilipat tanpa JavaScript:
```html
<details>
  <summary>Lihat Jadwal Praktikum</summary>
  <p>Hari: Senin, Pukul 09.00 - 11.30 WIB di Laboratorium Komputer 2.</p>
</details>
```

#### code snipet 3 — Layout Dua Kolom dengan CSS Flexbox
Menyusun menu samping dan konten utama secara berdampingan menggunakan `display: flex`:
```html
<style>
  .wadah-flex {
    display: flex;
    gap: 16px;
  }
  .menu-samping {
    flex: 1;
    background: #f0f0f0;
    padding: 12px;
  }
  .konten-utama {
    flex: 3;
    background: #fafafa;
    padding: 12px;
  }
</style>
<div class="wadah-flex">
  <nav class="menu-samping">Menu Navigasi</nav>
  <article class="konten-utama">Isi Artikel Utama</article>
</div>
```

#### code snipet 4 — Layout Halaman dengan CSS Grid
Mengatur tata letak *header*, *sidebar*, *konten*, dan *footer* menggunakan `display: grid`:
```html
<style>
  .wadah-grid {
    display: grid;
    grid-template-columns: 200px 1fr;
    gap: 10px;
  }
  .penuh { grid-column: 1 / -1; background: #333; color: #fff; padding: 10px; }
</style>
<div class="wadah-grid">
  <header class="penuh">Header Situs</header>
  <aside>Bilah Samping</aside>
  <section>Area Konten Utama</section>
  <footer class="penuh">Footer Situs</footer>
</div>
```

#### code snipet 5 — Layout Klasik dengan CSS Float
Membagi dua kolom menggunakan properti `float: left` dan membersihkan aliran dengan `clear: both`:
```html
<style>
  .kolom-kiri { float: left; width: 30%; background: #e8e8e8; }
  .kolom-kanan { float: left; width: 70%; background: #f9f9f9; }
  .pembungkus::after { content: ""; display: table; clear: both; }
</style>
<div class="pembungkus">
  <nav class="kolom-kiri">Daftar Modul</nav>
  <article class="kolom-kanan">Penjelasan Modul</article>
</div>
```

## Security and Privacy

Penggunaan elemen semantik tidak secara langsung menimbulkan risiko keamanan, namun jika menggunakan CSS Framework dari CDN eksternal, disarankan menambahkan atribut integritas (`integrity` dan `crossorigin`) atau memverifikasi sumber URL agar terhindar dari modifikasi skrip pihak ketiga.

## Technical Summary

- Gunakan elemen semantik HTML5 (`<header>`, `<nav>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<details>`, `<summary>`) agar dokumen terstruktur, aksesibel, dan ramah SEO.
- Pilih **CSS Flexbox** untuk layout 1 dimensi dan **CSS Grid** untuk layout 2 dimensi yang modern; gunakan **CSS Float** hanya untuk kebutuhan pemeliharaan atau kasus *wrapping* teks sederhana.
- Manfaatkan **CSS Frameworks** seperti Bootstrap atau W3.CSS jika ingin mempercepat pembangunan tata letak.

## Spesifications

- **Bahasa / Standar:** HTML5 & CSS3 (W3C / WHATWG Living Standard)
- **Konsep:** Semantic Layout Elements, CSS Frameworks, Float, Flexbox, Grid

## Compability

| Fitur / Teknik Layout | Chrome / Edge / Firefox / Safari / Opera | Internet Explorer 11 |
| :--- | :--- | :--- |
| Elemen Semantik (`<header>`, `<nav>`, dll.) | Didukung penuh | Didukung penuh |
| `<details>` & `<summary>` | Didukung penuh | Tidak Didukung |
| CSS Float | Didukung penuh | Didukung penuh |
| CSS Flexbox & CSS Grid | Didukung penuh | Didukung sebagian (sintaks lama) |

## Reference

- W3Schools. (n.d.). *HTML Layout Elements and Techniques*. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_layout.asp
- MDN Web Docs. (n.d.). *HTML elements reference*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/HTML/Element
