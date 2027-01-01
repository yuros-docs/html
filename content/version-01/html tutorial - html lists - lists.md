---
date: 2026-12-28T13:44:00+07:00
title: "HTML Lists"
group: "HTML"
sorts: 2
terms: "programming"
owner: "Firsya Faridah"
description: "Creating unordered, ordered, and description lists in HTML."
---

## General

List di HTML dipakai untuk mengelompokkan butir-butir yang saling berkaitan. Ada tiga jenis:

- **Unordered list** (`<ul>`): daftar tanpa urutan, bawaannya bertanda bulatan.
- **Ordered list** (`<ol>`): daftar berurutan, bawaannya bernomor.
- **Description list** (`<dl>`): daftar istilah beserta penjelasannya.

### Contoh dari W3Schools (Diadaptasi)

#### Unordered list

```html
<ul>
  <li>Coffee</li>
  <li>Tea</li>
  <li>Milk</li>
</ul>
```

Hasil: tiga butir dengan tanda bulatan.

#### Ordered list

```html
<ol>
  <li>Coffee</li>
  <li>Tea</li>
  <li>Milk</li>
</ol>
```

Hasil: tiga butir bernomor 1 sampai 3.

#### Description list

```html
<dl>
  <dt>Coffee</dt>
  <dd>Minuman panas berwarna hitam</dd>
  <dt>Milk</dt>
  <dd>Minuman dingin berwarna putih</dd>
</dl>
```

Hasil: tiap istilah diikuti penjelasannya.

## Attribute

- **`<ul>`**: daftar tanpa urutan
- **`<ol>`**: daftar berurutan
- **`<li>`**: satu butir daftar
- **`<dl>`**: daftar deskripsi
- **`<dt>`**: istilah
- **`<dd>`**: penjelasan istilah

## Example

### Code snippet 1: Daftar belanja

```html
<ul>
  <li>Beras</li>
  <li>Telur</li>
  <li>Minyak</li>
</ul>
```

Hasil: daftar belanja bertanda bulatan.

### Code snippet 2: Langkah membuat teh

```html
<ol>
  <li>Panaskan air</li>
  <li>Masukkan teh celup</li>
  <li>Tambahkan gula</li>
</ol>
```

Hasil: tiga langkah bernomor.

### Code snippet 3: Kamus kecil

```html
<dl>
  <dt>HTML</dt>
  <dd>Bahasa markup untuk menyusun halaman web</dd>
  <dt>CSS</dt>
  <dd>Bahasa untuk mengatur tampilan</dd>
</dl>
```

Hasil: dua istilah beserta artinya.

### Code snippet 4: List bersarang

```html
<ul>
  <li>Buah
    <ul>
      <li>Apel</li>
      <li>Mangga</li>
    </ul>
  </li>
  <li>Sayur</li>
</ul>
```

Hasil: daftar buah tampil menjorok di bawah "Buah".

### Code snippet 5: Menu navigasi

```html
<nav>
  <ul>
    <li><a href="#beranda">Beranda</a></li>
    <li><a href="#materi">Materi</a></li>
    <li><a href="#kontak">Kontak</a></li>
  </ul>
</nav>
```

Hasil: tiga tautan menu dalam bentuk daftar.

## Security and Privacy

List tidak berdampak khusus terhadap keamanan. Jika isinya berasal dari pengguna, saring dulu agar tidak disisipi kode berbahaya (XSS).

## Technical Summary

- Butir `<ul>` dan `<ol>` ditulis dengan `<li>`.
- List boleh diletakkan di dalam list lain.
- Bentuk tanda dan nomor bisa diubah dengan CSS.

## Spesifications

Elemen list diatur dalam HTML Standard, bagian *Grouping content*.

## Compability

- **Chrome, Edge**: Didukung
- **Firefox**: Didukung
- **Safari**: Didukung

## Reference

- W3Schools. (n.d.). *HTML lists*. https://www.w3schools.com/html/html_lists.asp
- WHATWG. (n.d.). *HTML standard: Grouping content*. https://html.spec.whatwg.org/multipage/grouping-content.html