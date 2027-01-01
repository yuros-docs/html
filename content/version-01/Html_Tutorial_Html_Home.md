---
date: 2026-12-29T19:00:00+07:00
title: HTML Home
group: html
sorts: 43
terms: programing
owner: Ammadhita Aurelia Putri
description: An introduction to HTML as the standard markup language for creating web pages, covering basic HTML structure, learning through examples, exercises, quizzes, and references.
---

## General

HTML (*HyperText Markup Language*) merupakan bahasa markup standar yang digunakan untuk membuat halaman web. Dengan HTML, seseorang dapat membangun dan menyusun konten pada situs web sendiri. HTML juga termasuk bahasa yang mudah dipelajari sehingga cocok digunakan oleh pemula yang ingin mulai memahami pengembangan web.

HTML bekerja dengan menggunakan elemen atau tag untuk menentukan struktur dan isi halaman. Melalui elemen tersebut, pengguna dapat membuat judul, paragraf, dan berbagai bagian lain yang ditampilkan pada browser.

W3Schools menyediakan tutorial HTML yang dilengkapi dengan penjelasan, contoh kode, latihan, dan kuis. Pengguna juga dapat mencoba mengubah kode melalui editor "Try it Yourself" untuk melihat hasilnya secara langsung di browser.

## Attribute

Beberapa hal penting yang diperkenalkan pada halaman utama HTML W3Schools adalah:

- **HTML Tutorial:** Materi pembelajaran yang menjelaskan dasar-dasar HTML hingga topik yang lebih lanjut.
- **HTML sebagai bahasa markup:** HTML digunakan sebagai bahasa standar untuk menyusun konten halaman web.
- **HTML Elements:** Elemen HTML digunakan untuk membentuk bagian-bagian halaman, seperti judul dan paragraf.
- **Try it Yourself Editor:** Fitur yang memungkinkan pengguna mengubah kode HTML dan melihat hasilnya langsung melalui browser.
- **HTML Examples:** Contoh kode yang disediakan untuk membantu memahami setiap penjelasan dalam tutorial.
- **HTML Exercises:** Latihan yang digunakan untuk menguji pemahaman setelah mempelajari materi.
- **HTML Quiz:** Kuis untuk menguji kemampuan dan pengetahuan mengenai HTML.
- **Track Your Progress:** Fitur akun W3Schools untuk melihat perkembangan pembelajaran, latihan, dan kuis yang telah diselesaikan.
- **HTML References:** Kumpulan referensi yang berisi informasi mengenai elemen, atribut, event, warna, karakter, dan berbagai bagian HTML lainnya.

### Struktur Dasar HTML

Halaman utama W3Schools memperlihatkan contoh struktur dasar dokumen HTML sebagai berikut:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Page Title</title>
</head>
<body>

  <h1>This is a Heading</h1>
  <p>This is a paragraph.</p>

</body>
</html>
```

Penjelasan bagian-bagiannya:

- `<!DOCTYPE html>`: Menyatakan bahwa dokumen menggunakan HTML.
- `<html>`: Elemen utama yang membungkus seluruh isi dokumen HTML.
- `<head>`: Bagian yang berisi informasi mengenai dokumen.
- `<title>`: Menentukan judul halaman yang ditampilkan pada tab browser.
- `<body>`: Bagian yang berisi konten utama halaman web.
- `<h1>`: Digunakan untuk membuat judul atau heading.
- `<p>`: Digunakan untuk membuat paragraf.

### Pembelajaran HTML di W3Schools

W3Schools menyediakan beberapa fasilitas untuk membantu proses belajar HTML, yaitu:

1. **Tutorial:** Menyediakan materi pembelajaran HTML secara bertahap.
2. **Contoh Kode:** Memberikan contoh untuk memperjelas penjelasan materi.
3. **Latihan:** Membantu pengguna menguji pemahaman melalui soal latihan.
4. **Kuis:** Digunakan untuk mengukur pengetahuan mengenai HTML.
5. **Referensi:** Menyediakan informasi tambahan mengenai elemen dan atribut HTML.
6. **Pelacakan Progres:** Memungkinkan pengguna melihat perkembangan belajar melalui akun W3Schools.

Pembuatan akun bersifat opsional, sehingga pengguna tetap dapat mempelajari materi HTML tanpa harus mendaftar.

## Example

### Code Snippet 1 – Membuat Dokumen HTML Sederhana

Contoh berikut menunjukkan struktur dasar HTML yang terdiri dari deklarasi dokumen, elemen utama, bagian head, dan body.

```html
<!DOCTYPE html>
<html>
<head>
  <title>Halaman Pertama</title>
</head>
<body>

  <h1>Selamat Datang</h1>
  <p>Ini adalah halaman HTML pertama saya.</p>

</body>
</html>
```

**Output:**

```text
Selamat Datang

Ini adalah halaman HTML pertama saya.
```

Browser akan menampilkan judul dan paragraf pada bagian halaman, sedangkan teks "Halaman Pertama" digunakan sebagai judul tab browser.

### Code Snippet 2 – Membuat Judul dan Paragraf

HTML menyediakan elemen heading dan paragraf untuk menyusun informasi pada halaman web.

```html
<!DOCTYPE html>
<html>
<body>

  <h1>Belajar HTML</h1>
  <h2>Pengenalan</h2>
  <p>HTML digunakan untuk membuat halaman web.</p>

