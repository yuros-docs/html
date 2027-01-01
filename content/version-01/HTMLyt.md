---
date: 2026-12-28T09:00:00+07:00
title: "HTML Youtube"
group: "HTML"
sorts: "125"
terms: "html media"
owner: "Divania-Choirunnisa"
description: "explains how to embed YouTube videos in HTML using the `<iframe>` element and its related attributes."
---

## General
### Menambahkan Video Youtube ke halaman web
Langkah-langkah: 
- Unggah video ke youtube
- salin ID yang tersedia
- tambahkan elemen `iframe` pada halaman web.
- biarkan atribut `src` mengarah ke URL vidio (dengan ID nya)
- atur ukuran pemutar dengan `width` dan `height`
- tambahkan parameter jika diperlukan.
```
<iframe width="420" height="315"
src="https://www.youtube.com/embed/tgbNymZ7vqY">
</iframe>
```
### Cara Mendapatkan ID Video Youtube
Buka vidio youtube, klik kanan pada vidio, lalu pilih "Stats for nerds". Nilai pertama yang muncul merupakan ID vidio.

### Pemutaran Otomatis dan Tanpa Suara di Youtube
Mengatur vidio agar diputar otomatis ketika halaman web dibuka. Parameter `autoplay=1` mengaktifkan pemutaran otomatis, `mute=1` agar vidio diputar tanpa suara. 
```
<iframe width="420" height="315"
src="https://www.youtube.com/embed/tgbNymZ7vqY?autoplay=1&mute=1">
</iframe>
```
### Youtube Playlist
Memutar beberapa video secara berurutan menggunakan daftar ID video yang dipisahkan dengan tanda koma.

### Youtube Loop
Tambahkan  `playlist=videoID` and `loop=1` agar vidio diputar tanpa henti.

`loop=0 (default)` vidio hanya diputar sekali.

`loop=1` diputar berulang kali tanpa henti. Contoh:
```
<iframe width="420" height="315"
src="https://www.youtube.com/embed/tgbNymZ7vqY?playlist=tgbNymZ7vqY&loop=1">
</iframe>
```
### Kontrol Pemutar Video Youtube
`controls=0` kontrol pemutar tidak ditampilkan.

`controls=1` kontrol pemutar ditampilkan. Contoh:
```
<iframe width="420" height="315"
src="https://www.youtube.com/embed/tgbNymZ7vqY?controls=0">
</iframe>
```

## Attribute
- `src`: Menentukan URL video YouTube yang akan ditampilkan.
- `width`: Menentukan lebar pemutar video.
- `height`: Menentukan tinggi pemutar video.
- `autoplay`: Mengatur pemutaran video secara otomatis.
- `mute`: Mengatur video agar diputar tanpa suara.
- `playlist`: Menentukan daftar ID video yang akan diputar.
- `loop`: Mengatur pemutaran video secara berulang.
- `controls`: Mengatur tampilan kontrol pada pemutar video.
## Example
Berikut contoh-contohnya:
###  code snipet 1 - Menambahkan Video Youtube ke halaman web
```
<iframe width="420" height="315"
src="https://www.youtube.com/embed/UO40CROuitg">
</iframe>
```
###  code snipet 2 - Pemutaran Otomatis dan Tanpa Suara
```
<iframe width="420" height="315"
src="https://www.youtube.com/embed/UO40CROuitg">
</iframe>
```

###  code snipet 3 -  Youtube loop=1
```
<iframe width="420" height="315"
src="https://www.youtube.com/embed/UO40CROuitgloop=1">
</iframe>
```

###  code snipet 4 - Youtube loop=0
```
<iframe width="420" height="315"
src="https://www.youtube.com/embed/UO40CROuitgloop=1">
</iframe>
```

###  code snipet 5 - Pemutaran otomatis dan tanpa suara
```
<iframe width="420" height="315"
src="https://www.youtube.com/embed/xWNIrOTJ6VA">
</iframe>
```

## Security and Privacy
Tidak dibahas secara khusus pada halaman ini.

## Technical Summary
Halaman W3Schools ini menjelaskan penggunaan video YouTube pada halaman web melalui elemen `<iframe>` dan pengaturan pemutar video menggunakan parameter URL, seperti autoplay, mute, playlist, loop, dan controls.

## Spesifications
- Elemen HTML: `<iframe>` untuk menyematkan video YouTube.
- Atribut ukuran: `width` dan `height` untuk mengatur dimensi pemutar.
- URL Embed: Menggunakan format https://www.youtube.com/embed/VIDEO_ID.
- Parameter URL: autoplay, mute, playlist, loop, dan controls untuk mengatur pemutaran video.

## Compability

| **Aspek** | **Kompatibilitas** |
|---------- |------------------- |
| `<iframe>`| Dapat digunakan dalam HTML untuk menyematkan video YouTube pada halaman web. |
| `width` dan `height`| Dapat digunakan untuk mengatur ukuran pemutar video. |
| `autoplay`| Didukung melalui parameter URL untuk mengatur pemutaran video secara otomatis. |
| `mute`| Didukung melalui parameter URL untuk mengatur video agar diputar tanpa suara. |
| `playlist`| Dapat digunakan untuk menentukan daftar video yang akan diputar. |
| `loop`| Didukung melalui parameter URL untuk mengatur pemutaran video secara berulang. |
| `controls`| Didukung melalui parameter URL untuk menampilkan atau menyembunyikan kontrol pemutar video. |

## Reference
W3Schools.(n.d.). *HTML Youtube*. https://www.w3schools.com/html/html_youtube.asp



