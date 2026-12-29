---
date: 2026-12-29 08:45:00 +0700
title: HTML Head Code Challenge
group: HTML Tutorial
sorts: 39
terms: programming
owner: Kayla Muthmainnah
description: A Complete Translation and Documentation of Metadata in HTML, along with practice exercises
---


## General
Elemen <head> menampung metadata (data tentang data) dan berada di antara tag <html> dan <body>. Halaman web tidak menampilkan metadata ini di area kontennya, tetapi browser, mesin pencari, dan layanan web lain memakainya.

Instruksi Tantangan: Lengkapi bagian <head> dengan character set (UTF-8), judul halaman (<title>), meta description, dan tautan ke stylesheet eksternal.

## Attribute

| Elemen     |	Deskripsi                                                                          |
|------------|-------------------------------------------------------------------------------------| 
| '<title>'  |	Untuk menentukan judul dokumen yang tampil pada tab browser                        |
| '<style>'  |	Untuk mendefinisikan informasi gaya CSS internal untuk satu halaman HTML           |
| '<link>'   |	Untuk menghubungkan dokumen saat ini ke sumber eksternal (seperti file CSS)        |
| '<meta>'   |	Untuk menentukan set karakter, deskripsi halaman, kata kunci, penulis, dan viewport|
| '<script>' |	Untuk mendefinisikan JavaScript sisi klien                                         |
| '<base>'   |	Untuk menentukan URL dasar dan target default untuk semua URL relatif di halaman   |

## Example

### code snippet 1

Struktur dasar '<head>' dengan '<title>' dan '<meta charset>':

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>Judul Halaman yang Bermakna</title>
</head>
```

### code snippet 2

Menambahkan metadata SEO dan viewport responsif:

```html
<meta name="description" content="Tutorial Web Gratis">
<meta name="keywords" content="HTML, CSS, JavaScript">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### code snippet 3

Menghubungkan file CSS eksternal dengan '<link>':

```html
<link rel="stylesheet" href="mystyle.css">

### code snippet 4

Menulis gaya CSS internal di dalam '<style>':

```html
<style>
  body { background-color: powderblue; }
  h1 { color: red; }
</style>
```

### code snippet 5

Menambahkan URL dasar menggunakan '<base>':

```html
<head>
  <base href="[https://www.w3schools.com/](https://www.w3schools.com/)" target="_blank">
</head>
```

##  Security and Privacy
Konfigurasi metadata seperti Content Security Policy (CSP) dapat ditambahkan lewat tag <meta> untuk membantu mencegah serangan XSS.

## Technical Summary
- <meta name="viewport" content="width=device-width, initial-scale=1.0"> wajib ada agar halaman HTML tampil responsif di perangkat seluler.
- Elemen <title> wajib ada di setiap dokumen HTML agar valid.

## Specifications
- Bahasa: HTML5
- Kategori: Document Metadata (<head>)

## Compatibility

| Teknologi / Browser |	Status Kompatibilitas |	Keterangan                   |
|---------------------|-----------------------|------------------------------|
| Semua Browser Modern|	Kompatibel penuh      |	Standar inti dokumen HTML5   |

## Reference
W3Schools. (2026). HTML - The Head Element. W3Schools. https://www.w3schools.com/html/html_head.asp
