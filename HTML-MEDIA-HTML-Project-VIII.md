| **date**       | 2026-12-28 09:08:00 +0700                                                                                      |
|----------------|----------------------------------------------------------------------------------------------------------------| 
| **title**      | HTML Media - HTML Project VIII                                                                                 |
| **group**      | HTML Media                                                                                                     |
| **sorts**      | 121                                                                                                            |
| **terms**      | programming                                                                                                    |
| **owner**      | Kayla Muthmainnah                                                                                              |
| **description**| Translation and documentation of HTML Multimedia projects (video, audio, YouTube embeds) based on HTML Content |

## General
HTML Multimedia memungkinkan penyematan berbagai format media seperti audio, video, gambar, dan animasi langsung ke dalam halaman web. Pada proyek multimedia (HTML Project VIII), Anda menggabungkan elemen <video>, <audio>, dan <iframe> (untuk video YouTube) beserta kontrol pemutaran dan teks cadangan (fallback).

## Attribute

| Elemen / Atribut | Deskripsi                                                              |
|------------------|------------------------------------------------------------------------|
| <video>          | Menyematkan konten video ke dalam dokumen HTML                         |
| <audio>          | Menyematkan konten suara/audio ke dalam dokumen HTML                   |
| <source>         | Menentukan beberapa sumber file media cadangan untuk browser           |
| controls         | Menampilkan tombol kontrol pemutaran (play, pause, volume)             |
| autoplay / muted | Memutar media otomatis (umumnya harus disertai muted di browser modern)|
| <iframe>         | Menyematkan halaman/video eksternal seperti YouTube                    |

## Example

### code snipet 1

Menyematkan video HTML5 dengan kontrol pemutaran:

<video width="320" height="240" controls>
  <source src="movie.mp4" type="video/mp4">
  Browser Anda tidak mendukung tag video.
</video>

### code snipet 2

Video putar otomatis dalam keadaan dibisukan (muted):

<video width="320" height="240" autoplay muted>
  <source src="movie.mp4" type="video/mp4">
</video>

### code snipet 3

Menyematkan audio HTML5 dengan <audio>:

<audio controls>
  <source src="horse.mp3" type="audio/mpeg">
  Browser Anda tidak mendukung elemen audio.
</audio>

### code snipet 4

Menyematkan video YouTube menggunakan <iframe>:

<iframe width="420" height="315"
  src="[https://www.youtube.com/embed/tgbNymZ7vqY](https://www.youtube.com/embed/tgbNymZ7vqY)">
</iframe>

### code snipet 5

Struktur ringkas halaman proyek multimedia HTML:

<!DOCTYPE html>
<html>
<body>
  <h1>Proyek Multimedia</h1>
  <video width="400" controls><source src="demo.mp4" type="video/mp4"></video>
  <audio controls><source src="sound.mp3" type="audio/mpeg"></audio>
</body>
</html>

## Security and Privacy
Saat menyematkan konten eksternal lewat <iframe>, batasi izinnya dengan atribut sandbox dan atur informasi rujukan dengan referrerpolicy. Untuk YouTube, pertimbangkan domain youtube-nocookie.com demi privasi pengguna.

## Technical Summary
- Format video yang paling luas didukung oleh HTML5 adalah MP4 (video/mp4), sedangkan untuk audio adalah MP3 (audio/mpeg).
- Teks di antara tag pembuka dan penutup <video>/<audio> hanya ditampilkan jika browser tidak mendukung elemen tersebut.

## Spesifications
- Bahasa: HTML5
- Kategori: Multimedia

## Compability

| Teknologi / Browser           | Status Kompatibilitas	| Keterangan                    |
|-------------------------------|-----------------------|-------------------------------|
| Chrome, Edge, Firefox, Safari | Kompatibel penuh      | Mendukung MP4 (H.264) dan MP3 |

## Reference
W3Schools. (2026). HTML Multimedia. W3Schools. https://www.w3schools.com/html/html_media.asp