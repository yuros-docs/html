---
date: 2026-12-29T20:26:00+07:00
title: "HTML Attributes: Atribut pada Elemen HTML"
group: "HTML"
sorts: 1
terms: "programming, HTML, attributes, href, src, alt, lang"
owner: "Maulana Malik Ibrahim"
description: "Basic documentation on HTML attributes, including their syntax, common attributes, usage examples, and accessibility and security considerations."
---

## General

### 1. Pengertian Atribut HTML

Atribut HTML (*HTML attributes*) adalah informasi tambahan yang ditambahkan pada elemen HTML untuk mengatur karakteristik, perilaku, atau informasi elemen tersebut. Atribut ditulis pada tag pembuka dan memiliki pasangan nama dan nilai.

Bentuk umum:

```html
<element attribute="value">Content</element>
```

Contoh:

```html
<a href="https://example.com">Buka Situs</a>
```

Pada contoh tersebut:
- `<a>` adalah elemen tautan.
- `href` adalah nama atribut.
- `https://example.com` adalah nilai atribut.
- `Buka Situs` adalah teks yang ditampilkan sebagai tautan.

Atribut tidak selalu harus memiliki nilai. Beberapa atribut HTML merupakan atribut boolean, misalnya `disabled`, `checked`, dan `required`. Keberadaan atribut boolean menandakan kondisi aktif; penulisan `disabled="false"` tetap dianggap sebagai atribut yang hadir dan tidak sama dengan menghilangkannya.

### 2. Aturan Penulisan Atribut

Atribut HTML ditulis di dalam tag pembuka setelah nama elemen. Beberapa pedoman penulisannya:

1. Pisahkan nama elemen dan atribut menggunakan spasi.
2. Gunakan bentuk `nama="nilai"` untuk atribut yang memiliki nilai.
3. Gunakan tanda kutip pada nilai atribut. Tanda kutip ganda merupakan kebiasaan yang umum.
4. Nama atribut HTML tidak peka terhadap huruf besar-kecil dalam sintaks HTML, tetapi huruf kecil merupakan konvensi yang disarankan.
5. Satu elemen dapat memiliki beberapa atribut.
6. Hindari menulis atribut yang sama lebih dari sekali pada satu tag karena hasilnya tidak dapat diandalkan dan tidak sesuai ketentuan HTML.

Contoh beberapa atribut pada satu elemen:

```html
<img src="foto.jpg" alt="Foto profil" width="120" height="80">
```

### 3. Atribut `href`

Atribut `href` digunakan pada elemen `<a>` untuk menentukan alamat tujuan tautan. Nilainya dapat berupa URL absolut atau URL relatif.

- URL absolut berisi alamat lengkap, misalnya `https://example.com`.
- URL relatif menunjuk ke lokasi berdasarkan alamat dokumen saat ini, misalnya `halaman/tentang.html`.

Contoh:

```html
<a href="https://example.com">Buka Situs</a>
<a href="tentang.html">Tentang Kami</a>
```

### 4. Atribut `src`, `alt`, `width`, dan `height`

Elemen `<img>` menggunakan beberapa atribut penting:

- `src`: menentukan sumber atau lokasi file gambar.
- `alt`: menyediakan teks alternatif yang dapat digunakan ketika gambar tidak tersedia dan oleh teknologi bantu seperti pembaca layar.
- `width`: menentukan lebar tampilan gambar.
- `height`: menentukan tinggi tampilan gambar.

Contoh:

```html
<img src="foto.jpg" alt="Foto profil" width="120" height="80">
```

Atribut `alt` sebaiknya menjelaskan informasi atau fungsi gambar. Untuk gambar dekoratif yang tidak menyampaikan informasi, gunakan `alt=""` agar pembaca layar dapat melewatinya.

Ukuran `width` dan `height` membantu browser menyediakan ruang tampilan sebelum gambar selesai dimuat. Nilainya umumnya berupa angka dalam satuan piksel CSS untuk atribut HTML tersebut.

### 5. Atribut `style`

Atribut `style` digunakan untuk menambahkan CSS langsung pada sebuah elemen (*inline CSS*).

Contoh:

```html
<p style="color: red;">Teks merah</p>
```

Properti CSS ditulis sebagai pasangan `property: value;`. Beberapa deklarasi dapat dipisahkan dengan tanda titik koma.

Inline CSS cocok untuk contoh sederhana, tetapi untuk halaman yang lebih besar penggunaan stylesheet eksternal atau elemen `<style>` biasanya lebih mudah dipelihara.

### 6. Atribut `lang`

Atribut `lang` menyatakan bahasa utama dari konten suatu elemen. Atribut ini umum diletakkan pada elemen `<html>` untuk menyatakan bahasa dokumen secara keseluruhan.

