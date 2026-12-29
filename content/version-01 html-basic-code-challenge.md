---
date: 2026-12-28T09:00:00+07:00
title: "HTML Basic Code Challenge"
group: "HTML Basic Code Challenge"
sorts: 4
terms: "Markup"
owner: Fathimah Al Zahra
description: "Latihan dasar struktur HTML beserta contohnya."
---

## General

Latihan ini menguji struktur dasar HTML. Langkahnya: tambahkan `<!DOCTYPE html>`, elemen `<html>`, lalu `<body>` di dalamnya, dan `<h1>` berisi teks Hello World di dalam body.

## Attribute

| Bagian | Keterangan |
| --- | --- |
| `<!DOCTYPE html>` | menandai dokumen HTML5 |
| `<html>` | elemen paling luar |
| `<body>` | isi yang tampil di halaman |
| `<h1>` | judul utama |

## Example

### code 1

Menu Kantin

```html
<!DOCTYPE html>
<html>
<body>

  <h1>Menu Kantin</h1>

  <h2>Makanan</h2>
  <ul>
    <li>Nasi goreng - Rp15.000</li>
    <li>Mie ayam - Rp12.000</li>
  </ul>

  <h2>Minuman</h2>
  <ul>
    <li>Es teh - Rp4.000</li>
    <li>Jus jeruk - Rp8.000</li>
  </ul>

</body>
</html>
```

Output:

```text
Menu Kantin

Makanan
• Nasi goreng - Rp15.000
• Mie ayam - Rp12.000

Minuman
• Es teh - Rp4.000
• Jus jeruk - Rp8.000
```

### code 2

Profil Singkat

```html
<!DOCTYPE html>
<html>
<body>

<h1>Profil Saya</h1>
<p>Nama: Raka</p>
<p>Hobi: Membaca</p>

</body>
</html>
```

Output:

```text
Profil Saya
Nama: Raka
Hobi: Membaca
```

### code 3

Daftar Tugas

```html
<!DOCTYPE html>
<html>
<body>

<h1>Tugas Minggu Ini</h1>
<ol>
  <li>Matematika</li>
  <li>Bahasa Inggris</li>
</ol>

</body>
</html>
```

Output:

```text
Tugas Minggu Ini
1. Matematika
2. Bahasa Inggris
```

### code 4

Link Sekolah

```html
<!DOCTYPE html>
<html>
<body>

<h1>Belajar HTML</h1>
<a href="https://developer.mozilla.org">Buka MDN</a>

</body>
</html>
```

Output:

```text
Belajar HTML
Buka MDN (berupa link)
```

### code 5

Tabel Nilai

```html
<!DOCTYPE html>
<html>
<body>

<table border="1">
  <tr><th>Nama</th><th>Nilai</th></tr>
  <tr><td>Sari</td><td>90</td></tr>
</table>

</body>
</html>
```

Output:

```text
Tabel 2 baris: Nama | Nilai, lalu Sari | 90
```

## Security and Privacy

- Jangan menaruh data pribadi asli di halaman contoh.
- Semua isi HTML bisa dilihat lewat view source.

## Technical Summary

Browser membaca HTML dan menyusunnya menjadi DOM sebelum ditampilkan.

## Specifications

HTML diatur dalam HTML Living Standard dari WHATWG.

## Compatibility

| Teknologi | Keterangan |
| --- | --- |
| Browser modern | didukung |
| Editor teks | file disimpan dengan ekstensi `.html` |

## Reference

- Mozilla. (n.d.). HTML: HyperText Markup Language. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTML
- W3Schools. (n.d.). HTML basics challenge. https://www.w3schools.com/html/html_challenges_basic.asp
