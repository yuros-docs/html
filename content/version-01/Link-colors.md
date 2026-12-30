---
date: 2026-12-24T09:00:00+07:00
title: "Warna Tautan HTML (HTML Link Colors)"
group: "HTML"
sorts: 64
terms: "programing"
owner: "nayla-farah-nursetyowati"
description: " materi warna tautan HTML beserta contoh kode CSS dan hasil pengujiannya."
---

## General

Browser memberi tampilan berbeda pada tautan sesuai kondisinya. Tanpa pengaturan tambahan, semua tautan bergaris bawah dengan warna berikut:

- Tautan yang belum dikunjungi berwarna biru.
- Tautan yang sudah dikunjungi berwarna ungu.
- Tautan yang sedang aktif (sedang diklik) berwarna merah.

Warna dan dekorasi tiap kondisi dapat diganti dengan CSS. Tautan juga dapat dibuat menyerupai tombol. Elemen HTML yang membentuk tautan adalah `<a>`.

## Attribute

Atribut dan elemen:

| Nama | Fungsi |
|---|---|
| `<a>` | Elemen untuk mendefinisikan hyperlink |
| `href` | Alamat tujuan tautan |

Pseudo-class CSS (bukan atribut HTML):

| Selektor | Berlaku saat |
|---|---|
| `a:link` | Tautan belum dikunjungi |
| `a:visited` | Tautan sudah dikunjungi |
| `a:hover` | Kursor berada di atas tautan |
| `a:focus-visible` | Tautan terfokus, misalnya lewat tombol Tab |
| `a:active` | Tautan sedang ditekan |

Tulis dengan urutan **LVHA**: `:link`, `:visited`, `:hover`, `:active`.

## Example

Semua contoh dijalankan di Chromium 159 (headless) melalui server lokal. Nilai warna diambil dari `getComputedStyle` dan dicocokkan dengan piksel tangkapan layar.

**Catatan:** kondisi `:visited` tidak berhasil dimunculkan di browser otomatis ini. Warna "dikunjungi" di bawah adalah **hasil yang diharapkan** menurut kode, bukan hasil pengujian. Untuk melihatnya, buka file di browser biasa, klik tautan, lalu kembali.

### code snippet 1

**Warna bawaan browser.** Tidak ada CSS untuk tautan.

```html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<style>
body { font: 20px Arial, sans-serif; padding: 16px; }
</style>
</head>
<body>
<a href="t1.html">Tautan bawaan</a>

</body>
</html>
```

**Output:**

| Kondisi | Hasil terukur | Tangkapan layar |
|---|---|---|
| Belum dikunjungi | `rgb(0, 0, 238)` biru, bergaris bawah | ![Belum dikunjungi](img/s1-belum.png) |
| Aktif | `rgb(255, 0, 0)` merah, bergaris bawah | ![Aktif](img/s1-aktif.png) |

Dikunjungi (diharapkan, tidak teruji): ungu, bergaris bawah.

### code snippet 2

**Mengubah warna dengan CSS.** Contoh sederhana dengan warna yang sama seperti materi sumber.

```html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<style>
body { font: 20px Arial, sans-serif; padding: 16px; }
a:link    { color: green;  text-decoration: none; }
a:visited { color: pink;   text-decoration: none; }
a:hover   { color: red;    text-decoration: underline; }
a:active  { color: yellow; text-decoration: underline; }
</style>
</head>
<body>
<a href="t2.html">Tautan berwarna</a>

</body>
</html>
```

**Output:**

| Kondisi | Hasil terukur | Tangkapan layar |
|---|---|---|
| Belum dikunjungi | hijau, tanpa garis bawah | ![Belum dikunjungi](img/s2-belum.png) |
| Hover | merah, bergaris bawah | ![Hover](img/s2-hover.png) |
| Aktif | kuning, bergaris bawah | ![Aktif](img/s2-aktif.png) |

Dikunjungi (diharapkan, tidak teruji): merah muda, tanpa garis bawah.

### code snippet 3

**Tautan berbentuk tombol.** `display: inline-block` membuat `padding` membentuk kotak tombol.

```html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<style>
body { font: 20px Arial, sans-serif; padding: 16px; }
a:link, a:visited {
  background-color: #f44336;
  color: white;
  padding: 15px 25px;
  text-decoration: none;
  display: inline-block;
}
a:hover, a:active { background-color: red; }
</style>
</head>
<body>
<a href="t3.html">Ini tautan</a>

</body>
</html>
```

**Output:**

| Kondisi | Hasil terukur | Tangkapan layar |
|---|---|---|
| Normal | latar `rgb(244, 67, 54)`, teks putih | ![Normal](img/s3-belum.png) |
| Hover | latar `rgb(255, 0, 0)`, teks putih | ![Hover](img/s3-hover.png) |
| Aktif | latar `rgb(255, 0, 0)`, teks putih | ![Aktif](img/s3-aktif.png) |

Dikunjungi: sama dengan kondisi normal menurut kode.

### code snippet 4

**Kesalahan urutan selektor.** `a:hover` ditulis sebelum `a:link`. Keduanya sama kuat, sehingga aturan terakhir yang menang.

```html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<style>
body { font: 20px Arial, sans-serif; padding: 16px; }
a:hover   { color: red; }
a:link    { color: green; }
</style>
</head>
<body>
<a href="t4.html">Urutan salah</a>

</body>
</html>
```

**Output:**

| Kondisi | Hasil terukur | Tangkapan layar |
|---|---|---|
| Belum dikunjungi | hijau | ![Belum dikunjungi](img/s4-belum.png) |
| Hover | **tetap hijau**, efek merah tidak muncul | ![Hover](img/s4-hover.png) |

Perbaikan: tulis `a:link` terlebih dahulu, baru `a:hover`.

### code snippet 5

**Tautan yang lebih aksesibel.** Warna lebih kontras, garis bawah dipertahankan, dan ada penanda fokus keyboard.

```html
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<style>
body { font: 20px Arial, sans-serif; padding: 16px; }
a:link    { color: #0b57d0; }
a:visited { color: #6b21a8; }
a:hover   { color: #b00020; }
a:focus-visible { outline: 3px solid #b00020; outline-offset: 3px; }
a:active  { color: #7a0016; }
</style>
</head>
<body>
<a href="t5.html">Tautan aksesibel</a>

</body>
</html>
```

**Output:**

| Kondisi | Hasil terukur | Tangkapan layar |
|---|---|---|
| Belum dikunjungi | `rgb(11, 87, 208)` biru | ![Belum dikunjungi](img/s5-belum.png) |
| Hover | `rgb(176, 0, 32)` merah | ![Hover](img/s5-hover.png) |
| Fokus (Tab) | biru dengan garis luar (outline) solid | ![Fokus (Tab)](img/s5-fokus.png) |
| Aktif | `rgb(122, 0, 22)` merah tua | ![Aktif](img/s5-aktif.png) |

Dikunjungi (diharapkan, tidak teruji): ungu `#6b21a8`.

## Security and Privacy

- Gaya `:visited` dibatasi browser agar situs tidak bisa mengintip riwayat penelusuran pengguna.
- Yang boleh diubah pada `:visited` hanya properti warna, misalnya `color`, `background-color`, `border-color`, dan `outline-color`. Nilai transparansi (alpha) diabaikan.
- `getComputedStyle` sengaja melaporkan tautan seolah belum dikunjungi.
- Di luar materi sumber: jika memakai `target="_blank"` ke situs lain, tambahkan `rel="noopener noreferrer"`.

## Technical Summary

| Hal | Ringkasan |
|---|---|
| Teknologi | HTML untuk struktur, CSS untuk tampilan |
| Urutan aturan | LVHA |
| Spesifisitas | Keempat selektor setara, jadi urutan penulisan menentukan |
| JavaScript | Tidak diperlukan |
| Kontras | Kuning dan merah muda di latar putih sulit dibaca; hindari di produksi |
| Perangkat sentuh | Jangan menaruh informasi penting hanya pada `:hover` |

## Spesifications

| Spesifikasi | Cakupan |
|---|---|
| HTML Living Standard (WHATWG) | Elemen `<a>`, atribut `href` |
| Selectors Level 4 (W3C) | `:link`, `:visited`, `:hover`, `:active`, `:focus-visible` |
| WCAG 2.2 (W3C) | Kontras warna dan fokus yang terlihat |

## Compability

| Fitur | Chrome | Edge | Firefox | Safari |
|---|---|---|---|---|
| `<a href>` | Ya | Ya | Ya | Ya |
| `:link`, `:visited`, `:hover`, `:active` | Ya | Ya | Ya | Ya |
| `:focus-visible` | 86+ | 86+ | 85+ | 15.4+ |

Hanya Chromium 159 yang diuji di sini; data browser lain berasal dari dokumentasi.

## Reference

- Mozilla. (n.d.-a). *:visited CSS pseudo-class*. MDN Web Docs. Retrieved December 30, 2026, from https://developer.mozilla.org/en-US/docs/Web/CSS/:visited
- Mozilla. (n.d.-b). *Privacy and the :visited selector*. MDN Web Docs. Retrieved December 30, 2026, from https://developer.mozilla.org/en-US/docs/CSS/Privacy_and_the_:visited_selector
- W3C. (n.d.-a). *Selectors level 4*. https://www.w3.org/TR/selectors-4/
- W3C. (n.d.-b). *Web content accessibility guidelines (WCAG) 2.2*. https://www.w3.org/TR/WCAG22/
- W3Schools. (n.d.). *HTML link colors*. Retrieved December 30, 2026, from https://www.w3schools.com/html/html_links_colors.asp
- WHATWG. (n.d.). *HTML living standard*. https://html.spec.whatwg.org/
