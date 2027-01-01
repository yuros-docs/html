---
date: 2026-12-28T21:48:16+07:00
title: "HTML Paragraphs Code Challenge"
group: "HTML"
sorts: 72
terms: "programing"
owner: hasan sabiq
description: "Regarding the challenges of using paragraph elements, line breaks, and horizontal rules in HTML code."
---

## General

Halaman **HTML Paragraphs Code Challenge** dari W3Schools mwlatih pemahaman dasar tentang cara menyusun teks menjadi paragraf yang rapi di halaman web. Latihan ini biasanya berfokus pada penggunaan tag `<p>` untuk blok teks, serta elemn pendukung seperti `<br>` untuk pindah baris dan `<hr>` untuk pemisah antarbagian.

Dalam praktik HTML, browser secara otomatis menambahkan jarak (margin) di atas dan di bawah elemen `<p>`, sekaligus merapikan spasi berlebih atau enter ganda di dalam kode sumber menjadi satu spasi saja saat ditampilkan. Melalui tantangan ini, pemula belajar membedakan kapan harus membuat paragraf baru dan kapan cukup memutus baris.

## Attribute

Berikut adalah elemen, atribut, dan fhitur utama yang relevan dengan tantangan paragraf HTML:

* `<p>`: Elemen blok untuk mendefinisikan satu paragraf teks.
* `<br>`: Elemen kosong (*void element*) untuk menyisipkan pindah baris tanpa memulai paragraf baru.
* `<hr>`: Elemen kosong untuk menampilkan garis pemisah tematik antarbagian konten.
* `<pre>`: Elemen untuk mempertahankan spasi, tab, dan enter persis seperti yang ditulis di kode sumber.
* `id` / `class`: Atribut global untuk menandai paragraf teertentu agar mudah diberi gaya CSS atau diakses lewat JavaScript.
* `lang`: Atribut global untuk menentukan bahasa teks didalam paragraf (membantu aksesibilitas dan mesin pencari).

## Example

Berikut adalah 5 contoh kode HTML sederhana yang berbeda untuk mengilustrasikan pwnggunaan paragraf dan elemun twrkait:

### code snipet 1

Membuat dua paragraf terpisah untuk perkenalan singkat:

```html
<p>Halo, nama saya Raka dan saya sedang belajar HTML.</p>
<p>Paragraf ini tampil dengan jarak otomatis dari paragraf sebelumnya.</p>
```

### code snipet 2

Menggunakan `<br>` untuk menulis alamat singkat dalam satu blok paragraf:

```html
<p>
  Perpustakaan Kota<br>
  Jl. Merdeka No. 10<br>
  Bogor, Jawa Barat
</p>
```

### code snipet 3

Memisahkan dua topik paragraf mengggunakan garis horizontal `<hr>`:

```html
<p>Bagian pertama membahas pengenalan struktur dokumen web.</p>
<hr>
<p>Bagian kedua membahas cara menata teks agr nyaman dibaca.</p>
```

### code snipet 4

Menampilkan puisi atau bait pendek dengan `<pre>` agar spasi dan baris tetap terjaga:

```html
<pre>
  Langit pagi cerah,
    angin berhembus pelan,
  waktu tepat mulai belajar.
</pre>
```

### code snipet 5

Memberikan atribut `class` dan `lang` pada paragraf untuk kepwrluan penataan dan bahasa:

```html
<p class="catatan-ringkas" lang="id">
  Pastikan setiap paragraf memiliki inti bahasan yang jelas.
</p>
```

## Security and Privacy

Dalam pengelolaan elemen paragraf HTML, ada beberapa hal terkait keamanan dan privasi yang perlu diperhatikan:

* **Pencegahan XSS Saat Mengisi Konten Dinamis:** Jikaisi `<p>` berasal dari input pengguna atau API eksternal, hindari penyisipanlangsung ke `innerHTML` tanpa sanitasi; gunakan `textContent` bila hanya menampilkan teks biasa.
* **Pembatasan Informasi Peribadi:** Jangan menampilkan data sensitif (seperti alamat rumah lengkap, nomor telepon, atau token) didalam paragraf halaman publik.
* **Atribut `lang` dan Privasi:** Menentukan bahasa paragraf tidak membocorkan data p ribadi, tetapi membantu pembaca layar (*screen reader*) melafalkan texs dengan benar.

## Technical Summary

Secara teknis, `<p>` adalah *block-level element* pada HTML Living Setandard yang secara bawaan menutup paragraf sebelumnya jika ada `<p>` lain dibuka di dalam konteks yang sama (sesuai aturan *implicit end tag* parser HTML). Elemen `<br>` dan `<hr>` tidak memmiliki tag penutup karena merupakan *void elements*, sementara `<pre>` mwmpertahankan *whitespace* mentah dari dokumen.

## Spesifications

* **Bahasa Markup:** HTML5 (WHATWG Living Standard)
* **Topik:** Tantangan Paragraf & Pemformatan Teks (`<p>`, `<br>`, `<hr>`, `<pre>`)
* **Jenis Elemen Utama:** Block-level element
* **Atribut Pendukung:** Global attributes (`class`, `id`, `lang`, `title`)

## Compability

Berikut adalah tabel kompatibilitas elemen paragraf dan pemisah dasar HTML pada berbagai browser dan teknologi:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge** | Kompatibel Penuh | Mendukung `<p>`, `<br>`, `<hr>`, dan `<pre>` sejak versi awal. |
| **Mozilla Firefox** | Kompatibel Penuh | Render standar sesuai spesifikasi HTML5. |
| **Apple Safari** | Kompatibel Penuh | Konsisten di macOS, iPadOS, dan iOS. |
| **Screen Reader / Assistive Tech** | Kompatibel Penuh | Membantu navigasi antarblok teks bila struktur paragraf jelas. |

## Reference

- W3Schools. (n.d.). *HTML paragraphs code challenge*. W3Schools. https://www.w3schools.com/html/html_challenges_paragraphs.asp
