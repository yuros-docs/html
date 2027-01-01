---
date: 2026-12-29 09:18:00 +0700
title: "HTML Security"
group: "HTML"
sorts: 141
terms: "programing"
owner: Ayu Kamila
description: "Understanding HTML security features for protecting web pages, managing user input, and controlling access to content."
---

## General
HTML Security merupakan pembahasan mengenai penggunaan fitur HTML untuk membantu meningkatkan keamanan sebuah halaman web. Sebagian besar keamanan website ditangani oleh server, tetapi HTML juga menyediakan beberapa fitur sederhana yang dapat digunakan untuk mengurangi risiko keamanan.
Fitur tersebut meliputi penggunaan HTTPS, penanganan teks yang dimasukkan pengguna, pengaturan tautan ke situs lain, pembatasan aktivitas iframe, Content Security Policy, serta pengelolaan formulir dan kata sandi. Penggunaan fitur-fitur ini membantu browser mengatur bagaimana halaman web memuat konten dan berinteraksi dengan data pengguna.

### Use HTTPS
HTTPS merupakan protokol komunikasi yang mengenkripsi pertukaran data antara server dan browser. Ketika halaman menggunakan alamat yang diawali https://, data yang dikirimkan akan dilindungi sehingga pihak lain tidak dapat dengan mudah membaca atau mengubahnya selama proses pengiriman.
Berbeda dengan HTTPS, HTTP mengirimkan data dalam bentuk teks biasa. Oleh karena itu, penggunaan HTTPS lebih disarankan untuk halaman web. Alamat HTTPS juga sebaiknya digunakan pada tautan, gambar, dan script yang dimuat oleh halaman.
Jika halaman HTTPS memuat file melalui HTTP, browser dapat memblokir file tersebut atau menampilkan peringatan karena adanya konten yang tidak aman.

**Contoh:**
```
<a href="https://example.com">Visit Website</a>
```

**Output:**
Tautan bertuliskan Visit Website yang mengarah ke alamat HTTPS.

Kode tersebut menggunakan protokol HTTPS pada atribut href. Dengan demikian, tautan mengarah ke halaman yang menggunakan koneksi terenkripsi.

### Show User Text Safely
Teks yang dimasukkan oleh pengguna tidak boleh langsung dianggap sebagai konten yang aman. Jika teks tersebut ditampilkan menggunakan innerHTML, browser akan membacanya sebagai kode HTML. Hal ini dapat menyebabkan elemen HTML atau script yang dimasukkan pengguna ikut diproses oleh browser.

Untuk menampilkan teks pengguna secara lebih aman, gunakan textContent. Properti ini menampilkan isi sebagai teks biasa sehingga tag HTML tidak diproses sebagai elemen halaman.

**Contoh:**
```
<input type="text" id="name" value="<b>Maria</b>">
<button onclick="show()">Show</button>

<p>With innerHTML:</p>
<p id="html"></p>

<p>With textContent:</p>
<p id="text"></p>

<script>
function show() {
  const name = document.getElementById("name").value;

  document.getElementById("html").innerHTML = name;
  document.getElementById("text").textContent = name;
}
</script>
``` 

**Output:**
```
- Dengan innerHTML: Maria ditampilkan dalam format tebal.
- Dengan textContent: <b>Maria</b> ditampilkan sebagai teks biasa.
  
Pada contoh tersebut, innerHTML membaca tag <b><b> sebagai elemen HTML sehingga tulisan menjadi tebal.
Sementara itu, textContent menampilkan tag tersebut sebagai teks biasa dan tidak menjalankannya sebagai kode HTML.
```

### Links to Other Sites
Tautan HTML dapat menggunakan atribut target="_blank" untuk membuka halaman tujuan pada tab browser baru. Namun, tautan yang membuka situs lain sebaiknya dilengkapi dengan atribut rel="noopener".

Atribut noopener membantu mencegah halaman yang dibuka mengendalikan halaman asal melalui properti window.opener. Penggunaan ini merupakan praktik yang baik, terutama untuk menjaga hubungan antara halaman yang saling terhubung.

**Contoh:**
```
<a href="https://example.com"
   target="_blank"
   rel="noopener">
   Visit example.com
</a>
```

**Output:**
Tautan Visit example.com yang membuka halaman tujuan pada tab baru.

Pada contoh tersebut, target="_blank" digunakan untuk membuka tautan pada tab baru, sedangkan rel="noopener" membatasi kemampuan halaman tujuan untuk mengendalikan halaman asal.

