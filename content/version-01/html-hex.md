---
date:  2026-12-30T18:16:00+07:00
title: "Warna HEX dan HEXA HTML (*HTML HEX and HEXA Colors*)"
group: "HTML"
sorts: 1
terms: "programming, HTML, CSS, HEX, HEXA, colors, transparency, alpha"
owner: "Maulana Malik Ibrahim"
description: "Documentation on HEX and HEXA colors in CSS, including their syntax, RGB and alpha components, usage examples, compatibility, and security considerations."
---

# Warna HEX dan HEXA HTML (*HTML HEX and HEXA Colors*)

## General

### 1. Pengertian Warna HEX

Warna HEX (*Hexadecimal Color*) adalah cara menentukan warna dalam CSS menggunakan sistem bilangan heksadesimal. Format umumnya adalah `#rrggbb`, yang terdiri dari tiga komponen warna: merah (*red*), hijau (*green*), dan biru (*blue*). Setiap komponen menggunakan dua digit heksadesimal dengan rentang `00` sampai `ff`, atau setara dengan angka desimal 0 sampai 255.

Contoh:

- `#000000`: hitam.
- `#ffffff`: putih.
- `#ff0000`: merah.
- `#00ff00`: hijau.
- `#0000ff`: biru.

Jika ketiga komponen memiliki nilai yang sama, warna yang dihasilkan merupakan gradasi abu-abu. Contohnya, `#a0a0a0`.

### 2. Pengertian Warna HEXA

HEXA merupakan format warna HEX yang menambahkan kanal alfa (*alpha*) untuk mengatur tingkat opasitas atau transparansi warna.

Format penulisannya:

    #rrggbbaa

Enam digit pertama menentukan warna RGB, sedangkan dua digit terakhir menentukan tingkat opasitas.

Contoh:

- `#0000ff00`: biru dengan transparansi penuh.
- `#0000ff80`: biru dengan opasitas sekitar 50%.
- `#0000ffff`: biru dengan opasitas penuh.

Semakin kecil nilai alfa, semakin transparan warnanya. Sebaliknya, semakin besar nilai alfa, semakin buram warnanya.

### 3. Warna HEX

Format HEX terdiri dari tiga komponen utama:

| Komponen | Keterangan |
|---|---|
| `rr` | Menentukan intensitas warna merah (*red*). |
| `gg` | Menentukan intensitas warna hijau (*green*). |
| `bb` | Menentukan intensitas warna biru (*blue*). |

Setiap komponen memiliki rentang nilai `00` hingga `ff`.

Contoh:

    #ff0000

Kode tersebut menghasilkan warna merah karena nilai merah berada pada tingkat maksimum, sedangkan hijau dan biru bernilai nol.

### 4. Alfa pada HEXA

Kanal alfa merupakan komponen tambahan pada format HEXA yang mengatur opasitas warna.

| Nilai Alfa | Tingkat Opasitas |
|---|---|
| `00` | 0% (transparan penuh) |
| `40` | Sekitar 25% |
| `80` | Sekitar 50% |
| `bf` | Sekitar 75% |
| `ff` | 100% (buram penuh) |

Contoh:

    #ff000080

Kode tersebut menghasilkan warna merah dengan opasitas sekitar 50%.

### 5. Penggunaan HEX dan HEXA dalam CSS

Warna HEX dan HEXA dapat digunakan pada berbagai properti CSS yang menerima nilai warna, seperti:

- `color`: mengatur warna teks.
- `background-color`: mengatur warna latar belakang.
- `border-color`: mengatur warna garis tepi.
- `box-shadow`: mengatur warna bayangan.

Contoh:

    p {
      color: #ff0000;
      background-color: #ffffff;
    }

Penggunaan warna dapat dilakukan melalui atribut `style` pada HTML maupun melalui stylesheet CSS eksternal.

---

## Attribute

| Komponen/Properti | Fungsi |
|---|---|
| `#rrggbb` | Format warna HEX dengan komponen merah, hijau, dan biru. |
| `#rrggbbaa` | Format warna HEXA dengan tambahan kanal alfa. |
| `rr` | Menentukan intensitas warna merah. |
| `gg` | Menentukan intensitas warna hijau. |
| `bb` | Menentukan intensitas warna biru. |
| `aa` | Mengatur tingkat opasitas atau transparansi. |
| `color` | Mengatur warna teks. |
| `background-color` | Mengatur warna latar belakang. |
| `border-color` | Mengatur warna garis tepi. |

CSS juga mendukung notasi singkat, yaitu `#rgb` dan `#rgba`. Contohnya, `#f08` setara dengan `#ff0088`.

