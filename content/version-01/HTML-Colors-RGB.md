---
date: 2026-12-28T09:00:00+07:00
title: "HTML Colors RGB"
group: "HTML"
sorts: 16
terms: "programing"
owner: Nur Adelia Sispa
description: "Explanation of RGB and RGBA colors in HTML along with example code."
---

## General

RGB adalah cara menentukan warna dengan mencampur tiga warna cahaya, yaitu Red (merah), Green (hijau), dan Blue (biru). Masing-masing bernilai 0 sampai 255. Semakin besar nilainya, semakin kuat warnanya.

Jika semua bernilai 0, hasilnya hitam. Jika semua bernilai 255, hasilnya putih. Jika ketiganya sama besar, hasilnya warna abu-abu.

RGBA adalah RGB yang ditambah nilai alpha untuk mengatur transparansi, dari 0 (tembus pandang) sampai 1 (pekat).

## Attribute

| Istilah | Penjelasan |
|---|---|
| `style` | Atribut untuk memberi gaya pada elemen |
| `color` | Warna teks |
| `background-color` | Warna latar |
| `border` | Garis tepi |
| `rgb()` | Fungsi warna merah, hijau, biru |
| `rgba()` | Fungsi RGB dengan transparansi |

## Example

Bentuk umum:

```html
<p style="color: rgb(merah, hijau, biru);">Teks</p>
<p style="background-color: rgba(merah, hijau, biru, alpha);">Teks</p>
```

### code snipet 1

Judul jadwal piket.

```html
<h2 style="color: rgb(0, 102, 204);">Jadwal Piket</h2>
```

Output:

```
Teks "Jadwal Piket" berwarna biru
```

### code snipet 2

Label status pembayaran.

```html
<span style="background-color: rgb(34, 139, 34); color: rgb(255, 255, 255);">Lunas</span>
```

Output:

```
Teks "Lunas" berwarna putih dengan latar hijau
```

### code snipet 3

Kotak pengumuman transparan.

```html
<div style="background-color: rgba(255, 193, 7, 0.3); padding: 10px;">
  Besok kuliah daring
</div>
```

Output:

```
Teks "Besok kuliah daring" di kotak kuning transparan
```

### code snipet 4

Tombol pesan.

```html
<button style="background-color: rgb(128, 0, 128); color: rgb(255, 255, 255);">
  Pesan Sekarang
</button>
```

Output:

```
Tombol ungu bertuliskan "Pesan Sekarang" berwarna putih
```

### code snipet 5

Catatan dengan garis tepi.

```html
<p style="border: 3px solid rgb(220, 20, 60); color: rgb(90, 90, 90); padding: 8px;">
  Jangan lupa bawa kartu ujian
</p>
```

Output:

```
Teks abu-abu di dalam kotak bergaris merah
```

## Security and Privacy

- Warna RGB tidak berdampak langsung pada keamanan atau privasi.

## Technical Summary

- Ada 256 × 256 × 256 = 16.777.216 kombinasi warna RGB.
- Pastikan warna teks dan latar cukup kontras agar mudah dibaca.

## Spesifications

| Item | Keterangan |
|---|---|
| Standar | CSS Color |
| Rentang RGB | 0 sampai 255 |
| Rentang alpha | 0 sampai 1 |

## Compability

| Teknologi | Dukungan | Keterangan |
|---|---|---|
| HTML | Ya | Lewat atribut `style` |
| CSS | Ya | Di file atau tag `<style>` |
| Browser modern | Ya | Mendukung RGB dan RGBA |

## Reference

- W3Schools. (n.d.). *HTML RGB and RGBA colors*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html_colors_rgb.asp