Contoh:

```html
<html lang="id">
  <body>
    <p>Halo.</p>
  </body>
</html>
```

Nilai `id` menunjukkan bahasa Indonesia. Kode bahasa mengikuti standar tag bahasa BCP 47. Kode wilayah dapat ditambahkan bila diperlukan, misalnya `en-US` untuk bahasa Inggris dengan konteks Amerika Serikat.

Atribut `lang` membantu teknologi bantu, mesin pencari, dan browser memahami bahasa konten.

### 7. Atribut `title`

Atribut `title` memberikan informasi tambahan berupa teks. Pada sejumlah browser desktop, teks tersebut dapat ditampilkan sebagai tooltip ketika pengguna mengarahkan kursor ke elemen.

Contoh:

```html
<p title='Kutipan "AI"'>Arahkan kursor</p>
```

Nilai atribut menggunakan tanda kutip tunggal sehingga tanda kutip ganda dapat muncul di dalam nilainya. Tooltip bukan pengganti label yang terlihat atau teks alternatif karena dukungan dan cara aksesnya berbeda-beda, terutama pada perangkat sentuh dan teknologi bantu.

### 8. Atribut Global dan Atribut Khusus

HTML memiliki atribut global yang dapat digunakan pada banyak elemen, misalnya:
- `id`: memberikan identitas unik pada elemen dalam satu dokumen.
- `class`: mengelompokkan elemen untuk CSS atau JavaScript.
- `style`: memberikan deklarasi CSS langsung.
- `title`: memberikan informasi tambahan.
- `lang`: menyatakan bahasa konten.
- `hidden`: menyatakan bahwa elemen belum perlu ditampilkan.

Ada pula atribut yang hanya relevan pada elemen tertentu, misalnya `href` pada tautan dan `src` pada gambar. Penggunaan atribut harus mengikuti aturan elemen HTML yang bersangkutan.

---

## Attributes

Tabel berikut merangkum atribut yang dibahas.

| Atribut | Elemen yang umum menggunakan | Fungsi |
|---|---|---|
| `href` | `<a>`, `<link>` | Menentukan alamat tujuan atau sumber yang ditautkan. |
| `src` | `<img>`, `<script>`, `<iframe>` | Menentukan sumber daya yang dimuat. |
| `alt` | `<img>` | Menyediakan teks alternatif untuk gambar. |
| `width` | `<img>`, `<video>`, elemen tertentu lainnya | Menentukan lebar tampilan. |
| `height` | `<img>`, `<video>`, elemen tertentu lainnya | Menentukan tinggi tampilan. |
| `style` | Banyak elemen HTML | Menambahkan CSS inline. |
| `lang` | Global | Menyatakan bahasa konten elemen. |
| `title` | Global | Memberikan informasi tambahan, yang sering ditampilkan sebagai tooltip. |
| `id` | Global | Memberikan identitas unik pada elemen. |
| `class` | Global | Mengelompokkan elemen untuk styling atau manipulasi. |
| `disabled` | Elemen formulir tertentu | Menonaktifkan kontrol. |
| `required` | Elemen formulir tertentu | Menandai input wajib diisi. |

---

## Example

### Code Snippet 1 — Tautan (`href`)

Atribut `href` menentukan alamat yang dibuka ketika pengguna mengaktifkan tautan.

```html
<a href="https://example.com">Buka Situs</a>
```

Output:

```text
Buka Situs
(Tautan mengarah ke https://example.com)
```

### Code Snippet 2 — Gambar (`src`, `alt`, dan ukuran)

Atribut `src` menentukan file gambar, `alt` memberikan teks alternatif, sedangkan `width` dan `height` menentukan ukuran tampilannya.

```html
<img src="foto.jpg" alt="Foto profil" width="120" height="80">
```

Gambaran output:

```text
[Gambar dengan ukuran 120 x 80 CSS pixel]
Teks alternatif: Foto profil
```

Tampilan gambar bergantung pada ketersediaan file `foto.jpg`.

### Code Snippet 3 — Gaya Inline (`style`)

Atribut `style` menerapkan aturan CSS langsung pada elemen.

```html
<p style="color: red;">Teks merah</p>
```

Output:

```text
Teks merah
(Teks ditampilkan dengan warna merah)
```

### Code Snippet 4 — Bahasa Dokumen (`lang`)

Atribut `lang` menyatakan bahasa utama dokumen. Contoh berikut menggunakan kode bahasa Indonesia (`id`).

```html
<!DOCTYPE html>
<html lang="id">
  <body>
    <p>Halo</p>
  </body>
</html>
```

Output:

```text
Halo
(Bahasa utama dokumen: Indonesia)
```

### Code Snippet 5 — Tooltip dan Kutip Ganda dalam Nilai