---

## Example

### Code Snippet 1 — Warna Dasar HEX

Kode berikut menggunakan warna HEX untuk mengatur warna teks menjadi merah.

```html
<p style="color:#ff0000;">Merah</p>
```

Output:

```text
Merah (warna #ff0000)
```

### Code Snippet 2 — Gradasi Abu-Abu

Nilai ketiga komponen RGB yang sama menghasilkan warna abu-abu.

```html
<p style="background:#a0a0a0;">Abu-abu</p>
```

Output:

```text
[Latar #a0a0a0] Abu-abu
```

### Code Snippet 3 — Transparansi 50% (HEXA)

Kode berikut menggunakan kanal alfa `80` untuk menghasilkan warna biru dengan opasitas sekitar 50%.

```html
<p style="background:#0000ff80;">Biru semi-transparan</p>
```

Output:

```text
[Latar biru ~50% alfa] Biru semi-transparan
```

### Code Snippet 4 — Transparansi Nol (`00`)

Nilai alfa `00` menghasilkan warna yang sepenuhnya transparan.

```html
<div style="background:#ff634700;">Kosong</div>
```

Output:

```text
Kosong (latar transparan penuh)
```

### Code Snippet 5 — Referensi Nilai Alfa Cepat

Kode berikut menggunakan nilai alfa `e6` untuk menghasilkan warna hijau dengan opasitas sekitar 90%.

```html
<p style="color:#3cb371e6;">Hijau 90%</p>
```

Output:

```text
Hijau 90% (warna #3cb371 dengan alfa ~90%)
```

## Security and Privacy

Warna HEX dan HEXA pada dasarnya tidak menimbulkan risiko keamanan secara langsung. Namun, risiko dapat muncul ketika nilai warna berasal dari masukan pengguna dan dimasukkan ke dalam HTML atau CSS tanpa validasi.

1. **Validasi nilai warna.** Pastikan nilai warna mengikuti format yang benar, seperti `#` diikuti enam atau delapan digit heksadesimal.
2. **Hindari masukan CSS yang tidak tepercaya.** Jangan memasukkan teks dari pengguna secara langsung ke dalam atribut `style` tanpa proses validasi.
3. **Perhatikan kontras warna.** Kombinasi warna teks dan latar belakang harus memiliki kontras yang cukup agar mudah dibaca.
4. **Jangan hanya mengandalkan warna.** Informasi seperti status berhasil atau gagal sebaiknya juga disampaikan menggunakan teks atau ikon.
5. **Hindari penggunaan warna untuk menyamarkan informasi penting.** Transparansi tidak boleh digunakan untuk membuat informasi penting sulit terlihat atau dibaca.

---

## Technical Summary

- HEX menggunakan format `#rrggbb`.
- HEXA menggunakan format `#rrggbbaa`.
- RGB terdiri dari tiga komponen: merah, hijau, dan biru.
- Setiap komponen RGB memiliki rentang `00` hingga `ff`.
- Kanal alfa mengatur opasitas warna.
- Nilai alfa `00` berarti transparan penuh.
- Nilai alfa `ff` berarti buram penuh.
- HEX dan HEXA digunakan sebagai nilai warna pada properti CSS.

---

## Spesifications

| Spesifikasi | Keterangan |
|---|---|
| Format HEX | `#rrggbb` |
| Format HEXA | `#rrggbbaa` |
| Sistem bilangan | Heksadesimal (basis 16) |
| Komponen warna | RGB (Red, Green, Blue) |
| Kanal tambahan | Alfa (Alpha) |
| Rentang RGB | `00`–`ff` atau 0–255 |
| Rentang alfa | `00`–`ff` |
| Standar terkait | CSS Color Module Level 4 |

---

## Compability

| Teknologi/Platform | Kompatibilitas | Keterangan |
|---|---|---|
| HTML | Didukung | Digunakan melalui atribut `style` atau stylesheet CSS. |
| CSS | Didukung | Dapat digunakan pada properti yang menerima nilai warna. |
| JavaScript | Didukung | Nilai HEX dan HEXA dapat digunakan sebagai string untuk mengatur style elemen melalui DOM. |
| Google Chrome | Didukung | Mendukung format HEX dan HEXA. |
| Mozilla Firefox | Didukung | Mendukung format HEX dan HEXA. |
| Safari | Didukung | Mendukung format HEX dan HEXA. |
| Microsoft Edge | Didukung | Mendukung format HEX dan HEXA. |
| Browser mobile | Didukung | Didukung pada browser seluler modern. |

---

## Reference
W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com
