---
date: 2026-12-29T09:14:00+07:00
title: "HTML Details and Summary"
group: "html"
sorts: 1
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for HTML details and summary elements, covering disclosure boxes, open and name attributes, accordions, CSS styling, and accessibility."
---

## General
Elemen HTML `<details>` dan `<summary>` menyediakan wadah *disclosure* bawaan peramban yang dapat dibuka-tutup tanpa JavaScript. `<summary>` berfungsi sebagai judul yang terlihat (dan sebaiknya menjadi anak pertama `<details>`), sementara atribut `open` menampilkan isi sejak awal dan atribut `name` mengelompokkan beberapa kotak menjadi *accordion* eksklusif.

## Attribute

| Atribut / Elemen | Jenis | Deskripsi |
| :--- | :--- | :--- |
| `<details>` | Element | Membungkus konten yang bisa disembunyikan atau ditampilkan. |
| `<summary>` | Element | Menentukan judul/label interaktif (bawaan: `"Details"` jika dihilangkan). |
| `open` | Boolean attribute | Menampilkan isi `<details>` dalam keadaan terbuka saat halaman dimuat. |
| `name` | Attribute | Mengelompokkan beberapa `<details>` agar hanya satu yang terbuka (*accordion*). |
| `::marker` | CSS Pseudo-element | Mengatur gaya penanda segitiga/indikator pada `<summary>`. |
| `details[open]` | CSS Selector | Menargetkan gaya khusus saat `<details>` sedang terbuka. |

## Example

### 1. Kotak Details Dasar dengan Summary
Menyediakan interaksi buka-tutup untuk FAQ tanpa JavaScript.

```html
<details>
  <summary>What is HTML?</summary>
  <p>HTML is the standard language for creating web pages.</p>
</details>
```

### 2. Terbuka Secara Bawaan dengan `open`
Menampilkan isi sejak awal, namun tetap bisa ditutup oleh pengguna.

```html
<details open>
  <summary>What is HTML?</summary>
  <p>HTML is the standard language for creating web pages.</p>
</details>
```

### 3. Accordion Eksklusif dengan Atribut `name`
Mengelompokkan beberapa kotak FAQ sehingga pembukaan satu item menutup item lain yang senama.

```html
<details name="faq">
  <summary>What is HTML?</summary>
  <p>HTML is the standard language for creating web pages.</p>
</details>

<details name="faq">
  <summary>What is CSS?</summary>
  <p>CSS describes how HTML elements look on the screen.</p>
