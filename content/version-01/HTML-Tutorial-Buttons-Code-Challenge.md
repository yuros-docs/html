---
date: 2026-12-29 09:09:00 +0700
title: "HTML Buttons Code Challenge"
group: "HTML"
sorts: 8
terms: "programing"
owner: Ayu Kamila
description: HTML Buttons exercise covering the use of clickable buttons and disabled buttons.
---

## General
Halaman ini berisi latihan interaktif untuk menguji pemahaman tentang tombol HTML, khususnya tombol yang dapat diklik (clickable buttons) dan tombol yang dinonaktifkan (disabled buttons). Lima contoh berikut dibuat sendiri dengan konsep yang sama, lengkap dengan output-nya.

## Attribute
```
- Elemen <button>.
- Atribut disabled.
- Atribut type.
- Tombol aktif.
- Tombol tidak aktif.
```  

## Example
###  code snipet 1: Membuat tombol aktif
```
<button>Klik Saya</button>
```
**Output:**
```
[ Klik Saya ]
```

###  code snipet 2: Membuat tombol tidak aktif
```
<button disabled>Klik Saya</button>
```
**Output:**
```
[ Klik Saya ] (Tidak aktif)
```

###  code snipet 3: Membuat dua tombol berbeda
```
<button>Setuju</button>
<button disabled>Tidak Setuju</button>
```
**Output:**
```
[ Setuju ] [ Tidak Setuju (Tidak aktif) ]
```

###  code snipet 4: Menggunakan atribut type
```
<button type="button">Beranda</button>
<button type="button" disabled>Profil</button>
```
**Output:**
```
[ Beranda ] [ Profil (Tidak aktif) ]
```

###  code snipet 5: Membuat beberapa tombol dengan status berbeda
```
<button>Mulai</button>
<button>Lanjut</button>
<button disabled>Selesai</button>
```
**Output:**
```
[ Mulai ] [ Lanjut ] [ Selesai (Tidak aktif) ]
```

## Security and Privacy
Pastikan tombol yang menjalankan tindakan penting memiliki pengaturan yang tepat. Atribut disabled hanya membatasi interaksi tombol pada browser dan bukan pengganti sistem keamanan.

## Technical Summary
Latihan mencakup pembuatan tombol HTML, penggunaan atribut disabled, dan perbedaan tombol aktif dengan tombol tidak aktif.

## Spesifications
```
- Bahasa: HTML
- Elemen: <button>.
- Atribut utama: disabled dan type.
- Format file: .html
- Browser: HTML Renderer.
```

## Compability
| Teknologi | Dukungan |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |

## Reference
- W3Schools. (n.d.). HTML Buttons Code Challenge. https://www.w3schools.com/html/html_challenges_buttons.asp
