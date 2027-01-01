---
date: 2026-12-29T09:13:00+07:00
title: "HTML Iframes"
group: "html"
sorts: 1
terms: "programing"
owner: Rizziq Akbar
description: "Documentation for the HTML iframe element, covering src and title attributes, sizing, border styling, and targeting frames via anchor links."
---

## General
Elemen HTML `<iframe>` (*inline frame*) digunakan untuk menyematkan dokumen HTML lain di dalam dokumen aktif. Atribut `src` menentukan URL dokumen yang disematkan, atribut `title` membantu pembaca layar menjelaskan isi *frame*, dan atribut `name` memungkinkan tautan `<a target="...">` memuat halaman ke dalam *iframe* tersebut.

## Attribute

| Atribut / Elemen | Jenis | Deskripsi |
| :--- | :--- | :--- |
| `<iframe>` | Element | Menyematkan *inline frame* di dalam halaman HTML. |
| `src` | Attribute | Menentukan URL dokumen yang akan ditampilkan di dalam *iframe*. |
| `title` | Attribute | Deskripsi singkat konten *frame* untuk aksesibilitas dan pembaca layar. |
| `height` / `width` | Attribute | Mengatur tinggi dan lebar *iframe* (bawaan: `150px` × `300px`). |
| `style` | Attribute | Mengatur gaya CSS seperti `height`, `width`, dan `border`. |
| `name` | Attribute | Memberi nama *frame* agar dapat dijadikan target atribut `target` pada tautan `<a>`. |

## Example

### 1. Ukuran Iframe dengan Atribut `height` dan `width`
Menentukan dimensi *iframe* secara langsung pada atribut HTML.

```html
<iframe src="demo_iframe.htm" height="200" width="300" title="Iframe Example"></iframe>
```

### 2. Ukuran Iframe dengan CSS Inline
Mengatur tinggi dan lebar menggunakan properti `style`.

```html
<iframe src="demo_iframe.htm" style="height:200px;width:300px;" title="Iframe Example"></iframe>
```

### 3. Menghapus atau Mengatur Border Iframe
Menghilangkan garis tepi bawaan atau menggantinya dengan batas kustom.

```html
<iframe src="demo_iframe.htm" style="border:none;" title="Iframe Example"></iframe>
<iframe src="demo_iframe.htm" style="border:2px solid red;" title="Iframe Example"></iframe>
```

### 4. Menjadikan Iframe sebagai Target Tautan
Memuat tautan ke dalam *iframe* bernama `iframe_a`.

```html
<iframe src="demo_iframe.htm" name="iframe_a" title="Iframe Example"></iframe>
<p><a href="[https://www.w3schools.com](https://www.w3schools.com)" target="iframe_a">W3Schools.com</a></p>
```

### 5. Iframe dengan Pembatasan `sandbox`
Menambahkan isolasi tambahan saat menyematkan konten eksternal.

```html
<iframe src="demo_iframe.htm" title="Sandboxed Frame" sandbox="allow-scripts allow-same-origin"></iframe>
```

## Security and Privacy
Sematkan hanya URL tepercaya berbasis HTTPS, gunakan atribut `sandbox` untuk membatasi kemampuan skrip atau formulir pada dokumen tertanam, dan perhatikan kebijakan `X-Frame-Options` / `frame-ancestors` pada sisi server.

## Technical Summary
`<iframe>` menciptakan *browsing context* bersarang pada DOM (`HTMLIFrameElement`) dengan isolasi *origin* standar dan *viewport* terpisah dari dokumen induk.

## Spesifications
HTML Living Standard (WHATWG) — The `iframe` element (`src`, `title`, `width`, `height`, `name`, `sandbox`).

## Compability

| Teknologi / Target | Status Kompatibilitas | Catatan |
| :--- | :--- | :--- |
| Chrome / Edge | Didukung penuh | Mendukung atribut ukuran, `name`, dan `sandbox`. |
| Firefox / Safari | Didukung penuh | Perilaku *target frame* dan `title` konsisten. |
| Pembaca Layar / Aksesibilitas | Didukung penuh | Memerlukan atribut `title` yang deskriptif. |

## Reference
- W3Schools. (n.d.). *HTML Iframes*. Retrieved December 29, 2026, from https://www.w3schools.com/html/html_iframe.asp
- MDN Web Docs. (n.d.). *&lt;iframe&gt;: The Inline Frame element*. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe
