---
date: 2026-12-28T20:30:00+07:00
title: "HTML Form Elements"
group: "HTML"
sorts: 104
terms: "programing"
owner: Sinta Nurjannah 
description: "Documentation on HTML form elements (input, label, select, option, optgroup, textarea, button, fieldset, legend, datalist, and output) along with five simple code examples and their output."
---

## General
**HTML Form Elements** adalah kumpulan kontrol interaktif yang ditempatkan di dalam elemen `<form>` untuk menerima masukan pengguna, mengatur tata letak isian, serta mengirimkan atau menampilkan hasil pemrosesan data di peramban web.

Berdasarkan W3Schools *HTML Form Elements*, komponen utamanya mencakup `<input>` (dengan beragam `type`), `<label>` untuk aksesibilitas dan area klik, `<select>` beserta `<option>` dan `<optgroup>` untuk daftar pilihan, `<textarea>` untuk teks multibaris, `<button>` untuk aksi klik, `<fieldset>` dan `<legend>` untuk pengelompokan bidang, `<datalist>` untuk saran opsi otomatis, serta `<output>` untuk menampilkan hasil kalkulasi.

## Attribute
Atribut dan elemen utama yang didokumentasikan pada pengelolaan formulir HTML meliputi:

- **`<input>` (`type`, `id`, `name`)**: Kontrol masukan serbaguna; `name` menentukan kunci saat data dikirim, sedangkan `id` menghubungkannya dengan `<label>`.
- **`<label>` (`for`)**: Mengikat teks label ke elemen formulir dengan `id` yang sama untuk *screen reader* dan kenyamanan klik.
- **`<select>` (`name`, `size`, `multiple`)**: Membuat daftar pilihan; `size` mengatur jumlah baris terlihat, dan `multiple` mengizinkan pemilihan lebih dari satu nilai.
-  **`<option>` (`value`, `selected`)**: Mendefinisikan item pilihan; `selected` menandai opsi bawaan yang sudah terpilih.
- **`<optgroup>` (`label`)**: Mengelompokkan beberapa `<option>` secara logis di dalam `<select>`.
- **`<textarea>` (`name`, `rows`, `cols`)**: Bidang masukan teks multibaris dengan tinggi baris dan lebar karakter yang terlihat.
- **`<button>` (`type`)**: Tombol interaktif (`submit`, `reset`, atau `button`).
- **`<fieldset>` & `<legend>`**: Membungkus kelompok bidang terkait dan memberikan judul/keterangan pada kelompok tersebut.
- **`<datalist>` & `list`**: Menyediakan daftar saran opsi bawaan yang dihubungkan melalui atribut `list` pada `<input>`.
- **`<output>` (`for`, `name`)**: Menampilkan hasil perhitungan atau keluaran skrip secara semantik.

## Example

### Contoh 1
Menggunakan `<label>` dan `<input type="text">` untuk menangkap nama depan pengguna.
```html
<form action="/submit" method="get">
  <label for="fname">Nama depan:</label>
  <input type="text" id="fname" name="fname" value="Rina">
  <button type="submit">Kirim</button>
</form>
```

**Output:**
```text
[Label: Nama depan:] [Input teks: "Rina"] [Tombol: Kirim]
Data terkirim: fname=Rina
```

### Contoh 2
Membuat daftar pilihan dengan `<select>`, opsi terpilih bawaan (`selected`), serta pengelompokan `<optgroup>`.
```html
<form>
  <label for="koleksi">Pilih jenis koleksi:</label>
  <select id="koleksi" name="koleksi">
    <optgroup label="Cetak">
      <option value="buku">Buku</option>
      <option value="jurnal" selected>Jurnal</option>
    </optgroup>
    <optgroup label="Digital">
      <option value="ebook">E-Book</option>
    </optgroup>
  </select>
</form>
```

**Output:**
```text
[Label: Pilih jenis koleksi:] [Dropdown terpilih: Jurnal]
Kelompok: Cetak (Buku, Jurnal*), Digital (E-Book)
```

### Contoh 3
Menggunakan `<fieldset>` dan `<legend>` untuk mengelompokkan isian identitas beserta `<textarea>` untuk catatan singkat.
```html
<form>
  <fieldset>
    <legend>Data Peminjaman</legend>
    <label for="anggota">Nama:</label>
    <input type="text" id="anggota" name="anggota" value="Bima">
    <label for="catatan">Catatan:</label>
    <textarea id="catatan" name="catatan" rows="2" cols="25">Dikembalikan Jumat</textarea>
  </fieldset>
</form>
```

