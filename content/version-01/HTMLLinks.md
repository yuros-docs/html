---
date: 2026-12-29T09:00:00+07:00
title: "HTML Links (Hyperlinks)"
group: "HTML"
sorts: 65
terms: "progaming"
owner: Mutiara Rengganis
description: "Penjelasan tautan HTML, atribut, contoh kode, dan hasil eksekusinya"
---

## General

Tautan (*hyperlink*) menghubungkan pengguna ke dokumen atau lokasi lain. Tautan dibuat dengan elemen `<a>`, dan tujuannya ditentukan oleh atribut `href`.

- Isi tautan bisa berupa teks, gambar, atau elemen lain.
- Kursor berubah menjadi bentuk tangan saat berada di atas tautan.
- Tampilan bawaan: bergaris bawah, biru (belum dikunjungi), ungu (sudah dikunjungi), merah (sedang diklik).
- URL absolut berisi alamat lengkap, sedangkan URL relatif mengacu pada lokasi halaman saat ini.
- Skema `mailto:` membuka aplikasi email.
- Tombol dapat berfungsi seperti tautan dengan bantuan JavaScript.

## Attribute

| Atribut | Fungsi |
|---|---|
| `href` | Alamat tujuan tautan |
| `target="_self"` | Membuka di tab yang sama (bawaan) |
| `target="_blank"` | Membuka di tab atau jendela baru |
| `target="_parent"` | Membuka di *frame* induk |
| `target="_top"` | Membuka di jendela penuh |
| `title` | Keterangan tambahan, umumnya muncul sebagai *tooltip* |
| `rel` | Hubungan dengan halaman tujuan, misalnya `noopener`, `noreferrer`, `nofollow` |
| `download` | Menyarankan agar tujuan diunduh sebagai berkas |

## Example

Kode dijalankan di Chromium (headless). Halaman uji memakai alamat simulasi `https://contoh.example/belajar/index.html`.

###  code snipet 1

Tautan dasar dan tampilan bawaannya.

```html
<a href="https://contoh.example/">Kunjungi Contoh</a>
```

Output:

```text
Teks    : Kunjungi Contoh
Tujuan  : https://contoh.example/
Warna   : rgb(0, 0, 238) (biru), bergaris bawah
Kursor  : pointer
Ditekan : rgb(255, 0, 0) (merah)
```

###  code snipet 2

Atribut `target`.

```html
<a href="/sama">Tab sama</a>
<a href="/baru" target="_blank" rel="noopener">Tab baru</a>
```

Output:

```text
Klik "Tab baru" : tab baru berisi https://contoh.example/baru (jumlah tab: 2)
Klik "Tab sama" : halaman asal pindah ke https://contoh.example/sama
```

###  code snipet 3

URL absolut dan relatif.

```html
<a href="https://contoh.example/css/">Absolut</a>
<a href="/css/">Dari root</a>
<a href="kontak.html">Folder sama</a>
```

Output (alamat lengkap hasil pembacaan browser):

```text
Absolut     -> https://contoh.example/css/
Dari root   -> https://contoh.example/css/
Folder sama -> https://contoh.example/belajar/kontak.html
```

###  code snipet 4

Gambar sebagai tautan.

```html
<a href="beranda.html">
  <img src="ikon.png" alt="Beranda" width="42" height="42">
</a>
```

Output (berkas `ikon.png` sengaja tidak disediakan):

```text
Tampilan   : ikon gambar rusak dengan teks alternatif "Beranda"
Setelah klik: https://contoh.example/belajar/beranda.html
```

###  code snipet 5

Email, `title`, dan tombol sebagai tautan.

```html
<a href="mailto:halo@example.com">Kirim email</a>
<a href="bantuan.html" title="Halaman bantuan">Bantuan</a>
<button onclick="document.location='menu.html'">Menu</button>
```

Output:

```text
Kirim email : href = mailto:halo@example.com (tidak diklik saat pengujian)
Bantuan     : title = "Halaman bantuan"
Klik Menu   : pindah ke https://contoh.example/belajar/menu.html
```

## Security and Privacy

- Pada `target="_blank"`, tambahkan `rel="noopener"` agar halaman baru tidak bisa mengakses halaman asal. Browser modern sudah menerapkannya secara bawaan, tetapi menuliskannya tetap baik untuk browser lama.
- `rel="noreferrer"` mencegah alamat halaman asal dikirim ke tujuan.
- Validasi URL dari input pengguna. Tolak skema berbahaya seperti `javascript:`.
- Alamat email pada `mailto:` dapat dipanen oleh bot *spam*.
- Jangan menaruh token atau data pribadi di URL karena dapat tersimpan di riwayat dan log server.
- Gunakan `https://` dan teks tautan yang jelas agar pengguna tahu tujuannya.

```javascript
const url = new URL(inputPengguna, location.href);
if (["http:", "https:"].includes(url.protocol)) {
  link.href = url.href;
}
```

## Technical Summary

- Elemen: `<a>` dengan tag pembuka dan penutup.
- Tampilan bawaan bersifat *inline*.
- Properti `link.href` di JavaScript mengembalikan URL lengkap, sedangkan `getAttribute("href")` mengembalikan nilai asli di kode.
- Warna dan garis bawah dapat diubah dengan *pseudo-class* CSS `:link`, `:visited`, `:hover`, dan `:active`.

## Spesifications

| Item | Keterangan |
|---|---|
| Standar | HTML Living Standard (WHATWG) |
| Antarmuka DOM | `HTMLAnchorElement` |
| Peran ARIA bawaan | `link` (jika memiliki `href`) |
| Standar URL | URL Living Standard (WHATWG) |

## Compability

| Teknologi | Dukungan | Catatan |
|---|---|---|
| Chrome, Edge | Ya | Contoh diuji pada Chromium |
| Firefox, Safari | Ya | Elemen dasar HTML |
| CSS | Ya | Tampilan dapat diubah |
| JavaScript | Ya | Diakses lewat DOM |
| Pembaca layar | Ya | Teks tautan atau `alt` gambar dibacakan |
| Aplikasi email | Tergantung | `mailto:` memerlukan aplikasi yang terpasang atau diatur |
| Markdown | Setara | `[teks](url)` menjadi elemen `<a>` |

## Reference

- Mozilla. (n.d.). *\<a\>: The anchor element*. MDN Web Docs. Retrieved December 29, 2026, from https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a
- W3Schools. (n.d.). *HTML links hyperlinks*. Retrieved December 29, 2026, from https://www.w3schools.com/html/html_links.asp
- WHATWG. (n.d.). *HTML living standard: Links*. Retrieved December 29, 2026, from https://html.spec.whatwg.org/multipage/links.html