### Sandbox Iframes
iframe merupakan elemen HTML yang digunakan untuk menampilkan halaman lain di dalam halaman web. Untuk membatasi aktivitas halaman yang dimuat melalui iframe, HTML menyediakan atribut sandbox.
Atribut sandbox dapat membatasi kemampuan halaman di dalam iframe, seperti menjalankan script, mengirimkan formulir, dan membuka pop-up. Pembatasan ini berguna ketika halaman web menampilkan konten dari sumber yang tidak dikendalikan sendiri.

**Contoh:**
```
<iframe sandbox
  srcdoc="<p>No script</p>
  <script>
    document.getElementById('msg').innerHTML = 'The script ran';
  </script>">
</iframe>
``` 

Pada contoh tersebut, atribut sandbox digunakan untuk membatasi aktivitas halaman di dalam iframe. Halaman yang dimuat tidak dapat menjalankan script secara bebas karena pembatasan tersebut.
W3Schools juga menunjukkan perbedaan antara iframe biasa dan iframe yang menggunakan sandbox. Pada iframe biasa, script dapat berjalan, sedangkan pada iframe dengan sandbox, script tidak dijalankan.

### Content Security Policy
Content Security Policy (CSP) merupakan kebijakan keamanan yang digunakan untuk menentukan script mana yang diperbolehkan berjalan pada sebuah halaman web. CSP dapat ditambahkan menggunakan elemen <meta> di bagian <head> dokumen HTML.
Salah satu pengaturan yang ditampilkan W3Schools adalah script-src 'self'. Pengaturan tersebut berarti browser hanya mengizinkan file script yang berasal dari situs sendiri. Script yang ditulis langsung di dalam halaman akan diblokir oleh kebijakan tersebut.

**Contoh:**
```
<head>
  <meta http-equiv="Content-Security-Policy"
        content="script-src 'self'">
</head>

<body>
  <p id="msg">The script did not run.</p>

  <script>
    document.getElementById("msg").innerHTML =
      "The script ran.";
  </script>
</body>
```

**Output:**
```
The script did not run.
```
Pada contoh tersebut, CSP membatasi script yang dapat dijalankan. Karena kebijakan hanya mengizinkan script dari sumber sendiri, script yang ditulis langsung di dalam halaman akan diblokir.

### Forms and Passwords
Formulir yang digunakan untuk mengumpulkan kata sandi memerlukan pengaturan keamanan yang tepat. W3Schools menjelaskan beberapa hal yang perlu diperhatikan, yaitu menggunakan type="password" agar karakter kata sandi disembunyikan saat diketik, menggunakan method="post" agar kata sandi tidak ditampilkan pada address bar, serta mengirimkan formulir hanya ke halaman yang menggunakan HTTPS.

**Contoh:**
```
<form action="/login" method="post">
  <label for="pwd">Password:</label>
  <input type="password" id="pwd" name="pwd">
  <input type="submit" value="Log in">
</form>
```

**Output:**
Formulir yang menampilkan kolom Password dan tombol Log in. Karakter yang diketik pada kolom password akan disembunyikan.
Pada contoh tersebut, type="password" menyembunyikan karakter yang dimasukkan pengguna. Atribut method="post" mengirimkan data melalui metode POST, sedangkan action="/login" menentukan alamat tujuan pengiriman formulir.
Pemeriksaan HTML seperti atribut required dapat membantu pengguna mengisi formulir dengan benar. Namun, pemeriksaan tersebut tidak cukup untuk melindungi website. Server tetap harus memeriksa kembali data yang diterima.

### Summary
Keamanan HTML dapat ditingkatkan melalui beberapa fitur, seperti HTTPS, textContent, rel="noopener", atribut sandbox, Content Security Policy, dan pengaturan formulir. Fitur-fitur tersebut membantu mengurangi risiko dari konten yang tidak aman, tetapi keamanan website secara keseluruhan tetap membutuhkan pemeriksaan dan perlindungan pada sisi server.

## Attribute
- https:// : Protokol untuk komunikasi terenkripsi antara browser dan server.
- textContent: Menampilkan isi sebagai teks biasa.
- innerHTML: Membaca atau mengubah isi elemen sebagai HTML.
- target="_blank": Membuka tautan pada tab baru.
- rel="noopener": Mencegah halaman tujuan mengendalikan halaman asal melalui window.opener.
- sandbox: Membatasi aktivitas halaman yang dimuat melalui iframe.
- srcdoc: Menentukan isi dokumen HTML di dalam iframe.
- Content-Security-Policy: Mengatur sumber konten yang diperbolehkan berjalan.
- http-equiv: Menentukan informasi HTTP header melalui elemen meta.
- script-src: Menentukan sumber script yang diizinkan.
- type="password": Menyembunyikan karakter yang dimasukkan pada kolom kata sandi.
- method="post": Mengirim data formulir menggunakan metode POST.
- action: Menentukan alamat tujuan pengiriman formulir.
- required: Menentukan bahwa input harus diisi sebelum formulir dikirimkan.

