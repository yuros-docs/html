---
date: 2026-12-26 19:00:00+07:00
title: "HTML Computer Code"
group: "HTML"
sorts: 20
terms: "Programing"
owner: "Labib Agus Priambodo"
description: "Guide to semantic HTML elements for representing computer code, keyboard input, program output, variables, and preformatted text."
---

## General
HTML menyediakan elemen semantik khusus untuk menandai input pengguna dan kode komputer. Elemen-elemen ini umumnya ditampilkan dalam font *monospace* (lebar huruf tetap) agar mudah dibaca dan dibedakan dari teks biasa.

- **`<code>`**: Mendefinisikan potongan kode komputer.
- **`<kbd>`**: Mendefinisikan input keyboard (tombol yang ditekan).
- **`<samp>`**: Mendefinisikan contoh output dari program komputer.
- **`<var>`**: Mendefinisikan variabel dalam pemrograman atau ekspresi matematika (biasanya ditampilkan miring).
- **`<pre>`**: Mendefinisikan teks terformat (*preformatted text*) yang mempertahankan spasi dan baris baru.

Elemen `<code>` tidak mempertahankan spasi berlebih dan baris baru. Untuk menampilkan blok kode multi-baris, letakkan `<code>` di dalam `<pre>`.

## Attribute
Atribut dan elemen dalam kategori computer code HTML:

- **`<code>`**: Menandai potongan kode; default font monospace.
- **`<kbd>`**: Menandai input keyboard; sering digabung dengan tanda `+` untuk kombinasi tombol.
- **`<samp>`**: Menandai output program/sistem.
- **`<var>`**: Menandai variabel atau simbol matematika; default *italic*.
- **`<pre>`**: Menandai teks terformat; mempertahankan whitespace dan line break.
- **`<sup>` / `<sub>`**: Sering dipadukan dengan `<var>` untuk pangkat dan indeks bawah.
- **CSS `font-family: monospace`**: Gaya bawaan browser untuk elemen-elemen ini.

## Example

###  code snipet 1

```html
<!DOCTYPE html>
<html>
<body>
  <p>Gunakan perintah <code>console.log("Halo")</code> untuk mencetak pesan ke konsol.</p>
</body>
</html>
```

Output:

```text
Gunakan perintah console.log("Halo") untuk mencetak pesan ke konsol.
```

###  code snipet 2

```html
<!DOCTYPE html>
<html>
<body>
  <p>Untuk menyimpan file, tekan <kbd>Ctrl</kbd> + <kbd>S</kbd> secara bersamaan.</p>
</body>
</html>
```

Output:

```text
Untuk menyimpan file, tekan Ctrl + S secara bersamaan.
```

###  code snipet 3

```html
<!DOCTYPE html>
<html>
<body>
  <p>Pesan dari sistem:</p>
  <p><samp>Koneksi berhasil. Selamat datang, pengguna!</samp></p>
</body>
</html>
```

Output:

```text
Pesan dari sistem:
Koneksi berhasil. Selamat datang, pengguna!
```

###  code snipet 4

```html
<!DOCTYPE html>
<html>
<body>
  <p>Luas lingkaran dihitung dengan rumus <var>L</var> = π × <var>r</var><sup>2</sup>, di mana <var>r</var> adalah jari-jari.</p>
</body>
</html>
```

Output:

```text
Luas lingkaran dihitung dengan rumus L = π × r2, di mana r adalah jari-jari.
```

###  code snipet 5

```html
<!DOCTYPE html>
<html>
<body>
  <pre><code>function sapa(nama) {
    return "Halo, " + nama + "!";
}

console.log(sapa("Dunia"));</code></pre>
</body>
</html>
```

Output:

```text
function sapa(nama) {
    return "Halo, " + nama + "!";
}

console.log(sapa("Dunia"));
```

## Security and Privacy
- **Escaping Karakter Khusus**: Saat menampilkan kode yang mengandung `<` atau `>`, wajib menggunakan entitas HTML (`&lt;`, `&gt;`, `&amp;`) agar tidak dieksekusi browser sebagai tag HTML (mencegah XSS).
- **Kebocoran Kode Sumber**: Jangan menampilkan kredensial, token API, atau kunci rahasia di dalam `<code>`/`<pre>` pada halaman produksi.

## Technical Summary
- `<code>`, `<kbd>`, `<samp>`, dan `<var>` adalah elemen *inline*.
- `<pre>` adalah elemen *block-level* yang mempertahankan whitespace.
- Browser menerapkan `font-family: monospace` secara default untuk `<code>`, `<kbd>`, `<samp>`, dan `<pre>`, sedangkan `<var>` menggunakan `font-style: italic`.
- `<pre>` mengabaikan *word wrapping* otomatis; konten panjang dapat menyebabkan scroll horizontal.

## Spesifications
- **Standar**: HTML Living Standard (WHATWG).
- **Kategori**: *Phrasing content* (untuk `code`, `kbd`, `samp`, `var`), *Flow content* (untuk `pre`).
- **Default Font**: `monospace` (untuk kode/pre/kbd/samp), `italic` (untuk var).
- **Perilaku Whitespace**: `<pre>` mempertahankan spasi dan baris baru secara literal.

## Compability

| Elemen / Fitur | Browser Modern | Screen Reader | Catatan Semantik |
|---|---|---|---|
| `<code>` | Didukung penuh | Dibacakan sesuai konteks | Tidak mempertahankan whitespace. |
| `<kbd>` | Didukung penuh | Dikenali sebagai input keyboard | Gunakan untuk tombol/pintasan. |
| `<samp>` | Didukung penuh | Dikenali sebagai output | Cocok untuk pesan konsol/error. |
| `<var>` | Didukung penuh | Dikenali sebagai variabel | Ditampilkan miring secara default. |
| `<pre>` | Didukung penuh | Mempertahankan baris | Gunakan `overflow-x: auto` untuk kode panjang. |
| `<pre><code>` | Didukung penuh | Terbaik untuk blok kode | Praktik standar dokumentasi teknis. |

## Reference

- W3Schools. (n.d.). *HTML computer code elements*. W3Schools. https://www.w3schools.com/html/html_computercode_elements.asp
