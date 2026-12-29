---
date: 2026-12-27T09:00:00+07:00
title: "Web Accessibility"
group: "HTML"
sorts: 131
terms: "markup"
owner: Pasha Haikal Rabbaani
description: "Basics of writing accessible HTML for everyone, including screen reader and keyboard users."
---

## General

Aksesibilitas web berarti membuat halaman yang dapat digunakan oleh semua orang, termasuk mereka yang:
* menggunakan pembaca layar (*screen reader*) karena tunanetra atau memiliki penglihatan rendah
* hanya menggunakan *keyboard* sebagai pengganti *mouse*
* kesulitan membedakan beberapa warna
* membutuhkan teks yang lebih besar atau kontras lebih tinggi

Jadi, perlu menulis kode HTML dengan mempertimbangkan aksesibilitas! 

Berikan pengguna cara yang baik untuk menavigasi dan berinteraksi dengan situsmu.


### Gunakan Semantic HTML
Sebagian besar konten web dapat dibuat aksesibel cukup dengan memastikan elemen HTML selalu digunakan sesuai tujuan yang benar. 

*Semantic HTML* berarti menggunakan elemen HTML yang tepat untuk fungsinya yang benar sebisa mungkin. Jadi, jika kamu membutuhkan sebuah tombol pada halaman webmu, gunakan elemen `<button>`, bukan elemen `<div>`.

* **Semantik:** `<button>Report Error</button>`
* **Non-semantik:** `<div>Report Error</div>`

*Semantic HTML* memberikan konteks kepada pembaca layar (*screen reader*), yang membacakan isi halaman dengan lantang. 

Dengan mengingat contoh tombol tadi:
* tombol memiliki gaya tampilan bawaan yang sesuai
* tombol memiliki aksesibilitas *keyboard* bawaan
* pembaca layar mengenalinya sebagai sebuah tombol
* tombol dapat difokuskan dan diklik


### Gunakan Konten Teks yang Terstruktur Baik
Salah satu bantuan aksesibilitas terbaik yang bisa dimiliki pengguna pembaca layar adalah struktur teks yang baik dengan *heading*, paragraf, daftar (*list*), dan lainnya.

**Contoh**
```html
<h1>My Heading</h1>

<p>The first section of text.</p>
<p>Some more text.</p>

<ul>
  <li>A list</li>
  <li>A list</li>
  <li>A list</li>
</ul>

<h2>My subheading</h2>
<p>Some more text.</p>

<h2>My 2nd subheading</h2>
<p>Some more text.</p>
```

* Pembaca layar membacakan setiap *header* saat pengguna menelusuri konten, memberi tahu mana yang berupa *heading*, mana yang berupa paragraf, dan sebagainya.
* Pembaca layar berhenti sejenak setelah setiap elemen, sehingga pengguna dapat mengikuti dengan kecepatan yang nyaman.
* Banyak pembaca layar memungkinkan pengguna melompat ke *heading* berikutnya atau sebelumnya.
* Banyak pembaca layar dapat menampilkan daftar semua *heading*, sehingga pengguna dapat memanfaatkannya sebagai daftar isi untuk menemukan konten tertentu.


### Heading Itu Perlu
*Heading* dapat didefinisikan menggunakan tag `<h1>` hingga `<h6>`:

**Contoh**
```html
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```

Mesin pencari menggunakan *heading* untuk mengindeks struktur dan konten halaman webmu. Pengguna memindai halamanmu berdasarkan *heading*-nya. Penting untuk menggunakan *heading* guna menunjukkan struktur dokumen dan hubungan antar bagian yang berbeda. 

Pembaca layar juga menggunakan *heading* sebagai alat navigasi. `<h1>` sebaiknya digunakan untuk judul utama, diikuti oleh *heading* `<h2>`, lalu `<h3>` yang tingkat kepentingannya lebih rendah, dan seterusnya.

> **Catatan:** Gunakan *heading* HTML hanya untuk *heading*. Jangan gunakan *heading* sekadar untuk membuat teks menjadi BESAR atau tebal.


### Gunakan Bahasa yang Jelas
Selalu gunakan bahasa yang jelas dan mudah dipahami dan dimengerti. 

Usahakan juga untuk menghindari bahasa serta karakter yang tidak dapat dibacakan dengan jelas oleh pembaca layar. Misalnya:
* Hindari tanda hubung (*dash*). Alih-alih menulis `1-3`, tulis `1 to 3` (1 sampai 3).
* Hindari singkatan. Alih-alih menulis `Feb`, tulis `February` (Februari).
* Hindari kata-kata gaul (*slang*).


### Gunakan Kode Bahasa
Kode bahasa adalah singkatan 2 huruf yang menentukan bahasa sebuah halaman web. Kode bahasa ini dimaksudkan untuk membantu mesin pencari dan *browser*. 

Selalu sertakan atribut `lang` di dalam tag `<html>` untuk mendeklarasikan bahasa halaman webmu.

Contoh berikut menegaskan bahwa halaman web ini ditulis dalam bahasa Inggris:
```html
<!DOCTYPE html>
<html lang="en">
<body>
...
</body>
</html>
```


