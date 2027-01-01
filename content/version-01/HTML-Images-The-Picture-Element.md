---
date: 2026-12-29T02:15:00+07:00
title: "HTML The Picture Element"
group: "HTML"
sorts: 52
terms: "programming"
owner: "Lulu Nafisha Lauda"
description: "A complete guide on the HTML <picture> element, explaining how to serve responsive images for different screen sizes and modern image formats."
---

## General

Elemen **HTML `<picture>`** berfungsi sebagai wadah (*container*) yang memberi pengembang web lebih banyak pilihan dalam menentukan gambar yang akan ditampilkan. Dengan elemen ini, browser dapat memilih gambar yang paling sesuai berdasarkan ukuran layar (*viewport*), kepadatan piksel, atau format gambar yang didukung perangkat, seperti **WebP** dan **AVIF**.

## Attribute

Berikut beberapa komponen dan ketentuan penting dalam penggunaan elemen `<picture>`:

1. **Elemen `<source>`**  
   Elemen ini digunakan untuk menyediakan beberapa pilihan sumber gambar. Atribut yang dapat digunakan di dalamnya antara lain `srcset` untuk menentukan alamat gambar, `media` untuk menetapkan kondisi *media query* CSS, dan `type` untuk menunjukkan tipe MIME gambar.

2. **Elemen `<img>` (Wajib sebagai Fallback)**  
   Setiap elemen `<picture>` harus memiliki satu tag `<img>` yang diletakkan paling akhir. Tag ini menjadi pilihan cadangan bagi browser yang belum mendukung `<picture>` atau ketika tidak ada kondisi `<source>` yang sesuai.

3. **Urutan Evaluasi**  
   Browser memeriksa elemen `<source>` secara berurutan, mulai dari bagian paling atas. Ketika menemukan sumber gambar dengan kondisi yang cocok, browser akan menggunakan sumber tersebut dan tidak melanjutkan pemeriksaan ke pilihan berikutnya.

## Example

Berikut lima contoh kode HTML yang menunjukkan cara menggunakan elemen `<picture>` beserta hasil yang diharapkan:

### code snipet 1

Menampilkan versi gambar yang berbeda sesuai dengan lebar layar (*art direction*) untuk profil Daydream Inc.:

```html
<picture>
  <source media="(min-width: 800px)" srcset="daydream-hq-wide.jpg">
  <source media="(min-width: 450px)" srcset="daydream-hq-medium.jpg">
  <img src="daydream-hq-small.jpg" alt="Gedung Daydream Inc.">
</picture>
```

**Output:**
```text
(Menampilkan gambar lebar di layar ≥800px, sedang di ≥450px, dan kecil di layar ponsel.)
```

### code snipet 2

Menyediakan gambar dalam format **WebP**, dengan JPEG sebagai format cadangan untuk foto Agent Grapes:

```html
<picture>
  <source srcset="agent-grapes.webp" type="image/webp">
  <img src="agent-grapes.jpg" alt="Profil Agent Grapes">
</picture>
```

**Output:**
```text
(Browser modern memuat agent-grapes.webp; browser lama otomatis memuat agent-grapes.jpg.)
```

### code snipet 3

Menggunakan beberapa pilihan format gambar, yaitu **AVIF** dan **WebP**, serta PNG sebagai cadangan untuk logo Hyunmoo Team 1:

```html
<picture>
  <source srcset="hyunmoo-team1.avif" type="image/avif">
  <source srcset="hyunmoo-team1.webp" type="image/webp">
  <img src="hyunmoo-team1.png" alt="Logo Hyunmoo Team 1">
</picture>
```

**Output:**
```text
(Browser memuat format paling efisien yang didukung: AVIF, lalu WebP, atau PNG.)
```

### code snipet 4

Menampilkan gambar yang berbeda berdasarkan pengaturan mode gelap (*dark mode*) atau mode terang pada perangkat:

```html
<picture>
  <source srcset="manual-dark.png" media="(prefers-color-scheme: dark)">
  <img src="manual-light.png" alt="Panduan Operasional">
</picture>
```

**Output:**
```text
(Menampilkan manual-dark.png jika perangkat pengguna menggunakan mode gelap.)
```

### code snipet 5

Menambahkan atribut `width` dan `height` pada tag `<img>` di dalam `<picture>` agar ukuran ruang gambar sudah ditentukan dan tidak menyebabkan pergeseran tata letak (*layout shift*):

```html
<picture>
  <source media="(min-width: 650px)" srcset="anomaly-map-large.jpg">
  <img src="anomaly-map-small.jpg" alt="Peta Anomali" width="400" height="300">
</picture>
```

**Output:**
```text
(Gambar peta anomali ditampilkan responsif dengan ruang ukuran yang stabil sejak awal.)
```

## Security and Privacy

Pastikan alamat gambar yang dimasukkan ke atribut `srcset` maupun `src` berasal dari sumber yang dapat dipercaya atau menggunakan protokol HTTPS. Hal ini membantu menghindari masalah *mixed content* dan risiko *hotlinking* yang berbahaya. Selain itu, tambahkan atribut `alt` yang menjelaskan isi gambar pada elemen `<img>`, sehingga pengguna pembaca layar (*screen reader*) tetap dapat memahami informasi gambar tersebut.

## Technical Summary

Saat memproses elemen `<picture>`, browser akan memeriksa setiap elemen `<source>` dari urutan paling atas ke bawah. Jika menemukan atribut `media` atau `type` yang sesuai dengan kondisi perangkat dan browser, browser akan memilih serta mengunduh gambar dari URL yang tercantum pada `srcset`. Sumber gambar lain yang tidak terpilih tidak perlu diunduh, sehingga penggunaan bandwidth dapat lebih efisien.

## Spesifications

| Elemen / Atribut | Fungsi / Perilaku |
| :--- | :--- |
| `<picture>` | Wadah utama untuk membungkus `<source>` dan `<img>` |
| `<source>` | Menentukan alternatif gambar berdasarkan kondisi tertentu |
| `srcset` | Menentukan URL atau daftar URL file gambar |
| `media` | Menentukan *media query* CSS (contoh: `min-width`, `prefers-color-scheme`) |
| `type` | Menentukan tipe MIME gambar (contoh: `image/webp`, `image/avif`) |
| `<img>` | Elemen wajib sebagai gambar *fallback* dan penyimpan atribut `alt` |

## Compability

| Fitur | Chrome | Edge | Firefox | Safari | Node.js |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<picture>` & `<source>` | Didukung (38+) | Didukung (13+) | Didukung (38+) | Didukung (9.1+) | Tidak (khusus Browser) |
| Format WebP | Didukung | Didukung | Didukung | Didukung (14+) | Tidak (khusus Browser) |
| Format AVIF | Didukung (85+) | Didukung (121+) | Didukung (93+) | Didukung (16+) | Tidak (khusus Browser) |

## Reference

- W3Schools. (n.d.). *HTML The Picture Element*. Retrieved December 29, 2026, from https://www.w3schools.com/html/html_images_picture.asp
- MDN Web Docs. (n.d.). *<picture>: The Picture element*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture
