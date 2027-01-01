---
date: 2026-12-24
title: "Warna Link pada HTML"
group: "HTML"
sorts: 64
terms: "programing"
owner: Nayla Farah Nursetyowati
description: "Penjelasan dan contoh pengaturan warna link HTML dengan CSS"
---
## General
Browser membedakan warna link berdasarkan keadaannya, sehingga pembaca tahu mana yang belum dibuka, sudah dibuka, atau sedang diklik. Secara bawaan, semua link bergaris bawah dengan warna berikut:

| Keadaan | Arti | Tampilan bawaan |
|---|---|---|
| Unvisited | Belum pernah dibuka | Biru |
| Visited | Sudah pernah dibuka | Ungu |
| Active | Sedang ditekan | Merah |

Tampilan tersebut bisa diubah dengan CSS. Link bahkan dapat dibuat menyerupai tombol.

## Attribute
| Nama | Jenis | Fungsi |
|---|---|---|
| `href` | Atribut HTML | Alamat tujuan link |
| `a:link` | Pseudo-class CSS | Link yang belum dikunjungi |
| `a:visited` | Pseudo-class CSS | Link yang sudah dikunjungi |
| `a:hover` | Pseudo-class CSS | Kursor berada di atas link |
| `a:active` | Pseudo-class CSS | Link sedang ditekan |
| `a:focus-visible` | Pseudo-class CSS | Link difokuskan, misalnya lewat keyboard |
| `color` | Properti CSS | Warna teks |
| `background-color` | Properti CSS | Warna latar |
| `text-decoration` | Properti CSS | Garis bawah |

## Example
Kode dijalankan di Chromium 159 melalui Playwright. Untuk mencoba sendiri, simpan sebagai `.html`, lalu buat file tujuan sesuai nilai `href`.

> **Notes:** keadaan *visited* tidak muncul pada browser otomatis yang dipakai, sehingga tidak ada tangkapan layarnya. Hasil visited yang tertulis adalah perkiraan dari aturan CSS. Periksa dengan mengklik link di browser biasa, lalu kembali.

###  code snipet 1
**Warna bawaan browser.** Tanpa CSS warna, browser memakai gayanya sendiri.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <style>
    body { font: 22px sans-serif; margin: 20px; }
  </style>
</head>
<body>
  <a href="target1.html">Buka halaman belajar</a>
</body>
</html>
```

**Output (tangkapan layar hasil eksekusi):**

| Belum dikunjungi | Hover | Active (ditekan) |
|---|---|---|
| ![Belum dikunjungi](images/c1-1-belum.png) | ![Hover](images/c1-3-hover.png) | ![Active (ditekan)](images/c1-4-active.png) |

Link biru bergaris bawah, lalu merah saat ditekan. Setelah dikunjungi, warnanya **seharusnya** ungu.

###  code snipet 2
**Mengatur :link dan :visited.** Warna link yang belum dan sudah dikunjungi diatur terpisah, tanpa garis bawah.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <style>
    body { font: 22px sans-serif; margin: 20px; }
    a:link { color: green; text-decoration: none; }
    a:visited { color: deeppink; text-decoration: none; }
  </style>
</head>
<body>
  <a href="target2.html">Buka halaman belajar</a>
</body>
</html>
```

**Output (tangkapan layar hasil eksekusi):**

| Belum dikunjungi | Hover | Active (ditekan) |
|---|---|---|
| ![Belum dikunjungi](images/c2-1-belum.png) | ![Hover](images/c2-3-hover.png) | ![Active (ditekan)](images/c2-4-active.png) |

Link hijau tanpa garis bawah. Setelah dikunjungi, **seharusnya** merah muda. Warna tidak berubah saat hover atau ditekan karena aturan penulis mengalahkan gaya bawaan.

###  code snipet 3
**Empat keadaan sekaligus (urutan LVHA).** Urutan penulisan: `:link`, `:visited`, `:hover`, `:active`. Jika urutannya terbalik, sebagian aturan bisa tertimpa.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <style>
    body { font: 22px sans-serif; margin: 20px; }
    a:link { color: green; text-decoration: none; }
    a:visited { color: deeppink; text-decoration: none; }
    a:hover { color: red; text-decoration: underline; }
    a:active { color: orange; text-decoration: underline; }
  </style>
</head>
<body>
  <a href="target3.html">Buka halaman belajar</a>
