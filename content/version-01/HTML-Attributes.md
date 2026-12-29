---
date: 2026-12-27T21:15:00+07:00
title: "HTML Attributes"
group: "HTML References"
sorts: 143
terms: "programing"
owner: Azmia El Fakhira Averus
description: "HTML attributes across specific elements, global attributes, and event handler attributes with usage examples based on W3Schools."
---

## General
Referensi **HTML Attributes** merangkum atribut yang dapat digunakan pada elemen HTML, terbagi menjadi atribut khusus elemen tertentu (seperti `accept`, `action`, `cols`, `src`, `pattern`, `sandbox`), atribut global (seperti `class`, `id`, `data-*`, `hidden`, `inert`, `lang`, `style`, `tabindex`, `translate`), serta atribut *event handler* (seperti `onclick`, `onchange`, `onsubmit`, `onload`, `onerror`). Setiap atribut mengatur perilaku data, aksesibilitas, media, formulir, atau skrip yang dijalankan saat peristiwa tertentu terjadi[cite: 17].

## Attribute
| Atribut / Kategori | Elemen / Cakupan | Deskripsi |
| :--- | :--- | :--- |
| **`accept` / `pattern` / `required`** | `<input>`, `<select>`, `<textarea>` | Membatasi tipe file unggahan, mencocokkan regex, dan mewajibkan pengisian form |
| **`action` / `method` / `novalidate`** | `<form>` | Mengatur tujuan kirim data, metode HTTP, serta menonaktifkan validasi bawaan |
| **`src` / `srcset` / `poster`** | `<img>`, `<video>`, `<audio>`, `<script>`, `<iframe>` | Menentukan sumber media/skrip, kandidat resolusi gambar, dan gambar pratinjau video |
| **`sandbox` / `srcdoc`** | `<iframe>` | Membatasi hak akses konten frame dan menyisipkan markup HTML langsung |
| **`class` / `id` / `data-*` / `inert`** | Global Attributes | Pengenal gaya/skrip, data privat aplikasi, dan mengabaikan interaksi/fokus bagian tertentu |
| **`onclick` / `onchange` / `onload`** | Event Attributes | Menjalankan skrip saat klik, perubahan nilai, atau selesainya pemuatan elemen |

## Example

### code snipet 1
```html
<form action="/api/daftar-peserta" method="post" novalidate>
  <label for="kode-voucher">Kode Voucher</label>
  <input id="kode-voucher" name="voucher" pattern="[A-Z]{3}-[0-9]{4}" required>
  <button type="submit">Kirim</button>
</form>
```

### code snipet 2
```html
<img
  src="/img/katalog-default.jpg"
  srcset="/img/katalog-480.jpg 480w, /img/katalog-960.jpg 960w"
  sizes="(max-width: 600px) 480px, 960px"
  alt="Katalog produk kedai"
  width="960"
  height="540"
>
```

### code snipet 3
```html
<video
  src="/media/demo-alat.mp4"
  poster="/img/poster-alat.jpg"
  controls
  preload="metadata"
  muted
></video>
```

### code snipet 4
```html
<iframe
  srcdoc="<p>Pratinjau aman</p>"
  sandbox="allow-scripts"
  width="400"
  height="180"
  title="Kotak Pratinjau"
></iframe>
```

### code snipet 5
```html
<section id="panel-antrian" data-shift="pagi" inert lang="id">
  <button type="button" onclick="muatUlangAntrian()" tabindex="0">Segarkan</button>
</section>
```

## Security and Privacy
- Gunakan `sandbox` pada `<iframe>` dengan izin seminimal mungkin dan hindari menyimpan data sensitif di atribut `data-*` yang mudah dibaca skrip di halaman[cite: 17].
- Atribut seperti `pattern`, `required`, dan `novalidate` bukan pengganti validasi maupun otorisasi di sisi server.

## Technical Summary
- Tabel referensi mencakup atribut spesifik elemen, *Global Attributes*, serta *event* berbasis DOM (`on*`).
- Atribut `inert` membantu mengunci fokus dan interaksi pada blok UI yang sedang tidak aktif.

## Spesifications
- Cakupan: HTML Attribute Reference (alfabetis dari `accept` hingga `wrap`).
- Kategori utama: Form/Input, Media/Embed, Global Attributes, dan Event Attributes.

## Compability
- Sebagian besar atribut inti dan event lama didukung lintas browser modern, sedangkan atribut yang lebih baru (seperti `inert` atau `popover`) bergantung pada dukungan versi browser.

## Reference
- W3Schools. (n.d.). HTML attribute reference. W3Schools. ([https://www.w3schools.com/tags/ref_attributes.asp]
