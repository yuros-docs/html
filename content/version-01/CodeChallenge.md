---
date: 2026-12-28T09:00:00+07:00
title: "HTML CSS: Internal Style Sheet"
group: "HTML"
sorts: 21
terms: "programing"
owner: Nayla Farah Nursetyowati 
description: "Cara memakai CSS di HTML dengan fokus pada internal style sheet"
---

## General
CSS (*Cascading Style Sheets*) mengatur tampilan elemen HTML, seperti warna, font, dan jarak. CSS dapat ditulis langsung pada elemen (*inline*), di dalam `<style>` pada halaman (*internal*), atau di file terpisah (*external*). Code Challenge yang menjadi sumber dokumen ini bertema *internal style sheet*.

## Attribute

| Nama | Jenis | Fungsi |
|---|---|---|
| `style` | Atribut HTML | CSS untuk satu elemen |
| `<style>` | Elemen HTML | CSS untuk satu halaman |
| `<link rel="stylesheet" href="...">` | Elemen HTML | Menghubungkan file CSS |
| `color`, `background-color` | Properti CSS | Warna teks dan latar |
| `font-family`, `font-size` | Properti CSS | Jenis dan ukuran huruf |
| `border`, `padding`, `margin` | Properti CSS | Garis tepi, jarak dalam, jarak luar |

## Example

Semua contoh dijalankan di Chromium (headless). Output adalah nilai dari `getComputedStyle`.

###  code snipet 1
Inline CSS

```html
<p style="color: blue;">Halo</p>
```

Output:

```text
p: color: rgb(0, 0, 255)
```

###  code snipet 2
Internal style sheet (topik challenge)

```html
<head>
  <style>
    body { background-color: powderblue; }
    h1 { color: blue; }
    p { color: red; }
  </style>
</head>
<body>
  <h1>Judul</h1>
  <p>Paragraf</p>
</body>
```

Output:

```text
body: background-color: rgb(176, 224, 230)
h1: color: rgb(0, 0, 255)
p: color: rgb(255, 0, 0)
```

###  code snipet 3
External style sheet

```html
<head>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <p>Halo</p>
</body>
```

File `styles.css`:

```css
p { color: green; }
```

Output:

```text
p: color: rgb(0, 128, 0)
```

###  code snipet 4
Font

```html
<style>
  p { font-family: courier; font-size: 24px; }
</style>
<p>Halo</p>
```

Output:

```text
p: font-family: courier
p: font-size: 24px
```

###  code snipet 5
Border, padding, dan margin

```html
<style>
  p { border: 2px solid red; padding: 10px; margin: 30px; }
</style>
<p>Halo</p>
```

Output:

```text
p: border-top-width: 2px
p: border-top-style: solid
p: border-top-color: rgb(255, 0, 0)
p: padding-top: 10px
p: margin-top: 30px
```

###  code snipet 6
Urutan prioritas (cascade)

```html
<style>
  p { color: red; }
</style>
<p>Internal</p>
<p id="b" style="color: blue;">Inline</p>
```

Output:

```text
p (pertama): color: rgb(255, 0, 0)
#b: color: rgb(0, 0, 255)
```

## Security and Privacy
- Jangan memasukkan input pengguna mentah ke dalam `<style>` atau atribut `style`.
- *Content Security Policy* (CSP) dapat membatasi CSS inline dan internal; gunakan nonce, hash, atau file eksternal.
- File CSS dari pihak ketiga mengirim request ke server mereka. Pertimbangkan untuk menyimpannya sendiri.

## Technical Summary
- Internal style sheet biasanya diletakkan di dalam `<head>` dan cocok untuk satu halaman.
- External style sheet cocok untuk banyak halaman dan dapat di-cache.
- Inline style mengalahkan aturan internal dan external biasa. Deklarasi `!important` dapat mengubah urutan ini.

## Spesifications

| Spesifikasi | Cakupan |
|---|---|
| HTML Living Standard | Elemen `style`, `link`, dan atribut `style` |
| CSS Cascading and Inheritance | Urutan prioritas aturan |

## Compability

| Cara | Browser modern | Email client |
|---|---|---|
| Inline | Didukung | Umumnya paling aman |
| Internal | Didukung | Dukungan bervariasi |
| External | Didukung | Sering tidak didukung |

## Reference

- W3C. (n.d.). *CSS cascading and inheritance level 4*. https://www.w3.org/TR/css-cascade-4/
- W3Schools. (n.d.). *HTML CSS code challenge*. https://www.w3schools.com/html/html_challenges_css.asp
- WHATWG. (n.d.). *HTML living standard*. https://html.spec.whatwg.org/
