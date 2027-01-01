---
date: 2026-12-29T00:17:00+07:00
title: "HTML JavaScript"
group: "HTML"
sorts: 55
terms: "programing"
owner: Ahmad Haikal Farrih
description: "Explanation of how to embed and use JavaScript in HTML documents using the script and noscript tags."
---

## General

JavaScript digunakan untuk membuat halaman web HTML menjadi lebih dinamis dan interaktif. Untuk menyisipkan kode JavaScript di dalam dokumen HTML, digunakan tag `<script>`. Kode JavaScript dapat ditulis langsung di dalam tag `<script>` maupun dipanggil dari berkas eksternal melalui atribut `src`.

Selain `<script>`, HTML juga menyediakan tag `<noscript>` untuk menampilkan konten alternatif bagi pengguna yang menonaktifkan JavaScript pada peramban (*browser*) mereka atau menggunakan peramban yang tidak mendukung skrip.

## Attribute

* **`<script>`**: Tag untuk mendefinisikan skrip sisi klien (*client-side script*), baik kode langsung maupun rujukan berkas eksternal.
* **`src`**: Atribut pada tag `<script>` untuk menentukan URL atau jalur berkas JavaScript eksternal.
* **`<noscript>`**: Tag untuk menyediakan teks atau elemen alternatif apabila JavaScript tidak aktif di peramban.
* **Seleksi DOM**: Umumnya menggunakan `document.getElementById()` untuk memilih dan memanipulasi elemen HTML.

## Example

### code snipet 1

Menulis teks salam secara langsung ke dalam elemen `<p>` menggunakan JavaScript di dalam tag `<script>`.

```html
<!DOCTYPE html>
<html>
<body>

<p id="greeting"></p>

<script>
document.getElementById("greeting").innerHTML = "Halo, selamat belajar HTML & JavaScript!";
</script>

</body>
</html>
```

**Output:**
Menampilkan teks: `Halo, selamat belajar HTML & JavaScript!`

### code snipet 2

Mengubah gaya warna dan ukuran teks elemen HTML saat sebuah tombol diklik.

```html
<!DOCTYPE html>
<html>
<body>

<h3 id="title">Status Pesanan: Menunggu</h3>
<button type="button" onclick="confirmOrder()">Konfirmasi</button>

<script>
function confirmOrder() {
  const el = document.getElementById("title");
  el.innerHTML = "Status Pesanan: Dikonfirmasi";
  el.style.color = "green";
}
</script>

</body>
</html>
```

**Output:**
Saat tombol diklik, teks berubah menjadi `Status Pesanan: Dikonfirmasi` dengan warna hijau.

### code snipet 3

Mengubah atribut `href` dan teks pada sebuah tautan menggunakan fungsi JavaScript.

```html
<!DOCTYPE html>
<html>
<body>

<a id="myLink" href="https://example.com">Situs Awal</a>
<button type="button" onclick="updateLink()">Ganti Tautan</button>

<script>
function updateLink() {
  const link = document.getElementById("myLink");
  link.href = "https://github.com";
  link.innerHTML = "Kunjungi GitHub";
}
</script>

</body>
</html>
```

**Output:**
Setelah tombol diklik, tautan berubah mengarah ke `https://github.com` dengan teks `Kunjungi GitHub`.

### code snipet 4

Menampilkan tanggal hari ini secara otomatis menggunakan objek `Date()`.

```html
<!DOCTYPE html>
<html>
<body>

<p>Tanggal hari ini: <span id="today"></span></p>

<script>
const now = new Date();
document.getElementById("today").innerHTML = now.toDateString();
</script>

</body>
</html>
```

**Output:**
Menampilkan tanggal hari ini sesuai waktu perangkat (contoh: `Tanggal hari ini: Tue Dec 29 2026`).

### code snipet 5

Menyediakan pesan alternatif menggunakan tag `<noscript>` jika JavaScript dinonaktifkan oleh peramban.

```html
<!DOCTYPE html>
<html>
<body>

<p id="status">JavaScript aktif di peramban Anda.</p>

<script>
document.getElementById("status").style.color = "blue";
</script>

<noscript>Mohon aktifkan JavaScript agar halaman ini dapat berjalan dengan baik.</noscript>

</body>
</html>
```

**Output:**
Jika JavaScript aktif, teks tampil berwarna biru. Jika nonaktif, pesan di dalam `<noscript>` akan ditampilkan.

## Security and Privacy

Pastikan skrip eksternal berasal dari sumber tepercaya dan hindari memasukkan data pengguna langsung ke `innerHTML` guna mencegah serangan *Cross-Site Scripting* (XSS).

## Technical Summary

Tag `<script>` mengeksekusi kode JavaScript secara langsung di sisi klien (*client-side*) oleh mesin JavaScript milik peramban untuk memodifikasi DOM maupun gaya CSS secara dinamis.

## Spesifications

* Bagian dari standar HTML5 (`<script>` dan `<noscript>`).
* Mendukung skrip *inline* dan eksternal (`src`).

## Compability

| Teknologi | Status | Keterangan |
| :--- | :--- | :--- |
| Modern Web Browsers | Kompatibel | Didukung penuh oleh Chrome, Firefox, Edge, dan Safari. |

## Reference

* W3Schools. (n.d.). *HTML JavaScript*. Diakses pada 29 Desember 2026, dari https://www.w3schools.com/html/html_scripts.asp
