---
date: 2026-12-28T13:15:00+07:00
title: "HTML Character Set"
group: "HTML"
sorts: 9
terms: "programing"
owner: "Kaesya Nursyafitri"
description: "An explanation of character sets in HTML, types of encoding, and their use in displaying characters on web pages."
---
# HTML Character Set
## General
Character set atau kumpulan karakter merupakan standar yang digunakan untuk menentukan karakter yang dapat ditampilkan pada halaman web. Agar halaman HTML dapat ditampilkan dengan benar, browser perlu mengetahui character set yang digunakan.

Pengaturan character set dilakukan menggunakan tag `<meta>` yang ditempatkan di dalam bagian `<head>` pada dokumen HTML. Dalam HTML5, character set yang dianjurkan adalah UTF-8 karena dapat mencakup hampir semua karakter dan simbol yang digunakan di dunia.

Terdapat beberapa jenis character set yang dibahas dalam HTML, yaitu ASCII, ANSI, ISO-8859-1, dan UTF-8.
**1. ASCII**

ASCII merupakan standar encoding karakter pertama yang digunakan untuk web. ASCII memiliki 128 karakter yang terdiri dari huruf alfabet bahasa Inggris, angka, dan beberapa karakter khusus, seperti tanda seru, tanda dolar, tanda tambah, dan tanda tanya.

**2. ANSI**

ANSI atau Windows-1252 merupakan character set yang pertama kali digunakan pada sistem Windows. Pada 127 karakter pertama, ANSI memiliki karakter yang sama dengan ASCII. ANSI juga memiliki karakter khusus pada rentang 128–159 serta karakter yang sama dengan UTF-8 pada rentang 160–255, sebagaimana dijelaskan dalam W3Schools.

**3. ISO-8859-1**

ISO-8859-1 merupakan character set default yang digunakan pada HTML 4. Character set ini mendukung 256 karakter. Pada rentang 0-127, karakternya sama dengan ASCII. Rentang 128-159 tidak digunakan, sedangkan rentang 160-255 memiliki karakter yang sama dengan ANSI dan UTF-8 menurut penjelasan W3Schools.

**4. UTF-8**

UTF-8 merupakan character set default yang digunakan pada HTML5 dan dianjurkan dalam spesifikasi HTML. UTF-8 memiliki karakter yang sama dengan ASCII untuk nilai 0-127, tidak menggunakan karakter pada rentang 128-159, serta mendukung berbagai karakter dan simbol lainnya. Cakupannya yang luas membuat UTF-8 dapat digunakan untuk menampilkan tulisan dari berbagai bahasa.
## Attribute
Dalam pengaturan character set HTML, terdapat atribut `charset` yang digunakan pada elemen `<meta>`. Atribut ini berfungsi untuk menentukan encoding karakter yang digunakan dalam dokumen HTML.

Penulisan atribut `charset` pada HTML5 lebih sederhana, yaitu dengan mencantumkan nama character set yang digunakan. UTF-8 menjadi pilihan yang dianjurkan karena mendukung hampir semua karakter dan simbol.

Selain itu, W3Schools juga menjelaskan penggunaan `http-equiv` dan `content` untuk menyatakan character set pada penulisan HTML 4.
## Example
## Example
###  code snipet 1

**UTF-8**

Deklarasi default untuk HTML5, mencakup hampir semua karakter dan simbol.

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
</head>
<body>
  <p>Kafe: café</p>
</body>
</html>
```

**Output:**

```text
Kafe: café
document.characterSet = UTF-8
```

###  code snipet 2

**ANSI (Windows-1252)**

Set karakter pertama milik Windows.

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="Windows-1252">
</head>
<body>
  <p>Kafe: café</p>
</body>
</html>
```

**Output:**

```text
Kafe: café
document.characterSet = windows-1252
```

###  code snipet 3

**ISO-8859-1**

Default HTML 4, ditulis dengan gaya `http-equiv`. Browser modern memperlakukannya sebagai Windows-1252.

```html
<!DOCTYPE html>
<html>
<head>
  <meta http-equiv="Content-Type" content="text/html;charset=ISO-8859-1">
</head>
<body>
  <p>Kafe: café</p>
</body>
</html>
```

**Output:**

```text
Kafe: café
document.characterSet = windows-1252
```

###  code snipet 4

**ASCII**

Huruf Inggris, angka, dan sebagian simbol termasuk dalam ASCII.

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
</head>
<body>
  <p>ABCD abcd 0123 !$+-()</p>
</body>
</html>
```
**Output:**

```text
ABCD abcd 0123 !$+-()
```
###  code snipet 5
**Karakter UTF-8**

UTF-8 juga dapat menampilkan karakter di luar ASCII, misalnya huruf Latin beraksen, tanda baca, dan Braille.

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
</head>
<body>
  <p>é Ā — ² ⠓⠁⠇⠕</p>
</body>
</html>
```
**Output:**
```text
é Ā — ² ⠓⠁⠇⠕
```
## Security and Privacy
Tidak ada pengaruh terhadap security and privacy yang dibahas secara khusus dalam materi HTML Character Set pada W3Schools.
## Technical Summary
- Character set digunakan untuk menentukan encoding karakter pada dokumen HTML.
- Browser perlu mengetahui character set agar teks dan simbol dapat ditampilkan dengan benar.
- Pengaturan character set dilakukan menggunakan elemen `<meta>`.
- ASCII merupakan standar encoding karakter yang memiliki 128 karakter.
- ANSI dikenal juga sebagai Windows-1252.
- ISO-8859-1 merupakan character set default pada HTML 4.
- UTF-8 merupakan character set default yang dianjurkan untuk HTML5.
- UTF-8 mendukung hampir semua karakter dan simbol yang digunakan di dunia.
## Specifications
| Bagian | Keterangan |
|---|---|
| Nama | HTML Character Set |
| Fungsi | Menentukan encoding karakter pada dokumen HTML. |
| Elemen yang digunakan | `<meta>` |
| Atribut utama | `charset` |
| ASCII | Memiliki 128 karakter. |
| ANSI | Dikenal sebagai Windows-1252. |
| ISO-8859-1 | Character set default pada HTML 4. |
| UTF-8 | Character set default pada HTML5. |
## Compatibility
Character set digunakan oleh browser untuk membaca dan menampilkan karakter dalam dokumen HTML. HTML 4 menggunakan ISO-8859-1 sebagai character set default, sedangkan HTML5 menggunakan UTF-8.

UTF-8 dianjurkan untuk digunakan pada dokumen HTML karena memiliki cakupan karakter dan simbol yang luas. Dengan menentukan character set yang sesuai, browser dapat menampilkan isi halaman web dengan benar.
## Reference
W3Schools. (n.d.). HTML Character Sets. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_charset.asp
