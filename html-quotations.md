---
date: 2026-12-27T14:39:00+07:00
title: "HTML Quotations"
group: "HTML"
sorts: 82
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of HTML quotation and citation elements including <blockquote>, <q>, <abbr>, <address>, <cite>, and <bdo> with 5 custom code examples."
---

## General

HTML menyediakan tag-tag khusus untuk menandai kutipan, referensi, singkatan, informasi kontak, dan arah teks, yaitu `<blockquote>`, `<q>`, `<abbr>`, `<address>`, `<cite>`, dan `<bdo>`. Elemen-elemen ini bersifat semantik karena memberi tahu browser, *screen reader*, serta mesin pencari (*search engine*) mengenai makna dari potongan teks tersebut, bukan sekadar tampilannya.

## Attribute

| Tag | Deskripsi |
| :--- | :--- |
| `<abbr>` | Mendefinisikan singkatan atau akronim (gunakan atribut `title` untuk menampilkan kepanjangannya saat kursor diarahkan ke teks). |
| `<address>` | Mendefinisikan informasi kontak penulis/pemilik dokumen (email, URL, alamat fisik, nomor telepon, dsb.). Biasanya ditampilkan miring (*italic*) dengan jeda baris sebelum dan sesudahnya. |
| `<bdo>` | *Bi-Directional Override*, digunakan untuk menimpa arah penulisan teks (misalnya dengan atribut `dir="rtl"` untuk kanan ke kiri). |
| `<blockquote>` | Mendefinisikan blok bagian yang dikutip dari sumber lain (biasanya diindentasi oleh browser). Mendukung atribut `cite` untuk URL sumber. |
| `<cite>` | Mendefinisikan judul dari sebuah karya kreatif (buku, puisi, lagu, film, lukisan, patung, dll.). Biasanya ditampilkan miring (*italic*). |
| `<q>` | Mendefinisikan kutipan pendek di dalam baris (*inline*). Browser secara otomatis menambahkan tanda kutip di sekeliling teks. |

## Example

Berikut adalah 5 contoh kode orisinal implementasi **HTML Quotations & Citations** di luar contoh bawaan W3Schools (*WWF*, *WHO*, *John Doe Disneyland*, *The Scream*, dan *This text will be written from right to left*).

#### code snipet 1 — `<blockquote>` dengan Atribut `cite`
Menampilkan kutipan panjang dari dokumentasi web:
```html
<p>Berikut adalah kutipan mengenai pentingnya aksesibilitas web:</p>
<blockquote cite="https://www.w3.org/WAI/fundamentals/accessibility-intro/">
  Web dirancang untuk bekerja bagi semua orang, apa pun perangkat keras, perangkat lunak, bahasa, lokasi, maupun kemampuan fisik mereka.
</blockquote>
```

#### code snipet 2 — `<q>` untuk Kutipan Pendek Inline
Menyisipkan kutipan singkat di dalam sebuah kalimat paragraf:
```html
<p>Motto belajar pemrograman hari ini adalah: <q>Mulai dari logika sederhana, lalu kembangkan secara bertahap.</q></p>
```

#### code snipet 3 — `<abbr>` dengan Atribut `title`
Menampilkan kepanjangan singkatan saat kursor diarahkan ke teks:
```html
<p>Setiap halaman web dibangun menggunakan <abbr title="HyperText Markup Language">HTML</abbr> dan dipercantik dengan <abbr title="Cascading Style Sheets">CSS</abbr>.</p>
```

#### code snipet 4 — `<address>` dan `<cite>`
Menampilkan referensi judul buku beserta informasi kontak penulis artikel:
```html
<p>Materi ini disusun berdasarkan buku <cite>Belajar Web Modern dari Nol</cite>.</p>

<address>
  Disusun oleh Amelia Rizkitha Lathifah.<br>
  Email: amelia@example.id<br>
  Tangerang, Indonesia
</address>
```

#### code snipet 5 — `<bdo>` untuk Mengubah Arah Teks
Menampilkan teks dari arah kanan ke kiri (*right-to-left*):
```html
<p>Teks normal: Pemrograman Web</p>
<p>Teks terbalik: <bdo dir="rtl">Pemrograman Web</bdo></p>
```

## Security and Privacy

Penggunaan atribut `cite` pada `<blockquote>` hanya menyediakan metadata URL sumber dan tidak menampilkan tautan aktif secara otomatis, sehingga aman dari klik tidak sengaja. Pastikan konten di dalam `<address>` yang dipublikasikan secara terbuka tidak mengekspos data pribadi sensitif seperti alamat rumah lengkap atau nomor telepon pribadi jika memang tidak dimaksudkan untuk publik.

## Technical Summary

- Gunakan `<blockquote>` untuk kutipan panjang (blok) dan `<q>` untuk kutipan pendek (*inline*).
- Gunakan `<abbr title="...">` untuk membantu pengguna dan *screen reader* memahami akronim.
- Gunakan `<address>` untuk informasi kontak penulis/pemilik, `<cite>` untuk judul karya, dan `<bdo dir="rtl|ltr">` untuk mengatur arah teks.

## Spesifications

- **Bahasa / Standar:** HTML5 (W3C / WHATWG Living Standard)
- **Kategori:** Quotation & Citation Semantic Elements

## Compability

| Tag HTML | Chrome / Edge / Firefox / Safari / Opera | Internet Explorer |
| :--- | :--- | :--- |
| `<blockquote>`, `<q>`, `<abbr>`, `<address>`, `<cite>`, `<bdo>` | Didukung penuh | Didukung penuh |

## Reference

- W3Schools. (n.d.). *HTML Quotation and Citation Elements*. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_quotation_elements.asp
- MDN Web Docs. (n.d.). *HTML elements reference*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/HTML/Element
