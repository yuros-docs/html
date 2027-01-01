---
date: 2026-12-29T10:42:00+07:00
title: "HTML Div Element"
group: "HTML"
sorts: 26
terms: "programing"
owner: Muhammad Hafidz Rahman Hakim
description: "Penjelasan elemen HTML div sebagai wadah untuk mengelompokkan konten dan membangun tata letak halaman web."
---

## General

Elemen `<div>` dalam HTML digunakan sebagai wadah umum untuk mengelompokkan elemen-elemen lain dalam sebuah halaman web. Elemen ini membantu menyusun konten menjadi beberapa bagian agar lebih mudah diatur dan diberi tampilan menggunakan CSS.

Secara bawaan, `<div>` merupakan elemen **block-level**. Artinya, elemen ini dimulai pada baris baru dan biasanya menggunakan seluruh lebar yang tersedia dari wadah induknya. Elemen `<div>` tidak memiliki atribut wajib, tetapi atribut `class`, `id`, dan `style` sering digunakan.

Elemen `<div>` juga dapat dipakai berulang kali dalam satu halaman. Untuk menyusun beberapa `<div>` secara berdampingan, pengembang dapat memanfaatkan CSS Flexbox atau CSS Grid.

## Attribute

Elemen `<div>` tidak mempunyai atribut khusus yang wajib diisi. Atribut yang umum digunakan antara lain:

| Atribut | Kegunaan |
|---|---|
| `class` | Memberikan nama kelompok agar beberapa elemen dapat menerima aturan CSS yang sama. |
| `id` | Memberikan identitas unik pada satu elemen. |
| `style` | Menambahkan aturan CSS langsung pada elemen. |
| `title` | Memberikan informasi tambahan yang biasanya muncul sebagai tooltip. |
| `data-*` | Menyimpan data khusus yang dapat dibaca melalui JavaScript. |

Selain atribut tersebut, `<div>` juga dapat menggunakan atribut global HTML lainnya.

## Example

Contoh berikut menggunakan situasi yang berbeda dari contoh pada sumber dan dibuat sesederhana mungkin.

### code snipet 1

Membuat wadah sederhana untuk informasi pengumuman.

```html
<div>
  <h2>Pengumuman</h2>
  <p>Perpustakaan tutup pada hari Minggu.</p>
</div>
```

### code snipet 2

Mengelompokkan informasi produk menggunakan atribut `class`.

```html
<div class="produk">
  <h3>Buku Tulis</h3>
  <p>Harga: Rp8.000</p>
</div>
```

### code snipet 3

Menggunakan `id` untuk memberi identitas pada bagian profil.

```html
<div id="profil">
  <h2>Profil Saya</h2>
  <p>Nama: Andi</p>
</div>
```

### code snipet 4

Mengatur warna latar dan jarak elemen dengan atribut `style`.

```html
<div style="background-color: lightyellow; padding: 12px;">
  <p>Jangan lupa membawa kartu pelajar.</p>
</div>
```

### code snipet 5

Menata beberapa kotak secara berdampingan dengan Flexbox.

```html
<style>
  .baris {
    display: flex;
    gap: 10px;
  }

  .kotak {
    background-color: lightblue;
    padding: 15px;
  }
</style>

<div class="baris">
  <div class="kotak">Beranda</div>
  <div class="kotak">Artikel</div>
  <div class="kotak">Kontak</div>
</div>
```

## Security and Privacy

Elemen `<div>` hanya berfungsi sebagai wadah tampilan dan tidak menyediakan perlindungan keamanan atau privasi secara otomatis. Beberapa hal yang perlu diperhatikan:

- Jangan menaruh kata sandi, token, atau informasi rahasia di dalam HTML karena konten halaman dapat diperiksa melalui browser.
- Hindari memasukkan teks dari pengguna sebagai HTML mentah tanpa validasi dan sanitasi yang tepat. Hal tersebut dapat membuka peluang serangan Cross-Site Scripting (XSS).
- Jangan menganggap penggunaan `id` atau `class` dapat membatasi akses terhadap suatu informasi.
- Gunakan mekanisme keamanan pada sisi server untuk melindungi data dan mengatur hak akses.

## Technical Summary

- **Nama elemen:** `<div>`.
- **Jenis elemen:** Block-level element.
- **Fungsi utama:** Mengelompokkan elemen dan konten HTML.
- **Atribut khusus wajib:** Tidak ada.
- **Atribut umum:** `class`, `id`, dan `style`.
- **Pengaturan tata letak:** Dapat menggunakan CSS biasa, Flexbox, atau Grid.
- **Elemen penutup:** Menggunakan tag penutup `</div>`.

Contoh struktur dasarnya:

```html
<div class="wadah">
  <!-- Konten diletakkan di sini -->
</div>
```

## Spesifications

| Aspek | Keterangan |
|---|---|
| Teknologi | HTML (HyperText Markup Language) |
| Elemen | `<div>` |
| Kategori | Flow content dan palpable content |
| Tampilan bawaan | Block-level |
| Tag pembuka | `<div>` |
| Tag penutup | `</div>` |
| Atribut | Mendukung atribut global HTML |
| Styling | Dapat diatur menggunakan CSS |
| Interaksi | Dapat dimanipulasi menggunakan JavaScript dan DOM |

## Compability

| Teknologi / Lingkungan | Kompatibilitas | Keterangan |
|---|---|---|
| HTML5 | Didukung | `<div>` merupakan elemen standar HTML. |
| CSS | Didukung | Dapat diberi gaya melalui `class`, `id`, atau `style`. |
| JavaScript | Didukung | Dapat dipilih dan dimanipulasi melalui DOM. |
| Flexbox | Didukung | Dapat menjadi wadah flex atau item flex. |
| CSS Grid | Didukung | Dapat menjadi wadah grid atau item grid. |
| Browser modern | Didukung | Didukung oleh browser modern seperti Chrome, Firefox, Safari, dan Edge. |

## Reference

W3Schools. (n.d). PHP file open/read. https://www.w3scholls.com/html/html_file_open.asp