Atribut `title` dapat berisi teks tambahan. Tanda kutip tunggal di luar nilai memungkinkan tanda kutip ganda digunakan di dalamnya.

```html
<p title='Kutipan "AI"'>Arahkan kursor</p>
```

Output:

```text
Arahkan kursor
(Teks title: Kutipan "AI")
```

Pada browser desktop yang mendukungnya, teks `title` dapat muncul sebagai tooltip ketika kursor diarahkan ke elemen.

---

## Security and Privacy

Atribut HTML dapat memengaruhi keamanan dan privasi halaman, terutama ketika nilainya berasal dari masukan pengguna atau menentukan sumber daya eksternal.

1. **Validasi URL pada `href` dan `src`.** Jangan memasukkan URL dari sumber tidak tepercaya tanpa validasi. Skema URL berbahaya seperti `javascript:` pada konteks tertentu dapat menyebabkan eksekusi skrip.
2. **Keamanan tautan yang membuka tab baru.** Jika tautan menggunakan `target="_blank"`, gunakan `rel="noopener"` untuk mencegah halaman tujuan mengakses objek `window.opener` pada lingkungan yang relevan. `noreferrer` dapat ditambahkan jika informasi referrer tidak ingin dikirim.
3. **Hati-hati dengan atribut `style`.** Jangan menyusun nilai CSS dari masukan tidak tepercaya tanpa validasi dan kebijakan yang tepat. Hindari memasukkan konten pengguna ke dalam konteks HTML atau CSS secara langsung.
4. **Jangan menaruh rahasia dalam atribut HTML.** Nilai atribut dapat dilihat melalui sumber halaman atau alat pengembang browser. Jangan menyimpan kata sandi, token rahasia, atau kunci API di dalam HTML.
5. **Perhatikan privasi sumber eksternal.** Memuat gambar, skrip, atau konten dari domain pihak ketiga dapat membuat browser menghubungi domain tersebut dan mengungkapkan informasi koneksi tertentu.
6. **Gunakan `alt` secara tepat.** Teks alternatif sebaiknya menjelaskan informasi gambar yang diperlukan, bukan mengungkapkan data pribadi yang tidak relevan.

Contoh tautan yang membuka tab baru dengan relasi yang lebih aman:

```html
<a href="https://example.com" target="_blank" rel="noopener">
  Buka Situs
</a>
```

---

## Technical Summary

- Atribut HTML memberikan informasi tambahan atau mengatur perilaku elemen.
- Atribut ditulis di dalam tag pembuka.
- Bentuk umum atribut bernilai adalah `nama="nilai"`.
- `href` menentukan tujuan tautan, sedangkan `src` menentukan sumber daya.
- `alt` memberikan teks alternatif untuk gambar.
- `width` dan `height` membantu menentukan ukuran tampilan media.
- `style` menerapkan CSS inline.
- `lang` menyatakan bahasa konten, sedangkan `title` memberikan informasi tambahan.
- Atribut global seperti `id` dan `class` dapat digunakan pada banyak elemen.

---

## Specifications

Atribut merupakan bagian dari standar HTML maka dari Atribut HTML tidak membutuhkan spesifikasi perangkat keras khusus. Perilaku atribut ditentukan oleh standar HTML serta implementasi browser. Dokumen HTML modern sebaiknya menggunakan deklarasi `<!DOCTYPE html>` dan struktur dasar yang sesuai standar. Nilai atribut harus mengikuti aturan masing-masing atribut dan elemen.

---

## Compatibility

Atribut HTML merupakan bagian dari platform web dan didukung oleh browser modern. Namun, perilaku atau dukungan atribut tertentu dapat berbeda menurut elemen, browser, dan konteks penggunaannya.

| Teknologi/Platform | Kompatibilitas | Keterangan |
|---|---|---|
| HTML5 | Terintegrasi | Atribut yang dibahas merupakan bagian dari penggunaan HTML modern. |
| CSS | Terintegrasi | Atribut `style`, `class`, dan `id` dapat digunakan untuk menghubungkan HTML dengan aturan CSS. |
| JavaScript | Terintegrasi | JavaScript dapat membaca atau mengubah atribut dan properti elemen melalui DOM. |
| Browser desktop | Didukung | Browser modern seperti Chrome, Firefox, Safari, dan Edge mendukung atribut umum yang dibahas. |
| Browser mobile | Didukung | Atribut umum didukung, tetapi tooltip `title` tidak selalu ditampilkan seperti pada desktop. |
| Screen reader | Bergantung atribut dan konteks | `alt` dan `lang` membantu teknologi bantu memahami konten. `title` tidak dapat menggantikan label yang terlihat. |

---

## Reference
W3Schools. (n.d.). W3Schools online web tutorials. https://www.w3schools.com
