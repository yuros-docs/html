---
date: 2026-12-27T09:00:00+07:00
title: "HTML Links Code Challenge"
group: "HTML"
sorts: 62
terms: "programing"
owner: Ghina Tsawab
description: "Practice exercises on HTML links, covering external links, new tabs, local pages, image links, and in-page anchors."
---

## General

Link (*hyperlink*) menghubungkan satu halaman dengan halaman, file, atau bagian lain. Link dibuat dengan tag `<a>`. Atribut `href` berisi alamat tujuan, dan konten di antara tag adalah bagian yang diklik.

```html
<a href="alamat-tujuan">Teks yang diklik</a>
```

Contoh dalam dokumen ini adalah latihan buatan sendiri, bukan soal atau jawaban dari W3Schools.

## Attribute

| Atribut | Fungsi | Contoh |
|---|---|---|
| `href` | Alamat tujuan link | `href="buah.html"` |
| `target` | Menentukan tempat link dibuka | `target="_blank"` |
| `rel` | Menyatakan hubungan dengan halaman tujuan | `rel="noopener noreferrer"` |
| `title` | Keterangan tambahan, biasanya tampil saat kursor diarahkan | `title="Ke daftar buah"` |
| `download` | Menyarankan file diunduh, untuk file dari asal (*origin*) yang sama | `download="daftar.pdf"` |
| `id` | Penanda elemen tujuan untuk link `#` (dipasang pada elemen tujuan) | `id="jeruk"` |

## Example

### code snipet 1: Link ke website lain

```html
<a href="https://www.wikipedia.org">Buka Wikipedia</a>
```

Hasil: teks **Buka Wikipedia** bisa diklik dan membuka situs Wikipedia.

### code snipet 2: Membuka di tab baru

```html
<a href="https://www.google.com" target="_blank" rel="noopener">Cari di Google</a>
```

Hasil: Google terbuka di tab baru.

### code snipet 3: Link ke halaman sendiri

```html
<a href="buah.html">Daftar Buah</a>
```

Hasil: membuka file `buah.html` yang berada di folder yang sama.

### code snipet 4: Gambar sebagai link

```html
<a href="apel.html">
  <img src="apel.jpg" alt="Gambar apel" width="150">
</a>
```

Hasil: saat gambar apel diklik, halaman `apel.html` terbuka. File `apel.jpg` perlu ada di folder yang sama.

### code snipet 5: Lompat ke bagian lain di halaman

```html
<a href="#jeruk">Lihat Jeruk</a>

<h2 id="jeruk">Jeruk</h2>
<p>Jeruk kaya akan vitamin C.</p>
```

Hasil: saat diklik, halaman bergulir ke judul **Jeruk** (terlihat jika halamannya panjang).

## Security and Privacy

- **Tab baru.** Tanpa perlindungan, halaman tujuan dapat mengakses halaman asal lewat `window.opener`. Browser modern sudah menerapkan `noopener` secara otomatis pada `target="_blank"`, tetapi menuliskannya tetap membantu browser lama.
- **Referrer.** `rel="noreferrer"` mencegah alamat halaman asal dikirim ke situs tujuan.
- **HTTPS.** Utamakan alamat `https://` agar koneksi terenkripsi.
- **URL dari pengguna.** Periksa dulu alamatnya. URL berawalan `javascript:` dapat menjalankan kode berbahaya.
- **Teks link yang jujur.** Teks harus sesuai dengan tujuannya agar pengguna tidak tertipu.

## Technical Summary

- **URL absolut** memuat alamat lengkap, misalnya `https://www.wikipedia.org`.
- **URL relatif** dihitung dari lokasi halaman saat ini, misalnya `buah.html`.
- **Fragment** (`#jeruk`) mengarah ke elemen dengan `id` yang sama.
- **Skema lain** yang umum: `mailto:` untuk email dan `tel:` untuk telepon.
- **Gambar sebagai link** memerlukan `alt` yang bermakna, karena teks itu dibaca oleh pembaca layar.

## Spesifications

| Item | Keterangan |
|---|---|
| Teknologi | HTML |
| Standar | HTML Living Standard (WHATWG) |
| Elemen | `<a>` (*anchor*) |
| Protokol umum | `https`, `http`, `mailto`, `tel` |

## Compability

| Browser | `<a href>` | `rel="noopener"` ditulis manual | `noopener` otomatis pada `target="_blank"` |
|---|---|---|---|
| Google Chrome | Didukung | 49 | 88 |
| Microsoft Edge | Didukung | 79 | 88 |
| Mozilla Firefox | Didukung | 52 | 79 |
| Safari | Didukung | 10.1 | 12.1 |
| Opera | Didukung | 36 | 74 |

## Reference

- Deveria, A. (n.d.-a). *HTML element: a: rel: noopener*. Can I use. https://caniuse.com/mdn-html_elements_a_rel_noopener
- Deveria, A. (n.d.-b). *HTML element: a: target="_blank" implies rel="noopener" behavior*. Can I use. https://caniuse.com/mdn-html_elements_a_implicit_noopener
- Mozilla. (n.d.). *\<a\>: The anchor element*. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a
- W3Schools. (n.d.). *HTML links*. https://www.w3schools.com/html/html_links.asp
- WHATWG. (n.d.). *HTML living standard: Links*. https://html.spec.whatwg.org/links.html

