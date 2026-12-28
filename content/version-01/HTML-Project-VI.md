---
date: 2026-12-28T09:00:00+07:00
title: "HTML Project VI"
group: "HTML"
sorts: 80
terms: "programing"
owner: Nur Adelia Sispa
description: "Explanation of page structure, blog, and FAQ in HTML along with example code."
---

## General

HTML Project VI adalah latihan menyusun halaman web agar strukturnya jelas. Halaman dilengkapi artikel blog, daftar pertanyaan yang bisa dibuka tutup, kotak informasi, dan footer.

Struktur dibuat dengan elemen semantik, yaitu elemen yang namanya menjelaskan isinya, seperti `<header>`, `<main>`, `<article>`, dan `<footer>`.

## Attribute

| Elemen / Atribut | Fungsi |
|---|---|
| `<header>` | Bagian kepala halaman |
| `<main>` | Isi utama halaman |
| `<article>` | Tulisan yang berdiri sendiri |
| `<details>` | Kotak yang bisa dibuka tutup |
| `<summary>` | Judul pada `<details>` |
| `<aside>` | Informasi tambahan |
| `<footer>` | Bagian bawah halaman |
| `datetime` | Format tanggal pada `<time>` |

## Example

Bentuk umum:

```html
<header>Judul halaman</header>
<main>
  <article>Isi artikel</article>
</main>
<footer>Informasi penutup</footer>
```

### code snipet 1

Kerangka halaman perpustakaan.

```html
<header><h1>Perpustakaan Kampus</h1></header>
<main><p>Tempat membaca yang tenang.</p></main>
<footer><p>Buka Senin sampai Jumat</p></footer>
```

Output:

```
Judul "Perpustakaan Kampus", satu paragraf, lalu jam buka di bawah
```

### code snipet 2

Artikel blog.

```html
<article>
  <h2>Koleksi Buku Baru</h2>
  <time datetime="2026-12-28">28 Desember 2026</time>
  <p>Rak pemrograman kini punya 20 buku tambahan.</p>
</article>
```

Output:

```
Judul artikel, tanggal terbit, dan isi artikel
```

### code snipet 3

FAQ yang bisa dibuka tutup.

```html
<details>
  <summary>Berapa lama boleh meminjam buku?</summary>
  <p>Maksimal 7 hari.</p>
</details>
```

Output:

```
Pertanyaan tampil, jawaban muncul setelah diklik
```

### code snipet 4

Kotak informasi Wi-Fi.

```html
<aside style="border: 2px solid rgb(0, 128, 128); padding: 10px;">
  <h3>Wi-Fi Perpustakaan</h3>
  <p>Nama jaringan: Pustaka-Tamu</p>
</aside>
```

Output:

```
Kotak bergaris hijau kebiruan berisi nama jaringan Wi-Fi
```

### code snipet 5

Footer dengan kontak.

```html
<footer>
  <p>Hubungi kami: <a href="mailto:pustaka@example.com">pustaka@example.com</a></p>
  <p>&copy; 2026 Perpustakaan Kampus</p>
</footer>
```

Output:

```
Alamat email yang bisa diklik dan keterangan hak cipta
```

## Security and Privacy

- Jangan menulis kata sandi Wi-Fi atau data pribadi di halaman publik.
- Alamat email di halaman publik bisa dikumpulkan oleh bot spam.

## Technical Summary

- Elemen semantik membantu pembaca layar dan mesin pencari memahami halaman.
- `<details>` bekerja tanpa JavaScript.
- Satu halaman sebaiknya hanya punya satu `<main>` yang tampil.

## Spesifications

| Item | Keterangan |
|---|---|
| Bahasa | HTML |
| Standar | HTML Living Standard |
| Ekstensi file | `.html` |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| Browser modern | Ya | Mendukung elemen semantik dan `<details>` |
| CSS | Ya | Untuk mengatur tampilan |
| JavaScript | Ya | Opsional |

## Reference

- W3Schools. (n.d.). *HTML project 6: Structure, blog and FAQ*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_project_blog.php
