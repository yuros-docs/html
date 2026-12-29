---
date: 2026-12-28T09:00:00+07:00
title: "HTML Entities"
group: "HTML"
sorts: 1
terms: "programing"
owner: Nayla Farah Nursetyowati 
description: "Menampilkan karakter khusus di HTML dengan entity"
---

## General
Sebagian karakter punya arti khusus di HTML. Contohnya `<` dan `>`, yang bisa dibaca browser sebagai bagian dari tag. Agar tampil sebagai teks, karakter itu ditulis sebagai *entity*, baik dengan nama (`&lt;`) maupun nomor (`&#60;`). Nama lebih mudah diingat, dan penulisannya membedakan huruf besar dan kecil.

## Attribute

| Hasil | Keterangan | Nama | Nomor |
|---|---|---|---|
| (spasi) | spasi yang tidak memutus baris | `&nbsp;` | `&#160;` |
| ‑ | tanda hubung yang tidak memutus baris | - | `&#8209;` |
| < | lebih kecil | `&lt;` | `&#60;` |
| > | lebih besar | `&gt;` | `&#62;` |
| & | ampersand | `&amp;` | `&#38;` |
| " | kutip ganda | `&quot;` | `&#34;` |
| ' | kutip tunggal | `&apos;` | `&#39;` |
| ¢ | sen | `&cent;` | `&#162;` |
| £ | pound | `&pound;` | `&#163;` |
| ¥ | yen | `&yen;` | `&#165;` |
| € | euro | `&euro;` | `&#8364;` |
| © | hak cipta | `&copy;` | `&#169;` |
| ® | merek terdaftar | `&reg;` | `&#174;` |
| ™ | merek dagang | `&trade;` | `&#8482;` |

## Example

Semua contoh dijalankan di Chromium (headless) dengan `<meta charset="utf-8">`. Output adalah teks yang tampil di halaman.

###  code snipet 1
Karakter yang dicadangkan.

```html
<p>5 &lt; 10 &gt; 3</p>
```

```text
5 < 10 > 3
```

###  code snipet 2
Nama, nomor, serta huruf besar dan kecil.

```html
<p>&lt; &#60; &LT; &Lt;</p>
```

```text
< < < ≪
```

`&LT;` memang terdaftar sebagai alias, sedangkan `&Lt;` adalah karakter lain.

###  code snipet 3
Beberapa spasi berurutan.

```html
<p>A&nbsp;&nbsp;&nbsp;B   C</p>
```

```text
A   B C
```

Tiga `&nbsp;` tetap tiga spasi, sedangkan tiga spasi biasa menjadi satu.

###  code snipet 4
Menjaga angka dan satuan tetap satu baris.

```html
<p style="width:6ch;font-family:monospace">Laju 10&nbsp;km/h</p>
```

```text
Laju
10 km/h
```

###  code snipet 5
Tanda hubung biasa dibandingkan dengan tanda hubung yang tidak memutus baris.

```html
<p style="width:7.5ch;font-family:monospace">Kode A-12</p>
<p style="width:7.5ch;font-family:monospace">Kode A&#8209;12</p>
```

```text
Kode A-
12

Kode
A‑12
```

###  code snipet 6
Tanda baca, mata uang, dan simbol.

```html
<p>&amp; &quot; &apos; &cent; &pound; &yen; &euro; &copy; &reg; &trade;</p>
```

```text
& " ' ¢ £ ¥ € © ® ™
```

###  code snipet 7
Tanda diakritik gabungan ditulis setelah huruf.

```html
<p>a&#768; a&#769; a&#770; a&#771; O&#768; O&#769; O&#770; O&#771;</p>
```

```text
à á â ã Ò Ó Ô Õ
```

## Security and Privacy
- Ubah input pengguna menjadi entity (*escaping*) sebelum dimasukkan ke HTML untuk mencegah *Cross-Site Scripting* (XSS). Minimal `&`, `<`, `>`, `"`, dan `'`.
- Cara escaping bergantung pada konteks. JavaScript, CSS, dan URL memerlukan cara yang berbeda.
- Di JavaScript, gunakan `textContent` untuk menampilkan teks dari pengguna, bukan `innerHTML`.

## Technical Summary
- Bentuk penulisan: `&nama;`, `&#desimal;`, atau `&#xheksadesimal;`.
- Selalu akhiri dengan titik koma.
- Huruf dengan diakritik gabungan terdiri dari dua *code point*, sehingga bisa berbeda dari huruf tunggal saat teks dibandingkan atau dicari.

## Spesifications

| Teknologi | Peran |
|---|---|
| HTML Living Standard | Daftar nama entity dan aturan penulisan |
| Unicode | Nomor (*code point*) setiap karakter |
| UTF-8 | Pengodean karakter halaman |

## Compability

| Subjek | Dukungan | Catatan |
|---|---|---|
| Browser modern | Didukung | Bentuk simbol bergantung pada font |
| XML / XHTML | Terbatas | Nama bawaan XML hanya `lt`, `gt`, `amp`, `quot`, `apos`; selebihnya pakai nomor |
| Sistem non-UTF-8 | Bervariasi | Entity membantu karena ditulis dengan ASCII |

## Reference

- OWASP Foundation. (n.d.). *Cross site scripting prevention cheat sheet*. https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html
- W3Schools. (n.d.). *HTML character entities*. https://www.w3schools.com/html/html_entities.asp
- WHATWG. (n.d.). *HTML living standard: Named character references*. https://html.spec.whatwg.org/multipage/named-characters.html