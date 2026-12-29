---
date: 2026-12-29T09:00:00+07:00
title: "HTML Media"
group: "html"
sorts: 120
terms: "programing"
owner:
  - "Andini Aida Ramadhani"
description: "An introduction to multimedia elements in HTML5, standard web video and audio formats, and embedding media natively using <video> and <audio> tags."
---

## General

**Multimedia** di internet mencakup berbagai format konten visual dan suara seperti gambar, musik, audio, video, dan animasi. Jika pada era web lama pemutaran video membutuhkan *plugin* eksternal (seperti Flash), standar **HTML5** mendukung pemutaran video dan audio secara langsung (*native*) menggunakan tag **`<video>`** dan **`<audio>`**.

Berikut adalah contoh struktur dasar elemen `<video>` dan `<audio>` di HTML5:

```html
<video width="320" height="240" controls>
  <source src="movie.mp4" type="video/mp4">
</video>

<audio controls>
  <source src="horse.mp3" type="audio/mpeg">
</audio>
```

## Attribute

Format file standar dan atribut utama elemen multimedia HTML5 meliputi:

1. **Format Video Standar HTML:** Hanya **MP4**, **WebM**, dan **Ogg** yang didukung secara resmi oleh standar HTML modern.
2. **Format Audio Standar HTML:** Format yang didukung secara luas adalah **MP3**, **WAV**, dan **Ogg** (dengan MP3 sebagai format terpopuler).
3. **Atribut Kontrol & Pemutaran:** `controls` (menampilkan tombol kontrol pemutar), `autoplay` (putar otomatis), `muted` (bisukan suara), `loop` (putar berulang), dan `poster` (gambar pratinjau video).

## Example

Berikut adalah lima contoh penerapan elemen multimedia HTML beserta hasil tampilannya:

### code snipet 1

```html
<video width="320" height="240" controls>
  <source src="movie.mp4" type="video/mp4">
  Browser Anda tidak mendukung tag video.
</video>
```

**Output:**
```text
(Menampilkan kotak pemutar video berukuran 320x240 piksel lengkap dengan tombol kontrol putar dan suara)
```

### code snipet 2

```html
<audio controls>
  <source src="musik.mp3" type="audio/mpeg">
  Browser Anda tidak mendukung elemen audio.
</audio>
```

**Output:**
```text
(Menampilkan bilah pemutar audio standar browser dengan tombol Play/Pause dan pengatur waktu)
```

### code snipet 3

```html
<video width="400" controls>
  <source src="presentasi.mp4" type="video/mp4">
  <source src="presentasi.ogg" type="video/ogg">
  Format video tidak didukung.
</video>
```

**Output:**
```text
(Browser memuat video presentasi.mp4, atau beralih ke presentasi.ogg jika MP4 tidak didukung)
```

### code snipet 4

```html
<video width="300" autoplay muted loop>
  <source src="animasi-banner.mp4" type="video/mp4">
</video>
```

**Output:**
```text
(Video animasi langsung berputar berulang kali secara otomatis tanpa suara saat halaman dimuat)
```

### code snipet 5

```html
<video width="320" height="240" controls poster="sampul-video.jpg">
  <source src="tutorial.mp4" type="video/mp4">
</video>
```

**Output:**
```text
(Menampilkan gambar "sampul-video.jpg" sebagai thumbnail pemutar video sebelum tombol Play diklik)
```

## Security and Privacy

Pastikan seluruh sumber file media (`src`) pada situs HTTPS juga dimuat melalui protokol aman **HTTPS** untuk mencegah pemblokiran *Mixed Content*. Browser modern juga memblokir fitur `autoplay` bersuara tanpa interaksi pengguna terlebih dahulu.

## Technical Summary

Elemen `<video>` dan `<audio>` mengimplementasikan antarmuka **`HTMLMediaElement`** dan melakukan *streaming* data secara bertahap menggunakan permintaan HTTP *Byte-Range Requests* (`Accept-Ranges: bytes`) serta memanfaatkan akselerasi perangkat keras GPU untuk dekoding codec video/audio.

## Spesifications

* **Standar Spesifikasi:** HTML Living Standard (WHATWG) — Embedded Content (`video`, `audio`, `source`, `track`)
* **Antarmuka DOM:** `HTMLMediaElement`, `HTMLVideoElement`, dan `HTMLAudioElement`
* **MIME Types Resmi:** `video/mp4`, `video/webm`, `video/ogg`, `audio/mpeg`, `audio/wav`, `audio/ogg`

## Compability

| Format Media / Codec | Google Chrome | Mozilla Firefox | Apple Safari | Microsoft Edge |
| :--- | :--- | :--- | :--- | :--- |
| **MP4 (`video/mp4` - H.264)** | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh |
| **WebM (`video/webm` - VP8/VP9)** | Didukung Penuh | Didukung Penuh | Didukung (Safari 14.1+) | Didukung Penuh |
| **Ogg Video (`video/ogg`)** | Didukung Penuh | Didukung Penuh | Tidak Didukung | Didukung Penuh |
| **MP3 (`audio/mpeg`)** | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh |
| **WAV (`audio/wav`)** | Didukung Penuh | Didukung Penuh | Didukung Penuh | Didukung Penuh |

## Reference

- Refsnes Data. (2024). *HTML Media*. W3Schools. https://w3schools.com
- WHATWG. (2024). *The video and audio elements — HTML Living Standard*. Web Hypertext Application Technology Working Group. https://whatwg.org
