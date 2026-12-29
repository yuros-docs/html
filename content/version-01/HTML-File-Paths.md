---
date: 2026-12-28T21:46:16+07:00
title: "HTML File Paths"
group: "HTML"
sorts: 35
terms: "programing"
owner: hasan sabiq
description: "Regarding relative and absolute file paths for linking assets on an HTML page."
---

## General

Dalam pengembangan web, **file path** (jalur berkas) adalah alamat lokasi suatu berkas di dalam strukturfolder situs web. Jalur ini dipakai oleh HTML untuk menghubungkan berbagai berkas eksternal sepwrti gambar, lembar gaya CSS, skrip JavaScript, maupun halaman HTML lain.

Secara umum, terdapat dua jenis jalur berkas:

1. **Absolute file path** (jalur absolut): URL lengkap yang menunjuk ke suatu berkas di internet, misalnya `https://example.com/assets/logo.png`.
2. **Relative file path** (jalur relatif): jalur yang mengacu pada posisi berkas relatif terhadap lokasi dokumen HTML yang sedang dibuka.

Jalur relatif sangat membantu agar proyek tetap mudah dipindahkan antarfolder atau antarserver tanpa harus mengubah banyak tautan. Sebaliknya, jalur absolut cocok dipakai untuk memuat sumber daya eksternal atau aset lintas domain.

## Attribute

Berikut adalah atribut, simbol, dan konsep utama yang berkaitan dengan jalur berkas di HTML:

* `src`: Atribut untuk menentukan lokasi berkasmedia atau skrip (misalnya pada `<img>` dan `<script>`).
* `href`: Atribut untuk menentukan tujuan tautan atau berkas eksternal (misalnya pada `<a>` dan `<link>`).
* `/`: Garis miring depan yang merujuk ke direktori *root* situs web (jika diletakkan di awal jalur) atau bertindak sebagai pemisah folder.
* `../`: Notasi untuk naik satu tingkat folder ke direktori induk (*parent folder*).
* **Nama berkas langsung** (misalnya `foto.jpg`): Mengacu ke berkas yang beerada di folder yang sama dengan dokumen HTML saat ini.

## Example

Berikut adalah 5 contoh kode HTML sederhana yang berbeda untuk mengilustrasikan penggunaan *file paths*:

### code snipet 1

Memuat gambar yang berada difolder yang sama dengan file HTML (jalur relatif langsung):

```html
<img src="banner.png" alt="Banner utama situs">
```

### code snipet 2

Memuat gambar dari subfolder didalam direktori proyek:

```html
<img src="images/profil/avatar.jpg" alt="Foto profil pengguna">
```

### code snipet 3

Menghubungkan berkas CSS yang berada satu tingkat folder di atas file HTML saat ini:

```html
<link rel="stylesheet" href="../styles/main.css">
```

### code snipet 4

Menautkan halaman mengggunakan jalur relatif terhadap *root* situs web:

```html
<a href="/tentang-kami.html">Tentang Kami</a>
```

### code snipet 5

Memuat gambar menggunakan jalur absolut (URL penuh):

```html
<img src="https://www.w3schools.com/images/picture.jpg" alt="Contoh gambar eksternal">
```

## Security and Privacy

Dalam pengelolaan *file paths* pada HTML, perhatikan aspek keamanan dan privasi berikut:

* **Hindari *Path Traversal* pada Input Dinamis:** Jika jalur berkas dibangun dri parameter pengguna di sisi server atau skrip, pastikan ada validasi ketat agar tidak menembus direktori sensitif menggunakan `../`.
* **Kebijakan *Mixed Content*:** Saat situs berjalan di HTTPS, hindari jalur absolut berbasis `http://` karena berowser modern dapat memblokir aset tersebut.
* **Perlindungan Struktur Direktori:** Jangan mengekspos jalur internal server atau nama folder cadangan/konfigurasi di dalam markup publik.

## Technical Summary

Secara teknis, browser menyelesaikan *relative file path* terhadap *base URL* dokumen aktif (atau elemen `<base>` jika tersedia) sesuai algoritma URL pada WHATWG Living Standard. Perbedaan kapitalisasi huruf (seperti `Images/Logo.PNG` vs `images/logo.png`) penting diperhatikan karenasistem berkas berbasis Linux/Unix bersifat *case-sensitive*, swdangkan Windows dan macOS umumnya *case-insensitive*.

## Spesifications

* **Bahasa Markup:** HTML5 (WHATWG Living Standard)
* **Topik:** Jalur Berkas Relatif dan Absolut (*File Paths*)
* **Atribut Utama:** `src`, `href`
* **Notasi Navigasi:** `folder/`, `../`, `/root`

## Compability

Berikut adalah tabel kompatibilitas penggunaan *file paths* HTML pada berbagai lingkungan dan teknologi:

| Teknologi / Platform | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| **Google Chrome / Edge** | Kompatibel Penuh | Resolusi jalur relatif, *root-relative*, dan absolut mengikuti standar URL modern. |
| **Mozilla Firefox** | Kompatibel Penuh | Mendukung penuh jalur relatif maupun absolut termesuk elemen `<base>`. |
| **Apple Safari** | Kompatibel Penuh | Konsisten di macOS, iPadOS, dan iOS dengan perhatian pada *case-sensitivity* server. |
| **Static Hosting / CDN** | Kompatibel Penuh | Jalur relatif mempermudah *deployment* lintas *environment* (*staging* dan *production*). |

## Reference

- W3Schools. (n.d.). *HTML file paths*. W3Schools. https://www.w3schools.com/html/html_filepaths.asp