**Output:**
```text
+-- Data Peminjaman -----------------------+
| Nama: [Bima]                             |
| Catatan: [Dikembalikan Jumat]            |
+------------------------------------------+
```

### Contoh 4
Menghubungkan `<input list="...">` dengan `<datalist>` untuk memberikan saran kata kunci secara otomatis.
```html
<form>
  <label for="subjek">Subjek:</label>
  <input list="daftar-subjek" id="subjek" name="subjek" value="Kearsipan">
  <datalist id="daftar-subjek">
    <option value="Kearsipan">
    <option value="Katalogisasi">
    <option value="Museologi">
  </datalist>
</form>
```

**Output:**
```text
[Label: Subjek:] [Input: "Kearsipan"]
Saran datalist: Kearsipan, Katalogisasi, Museologi
```

### Contoh 5
Menampilkan hasil perhitungan sederhana dengan `<output>` yang diperbarui oleh skrip.
```html
<form oninput="hasil.value = Number(a.value) + Number(b.value)">
  <input type="number" id="a" name="a" value="4"> +
  <input type="number" id="b" name="b" value="6"> =
  <output name="hasil" for="a b">10</output>
</form>
```

**Output:**
```text
[4] + [6] = 10
```

## Security and Privacy
- **Validasi Sisi Server**: Atribut formulir seperti `required`, `pattern`, atau `maxlength` hanya membantu di peramban dan mudah dilewati; validasi wajib dilakukan ulang di server.
- **Perlindungan XSS & CSRF**: Sanitasi nilai yang ditampilkan kembali ke halaman untuk mencegah *Cross-Site Scripting* (XSS), dan sertakan token anti-CSRF pada formulir yang mengubah data.
- **Transmisi Aman & Privasi**: Gunakan HTTPS untuk mengirim kredensial atau data pribadi, serta batasi penggunaan `autocomplete` pada bidang sensitif bila diperlukan.

## Technical Summary
- **Serialisasi Data**: Hanya elemen formulir yang aktif dan memiliki atribut `name` (serta tidak `disabled`) yang nilainya disertakan saat pengiriman formulir.
- **Aksesibilitas Semantik**: Pasangan `for`/`id` pada `<label>` dan struktur `<fieldset>`/`<legend>` meningkatkan keterbacaan bagi pembaca layar.
- **Pemisahan Tata Letak**: Ukuran `<textarea>` sebaiknya diatur menggunakan CSS (`resize`, `width`, `height`) agar konsisten di berbagai perangkat.

## Spesifications
| Spesifikasi | Status / Standar | Keterangan |
| --- | --- | --- |
| **HTML Living Standard (WHATWG)** | Living Standard | Mendefinisikan elemen `<form>`, `<input>`, `<select>`, `<textarea>`, `<button>`, `<datalist>`, `<fieldset>`, `<legend>`, dan `<output>`. |
| **WAI-ARIA / WCAG** | Recommendation / Best Practice | Mendukung pelabelan, pengelompokan, dan navigasi kontrol formulir yang aksesibel. |

## Compability
| Teknologi / Peramban | Elemen Dasar (`input`, `select`, `textarea`, `button`) | `datalist` & `output` | Catatan Kompatibilitas |
| --- | --- | --- | --- |
| **Google Chrome** | Didukung | Didukung | Dukungan penuh pada versi modern |
| **Mozilla Firefox** | Didukung | Didukung | Dukungan penuh pada versi modern |
| **Apple Safari** | Didukung | Didukung | Dukungan penuh pada versi modern |
| **Microsoft Edge** | Didukung | Didukung | Dukungan penuh pada versi modern |
| **Opera** | Didukung | Didukung | Dukungan penuh pada versi modern |
| **Internet Explorer** | Didukung (sebagian) | Terbatas / Tidak penuh | `output` dan perilaku `datalist` bervariasi pada IE lama |

## Reference
- W3Schools. (2026). *HTML Form Elements*.  Diakses pada 28 Desember 2026 dari https://www.w3schools.com/html/html_form_elements.asp