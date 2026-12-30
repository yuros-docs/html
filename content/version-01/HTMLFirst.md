---
date: 2026-12-29T09:00:00+07:00
title: "HTML-First: Membangun Web dengan HTML sebagai Fondasi"
group: "JavaScript"
sorts: 71
terms: "progaming"
owner: Mutiara Rengganis
description: "Penjelasan fitur HTML-First beserta contoh kode dan outputnya"
---

## General

**HTML-First** adalah cara membangun situs dengan menjadikan HTML sebagai dasar halaman. Isi dan struktur halaman sebaiknya sudah bisa dibaca, dipakai, dan diakses hanya dengan HTML dan CSS dasar, sebelum JavaScript ditambahkan. Pendekatan ini berkaitan erat dengan *Progressive Enhancement*.

- **Kurangi JavaScript yang tidak perlu.** Skrip yang terlalu banyak membuat situs lebih lambat dan rumit.
- **Progressive Enhancement.** Mulai dari halaman dasar yang berfungsi, lalu tambahkan fitur jika browser mendukungnya.
- **Manfaatkan kemampuan browser.** Gunakan fitur bawaan lebih dulu sebelum menambah kerumitan.
- **Sedikit JavaScript, halaman lebih ringan.** Skrip harus diunduh, diurai, dikompilasi, dan dijalankan. Dampaknya terasa di ponsel dan jaringan lambat.
- **HTML tampil lebih dulu.** Pengguna sering sudah bisa membaca sebelum skrip selesai dimuat.
- **HTML semantik.** Elemen yang dipakai sesuai maknanya membantu pembaca layar, mesin pencari, dan pengguna keyboard.
- **JavaScript tetap berguna.** Prinsipnya bukan "tanpa JavaScript", melainkan "HTML dulu, JavaScript bila dibutuhkan".

Manfaat yang diharapkan: kecepatan halaman, aksesibilitas, visibilitas di mesin pencari, kemudahan pemeliharaan, dan keandalan.

## Attribute

| Atribut / elemen | Fungsi |
|---|---|
| `lang` | Menyatakan bahasa halaman |
| `action`, `method` | Tujuan dan cara pengiriman form |
| `type="email"` | Memeriksa format email |
| `required` | Mewajibkan isian |
| `for`, `id` | Menghubungkan label dengan input |
| `name` | Nama data yang dikirim ke server |
| `<details>`, `<summary>` | Konten buka-tutup |
| `<dialog>`, `method="dialog"` | Kotak dialog dan cara menutupnya |

## Example

Semua contoh dijalankan di Chromium 159 (headless) melalui Playwright, dengan JavaScript aktif dan nonaktif. Server form disimulasikan.

###  code snipet 1: HTML sebagai fondasi

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <h1>Toko Kopi</h1>
  <p>Buka setiap hari pukul 08.00-17.00.</p>
</body>
</html>
```

Output (sama, baik JavaScript aktif maupun nonaktif):

```text
Toko Kopi

Buka setiap hari pukul 08.00-17.00.
```

###  code snipet 2: HTML tampil tanpa menunggu JavaScript

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <p>Menu dari HTML: Kopi Susu</p>
  <div id="menu"></div>
  <script>
    document.getElementById("menu").textContent = "Menu dari JavaScript: Teh Manis";
  </script>
</body>
</html>
```

Output, JavaScript nonaktif:

```text
Menu dari HTML: Kopi Susu
```

Output, JavaScript aktif:

```text
Menu dari HTML: Kopi Susu

Menu dari JavaScript: Teh Manis
```

Konten penting sebaiknya ditulis di HTML, karena isi buatan skrip hilang jika skrip gagal. Contoh ini menunjukkan ketergantungan pada skrip, bukan mengukur kecepatan.

###  code snipet 3: Progressive Enhancement pada form

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <form id="daftar" action="/daftar" method="post">
    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>
    <button type="submit">Daftar</button>
  </form>
  <p id="status"></p>

  <script>
    // Tambahan opsional: kirim tanpa memuat ulang halaman
    const form = document.getElementById("daftar");
    form.addEventListener("submit", (event) => {
      event.preventDefault();
      document.getElementById("status").textContent =
        "Terima kasih, " + form.email.value;
    });
  </script>
