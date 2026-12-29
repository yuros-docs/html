---
date: 2026-12-27T09:00:00+07:00
title: "HTML Language Codes"
group: "HTML"
sorts: 153
terms: "programming"
owner: Ghina Tsawab
description: "A reference for HTML language codes, explaining the lang attribute with a list of common codes and five example pages."
---
 
## General
 
HTML memakai tag bahasa **BCP 47**, yang umumnya berupa kode dua huruf dari standar **ISO 639-1**, untuk menyatakan bahasa sebuah halaman web. Kode tersebut ditulis pada atribut `lang` di tag `<html>`. Ini membantu browser dan mesin pencari mengenali bahasa halaman.
 
```html
<html lang="id">
```
 
### Beberapa Kode Bahasa
 
| Bahasa | Kode |
|---|---|
| Indonesia | `id` |
| Inggris | `en` |
| Arab | `ar` |
| Jepang | `ja` |
| Tionghoa (Cina) | `zh` |
| Prancis | `fr` |
| Jerman | `de` |
| Spanyol | `es` |
| Hindi | `hi` |
| Rusia | `ru` |
| Portugis | `pt` |
| Norwegia | `no` |
 
Daftar lengkapnya ada di referensi W3Schools pada bagian [Reference](#reference).
 
## Attribute
 
| Atribut | Fungsi dalam dokumen |
|---|---|
| `lang` | Menyatakan bahasa halaman, ditulis di tag `<html>` |
| `dir="rtl"` | Membuat teks dibaca dari kanan ke kiri |
| `charset="UTF-8"` | Dipakai pada tag `<meta>` di setiap contoh |
 
## Example
 
### code snippet 1: Bahasa Indonesia
 
```html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>Toko Buah</title>
</head>
<body>
<p>Selamat datang di toko buah.</p>
</body>
</html>
```
 
Kode `id` menandakan halaman berbahasa Indonesia.
 
### code snippet 2: Bahasa Inggris
 
```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Fruit Shop</title>
</head>
<body>
<p>Welcome to our fruit shop.</p>
</body>
</html>
```
 
Artinya: "Selamat datang di toko buah kami."
 
### code snippet 3: Bahasa Arab
 
```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<title>الفواكه</title>
</head>
<body>
<p>أنا أحب التفاح.</p>
</body>
</html>
```
 
Artinya: "Saya suka apel." Atribut `dir="rtl"` membuat teks dibaca dari kanan ke kiri.
 
### code snippet 4: Bahasa Jepang
 
```html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<title>果物</title>
</head>
<body>
<p>りんごが好きです。</p>
</body>
</html>
```
 
Artinya: "Saya suka apel."
 
### code snippet 5: Bahasa Prancis
 
```html
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Fruits</title>
</head>
<body>
<p>J'aime les pommes.</p>
</body>
</html>
```
 
Artinya: "Saya suka apel."
 
## Security and Privacy
 
Atribut `lang` hanya mendeskripsikan bahasa konten dan tidak memberi akses atau perlindungan apa pun. Hal yang perlu diperhatikan:
 
- Jangan mengandalkan `lang` untuk validasi, otorisasi, atau pembatasan akses.
- Jika nilai `lang` berasal dari input pengguna, cocokkan dengan daftar kode yang diizinkan sebelum dimasukkan ke HTML agar tidak membuka celah injeksi (XSS).
- Preferensi bahasa pengunjung (header `Accept-Language` atau `navigator.languages`) dapat ikut dipakai untuk *fingerprinting*, sehingga hindari menyimpannya jika tidak diperlukan.
 
## Technical Summary
 
- Nilai `lang` mengikuti BCP 47; kode dua huruf berasal dari ISO 639-1.
- Kode ditulis pada atribut `lang` di tag `<html>`.
- Halaman berbahasa Arab memakai `dir="rtl"`.
 
## Specifications
 
| Item | Keterangan |
|---|---|
| Teknologi | HTML |
| Standar tag bahasa | BCP 47 (kode dasar dari ISO 639) |
| Atribut | `lang` |
 
## Compatibility
 
Atribut global `lang` didukung luas oleh browser modern dan berstatus *Baseline Widely available* di MDN (tersedia lintas browser sejak Juli 2015).
 
| Teknologi | Peran |
|---|---|
| Browser | Membantu memilih font dan aturan tampilan sesuai bahasa |
| Pembaca layar | Memilih pelafalan yang sesuai |
| CSS | Menargetkan bahasa tertentu dengan selektor `:lang()` |
| Mesin pencari | Dapat memakainya sebagai petunjuk bahasa halaman |
 
Untuk aksesibilitas, WCAG 3.1.1 mewajibkan bahasa halaman dinyatakan, dan WCAG 3.1.2 mencakup bagian halaman yang memakai bahasa berbeda.
 
## Reference
 
- MDN Web Docs. (n.d.). [*HTML lang global attribute*](https://developer.mozilla.org/docs/Web/HTML/Reference/Global_attributes/lang).
- W3C Internationalization. (n.d.). [*Declaring language in HTML*](https://www.w3.org/International/questions/qa-html-language-declarations).
- W3C Internationalization. (n.d.). [*Language tags in HTML and XML*](https://www.w3.org/International/articles/language-tags/).
- W3Schools. (n.d.). [*HTML language code reference*](https://www.w3schools.com/tags/ref_language_codes.asp).

- *Referensi kode bahasa HTML* [Dokumen teks]. (n.d.). HTML_Language_Codes.txt.