</body>
</html>
```

**Output:**

```text
Belajar HTML

Pengenalan

HTML digunakan untuk membuat halaman web.
```

Judul utama ditampilkan menggunakan `<h1>`, subjudul menggunakan `<h2>`, dan penjelasan ditampilkan menggunakan `<p>`.

### Code Snippet 3 – Membuat Judul Halaman

Elemen `<title>` digunakan untuk menentukan judul dokumen yang ditampilkan pada tab browser.

```html
<!DOCTYPE html>
<html>
<head>
  <title>Website Perpustakaan</title>
</head>
<body>

  <h1>Perpustakaan Digital</h1>
  <p>Selamat datang di perpustakaan digital.</p>

</body>
</html>
```

**Output:**

```text
Judul Tab Browser:
Website Perpustakaan

Isi Halaman:
Perpustakaan Digital

Selamat datang di perpustakaan digital.
```

Judul pada tab browser berasal dari elemen `<title>`, sedangkan isi halaman berasal dari elemen yang berada di dalam `<body>`.

### Code Snippet 4 – Membuat Halaman dengan Beberapa Elemen

Contoh berikut menggabungkan beberapa elemen HTML untuk menyusun konten halaman web yang lebih lengkap.

```html
<!DOCTYPE html>
<html>
<head>
  <title>Profil Mahasiswa</title>
</head>
<body>

  <h1>Profil Mahasiswa</h1>

  <h2>Identitas</h2>
  <p>Nama: Ammadhita</p>
  <p>Program Studi: Ilmu Perpustakaan</p>

</body>
</html>
```

**Output:**

```text
Profil Mahasiswa

Identitas

Nama: Ammadhita

Program Studi: Ilmu Perpustakaan
```

Setiap elemen digunakan untuk menyusun informasi agar lebih teratur dan mudah dibaca oleh pengunjung halaman.

### Code Snippet 5 – Menggabungkan Struktur HTML dengan Editor Try it Yourself

Contoh berikut memperlihatkan dokumen HTML sederhana yang dapat dimasukkan ke dalam editor untuk melihat hasilnya secara langsung melalui browser.

```html
<!DOCTYPE html>
<html>
<head>
  <title>Belajar HTML</title>
</head>
<body>

  <h1>Belajar HTML di W3Schools</h1>

  <p>HTML merupakan bahasa markup
  untuk membuat halaman web.</p>

  <h2>Mulai Belajar</h2>

  <p>Saya sedang mempelajari
  struktur dasar HTML.</p>

</body>
</html>
```

**Output:**

```text
Belajar HTML di W3Schools

HTML merupakan bahasa markup
untuk membuat halaman web.

Mulai Belajar

Saya sedang mempelajari
struktur dasar HTML.
```

Kode tersebut dapat dicoba melalui editor "Try it Yourself" untuk mengubah bagian kode dan melihat hasilnya langsung di browser.

## Security and Privacy

Dalam membuat halaman HTML, pastikan informasi yang ditampilkan sesuai dengan kebutuhan pengguna dan jangan memasukkan data pribadi atau informasi rahasia ke dalam konten halaman secara sembarangan.

## Technical Summary

HTML merupakan bahasa markup standar yang digunakan untuk membuat dan menyusun halaman web. Struktur dasarnya terdiri dari deklarasi `<!DOCTYPE html>`, elemen `<html>`, bagian `<head>`, dan `<body>`. HTML dapat digunakan untuk membuat judul dan paragraf melalui elemen seperti `<h1>`, `<h2>`, dan `<p>`. W3Schools menyediakan tutorial, contoh kode, latihan, kuis, editor interaktif, serta referensi untuk membantu pengguna mempelajari HTML secara bertahap.

## Spesifications

| Komponen | Keterangan |
|---|---|
| HTML | Bahasa markup standar untuk membuat halaman web. |
| `<!DOCTYPE html>` | Deklarasi yang menunjukkan dokumen menggunakan HTML. |
| `<html>` | Elemen utama yang membungkus dokumen HTML. |
| `<head>` | Bagian yang berisi informasi mengenai dokumen. |
| `<title>` | Menentukan judul halaman pada tab browser. |
| `<body>` | Bagian yang berisi konten utama halaman web. |
| `<h1>` | Elemen untuk membuat judul utama. |
| `<p>` | Elemen untuk membuat paragraf. |
| Try it Yourself | Editor untuk mengubah kode dan melihat hasilnya di browser. |

## Compability

| Fitur W3Schools | Fungsi |
|---|---|
| HTML Tutorial | Menyediakan materi pembelajaran HTML. |
| HTML Examples | Memberikan contoh kode untuk memperjelas materi. |
| HTML Exercises | Menyediakan latihan untuk menguji pemahaman. |
| HTML Quiz | Menguji kemampuan dan pengetahuan HTML. |
| Try it Yourself | Memungkinkan pengguna mencoba kode secara langsung. |
| Track Your Progress | Membantu pengguna memantau perkembangan belajar melalui akun. |
| HTML References | Menyediakan informasi mengenai elemen, atribut, dan bagian HTML lainnya. |

Pengguna dapat mempelajari HTML melalui tutorial dan contoh yang tersedia tanpa harus membuat akun. Namun, fitur pelacakan perkembangan belajar memerlukan akun W3Schools.

## Reference

W3Schools. (n.d.). *HTML tutorial*. https://www.w3schools.com/html/default.asp
