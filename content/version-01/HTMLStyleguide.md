---
date: 2026-12-28T09:00:00+07:00
title: "HTML Style Guide"
group: "HTML"
sorts: 88
terms: "HTML Style Guide"
owner: Divania Choirunnisa
description: "guidelines for writing HTML code to make it readable, well-organized, and consistent."
---

## General
### HTML Syle Guide
HTML dengan struktur kode yang konsisten, rapi, dan mudah dibaca membantu orang lain untuk memahami kode menjadi lebih mudah.

Berikut beberapa aturan yang disarankan dalam menulis kode HTML:

#### **1. Mendeklarasikan Tipe Dokumen**

Setiap dokumen HTML harus diawali dengan deklarasi tipe dokumen di baris pertama untuk memberi tau browser bahwa dokumen tersebut menggunakan HTML.

Deklarasi yang benar:
`<!DOCTYPE html>`

#### **2. Menggunakan Huruf Kecil pada Nama Elemen**
HTML memperbolehkan kombinasi antara huruf besar dan huruf kecil untuk digunakan di nama elemen. Tetapi penggunaan huruf kecil lebih disarankan karena beberapa alasan berikut:
- Kombinasi antara huruf besar dan kecil terlihat kurang bagus.
- Pengembang biasanya menggunakan huruf kecil untuk nama elemen.
- Huruf kecil terlihat lebih rapih dan mudah diketik.

**Contoh yang disarankan:**
```
<body>
<p>This is a paragraph<p>
</body>
```
**Contoh yang kurang disarankan:**
```
<BODY>
<P>This is a paragraph.</P>
</BODY>
```
#### **3. Menutup Semua elemen HTML**
Beberapa elemen di HTML tidak diwajibkan memiliki tag penutup. Tapi agar dokumen lebih sturktur dokumen lebih teratur dan mudah dipahami sebaiknya elemen HTML ditutup seperti ini:  
**Contoh yang disarankan:**  
```
<section>
  <p>This is a paragraph.</p>
  <p>This is a paragraph.</p>
</section>
```
**Contoh yang kurang disarankan:**
```
<section>
  <p>This is a paragraph.
  <p>This is a paragraph.
</section>
```
#### **4. Menggunakan Huruf Kecil pada Nama Atribut**
HTML memperbolehkan kombinasi antara huruf besar dan huruf kecil untuk digunakan di nama atribut. Tetapi penggunaan huruf kecil lebih disarankan karena agar penulisan kode konsisten, rapih, serta huruf kecil lebih mudah untuk diketik.  
**Contoh yang disarankan:**
```
<a href="https://www.w3schools.com/html/">Visit our HTML tutorial</a>
```
**Contoh yang kurang disarankan:**
```
<a HREF="https://www.w3schools.com/html/">Visit our HTML tutorial</a>
```
#### **5. Menggunakan Tanda Kutip pada Nilai Atribut**
HTML memperbolehkan menulis nilai atribut tanpa tanda kutip. Tetapi sebaiknya tanda kutip tetap digunakan agar kode lebih mudah dibaca. Tanda kutip juga diperlukan apabila nilai atribut terdapat spasi.  
**Contoh yang disarankan:**  
`<table class="striped">`

**Contoh yang kurang disarankan:**
`<table class=striped>`

**Contoh yang sangat tidak disarankan:**  
Kode ini tidak akan diproses karena terdapat spasi pada nilai atribut.  
`<table class=table striped>`

#### **6. Menentukan Atribut alt, width, height Pada Gambar**
- `alt` untuk menyediakan teks alternatif jika gambar tidak bisa ditampilkan.
- `width` untuk menentukan lebar gambar.
- `height` untuk menentukan tinggi gambar.

Penentuan ukuran gambar membantu browser menyediakan ruang sebelum gambar selesai dimuat sehingga tidak terlalu merubah penampilan halaman.  
**Contoh yang disarankan:**
```
<img src="html5.gif" alt="HTML5" style="width:128px;height:128px">
```

**Contoh yang kurang disarankan:**
```
<img src="html5.gif">
```
#### **7. Mengatur Spasi pada Tanda Sama dengan ( = )**
Walaupun HTML memperbolehkan, tetapi sebaiknya penulisan atribut tidak memakai spasi di antara sama dengan agar kode lebih ringkas.  
**Contoh yang disarankan:**  
`<link rel="stylesheet" href="styles.css">`

