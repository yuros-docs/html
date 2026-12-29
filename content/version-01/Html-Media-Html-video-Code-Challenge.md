---
date: 2026-12-29T09:20:00+07:00
title: "HTML Video Code Challenge"
group: "HTML Media"
sorts: 124
terms: "programming"
owner: Safarah Nadia Shifa
description: "Code challenges demonstrating how to embed, control, configure fallback sources, and add subtitles to HTML5 video elements."
---

## General
Elemen `<video>` pada HTML5 memudahkan kita menyematkan file video langsung ke halaman web tanpa perlu plugin pihak ketiga. Dalam tantangan kode ini, fokus utamanya adalah mengatur dimensi pemutar, menampilkan tombol kontrol bawaan, menyediakan format video cadangan dengan `<source>`, serta menyertakan teks fallback untuk browser lama.

## Attribute
- **`controls`**: Menampilkan tombol putar, jeda, pengatur volume, dan layar penuh.
- **`width` / `height`**: Menentukan dimensi tampilan pemutar video.
- **`autoplay` & `muted`**: Mengatur video agar langsung diputar (biasanya wajib disertai `muted` agar diizinkan browser).
- **`loop`**: Memutar ulang video secara otomatis saat selesai.
- **`poster`**: Menampilkan gambar pratinjau sebelum video ditekan putar.

## Example

### code snipet 1
Tantangan 1: Pemutar video dasar dengan kontrol dan ukuran.
```html
<video width="400" controls>
  <source src="video.mp4" type="video/mp4">
  Browser Anda tidak mendukung tag video.
</video>
```

### code snipet 2
Tantangan 2: Menyediakan dua format sumber video (MP4 dan WebM).
```html
<video width="480" height="270" controls>
  <source src="klip.mp4" type="video/mp4">
  <source src="klip.webm" type="video/webm">
  Browser tidak mendukung pemutaran video HTML5.
</video>
```

### code snipet 3
Tantangan 3: Video otomatis diputar dalam keadaan bisu (`autoplay muted`).
```html
<video width="320" autoplay muted loop>
  <source src="animasi.mp4" type="video/mp4">
</video>
```

### code snipet 4
Tantangan 4: Menambahkan gambar thumbnail awal dengan `poster`.
```html
<video width="400" controls poster="thumbnail.jpg">
  <source src="materi.mp4" type="video/mp4">
</video>
```

### code snipet 5
Tantangan 5: Menambahkan subtitle menggunakan elemen `<track>`.
```html
<video width="480" controls>
  <source src="tutorial.mp4" type="video/mp4">
  <track src="subtitles_id.vtt" kind="subtitles" srclang="id" label="Indonesia" default>
</video>
```

## Security and Privacy
Jika video dimuat dari server eksternal, pastikan menggunakan HTTPS untuk menghindari peringatan *mixed content*. Selain itu, gunakan atribut `preload="metadata"` atau `preload="none"` jika halaman memiliki banyak video agar tidak membebani kuota data pengunjung.

## Technical Summary
Format MP4 (codec H.264) memiliki kompatibilitas paling luas di hampir semua browser dan perangkat seluler. WebM menjadi alternatif yang sangat baik karena ukurannya cenderung lebih hemat untuk kualitas visual serupa.

## Spesifications
- **Standar**: HTML5 Media Elements
- **Format umum**: MP4 (`video/mp4`), WebM (`video/webm`), Ogg (`video/ogg`)
- **Format subtitle**: WebVTT (`.vtt`)

## Compability

| Browser | MP4 | WebM | Ogg |
| --- | --- | --- | --- |
| Chrome | Didukung | Didukung | Didukung |
| Firefox | Didukung | Didukung | Didukung |
| Edge | Didukung | Didukung | Didukung |
| Safari | Didukung | Didukung (14.1+) | Terbatas |

## Reference
- MDN Web Docs. (n.d.). *<video>: The video embed element*. Retrieved December 28, 2026, from https://developer.mozilla.org/en-US/docs/Web/HTML/Element/video
- W3Schools. (n.d.). *HTML video*. Retrieved December 28, 2026, from https://www.w3schools.com/html/html5_video.asp
