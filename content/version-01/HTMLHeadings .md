---
date: 2026-12-29T09:00:00+07:00
title: "HTML Headings"
group: "HTML"
sorts: 41
terms: "progaming"
owner: Mutiara Rengganis
description: "Penjelasan heading HTML (h1–h6), atribut, contoh kode, dan hasil eksekusinya"
---

## General

Heading adalah judul atau subjudul pada halaman web. HTML menyediakan enam tingkat, dari `<h1>` (paling penting) sampai `<h6>` (paling rendah).

- Heading membentuk kerangka dokumen sehingga pembaca dapat memindai isi halaman.
- Mesin pencari memanfaatkannya untuk memahami struktur konten.
- Sebaiknya gunakan satu `<h1>` sebagai judul utama, lalu turun berurutan ke `<h2>`, `<h3>`, dan seterusnya.
- Heading dipakai untuk struktur, bukan sekadar membuat teks besar atau tebal.
- Browser memberi ukuran huruf dan jarak (margin) bawaan.

## Attribute

Elemen heading tidak memiliki atribut khusus. Yang digunakan adalah atribut global.

| Atribut | Fungsi | Contoh |
|---|---|---|
| `id` | Penanda unik, bisa menjadi tujuan tautan | `<h2 id="kontak">` |
| `class` | Mengelompokkan elemen untuk CSS atau JavaScript | `<h2 class="judul">` |
| `style` | Gaya langsung pada elemen | `<h1 style="font-size:48px;">` |
| `title` | Keterangan tambahan, umumnya muncul saat kursor diarahkan | `<h2 title="Info">` |
| `lang` | Bahasa isi heading | `<h2 lang="en">` |

## Example

Potongan kode di bawah dijalankan di Chromium (headless) dengan pengaturan bawaan. Output berupa teks hasil pembacaan dari browser, bukan tangkapan layar.

###  code snipet 1

Enam tingkat heading.

```html
<h1>Judul 1</h1>
<h2>Judul 2</h2>
<h3>Judul 3</h3>
<h4>Judul 4</h4>
<h5>Judul 5</h5>
<h6>Judul 6</h6>
```

Output:

```text
H1  "Judul 1"  32px     tebal
H2  "Judul 2"  24px     tebal
H3  "Judul 3"  18.72px  tebal
H4  "Judul 4"  16px     tebal
H5  "Judul 5"  13.28px  tebal
H6  "Judul 6"  10.72px  tebal
```

###  code snipet 2

Hierarki heading.

```html
<h1>Belajar Web</h1>
<h2>HTML</h2>
<h3>Heading</h3>
<h3>Paragraf</h3>
<h2>CSS</h2>
```

Output (indentasi ditambahkan untuk menggambarkan tingkat):

```text
Belajar Web        (H1, 32px)
  HTML             (H2, 24px)
    Heading        (H3, 18.72px)
    Paragraf       (H3, 18.72px)
  CSS              (H2, 24px)
```

###  code snipet 3

Mengubah ukuran dengan CSS.

```html
<h1>Ukuran Default</h1>
<h1 style="font-size:48px;">Ukuran Khusus</h1>
```

Output:

```text
H1  "Ukuran Default"  32px
H1  "Ukuran Khusus"   48px
```

Dua `<h1>` di sini hanya untuk membandingkan ukuran.

###  code snipet 4

Atribut `id` dan `title`.

```html
<a href="#kontak">Ke Kontak</a>
<h2 id="kontak" title="Bagian kontak">Kontak</h2>
```

Output setelah tautan diklik:

```text
Tautan : "Ke Kontak" (href="#kontak")
Heading: H2 "Kontak" (id="kontak", title="Bagian kontak")
location.hash = "#kontak"
```

###  code snipet 5

Heading berbeda dengan teks tebal.

```html
<h2>Ini heading</h2>
<p><b>Ini hanya teks tebal</b></p>
```

Output:

```text
H2  "Ini heading"           24px  tebal (bagian dari struktur)
B   "Ini hanya teks tebal"  16px  tebal (bukan heading)
```

## Security and Privacy

- Tag heading sendiri tidak mengumpulkan data.
- Jika teks heading berasal dari input pengguna, gunakan `textContent`, bukan `innerHTML`, untuk mencegah *cross-site scripting* (XSS).
- Jangan menaruh data pribadi atau rahasia di heading, `id`, atau `title`, karena semuanya terlihat di kode sumber.

```javascript
document.querySelector("h2").textContent = inputPengguna;
```

## Technical Summary

- Elemen: `h1`, `h2`, `h3`, `h4`, `h5`, `h6`.
- Tampilan bawaan: `display: block`, huruf tebal.
- Tag pembuka dan penutup wajib ditulis.
- Isinya berupa *phrasing content* (teks dan elemen sebaris).
- Ukuran bawaan dapat berbeda menurut browser, pengaturan pengguna, dan CSS.

## Spesifications

| Item | Keterangan |
|---|---|
| Standar | HTML Living Standard (WHATWG) |
| Kategori konten | Flow content, heading content |
| Antarmuka DOM | `HTMLHeadingElement` |
| Peran ARIA bawaan | `heading`, dengan level 1–6 |

## Compability

| Teknologi | Dukungan | Catatan |
|---|---|---|
| Chrome, Edge | Ya | Contoh di atas diuji pada Chromium |
| Firefox, Safari | Ya | Elemen dasar HTML |
| CSS | Ya | Ukuran, warna, dan jarak dapat diubah |
| JavaScript | Ya | Dapat diakses lewat DOM |
| Pembaca layar | Ya | Mendukung navigasi antar heading |
| Markdown | Setara | `#` sampai `######` menjadi `h1`–`h6` |

## Reference

- Mozilla. (n.d.). *\<h1\>–\<h6\>: The HTML section heading elements*. MDN Web Docs. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/Heading_Elements
- W3Schools. (n.d.-a). *HTML headings*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_headings.asp
- W3Schools. (n.d.-b). *HTML headings code challenge*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_challenges_headings.asp
- WHATWG. (n.d.). *HTML living standard: Sections*. Retrieved December 28, 2026, from https://html.spec.whatwg.org/multipage/sections.html