**Contoh yang kurang disarankan**
`<link rel = "stylesheet" href = "styles.css">`

#### **8. Menghindari Baris Kode yang Terlalu Panjang**
Baris kode sebaiknya tidak terlalu panjang agar lebih mudah dibaca tanpa harus menggulir tampilan secara horizontal.

#### **9. Baris Kosong dan Indentasi**
Gunakan baris kosong untuk memisahkan bagian kode dan indentasi dua spasi agar struktur dokumen mudah dipahami.  
**Contoh yang disarankan:**
```
<body>

<h1>Famous Cities</h1>

<h2>Tokyo</h2>
<p>Tokyo is the capital of Japan, the center of the Greater Tokyo Area, and the most populous metropolitan area in the world.</p>

<h2>London</h2>
<p>London is the capital city of England. It is the most populous city in the United Kingdom.</p>

<h2>Paris</h2>
<p>Paris is the capital of France. The Paris area is one of the largest population centers in Europe.</p>

</body>
```
**Contoh yang kurang disarankan:**
```
<body>
<h1>Famous Cities</h1>
<h2>Tokyo</h2><p>Tokyo is the capital of Japan, the center of the Greater Tokyo Area, and the most populous metropolitan area in the world.</p>
<h2>London</h2><p>London is the capital city of England. It is the most populous city in the United Kingdom.</p>
<h2>Paris</h2><p>Paris is the capital of France. The Paris area is one of the largest population centers in Europe.</p>
</body>
```
**Contoh Tabel yang disarankan:**
```
<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>A</td>
    <td>Description of A</td>
  </tr>
  <tr>
    <td>B</td>
    <td>Description of B</td>
  </tr>
</table>
```
**Contoh Daftar yang disarankan:**
```
<ul>
  <li>London</li>
  <li>Paris</li>
  <li>Tokyo</li>
</ul>
```

#### **10. Menggunakan Elemen Tittle**
`<title>` harus digunakan untuk menentukan judul halaman yang ditampilkan di tab browser dan hasil pencarian.

Judul harus seakurat mungkin:
` <title>HTML Style Guide and Coding Conventions</title>`

#### **11. Menghilangkan Elemen html, dan body?**
Halaman HTML sebenarnya tetap valid meskipun tanpa tag `<html>` dan `<body>`.  
**Contoh:**
```
<!DOCTYPE html>
<head>
  <title>Page Title</title>
</head>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>
```
Tetapi lebih disarankan untuk memakainya untuk menjaga struktur dokumen dan menghindari masalah pada browser tertentu.

#### **12. Menghilangkan <head>?**
Elemen `<head>` dapat dihilangkan karena browser akan otomatis memasukkan elemen sebelum `<body>` ke dalam bagian `<head>`. 
```
<!DOCTYPE html>
<html>
<title>Page Title</title>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
```
Namun, penggunaannya tetap disarankan.

#### **13. Menutup Elemen HTML Kosong**
Elemen HTML kosong seperti `<meta>` boleh ditulis tanpa tanda garis miring penutup (/). Namun, tanda tersebut tetap diperlukan jika halaman diakses menggunakan perangkat lunak XML atau XHTML. Contoh yang diperbolehkan:
`<meta charset="utf-8">` dan `<meta charset="utf-8" />`

#### **14. Menggunakan Atribut lang**
Atribut `lang` sebaiknya ditambahkan untuk menentukan bahasa halaman web untuk dikenali browser dan mesin pencari.
```
<!DOCTYPE html>
<html lang="en-us">
<head>
  <title>Page Title</title>
</head>
<body>

<h1>This is a heading</h1>
<p>This is a paragraph.</p>

</body>
</html>
```
#### **15. Mengatur Metadata**
Bahasa dokumen dan pengodean karakter, seperti UTF-8, sebaiknya ditentukan sejak awal dokumen HTML agar browser dapat menafsirkan konten dengan benar.

#### **16. Mengatur Viewport**
Viewport merupakan area halaman web yang terlihat oleh pengguna. Pengaturannya menggunakan tag `<meta name="viewport">` agar lebar dan skala halaman menyesuaikan ukuran layar perangkat.
- width=device-width: Menyesuaikan lebar halaman dengan layar perangkat.
- initial-scale=1.0: Mengatur tingkat pembesaran awal halaman.