</body>
</html>
```

Input `abc` (aktif maupun nonaktif), form tidak terkirim:

```text
Please include an '@' in the email address. 'abc' is missing an '@'.
```

Input `ani@contoh.com`, JavaScript nonaktif (form terkirim normal):

```text
Data diterima server : email=ani%40contoh.com
Tampilan halaman     : Server menerima pendaftaran.
```

Input `ani@contoh.com`, JavaScript aktif (tanpa muat ulang):

```text
Terima kasih, ani@contoh.com
```

Pada versi JavaScript ini data **tidak** dikirim ke server; skrip hanya mensimulasikan pesan sukses. Di aplikasi nyata, kirim data dengan `fetch()`.

###  code snipet 4: Elemen bawaan browser

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <details>
    <summary>Lihat jam buka</summary>
    <p>Senin-Jumat, 08.00-17.00</p>
  </details>

  <button id="buka">Info promo</button>
  <dialog id="promo">
    <p>Diskon 10% hari ini.</p>
    <form method="dialog"><button>Tutup</button></form>
  </dialog>

  <script>
    document.getElementById("buka").addEventListener("click", () => {
      document.getElementById("promo").showModal();
    });
  </script>
</body>
</html>
```

Output awal:

```text
Lihat jam buka
Info promo
```

Setelah "Lihat jam buka" diklik (tanpa JavaScript pun berhasil):

```text
Lihat jam buka

Senin-Jumat, 08.00-17.00

Info promo
```

Status dialog (`dialog.open`):

```text
JavaScript nonaktif, klik "Info promo" : false
JavaScript aktif, klik "Info promo"    : true
Setelah klik "Tutup"                   : false
```

`<details>` bekerja murni dengan HTML. Membuka dialog pada contoh ini masih butuh JavaScript, sedangkan menutupnya cukup dengan HTML.

###  code snipet 5: HTML semantik dan aksesibilitas

```html
<!DOCTYPE html>
<html lang="id">
<body>
  <header><h1>Blog Saya</h1></header>
  <nav><a href="/tentang">Tentang</a></nav>
  <main>
    <article>
      <h2>Belajar HTML</h2>
      <p>Gunakan elemen sesuai maknanya.</p>
    </article>
  </main>
  <footer>Hak cipta 2026</footer>
</body>
</html>
```

Output berupa struktur aksesibilitas yang dikenali browser:

```text
- banner:
  - heading "Blog Saya" [level=1]
- navigation:
  - link "Tentang":
    - /url: /tentang
- main:
  - article:
    - heading "Belajar HTML" [level=2]
    - paragraph: Gunakan elemen sesuai maknanya.
- contentinfo: Hak cipta 2026
```

## Security and Privacy

Bagian ini merupakan tambahan di luar isi halaman sumber.

- Validasi HTML (`required`, `type="email"`) mudah dilewati, jadi server wajib memvalidasi ulang.
- Gunakan HTTPS dan `method="post"` agar data tidak tampil di URL.
- Lindungi form dari CSRF dan cegah XSS dengan meng-escape keluaran.
- Lebih sedikit skrip pihak ketiga berarti lebih sedikit peluang pelacakan dan serangan rantai pasok. HTML-First sendiri tidak menjamin keamanan.

## Technical Summary

- Lapisan: HTML (isi dan struktur), CSS (tampilan), JavaScript (penyempurnaan).
- Uji halaman dengan JavaScript dimatikan untuk memastikan fungsi inti tetap berjalan.
- `event.preventDefault()` menghentikan pengiriman bawaan form, sehingga skrip harus menggantikannya.

## Spesifications

| Teknologi | Spesifikasi |
|---|---|
| Elemen HTML, form, dialog | HTML Living Standard (WHATWG) |
| DOM dan event | DOM Living Standard (WHATWG) |
| JavaScript | ECMAScript (ECMA-262) |
| Aksesibilitas | WCAG dan WAI-ARIA (W3C) |

## Compability

Versi minimum browser desktop:

| Fitur | Chrome | Edge | Firefox | Safari |
|---|---|---|---|---|
| `<details>` / `<summary>` | 12 | 79 | 49 | 6 |
| `<dialog>` | 37 | 79 | 98 | 15.4 |
| Validasi form HTML* | 10 | 12 | 4 | 10.1 |
| `<main>`* | 26 | 12 | 21 | 7 |

\* Angka berasal dari pengetahuan umum dan belum diverifikasi ulang; cek di caniuse.com.

## Reference

- Can I use. (n.d.). *Details & summary elements*. Retrieved December 28, 2026, from https://caniuse.com/details
- W3Schools. (n.d.). *HTML-first tutorial*. Retrieved December 28, 2026, from https://www.w3schools.com/js/js_htmlfirst.asp
- Web Platform DX. (n.d.-a). *&lt;details&gt;*. Retrieved December 28, 2026, from https://web-platform-dx.github.io/web-features-explorer/features/details
- Web Platform DX. (n.d.-b). *&lt;dialog&gt;*. Retrieved December 28, 2026, from https://web-platform-dx.github.io/web-features-explorer/features/dialog