</body>
</html>
```

**Output (tangkapan layar hasil eksekusi):**

| Belum dikunjungi | Hover | Active (ditekan) |
|---|---|---|
| ![Belum dikunjungi](images/c3-1-belum.png) | ![Hover](images/c3-3-hover.png) | ![Active (ditekan)](images/c3-4-active.png) |

Hijau, menjadi merah bergaris bawah saat hover, lalu oranye saat ditekan. Setelah dikunjungi, **seharusnya** merah muda.

###  code snipet 4
**Link berbentuk tombol.** `padding`, `background-color`, dan `display: inline-block` membuat link tampak seperti tombol.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <style>
    body { font: 22px sans-serif; margin: 20px; }
    a:link, a:visited { background-color: #1565c0; color: white; padding: 12px 24px; display: inline-block; text-decoration: none; }
    a:hover, a:active { background-color: #0d3c75; }
  </style>
</head>
<body>
  <a href="target4.html">Buka halaman belajar</a>
</body>
</html>
```

**Output (tangkapan layar hasil eksekusi):**

| Belum dikunjungi | Hover | Active (ditekan) |
|---|---|---|
| ![Belum dikunjungi](images/c4-1-belum.png) | ![Hover](images/c4-3-hover.png) | ![Active (ditekan)](images/c4-4-active.png) |

Tombol biru yang menjadi biru tua saat hover atau ditekan. Tampilannya sama sebelum dan sesudah dikunjungi.

###  code snipet 5
**Penanda fokus keyboard (tambahan, di luar halaman sumber).** `:focus-visible` membantu pengguna keyboard melihat link yang sedang dipilih dengan tombol Tab.

```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8">
  <style>
    body { font: 22px sans-serif; margin: 20px; }
    a:link { color: #0645ad; }
    a:visited { color: #6b21a8; }
    a:focus-visible { outline: 3px solid #e65100; outline-offset: 3px; }
  </style>
</head>
<body>
  <a href="target5.html">Buka halaman belajar</a>
</body>
</html>
```

**Output (tangkapan layar hasil eksekusi):**

| Belum dikunjungi | Fokus (Tab) |
|---|---|
| ![Belum dikunjungi](images/c5-1-belum.png) | ![Fokus (Tab)](images/c5-2-fokus.png) |

Garis tepi oranye muncul saat link difokuskan. Setelah dikunjungi, warna teks **seharusnya** ungu.

## Security and Privacy
- Dahulu situs bisa menebak riwayat penelusuran pengunjung lewat `:visited`. Karena itu, browser membatasi gaya yang boleh dipakai, terutama hanya properti warna.
- `window.getComputedStyle()` sengaja melaporkan link seolah belum dikunjungi.
- Nilai transparansi (alpha) pada `:visited` diabaikan.
- Sejak versi 136, Chrome memisahkan riwayat visited menurut URL link, situs tingkat atas, dan origin frame. Link ke halaman di situs yang sama mendapat pengecualian.

## Technical Summary
- Urutan aman: `:link` → `:visited` → `:hover` → `:active` (LVHA).
- `:link` dan `:visited` tidak berlaku bersamaan pada satu link.
- Contoh 4 memakai `inline-block` agar `padding` atas dan bawah memengaruhi tata letak.
- Jangan mengandalkan warna saja. Pertahankan garis bawah pada link di dalam paragraf dan pastikan kontrasnya cukup.

## Spesifications
| Teknologi | Spesifikasi | Cakupan |
|---|---|---|
| Elemen `<a>` | HTML Living Standard (WHATWG) | Hyperlink dan atribut `href` |
| Pseudo-class link | Selectors Level 4 (W3C) | `:link`, `:visited`, `:hover`, `:active`, `:focus-visible` |
| Pewarnaan | CSS Color Module Level 4 (W3C) | Nama warna, HEX, RGB |

## Compability
| Teknologi | Kompatibilitas | Keterangan |
|---|---|---|
| Chrome, Edge, Firefox, Safari modern | `:link`, `:visited`, `:hover`, `:active` didukung | Hanya Chromium 159 yang diuji di sini |
| `:focus-visible` | Chrome/Edge 86+, Firefox 85+, Safari 15.4+ | Browser lama mengabaikannya |
| Layar sentuh | Terbatas untuk `:hover` | Jangan menaruh informasi penting hanya pada hover |
| React, Vue, Angular | Bisa dipakai | Pseudo-class ditulis di file CSS, bukan atribut `style` inline |
| Bootstrap, Tailwind CSS | Bisa dipakai | Gaya bawaan framework mungkin perlu ditimpa |

## Reference
- Mozilla Developer Network. (n.d.). *:visited CSS pseudo-class*. MDN Web Docs. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/CSS/:visited
- Mozilla Developer Network. (n.d.). *Privacy and the :visited selector*. MDN Web Docs. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/CSS/Privacy_and_the_:visited_selector
- Seevers, K. (2025, April 2). *Making :visited more private*. Chrome for Developers. https://developer.chrome.com/blog/visited-links
- W3Schools. (n.d.). *HTML link colors*. Retrieved December 29, 2026, from https://www.w3schools.com/html/html_links_colors.asp