#### **17. Menulis Komentar HTML**
Komentar digunakan untuk memberikan keterangan pada kode dan tidak ditampilkan di halaman web. Komentar singkat ditulis dalam satu baris, sedangkan komentar panjang dapat ditulis dalam beberapa baris dengan indentasi dua spasi.

#### **18. Menggunakan Stylesheet**
Pemanggilan stylesheet eksternal dapat menggunakan elemen `<link>` tanpa atribut type. Penulisan CSS juga perlu memperhatikan penggunaan spasi, indentasi, tanda kurung kurawal, dan titik koma agar kode lebih mudah dibaca.
Memuat JavaScript dalam HTML
File JavaScript eksternal dapat dihubungkan menggunakan elemen `<script>` dengan atribut src tanpa perlu menambahkan atribut type.

#### **19. Mengakses Elemen HTML dengan JavaScript**
Penulisan HTML yang tidak konsisten dapat menyebabkan kesalahan saat elemen diakses menggunakan JavaScript. Hal ini karena JavaScript membedakan huruf besar dan kecil, seperti Demo dan demo.

#### **20. Menggunakan Huruf Kecil pada Nama File**
Nama file sebaiknya menggunakan huruf kecil karena beberapa server membedakan penggunaan huruf besar dan kecil. Kesalahan penulisan dapat menyebabkan file tidak ditemukan.

#### **21. Menggunakan Ekstensi File**
Setiap jenis file sebaiknya menggunakan ekstensi sesuai fungsinya, yaitu .html atau .htm untuk HTML, .css untuk CSS, dan .js untuk JavaScript.

#### **22. Perbedaan Ekstensi .htm dan .html**
Ekstensi .htm dan .html tidak memiliki perbedaan fungsi. Keduanya dikenali sebagai file HTML oleh browser dan server web.

#### **23. Menentukan Nama File Default**
Server web biasanya menggunakan file default ketika URL tidak mencantumkan nama file. Contohnya index.html, index.htm, default.html, atau default.htm, sesuai konfigurasi server.


## Attribute
Tidak ada atribut khusus.

## Example
###  code snipet 1 - Penulisan Nama Elemen
```
<!-- Benar -->
<body>
  <p>ini yg benar.</p>
</body>

<!-- Salah -->
<BODY>
  <P>ini yg salah.</P>
</BODY>
```
###  code snipet 2 - Menutup Elemen HTML
```
<!-- Benar -->
<section>
  <p>ini yang benar.</p>
  <p>kaya gini yaa.</p>
</section>

<!-- Salah -->
<section>
  <p>ini salah.
  <p>jangan kaya gini.
</section>
```

###  code snipet 3 - Penulisan Nama Atribut
```
<!-- Benar -->
<a href="https://www.w3schools.com/html/">contoh benar</a>

<!-- Salah -->
<a HREF="https://www.w3schools.com/html/">contoh salah</a>
```

###  code snipet 4 - Penggunaan Tanda Kutip pada Atribut
```
<!-- Benar -->
<table class="ohyul">

<!-- Salah -->
<table class=ohyul>
```
###  code snipet 5 - Menentukan Atribut pada Gambar
```
<!-- Benar -->
<img src="https://i.imgur.com/lh3SxOn.png" alt="HTML5" style="width:128px;height:128px">

<!-- Salah -->
<img src="https://i.imgur.com/lh3SxOn.png">
```

## Security and Privacy
Tidak ada pembahasan khusus mengenai ini.

## Technical Summary
- Jenis: Panduan penulisan kode HTML.
- Fungsi: Membantu menghasilkan kode HTML yang rapi, konsisten, dan mudah dibaca.
- Cakupan: Penulisan elemen, atribut, komentar, metadata, CSS, JavaScript, serta struktur dokumen HTML.

## Spesifications
Tidak dijelaskan di dalam sumber.


## Compability
| **Aspek** | **Kompabilitas** |
|-----|-----|
| Tidak ada pembahasannya di halaman ini | Tidak ada pembahasannya di halaman ini |

## Reference
- W3Schools.(n.d.). *HTML Style Guide*. https://www.w3schools.com/html/html5_syntax.asp



