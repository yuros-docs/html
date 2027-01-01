---
date: 2026-12-26T04:33:00+07:00
title: "HTML Audio"
group: "html"
sorts: 119
terms: "Markup / Web Technology"
owner: Noya Shafana Meshia Ave
description: "Documentation on audio playback using HTML, covering controls, source, loop, autoplay, and muted, as well as audio control via JavaScript play() and pause()."
---

## General

Penerapan elemen `<audio>` untuk menyematkan dan memutar file audio pada halaman web. Materi ini mencakup penggunaan kontrol pemutar, pengulangan audio, pemutaran otomatis, pengaturan suara, dukungan berbagai format audio, serta pengendalian pemutaran menggunakan JavaScript.

## Attribute

- `<audio>`: Elemen HTML untuk menyematkan pemutar audio.
- `controls`: Menampilkan kontrol pemutar audio seperti play, pause, dan volume.
- `loop`: Memutar audio secara berulang setelah selesai.
- `autoplay`: Memulai pemutaran audio secara otomatis jika diizinkan browser.
- `muted`: Memulai audio dalam keadaan tanpa suara.
- `<source>`: Menentukan sumber file audio.
- `src`: Menentukan lokasi file audio.
- `type`: Menentukan jenis MIME atau format audio.
- `play()`: Memulai pemutaran audio melalui JavaScript.
- `pause()`: Menghentikan sementara pemutaran audio melalui JavaScript.

## Example

Latihan 1–5 pada bagian HTML Audio.

### Code Snippet 1 — Pemutar Audio Dasar

```html
<audio controls>
  <source src="musik.mp3" type="audio/mpeg">
  Browser Anda tidak mendukung audio.
</audio>
```

**Output:**

```text
+------------------------------------------+
| ▶  ━━━━━━━━━━━━━━━━━━━  🔊  ⋮            |
+------------------------------------------+
```

Menampilkan kontrol pemutar audio untuk memutar, menjeda, dan mengatur volume. File `musik.mp3` harus tersedia pada lokasi yang ditentukan.

### Code Snippet 2 — Audio Berulang

```html
<audio controls loop>
  <source src="musik.mp3" type="audio/mpeg">
  Browser Anda tidak mendukung audio.
</audio>
```

**Output:**

```text
+------------------------------------------+
| ▶  ━━━━━━━━━━━━━━━━━━━  🔊  ⋮            |
+------------------------------------------+

Audio diputar kembali setelah selesai.
```

Atribut `loop` membuat audio diputar kembali secara otomatis setelah mencapai akhir.

### Code Snippet 3 — Autoplay dan Muted

```html
<audio controls autoplay muted>
  <source src="musik.mp3" type="audio/mpeg">
  Browser Anda tidak mendukung audio.
</audio>
```

**Output:**

```text
+------------------------------------------+
| ▶  ━━━━━━━━━━━━━━━━━━━  🔇  ⋮            |
+------------------------------------------+

Audio mulai diputar otomatis dalam keadaan senyap,
jika diizinkan oleh browser.
```

Atribut `autoplay` meminta browser memulai audio secara otomatis, sedangkan `muted` membuat audio dimulai tanpa suara.

### Code Snippet 4 — Mendukung Berbagai Format Audio

```html
<audio controls>
  <source src="musik.ogg" type="audio/ogg">
  <source src="musik.mp3" type="audio/mpeg">
  Browser Anda tidak mendukung audio.
</audio>
```

**Output:**

```text
+------------------------------------------+
| ▶  ━━━━━━━━━━━━━━━━━━━  🔊  ⋮            |
+------------------------------------------+

Browser mencoba memutar format audio
yang didukung dari daftar sumber.
```

Browser mengevaluasi elemen `<source>` secara berurutan dan mencoba menggunakan sumber pertama yang dapat diputar.

### Code Snippet 5 — Kontrol Audio dengan JavaScript

```html
<audio id="lagu" src="musik.mp3"></audio>

<button onclick="document.getElementById('lagu').play()">
  Putar
</button>

<button onclick="document.getElementById('lagu').pause()">
  Jeda
</button>
```

**Output:**

```text
[Putar]  [Jeda]

Putar : Memulai pemutaran audio.
Jeda  : Menghentikan sementara pemutaran audio.
```

JavaScript digunakan untuk mengendalikan pemutaran audio melalui metode `play()` dan `pause()` berdasarkan tombol yang diklik pengguna.

## Security and Privacy

- Browser modern umumnya membatasi autoplay audio yang memiliki suara untuk menghindari pemutaran tanpa interaksi pengguna.
- Atribut `muted` dapat membantu memenuhi kebijakan autoplay browser, tetapi tidak menjamin pemutaran otomatis di semua kondisi.
- Gunakan file audio dari sumber yang tepercaya dan memiliki izin penggunaan.
- Hindari memuat file audio dari alamat yang tidak dikenal atau mencurigakan.
- Pastikan pengguna tetap memiliki kontrol untuk memutar dan menjeda audio.
- Metode `play()` dapat menghasilkan Promise yang ditolak apabila browser tidak mengizinkan pemutaran.

## Technical Summary

- Elemen `<audio>` digunakan untuk menyematkan pemutar audio pada halaman HTML.
- Atribut `controls` menampilkan kontrol pemutar yang dapat digunakan pengguna.
- Atribut `loop` mengulang pemutaran audio setelah selesai.
- Atribut `autoplay` meminta browser memulai audio secara otomatis.
- Atribut `muted` mengatur audio agar tidak mengeluarkan suara.
- Elemen `<source>` memungkinkan penggunaan beberapa sumber audio dengan format berbeda.
- Browser memilih sumber audio berdasarkan dukungan format dan codec.
- Metode `play()` digunakan untuk memulai pemutaran audio melalui JavaScript.
- Metode `pause()` digunakan untuk menjeda pemutaran audio.

## Specifications

- Standar: HTML Living Standard (HTML5).
- Elemen utama: `<audio>` dan `<source>`.
- Format audio: MP3, OGG, dan format lain yang didukung browser.
- Pengaturan pemutaran: Controls, loop, autoplay, dan muted.
- Pengendalian melalui JavaScript: `play()` dan `pause()`.
- Jenis MIME:
  - MP3: `audio/mpeg`
  - OGG: `audio/ogg`

## Compatibility

| Teknologi/Versi | Status | Catatan |
|---|---|---|
| HTML5 | Kompatibel | Mendukung elemen audio dan source. |
| Google Chrome | Kompatibel | Mendukung pemutar audio HTML5. |
| Mozilla Firefox | Kompatibel | Mendukung pemutar audio HTML5. |
| Microsoft Edge | Kompatibel | Mendukung pemutar audio HTML5. |
| Safari | Kompatibel | Mendukung pemutar audio HTML5. |

**Catatan:** Dukungan format dan codec audio dapat berbeda antarbrowser. File `musik.mp3` atau `musik.ogg` harus tersedia pada lokasi yang sesuai. Kebijakan autoplay juga bergantung pada browser dan interaksi pengguna.

## Reference

- MDN Web Docs. (n.d.). *<audio>: The Embed Audio element*. https://developer.mozilla.org/en-US/docs/Web/HTML/Element/audio

- W3Schools. (n.d.). *HTML audio challenges*. https://www.w3schools.com/html/html_challenges_audio.asp
