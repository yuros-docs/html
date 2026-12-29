---
date: 2026-12-29T20:14:00+07:00
title: "HTML Video"
group: "HTML"
sorts: 123
terms: "programing"
owner: Amelia Rizkitha Lathifah
description: "Documentation and paraphrased explanation of the HTML <video> element, attributes (controls, width, height, autoplay, muted, loop), supported formats (MP4, Ogg, WebM), and JavaScript DOM control with 5 custom code examples."
---

## General

Elemen **`<video>`** pada HTML digunakan untuk menampilkan dan memutar video secara langsung di dalam halaman web. Elemen ini mendukung berbagai kontrol pemutaran bawaan seperti *play*, *pause*, pengaturan *volume*, dan mode layar penuh (*fullscreen*).

Teks yang diletakkan di antara tag `<video>` dan `</video>` hanya akan muncul pada browser lama yang tidak mendukung elemen video HTML5. Selain itu, kita dapat menyertakan beberapa elemen `<source>` di dalamnya agar browser memilih format video pertama yang dikenali. HTML DOM juga menyediakan metode, properti, dan *event* sehingga pemutaran video dapat dikendalikan secara dinamis menggunakan JavaScript.

## Attribute

| Tag / Atribut | Deskripsi |
| :--- | :--- |
| `<video>` | Mendefinisikan sebuah pemutar video atau film di halaman web. |
| `<source>` | Menyediakan beberapa alternatif sumber file media agar browser memilih format yang didukung. |
| `<track>` | Mendefinisikan trek teks (seperti takarir/*subtitle* atau *caption*) pada pemutar media. |
| `controls` | Menampilkan kontrol pemutaran standar (putar, jeda, volume, layar penuh). |
| `width` & `height` | Menentukan lebar dan tinggi video. Disarankan untuk selalu diatur agar halaman tidak berkedip (*flicker*) saat video dimuat. |
| `autoplay` | Memutar video secara otomatis saat halaman selesai dimuat. |
| `muted` | Membisukan suara video (biasanya dipasangkan dengan `autoplay` agar diizinkan oleh browser modern). |
| `loop` | Memutar ulang video dari awal secara otomatis setiap kali durasinya berakhir. |

### Format Video yang Didukung HTML5

| Format Video | Ekstensi File | Media Type |
| :--- | :--- | :--- |
| MPEG-4 / MP4 | `.mp4` | `video/mp4` |
| Ogg | `.ogg` | `video/ogg` |
| WebM | `.webm` | `video/webm` |

## Example

Berikut adalah 5 contoh kode orisinal implementasi **HTML Video** di luar contoh bawaan W3Schools (*mov_bbb.mp4*, *Big Buck Bunny*, dan *movie.mp4*).

#### code snipet 1 — Pemutar Video Dasar dengan Multi-Sumber
Menampilkan video dengan kontrol standar, dimensi tetap, dan alternatif format MP4 serta WebM:
```html
<video width="480" height="270" controls>
  <source src="profil-kampus.mp4" type="video/mp4">
  <source src="profil-kampus.webm" type="video/webm">
  Browser Anda tidak mendukung pemutaran video HTML5.
</video>
```

#### code snipet 2 — Video Latar Otomatis (`autoplay` & `muted`)
Memutar video promosi secara otomatis dalam kondisi tanpa suara agar lolos kebijakan browser:
```html
<video width="640" height="360" autoplay muted>
  <source src="banner-promosi.mp4" type="video/mp4">
  Video tidak dapat ditampilkan di browser ini.
</video>
```

#### code snipet 3 — Video Berulang (`loop`) Tanpa Henti
Memutar ulang animasi panduan secara terus-menerus:
```html
<video width="320" height="240" controls loop muted>
  <source src="animasi-tutorial.mp4" type="video/mp4">
  <source src="animasi-tutorial.ogg" type="video/ogg">
  Pemutar video tidak didukung.
</video>
```

#### code snipet 4 — Menambahkan Takarir dengan `<track>`
Menyertakan file *subtitle* bahasa Indonesia pada pemutar video:
```html
<video width="500" height="280" controls>
  <source src="kuliah-umum.mp4" type="video/mp4">
  <track src="subtitle-id.vtt" kind="subtitles" srclang="id" label="Bahasa Indonesia">
  Browser tidak mendukung elemen video.
</video>
```

#### code snipet 5 — Kontrol Pemutaran Video dengan JavaScript DOM
Mengendalikan putar/jeda dan volume video menggunakan tombol kustom:
```html
<video id="videoMateri" width="400" height="225">
  <source src="demo-praktikum.mp4" type="video/mp4">
</video>
<div>
  <button onclick="aturPutar()">Putar / Jeda</button>
  <button onclick="bisukanSuara()">Bisukan</button>
</div>

<script>
  const vid = document.getElementById("videoMateri");
  function aturPutar() {
    if (vid.paused) vid.play();
    else vid.pause();
  }
  function bisukanSuara() {
    vid.muted = !vid.muted;
  }
</script>
```

## Security and Privacy

Pastikan file video berasal dari sumber yang tepercaya dan menggunakan protokol HTTPS saat dihosting secara eksternal. Hindari mengaktifkan `autoplay` dengan suara tanpa interaksi pengguna karena selain mengganggu pengalaman pengguna, sebagian besar browser modern juga memblokir perilaku tersebut secara otomatis.

## Technical Summary

- Gunakan elemen `<video>` bersama `<source>` untuk memastikan kompatibilitas lintas format (`mp4`, `webm`, `ogg`).
- Selalu tentukan atribut `width` dan `height` untuk mencegah pergeseran tata letak saat halaman dimuat.
- Gunakan atribut `autoplay muted` untuk pemutaran otomatis, `loop` untuk pengulangan, dan HTML DOM JavaScript untuk kontrol pemutar kustom.

## Spesifications

- **Bahasa / Standar:** HTML5 (W3C / WHATWG Living Standard)
- **Kategori:** HTML Media Elements (`<video>`, `<source>`, `<track>`)

## Compability

| Fitur / Format | Chrome / Edge / Firefox / Safari / Opera | Internet Explorer 11 |
| :--- | :--- | :--- |
| Elemen `<video>` & MP4 (`video/mp4`) | Didukung penuh | Didukung |
| WebM (`video/webm`) & Ogg (`video/ogg`) | Didukung penuh | Tidak Didukung |
| `<track>` (WebVTT subtitles) | Didukung penuh | Didukung sebagian |

## Reference

- W3Schools. (n.d.). *HTML Video*. W3Schools Online Web Tutorials. https://www.w3schools.com/html/html5_video.asp
- MDN Web Docs. (n.d.). *`<video>`: The Video Embed element*. Mozilla. https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video
