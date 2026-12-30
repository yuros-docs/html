---
date: 2026-12-28T07:48:00+07:00
title: "HTML Form Attributes"
group: "HTML Forms"
sorts: 113
terms: "markup"
owner: Azmia El Fakhira Averus
description: "Explanation of HTML <form> attributes including action, target, method, autocomplete, novalidate, accept-charset, enctype, name, and rel based on W3Schools."
---

## General
Elemen HTML `<form>` memiliki berbagai atribut yang mengatur perilaku pengiriman data, lokasi tujuan respons, metode HTTP, serta validasi bawaan browser. Atribut utama yang dibahas pada materi ini meliputi `action` (tujuan pemrosesan data, default ke halaman saat ini jika dikosongkan), `target` (tempat menampilkan respons seperti `_blank`, `_self`, `_parent`, `_top`, atau nama frame), `method` (`get` sebagai default atau `post`), `autocomplete` (`on`/`off`), dan `novalidate` (menonaktifkan validasi bawaan saat submit), dilengkapi referensi atribut lain seperti `accept-charset`, `enctype`, `name`, dan `rel`.

## Attribute
| Atribut / Elemen | Deskripsi |
| :--- | :--- |
| **`action`** | Menentukan tujuan/URL atau skrip pemroses saat form dikirim |
| **`target`** | Menentukan lokasi tampilan respons (`_blank`, `_self` default, `_parent`, `_top`, atau `framename`) |
| **`method`** | Metode HTTP saat mengirim data (`get` melalui URL atau `post` melalui transaksi HTTP) |
| **`autocomplete`** | Mengatur pelengkapan otomatis nilai input oleh browser (`on` atau `off`) |
| **`novalidate`** | Atribut boolean untuk melewati validasi form bawaan saat submit |
| **`accept-charset`** | Menentukan encoding karakter yang dipakai saat pengiriman form |
| **`enctype`** | Cara encoding data saat dikirim ke server (khusus `method="post"`) |
| **`name`** | Nama identifikasi form |
| **`rel`** | Hubungan antara resource tertaut dan dokumen saat ini |

## Example

### code snippet 1
```html
<form action="/api/cari-menu" method="get" autocomplete="on">
  <label for="kata-kunci">Cari kopi:</label>
  <input type="text" id="kata-kunci" name="q">
  <button type="submit">Cari</button>
</form>
```

### code snippet 2
```html
<form action="/pesanan/simpan" method="post" enctype="multipart/form-data">
  <label for="bukti">Unggah bukti bayar:</label>
  <input type="file" id="bukti" name="bukti_bayar">
  <button type="submit">Kirim</button>
</form>
```

### code snippet 3
```html
<form action="/cetak-struk" method="post" target="_blank" name="formStruk">
  <input type="hidden" name="id_order" value="ORD-2026-09">
  <button type="submit">Buka Struk di Tab Baru</button>
</form>
```

### code snippet 4
```html
<form action="/draft/simpan" method="post" novalidate>
  <label for="catatan">Catatan internal:</label>
  <input type="email" id="catatan" name="email_draft">
  <button type="submit">Simpan Draft</button>
</form>
```

### code snippet 5
```html
<form action="/ekspor/laporan" method="post" accept-charset="UTF-8" target="_top">
  <input type="text" name="periode" value="2026-12">
  <button type="submit">Ekspor Laporan</button>
</form>
```

## Security and Privacy
- Hindari penggunaan `method="get"` untuk data sensitif (seperti kredensial atau token) karena parameter dikirim melalui URL yang mudah tercatat di riwayat browser, log server, atau referrer
- `novalidate` hanya menonaktifkan validasi sisi klien saat submit; sanitasi dan validasi input wajib tetap dijalankan di server.

## Technical Summary
- `method="get"` cocok untuk query pencarian yang dapat di-bookmark, sedangkan `method="post"` dipakai untuk mutasi data atau payload besar
- `enctype` hanya berlaku untuk `method="post"`, dan `target` mengontrol konteks browsing tempat hasil respons dirender.

## Specifications
- Elemen: HTML `<form>`
- Nilai `target`: `_blank`, `_self`, `_parent`, `_top`, `framename`
- Nilai `method`: `get`, `post`.

## Compability

| Aspek | Status | Keterangan |
| :--- | :---: | :--- |
| Ketersediaan variabel | Bawaan (Built-in) | Tersedia di lingkungan PHP standar yang mendukung superglobal. |
| Perilaku pemrosesan | Kondisional | Bergantung pada konfigurasi server dan sanitasi input di sisi aplikasi. |

## Reference
- W3Schools. (n.d.). HTML form attributes. W3Schools.[https://www.w3schools.com/html/html_form_attributes.asp]