## Example
###  code snipet 1: Menggunakan HTTPS pada Tautan
```
<a href="https://example.com">Visit Website</a>
```
**Output:** Tautan Visit Website yang mengarah ke halaman dengan protokol HTTPS.
**Penjelasan:** Atribut href menggunakan alamat HTTPS untuk mengarahkan pengguna ke halaman yang menggunakan koneksi terenkripsi.

###  code snipet 2: Menampilkan Teks dengan textContent
```
<input type="text" id="name" value="<b>Maria</b>">
<button onclick="show()">Show</button>
<p id="result"></p>

<script>
function show() {
  const name = document.getElementById("name").value;
  document.getElementById("result").textContent = name;
}
</script>
```
**Output:** 
```
<b>Maria</b>
```
**Penjelasan:** Properti textContent menampilkan isi input sebagai teks biasa. Tag HTML tidak diproses sebagai elemen sehingga lebih aman untuk menampilkan teks dari pengguna.

###  code snipet 3: Menggunakan rel="noopener"
```
<a href="https://example.com"
   target="_blank"
   rel="noopener">
   Visit example.com
</a>
```
**Output:** Tautan Visit example.com yang terbuka pada tab baru.
**Penjelasan:** Atribut target="_blank" membuka halaman pada tab baru, sedangkan rel="noopener" membantu mencegah halaman tujuan mengendalikan halaman asal.

###  code snipet 4: Menggunakan Sandbox pada Iframe
```
<iframe sandbox
  srcdoc="<p>No script</p>
  <script>
    document.getElementById('msg').innerHTML = 'The script ran';
  </script>">
</iframe>
```
**Output:** 
```
No script
```
**Penjelasan:** Atribut sandbox membatasi aktivitas di dalam iframe. Pada contoh ini, script yang terdapat pada dokumen iframe tidak dijalankan.

###  code snipet 5:Membuat Form Password
```
<form action="/login" method="post">
  <label for="pwd">Password:</label>
  <input type="password" id="pwd" name="pwd">
  <input type="submit" value="Log in">
</form>
```
**Output:** Formulir dengan kolom Password dan tombol Log in. Karakter yang diketik pada kolom password tidak ditampilkan secara langsung.
**Penjelasan:** Atribut type="password" menyembunyikan karakter yang dimasukkan. Atribut method="post" digunakan untuk mengirim data melalui metode POST, sedangkan action menentukan tujuan pengiriman formulir.

## Security and Privacy
Keamanan HTML berfokus pada perlindungan halaman web dan pengelolaan data pengguna. Penggunaan HTTPS membantu melindungi komunikasi, textContent mencegah teks pengguna diproses sebagai HTML, dan sandbox membatasi aktivitas iframe. Selain itu, CSP mengatur script yang diizinkan berjalan. Pemeriksaan data formulir tetap harus dilakukan kembali oleh server karena validasi HTML saja tidak cukup untuk menjamin keamanan.

## Technical Summary
HTML Security menyediakan beberapa fitur untuk membantu menjaga keamanan halaman web. Fitur utamanya meliputi penggunaan HTTPS, penanganan teks menggunakan textContent, pengamanan tautan dengan rel="noopener", pembatasan iframe melalui sandbox, pengaturan script menggunakan Content Security Policy, serta perlindungan formulir dan kata sandi. Fitur tersebut membantu mengurangi risiko keamanan, tetapi tidak menggantikan perlindungan pada sisi server.

## Spesifications
- Bahasa: HTML.
- Kategori: HTML Advanced Security.
- Fungsi utama: Membantu meningkatkan keamanan halaman web.
- Protokol keamanan: HTTPS.
- Penanganan teks: textContent.
- Keamanan tautan: rel="noopener".
- Keamanan iframe: sandbox.
- Kebijakan script: Content Security Policy.
- Keamanan formulir: type="password" dan method="post".
- Pemeriksaan data: Tetap dilakukan oleh server.

## Compability
| Teknologi | Dukungan |
|---|---|
| Google Chrome | Didukung |
| Mozilla Firefox | Didukung |
| Microsoft Edge | Didukung |
| Safari | Didukung |
| Opera | Didukung |

## Reference
- W3Schools. (n.d.). HTML Security. https://www.w3schools.com/html/html_advanced_security.asp
