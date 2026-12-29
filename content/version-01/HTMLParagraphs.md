---
date: 2026-12-29T09:00:00+07:00
title: "HTML Paragraphs"
group: "HTML"
sorts: 73
terms: "progaming"
owner: Mutiara Rengganis
description: "Penjelasan paragraf HTML, elemen pendukung, contoh kode, dan hasil eksekusinya"
---

## General

Paragraf ditulis dengan elemen `<p>` dan umumnya berisi satu blok teks.

- Paragraf selalu dimulai di baris baru, dan browser memberi jarak sebelum serta sesudahnya.
- Spasi dan baris baru berlebih di kode sumber diringkas menjadi satu spasi.
- `<hr>` menandai pergantian topik, biasanya tampil sebagai garis mendatar.
- `<br>` pindah baris tanpa membuat paragraf baru.
- `<pre>` mempertahankan spasi dan baris baru, cocok untuk puisi atau teks berformat.
- `<hr>` dan `<br>` tidak memiliki tag penutup.

## Attribute

Elemen `<p>` tidak memiliki atribut khusus. Yang digunakan adalah atribut global.

| Atribut | Fungsi | Contoh |
|---|---|---|
| `id` | Penanda unik | `<p id="intro">` |
| `class` | Pengelompokan untuk CSS atau JavaScript | `<p class="catatan">` |
| `style` | Gaya langsung | `<p style="color:blue;">` |
| `title` | Keterangan tambahan | `<p title="Info">` |
| `lang` | Bahasa isi paragraf | `<p lang="en">` |

## Example

Kode dijalankan di Chromium (headless) dengan pengaturan bawaan. Output adalah teks halaman yang dibaca dari browser.

###  code snipet 1

Dua paragraf.

```html
<p>Ini paragraf pertama.</p>
<p>Ini paragraf kedua.</p>
```

Output:

```text
Ini paragraf pertama.

Ini paragraf kedua.
```

###  code snipet 2

Spasi dan baris berlebih diabaikan.

```html
<p>
Saya      sedang
belajar          HTML.
</p>
```

Output:

```text
Saya sedang belajar HTML.
```

###  code snipet 3

Pemisah topik dengan `<hr>`.

```html
<p>Topik pertama.</p>
<hr>
<p>Topik kedua.</p>
```

Output (garis digambarkan dengan tanda hubung):

```text
Topik pertama.
------------------------------
Topik kedua.
```

###  code snipet 4

Pindah baris dengan `<br>`.

```html
<p>Baris satu<br>Baris dua<br>Baris tiga</p>
```

Output:

```text
Baris satu
Baris dua
Baris tiga
```

###  code snipet 5

Mempertahankan format dengan `<pre>`.

```html
<pre>
Pagi    cerah
  Ayo belajar
</pre>
```

Output (huruf *monospace*):

```text
Pagi    cerah
  Ayo belajar
```

## Security and Privacy

- Elemen `<p>` sendiri tidak mengumpulkan data.
- Tampilkan input pengguna dengan `textContent`, bukan `innerHTML`, untuk mencegah *cross-site scripting* (XSS).
- Jangan menaruh kata sandi atau data rahasia di HTML. Teks yang disembunyikan pun tetap terlihat di kode sumber.

```javascript
document.querySelector("p").textContent = inputPengguna;
```

## Technical Summary

Nilai bawaan yang terukur pada pengujian di atas:

| Elemen | `display` | Margin atas/bawah | `white-space` |
|---|---|---|---|
| `p` | block | 16px | normal |
| `hr` | block | 8px | normal |
| `br` | inline | 0px | normal |
| `pre` | block | 13px | pre |

## Spesifications

| Item | Keterangan |
|---|---|
| Standar | HTML Living Standard (WHATWG) |
| Antarmuka DOM `p` | `HTMLParagraphElement` |
| Antarmuka DOM `hr` | `HTMLHRElement` |
| Antarmuka DOM `br` | `HTMLBRElement` |
| Antarmuka DOM `pre` | `HTMLPreElement` |
| Kategori `p` | Flow content |
| Isi `p` | Phrasing content; tidak boleh berisi elemen blok seperti `div` |

## Compability

| Teknologi | Dukungan | Catatan |
|---|---|---|
| Chrome, Edge | Ya | Contoh diuji pada Chromium |
| Firefox, Safari | Ya | Elemen dasar HTML |
| CSS | Ya | `white-space: pre-line` dapat mempertahankan baris baru pada `p` |
| JavaScript | Ya | Dapat diakses lewat DOM |
| Pembaca layar | Ya | Teks paragraf dapat dibacakan |
| Markdown | Setara | Baris kosong memisahkan paragraf |

## Reference

- Mozilla. (n.d.). *\<p\>: The paragraph element*. MDN Web Docs. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/p
- W3Schools. (n.d.). *HTML paragraphs*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_paragraphs.asp
- WHATWG. (n.d.). *HTML living standard: Grouping content*. Retrieved December 28, 2026, from https://html.spec.whatwg.org/multipage/grouping-content.html
