---
date: 2026-12-24T09:00:00+07:00
title: "HTML Languages"
group: "HTML"
sorts: 56
terms: "programing"
owner: Sarah Nabila Ramadhanti
description: "Documentation for HTML language declaration and text direction, covering the lang attribute, hreflang alternate links, and dir attribute values."
---

## General
Deklarasi bahasa dan arah teks pada HTML membantu *browser*, *screen reader*, mesin pencari, serta alat penerjemah memproses konten dengan tepat[cite: 31, 32, 34]. Pengaturan ini mencakup atribut `lang` untuk bahasa, tautan `<link>` dengan `hreflang` untuk versi terjemahan, dan atribut `dir` untuk arah penulisan[cite: 30, 32, 34].

## Attribute
Berikut adalah atribut utama yang terdokumentasi pada halaman HTML Languages:
* **`lang`**: Menetapkan bahasa elemen (sebaiknya pada `<html>` untuk mencakup seluruh halaman, atau pada elemen tertentu; mendukung kode bahasa seperti `en`, `es`, `fr`, `de`, `ar` serta subkode wilayah seperti `en-GB` dan `pt-BR`)
* **`hreflang`**: Digunakan pada `<link rel="alternate">` di dalam `<head>` untuk memberi tahu mesin pencari versi bahasa lain dari halaman
* **`dir`**: Menentukan arah teks, seperti `rtl` (*right-to-left* untuk bahasa Arab, Ibrani, atau Persia) dan `auto` (membiarkan *browser* menentukan arah berdasarkan teks)[cite: 30, 32, 34, 35, 36]

## Example
Berikut adalah 5 contoh kode berbeda yang diambil dari dokumentasi HTML Languages di W3Schools:

### code snipet 1
Menetapkan bahasa utama seluruh dokumen HTML menggunakan atribut `lang` pada tag `<html>`[cite: 32].

<!DOCTYPE html>
<html lang="en">
<body>
  ...
</body>
</html>

### code snipet 2
Menautkan versi terjemahan halaman untuk mesin pencari menggunakan `<link rel="alternate">` dan `hreflang` di dalam `<head>`[cite: 30].

<head>
  <link rel="alternate" hreflang="en" href="https://example.com/en/">
  <link rel="alternate" hreflang="es" href="https://example.com/es/">
</head>

### code snipet 3
Mengatur bahasa pada bagian tertentu di dalam halaman agar tanda kutip dan pelafalan *screen reader* menyesuaikan bahasa masing-masing[cite: 33, 34].

<p>In English: <q>Hello</q></p>
<p lang="fr">In French: <q>Bonjour</q></p>
<p lang="de">In German: <q>Hallo</q></p>

### code snipet 4
Mengatur arah penulisan *right-to-left* (`rtl`) untuk teks maupun keseluruhan dokumen berbahasa Arab[cite: 34, 35].

<p lang="ar" dir="rtl">مرحبا بالعالم!</p>
<html lang="ar" dir="rtl">

### code snipet 5
Membiarkan *browser* mendeteksi arah teks secara otomatis menggunakan `dir="auto"` (misalnya untuk komentar pengguna)[cite: 36].

<p dir="auto">Hello World!</p>
<p dir="auto">مرحبا بالعالم!</p>

## Security and Privacy
Atribut `lang` dan `dir` bersifat metadata presentasi/aksesibilitas dan tidak mengeksekusi kode secara langsung[cite: 31, 32, 34]. Namun, pada konten multibahasa yang berasal dari input pengguna (seperti komentar), pastikan teks tetap disanitasi sebelum dirender agar terhindar dari *Cross-Site Scripting* (XSS), serta hindari menautkan URL alternatif atau sumber eksternal yang tidak tepercaya[cite: 30, 36].

## Technical Summary
Mendeklarasikan `lang` pada `<html>` membantu *screen reader* memilih pelafalan yang sesuai, memandu mesin penerjemah, menyesuaikan tanda kutip bawaan (seperti pada `<q>`), dan memengaruhi pemilihan font[cite: 31, 32, 33, 34]. Untuk naskah kanan-ke-kiri, `dir="rtl"` membalikkan alur tata letak paragraf dan posisi tanda baca akhir, sedangkan `dir="auto"` mengevaluasi isi teks per elemen[cite: 34, 35, 36].

## Spesifications
* **Bahasa Markup**: HTML5
* **Atribut Terkait**: `lang`, `dir` (nilai `rtl`, `auto`), `hreflang` (pada `<link rel="alternate">`)
* **Elemen Terkait**: `<html>`, `<head>`, `<link>`, `<p>`, `<q>`[cite: 30, 32, 33, 34, 35, 36]

## Compability
Berikut adalah kompatibilitas pengaturan bahasa dan arah teks HTML dengan ekosistem web:

| Teknologi / Komponen | Status Kompatibilitas | Keterangan |
| :--- | :--- | :--- |
| Browser Modern | Kompatibel | Mendukung `lang`, `dir="rtl"`, `dir="auto"`, serta pemilihan tanda kutip per bahasa |
| Screen Reader & Assistive Tech | Kompatibel | Memanfaatkan `lang` untuk menyesuaikan pelafalan/suara bahasa |
| Search Engines / SEO | Kompatibel | Membaca `lang` dan `<link rel="alternate" hreflang="...">` untuk relevansi bahasa |
| Input Campuran / User-Generated | Kompatibel Bersyarat | `dir="auto"` membantu arah teks, namun validasi/sanitasi tetap diperlukan[cite: 30, 31, 33, 34, 35, 36] |

## Reference
- W3Schools. (n.d.). HTML languages and text direction. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html_languages.asp
- MDN Web Docs. (n.d.). lang. Mozilla. https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/lang
  
