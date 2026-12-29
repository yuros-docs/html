---
date: 2026-12-29T08:23:00+07:00
title: "HTML Quotations Code Challenge"
group: "HTML Tutorial"
sorts: 81
terms: "programming"
owner: "Kayla Muthmainnah"
description: "A Complete Translation and documentation of the coding challenges for the quote element in HTML"
---

## General
HTML menyediakan elemen kutipan (quotations) dan sitasi untuk menandai kutipan dari sumber lain, singkatan, informasi kontak, dan judul karya.

Instruksi Tantangan: Gunakan elemen HTML yang sesuai untuk menampilkan kutipan blok (blockquote), kutipan pendek sebaris (inline quote), dan singkatan (abbreviation) dengan atribut title.

## Attribute

| Elemen / Atribut   | Deskripsi                                                                               |
| ------------------ | --------------------------------------------------------------------------------------- |
| `<blockquote>`     | Untuk mendefinisikan bagian teks yang dikutip dari sumber lain (biasanya diindentasi)   |
| `cite` (atribut)   | Untuk menentukan URL sumber dari kutipan pada `<blockquote>` atau `<q>`                 |
| `<q>`              | Untuk mendefinisikan kutipan pendek sebaris (otomatis diberi tanda kutip)               |
| `<abbr>`           | Untuk mendefinisikan singkatan atau akronim dengan atribut `title` sebagai penjelasan   |
| `<address>`        | Untuk mendefinisikan informasi kontak penulis/pemilik dokumen                           |
| `<cite>`           | Untuk mendefinisikan judul sebuah karya kreatif (buku, puisi, lukisan, dll.)            |


## Example

### code snippet 1

Kutipan blok dengan atribut `cite`:

```html
<blockquote cite="[http://www.worldwildlife.org/who/index.html](http://www.worldwildlife.org/who/index.html)">
  Selama 60 tahun, WWF telah bekerja untuk membantu manusia dan alam berkembang bersama.
</blockquote>
```

### code snippet 2

Kutipan pendek di dalam paragraf dengan `<q>`:

```html
<p>Tujuan WWF adalah: <q>Membangun masa depan di mana manusia hidup selaras dengan alam.</q></p>
```

### code snippet 3

Singkatan dengan `<abbr>` dan atribut `title`:

```html
<p><abbr title="World Health Organization">WHO</abbr> didirikan pada tahun 1948.</p>
```

### code snippet 4

Menampilkan informasi kontak dengan `<address>`:

```html
<address>
  Ditulis oleh John Doe.<br>
  Kunjungi kami di: Example.com
</address>
```

### code snippet 5

Menandai judul karya dengan `<cite>`:

```html
<p><cite>The Scream</cite> oleh Edvard Munch. Dilukis pada tahun 1893.</p>
```

## Security and Privacy 
Browser menampilkan elemen kutipan HTML sebagai konten statis. Untuk URL pada atribut cite, gunakan https:// dan sumber tepercaya.

## Technical Summary
- Browser secara otomatis menambahkan indentasi pada <blockquote> dan tanda kutip pada <q>.
- Atribut title pada <abbr> menampilkan tooltip saat kursor diarahkan ke singkatan.

## Specification
- Bahasa: HTML5
- Kategori: Text Formatting & Quotations

## Compatibility          

| Teknologi / Browser  | Status Kompatibilitas | Keterangan                                 |
|----------------------|-----------------------|--------------------------------------------|	
| Semua browser modern | Kompatibel penuh      | Mendukung seluruh tag kutipan standar HTML |

## Reference
W3Schools. (2026). HTML Quotation and Citation Elements. W3Schools. https://www.w3schools.com/html/html_quotation_elements.asp
