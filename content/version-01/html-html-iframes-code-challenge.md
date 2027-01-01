---
date: 2026-12-26T04:33:00+07:00
title: "HTML Iframes"
group: "html"
sorts: 46
terms: "Markup / Web Technology"
owner: Noya Shafana Meshia Ave
description: "Documentation on embedding pages using iframes, covering src, srcdoc, size and border settings, link targets, and sandbox security."
---

## General

Penerapan elemen `<iframe>` untuk menampilkan halaman web eksternal maupun dokumen HTML secara langsung di dalam sebuah bingkai pada halaman web. Latihan ini mencakup pengaturan sumber konten, ukuran, tampilan bingkai, navigasi tautan, dan pembatasan keamanan menggunakan atribut `sandbox`.

## Attribute

- `src`: Menentukan alamat URL halaman yang akan ditampilkan di dalam iframe.
- `srcdoc`: Menentukan dokumen HTML inline yang ditampilkan di dalam iframe.
- `width`: Mengatur lebar bingkai.
- `height`: Mengatur tinggi bingkai.
- `title`: Memberikan judul atau deskripsi untuk membantu aksesibilitas.
- `name`: Memberikan nama pada iframe agar dapat menjadi target navigasi.
- `target`: Menentukan tempat tautan dibuka.
- `sandbox`: Membatasi kemampuan konten yang dimuat di dalam iframe.
- `style`: Mengatur tampilan iframe, seperti border dan ukuran.

## Example

Latihan 1–5 pada bagian HTML Iframes.

### Code Snippet 1 — Menampilkan Website Eksternal

```html
<iframe
  src="https://www.w3schools.com"
  width="500"
  height="300"
  title="Website W3Schools">
</iframe>
```

**Output:**

```text
+------------------------------------------+
|                                          |
|             Website W3Schools            |
|                                          |
|       Konten halaman ditampilkan        |
|          di dalam iframe                 |
|                                          |
+------------------------------------------+
```

Iframe mencoba menampilkan halaman W3Schools di dalam bingkai berukuran 500 × 300 piksel. Tampilan bergantung pada kebijakan keamanan situs yang dituju.

### Code Snippet 2 — Menggunakan srcdoc

```html
<iframe
  srcdoc="<h3>Halo, Noya!</h3><p>Selamat belajar HTML.</p>"
  width="400"
  height="150"
  title="Pesan sambutan">
</iframe>
```

**Output:**

```text
+----------------------------------+
| Halo, Noya!                      |
|                                  |
| Selamat belajar HTML.            |
+----------------------------------+
```

Atribut `srcdoc` digunakan untuk menampilkan dokumen HTML langsung di dalam iframe tanpa perlu memanggil file atau halaman eksternal.

### Code Snippet 3 — Mengatur Border Iframe

```html
<iframe
  srcdoc="<p>Ruang Baca</p>"
  style="border: 4px solid blue; width: 100%; height: 150px;"
  title="Ruang baca">
</iframe>
```

**Output:**

```text
+------------------------------------------+
|                                          |
|              Ruang Baca                  |
|                                          |
|          Bingkai berwarna biru           |
|                                          |
+------------------------------------------+
```

Iframe menampilkan teks Ruang Baca dengan border biru setebal 4 piksel dan lebar mengikuti ukuran elemen induknya.

### Code Snippet 4 — Membuka Tautan di Dalam Iframe

```html
<a href="https://example.com" target="bingkai">
  Buka Halaman Contoh
</a>

<iframe
  name="bingkai"
  srcdoc="<p>Klik tautan di atas.</p>"
  width="500"
  height="300"
  title="Tampilan tautan">
</iframe>
```

**Output:**

```text
Buka Halaman Contoh

+------------------------------------------+
|                                          |
|       Klik tautan di atas.               |
|                                          |
|       Halaman tujuan akan ditampilkan    |
|       di dalam iframe jika diizinkan.    |
|                                          |
+------------------------------------------+
```

Atribut `name` pada iframe dipasangkan dengan nilai `target` pada tautan. Ketika tautan diklik, halaman tujuan diarahkan ke iframe yang memiliki nama tersebut, selama situs tujuan mengizinkan penyematan.

### Code Snippet 5 — Menggunakan Sandbox

```html
<iframe
  srcdoc="<p>Teks asli</p><script>document.body.innerHTML = 'Teks diubah';</script>"
  sandbox
  width="400"
  height="150"
  title="Contoh sandbox">
</iframe>
```

**Output:**

```text
+----------------------------------+
|                                  |
| Teks asli                        |
|                                  |
+----------------------------------+
```

Atribut `sandbox` tanpa nilai membatasi kemampuan konten iframe, termasuk mencegah eksekusi JavaScript. Oleh karena itu, teks tetap ditampilkan sebagai Teks asli dan tidak berubah menjadi Teks diubah.

## Security and Privacy

- Atribut `sandbox` digunakan untuk membatasi kemampuan dokumen yang dimuat di dalam iframe.
- Tanpa token izin tambahan, sandbox membatasi eksekusi skrip, pengiriman formulir, dan sejumlah kemampuan lainnya.
- Hindari memberikan izin sandbox yang tidak diperlukan, terutama pada konten dari sumber yang tidak tepercaya.
- Situs eksternal dapat menolak penyematan melalui kebijakan keamanan seperti `X-Frame-Options` atau `Content-Security-Policy` dengan direktif `frame-ancestors`.
- Gunakan atribut `title` agar iframe lebih mudah dipahami oleh pengguna teknologi pembaca layar.
- Hindari menyematkan halaman yang meminta informasi pribadi atau kredensial tanpa memastikan sumbernya tepercaya.

## Technical Summary

- `<iframe>` digunakan untuk menyematkan dokumen atau halaman web ke dalam halaman HTML.
- Atribut `src` memuat halaman dari alamat URL eksternal.
- Atribut `srcdoc` menampilkan dokumen HTML inline dan memiliki prioritas terhadap `src` apabila keduanya digunakan.
- Atribut `width` dan `height` mengatur ukuran bingkai.
- Atribut `style` dapat digunakan untuk mengatur border dan tampilan iframe.
- Atribut `name` dan `target` memungkinkan tautan membuka halaman pada iframe tertentu.
- Atribut `sandbox` membatasi kemampuan konten iframe berdasarkan izin yang diberikan.

## Specifications

- Standar: HTML Living Standard (HTML5).
- Elemen utama: `<iframe>`.
- Jenis konten: Halaman eksternal dan dokumen HTML inline.
- Pengaturan tampilan: Width, height, dan CSS border.
- Pengaturan navigasi: Name dan target.
- Pengaturan keamanan: Sandbox.

## Compatibility

| Teknologi/Versi | Status | Catatan |
|---|---|---|
| HTML5 | Kompatibel | Mendukung elemen iframe dan atribut yang digunakan. |
| Google Chrome | Kompatibel | Mendukung iframe dan sandbox. |
| Mozilla Firefox | Kompatibel | Mendukung iframe dan sandbox. |
| Microsoft Edge | Kompatibel | Mendukung iframe dan sandbox. |
| Safari | Kompatibel | Mendukung iframe dan sandbox. |

**Catatan:** Keberhasilan menampilkan halaman eksternal bergantung pada kebijakan keamanan situs tujuan. Konten dari `srcdoc` dapat ditampilkan secara langsung tanpa memerlukan akses ke situs eksternal.

## Reference

- MDN Web Docs. (n.d.). *<iframe>: The Inline Frame element*. https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe

- W3Schools. (n.d.). *HTML iframe challenges*. https://www.w3schools.com/html/html_challenges_iframes.asp