### Gunakan Teks Alternatif
Selalu gunakan atribut `alt` untuk menyediakan teks alternatif bagi sebuah gambar, jika karena alasan tertentu pengguna tidak dapat melihatnya (karena koneksi lambat, kesalahan pada atribut `src`, atau jika pengguna memakai pembaca layar).

Nilai atribut `alt` harus selalu berisi deskripsi gambar yang baik:

**Contoh**
```html
<img src="img_chania.jpg" alt="A narrow city street with flowers in Chania">
```

Jika *browser* tidak dapat menampilkan gambar tersebut, *browser* akan menampilkan nilai dari atribut `alt`:

**Contoh**
```html
<img src="wrongname.gif" alt="A narrow city street with flowers in Chania">
```


### Gunakan Teks Tautan yang Baik
Teks tautan (*link text*) harus menjelaskan dengan jelas informasi apa yang akan didapatkan pembaca saat mengklik tautan tersebut.

| Baik | Buruk |
| :--- | :--- |
| [Find out more about the HTML language] | [Click here] |
| [Read more about how to eat healthy] | [Read more..] |
| [Buy tickets to Mars here] | Buy tickets to Mars [here] |

## Attribute

| Atribut | Keterangan |
| :--- | :--- |
| Bahasa pemrograman | HTML |
| Tingkat | -- |
| Prasyarat | -- |
| Materi sebelumnya | HTML Project VIII |
| Materi lanjutan | ARIA Attributes |
| Tags | -- |

## Example

### Code Snippet 1: Menggunakan `<button>` Semantik
```html
<button type="button" onclick="alert('Form dikirim!')">Kirim Data</button>
```
**Output:**
```text
(Menampilkan tombol interaktif bertuliskan "Kirim Data" yang dapat difokuskan dengan tombol Tab dan ditekan dengan Enter/Space)
```

### Code Snippet 2: Struktur Heading Berurutan
```html
<h1>Panduan Perpustakaan</h1>
<h2>Koleksi Buku</h2>
<h3>Buku Pemrograman</h3>
<p>Tersedia di rak lantai dua.</p>
```
**Output:**
```text
Panduan Perpustakaan (Judul Utama)
  Koleksi Buku (Subjudul)
    Buku Pemrograman (Sub-subjudul)
    Tersedia di rak lantai dua.
```

### Code Snippet 3: Deklarasi Bahasa Halaman (`lang="id"`)
```html
<!DOCTYPE html>
<html lang="id">
<head>
  <title>Beranda</title>
</head>
<body>
  <p>Selamat datang di situs resmi kami.</p>
</body>
</html>
```
**Output:**
```text
(Halaman menampilkan "Selamat datang di situs resmi kami." dan screen reader akan membacakannya dengan pelafalan Bahasa Indonesia)
```

### Code Snippet 4: Teks Alternatif pada Gambar yang Gagal Dimuat
```html
<img src="gambar_hilang.jpg" alt="Ilustrasi rak buku kayu dengan katalog tersusun rapi">
```
**Output:**
```text
[ikon gambar rusak] Ilustrasi rak buku kayu dengan katalog tersusun rapi
```

### Code Snippet 5: Teks Tautan yang Deskriptif
```html
<p>
  Pelajari dasar halaman web di
  <a href="https://www.w3schools.com/html/">Tutorial HTML W3Schools</a>.
</p>
```
**Output:**
```text
Pelajari dasar halaman web di Tutorial HTML W3Schools.
(Tautan "Tutorial HTML W3Schools" langsung menjelaskan tujuan halaman)
```
## Security and Privacy

Tidak ditemukan pada page HTML Web Accessibility

## Technical Summary

Tidak ditemukan pada page HTML Web Accessibility

## Spesifications

Tidak ditemukan pada page HTML Web Accessibility

## Compability

| Teknologi | Kompatibilitas |
| :--- | :--- |
| Screen reader | Membaca heading, paragraf, daftar, tombol, dan teks `alt` |
| Keyboard | Elemen `<button>` dapat difokuskan dan digunakan tanpa mouse |
| Mesin pencari | Memakai heading untuk mengindeks struktur halaman |

Versi minimum browser untuk elemen HTML yang dipakai:

| Elemen | Chrome | Edge | Firefox | Safari | Opera |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<a>` | 4 | 6 | 2 | 3.1 | 15 |
| `<button>` | 4 | 6 | 2 | 3.1 | 15 |
| `<h1>` - `<h6>` | 4 | 6 | 2 | 3.1 | 15 |
| `<html>` | 4 | 6 | 2 | 3.1 | 10 |
| `<img>` | 4 | 6 | 2 | 3.1 | 15 |
| `<ul>` | 4 | 6 | 2 | 3.1 | 15 |

## Reference

- W3Schools. (n.d.). *HTML reference - browser support*. Retrieved December 27, 2026, from https://www.w3schools.com/tags/ref_html_browsersupport.asp
- W3Schools. (n.d.). *Web accessibility*. Retrieved December 27, 2026, from https://www.w3schools.com/html/html_accessibility.asp
