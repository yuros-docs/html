---
date: 2026-12-28T14:44:00+07:00
title: "Web Accessibility - Landmarks"
group: "HTML & Accessibility"
sorts: 129
terms: "programing"
owner: Aisha Kamila
description: "Documentation on the use of Landmark Regions in HTML to improve web accessibility for screen reader users."
---

## General
**Landmarks** adalah area-area utama pada sebuah halaman web, seperti *header*, menu navigasi, dan konten utama. Pengguna pembaca layar (*screen reader*) dapat menampilkan daftar seluruh *landmark* dan langsung melompat ke bagian yang diinginkan, mirip seperti menggunakan daftar isi. Dengan menggunakan elemen HTML semantik yang tepat, pengembang otomatis mendapatkan fitur *landmark* tanpa konfigurasi tambahan[cite: 22].

## Attribute
Berikut adalah daftar elemen HTML, peran *landmark* yang dihasilkan, serta kegunaannya:
- **`<header>` (`banner`)**: Bagian atas halaman yang biasanya berisi logo dan nama situs.
- **`<nav>` (`navigation`)**: Menu dan tautan navigasi ke halaman lain.
- **`<main>` (`main`)**: Konten utama halaman (gunakan hanya satu elemen `<main>` per halaman).
- **`<aside>` (`complementary`)**: Konten sampingan atau pendukung, seperti tautan terkait.
- **`<footer>` (`contentinfo`)**: Bagian bawah halaman yang memuat hak cipta dan informasi kontak.
- **`<search>` (`search`)**: Formulir pencarian.
- **`<section>` dengan nama (`region`)**: Area penting yang membutuhkan label tersendiri.
- **`aria-label`**: Atribut untuk memberi nama unik apabila terdapat lebih dari satu *landmark* bertipe sama (misalnya dua elemen `<nav>` diberi label `"Main"` dan `"Footer"`).

*Catatan: `<header>` dan `<footer>` hanya berfungsi sebagai landmark apabila berlaku untuk keseluruhan halaman, bukan saat berada di dalam `<article>` atau `<section>`*[cite: 22].

## Example

### code snipet 1
**Struktur Halaman Lengkap dengan Landmark Regions**
```html
<body>
  <header>
    <a href="/">Situs Saya</a>
  </header>

  <nav aria-label="Main">
    <a href="/">Beranda</a>
    <a href="/about">Tentang</a>
  </nav>

  <main>
    <h1>Selamat Datang</h1>
    <p>Ini adalah konten utama halaman.</p>
  </main>

  <aside aria-label="Artikel Terkait">
    <h2>Baca Juga</h2>
    <a href="/tips">Tips Aksesibilitas</a>
  </aside>

  <footer>
    <p>&copy; 2026 Situs Saya</p>
  </footer>
</body>
```

### code snipet 2
**Membedakan Dua Elemen `<nav>` dengan `aria-label`**
```html
<header>
  <nav aria-label="Main">
    <a href="/">Beranda</a>
    <a href="/produk">Produk</a>
    <a href="/kontak">Kontak</a>
  </nav>
</header>

<footer>
  <nav aria-label="Footer">
    <a href="/privasi">Kebijakan Privasi</a>
    <a href="/syarat">Syarat & Ketentuan</a>
  </nav>
</footer>
```

### code snipet 3
**Menambahkan Landmark Pencarian dengan `<search>`**
```html
<search>
  <form action="/cari" method="get">
    <label for="q">Cari artikel:</label>
    <input type="search" id="q" name="q">
    <button type="submit">Cari</button>
  </form>
</search>
```

### code snipet 4
**Memberi Label pada `<section>` agar Menjadi `region`**
```html
<main>
  <section aria-label="Berita Terbaru">
    <h2>Berita Terbaru</h2>
    <article>
      <header><h3>Rilis Versi Baru</h3></header>
      <p>Pembaruan tersedia hari ini.</p>
      <footer><small>Dipublikasikan 2026</small></footer>
    </article>
  </section>
</main>
```

### code snipet 5
**Penggunaan `<aside>` untuk Konten Pendukung di Samping Konten Utama**
```html
<div class="layout">
  <main>
    <h1>Panduan Web</h1>
    <p>Materi utama mengenai struktur semantik HTML.</p>
  </main>

  <aside aria-label="Tautan Referensi">
    <h2>Referensi</h2>
    <ul>
      <li><a href="[https://www.w3.org/WAI/](https://www.w3.org/WAI/)">W3C WAI</a></li>
      <li><a href="[https://developer.mozilla.org/](https://developer.mozilla.org/)">MDN Web Docs</a></li>
    </ul>
  </aside>
</div>
```

## Security and Privacy
- **Kejelasan Navigasi Pengguna**: Menamai *landmark* yang sama dengan `aria-label` (misalnya `"Main"` dan `"Footer"`) mencegah kebingungan pengguna *screen reader* saat menavigasi tautan penting seperti kebijakan privasi atau kontak[cite: 22].
- **Privasi Data**: Penggunaan elemen semantik *landmark* berjalan sepenuhnya di sisi browser (*client-side*) untuk memetakan struktur halaman ke *accessibility tree* dan tidak mengirimkan data pengguna ke pihak ketiga.

## Technical Summary
Browser modern secara otomatis memetakan elemen HTML semantik (`<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`, `<search>`, serta `<section>` yang memiliki nama) ke peran *ARIA landmark* di dalam *accessibility tree*. Hal ini memungkinkan teknologi bantu seperti pembaca layar untuk menavigasi struktur halaman tanpa memerlukan atribut `role` tambahan. Khusus untuk `<header>` dan `<footer>`, peran `banner` dan `contentinfo` hanya aktif jika keduanya berada pada tingkat halaman penuh, bukan di dalam `<article>` atau `<section>`[cite: 22].

## Spesifications
- **Standar**: HTML5 & WAI-ARIA Landmarks
- **Elemen Utama**: `<header>`, `<nav>`, `<main>`, `<aside>`, `<footer>`, `<search>`, `<section>`
- **Atribut Pelabelan**: `aria-label`
- **Aturan Penggunaan `<main>`**: Maksimal 1 elemen `<main>` per halaman[cite: 22]

## Compability

| Elemen HTML | Landmark Role | Tingkat Kompatibilitas | Keterangan |
| :--- | :--- | :--- | :--- |
| **`<header>`** | `banner` | Penuh (Browser Modern) | Menjadi *landmark* hanya jika untuk keseluruhan halaman. |
| **`<nav>`** | `navigation` | Penuh (Browser Modern) | Gunakan `aria-label` jika terdapat lebih dari satu `<nav>`. |
| **`<main>`** | `main` | Penuh (Browser Modern) | Hanya boleh digunakan satu kali per halaman. |
| **`<aside>`** | `complementary` | Penuh (Browser Modern) | Digunakan untuk konten sampingan/pendukung. |
| **`<footer>`** | `contentinfo` | Penuh (Browser Modern) | Menjadi *landmark* hanya jika untuk keseluruhan halaman. |
| **`<search>`** | `search` | Browser Modern | Membungkus formulir pencarian pada halaman. |
| **`<section>` + nama** | `region` | Penuh (Browser Modern) | Menjadi *landmark* jika diberi label/nama yang jelas.[cite: 22] |

## Reference
- Mozilla Developer Network (MDN). (n.d.). *ARIA: landmark roles*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/landmark_role
- W3Schools. (n.d.). *Web Accessibility - Landmarks*. W3Schools Online Web Tutorials. https://www.w3schools.com/accessibility/accessibility_landmarks.php
