---
date: 2026-12-28T20:00:00+07:00
title: "HTML Table Colspan and Rowspan"
group: "HTML"
sorts: 93
terms: "programing"
owner: Sinta Nurjannah 
description: "Documentation on merging HTML table cells using the colspan and rowspan attributes." 
---

## General
Dalam HTML, sel tabel (`<th>` dan `<td>`) tidak selalu terbatas pada satu kotak tunggal. Melalui atribut **`colspan`** dan **`rowspan`**, satu sel dapat diperluas secara horizontal (melintasi beberapa kolom) atau secara vertikal (melintasi beberapa baris).

## Attribute
Atribut utama yang digunakan untuk mengatur rentang sel pada tabel HTML meliputi:
- **`colspan="n"`**: Menentukan jumlah kolom yang digabungkan secara horizontal oleh sel `<th>` atau `<td>`. Nilai `n` berupa bilangan bulat positif (bawaan `1`).
- **`rowspan="n"`**: Menentukan jumlah baris yang digabungkan secara vertikal oleh sel `<th>` atau `<td>`. Nilai `n` berupa bilangan bulat positif (bawaan `1`).
- **`scope` (pendukung aksesibilitas)**: Menunjukkan apakah sel header berlaku untuk `row`, `col`, `colgroup`, atau `rowgroup` saat sel digabung.
- **`headers` (pendukung aksesibilitas)**: Menghubungkan sel data (`<td>`) dengan `id` sel header (`<th>`) tertentu pada tabel kompleks.

## Example

### Contoh 1
Menggabungkan dua kolom header menggunakan `colspan="2"` (kasus sederhana **NAME** untuk nama depan dan belakang).
```html
<table border="1">
  <tr>
    <th colspan="2">NAME</th>
    <th>Age</th>
  </tr>
  <tr>
    <td>Jill</td>
    <td>Smith</td>
    <td>43</td>
  </tr>
  <tr>
    <td>Eve</td>
    <td>Jackson</td>
    <td>57</td>
  </tr>
</table>
```

**Output:**
| NAME |  | Age |
| --- | --- | --- |
| Jill | Smith | 43 |
| Eve | Jackson | 57 |

### Contoh 2
Menggabungkan beberapa baris secara vertikal menggunakan `rowspan="3"` (kasus sederhana label bulan **APRIL** untuk tiga entri jadwal).
```html
<table border="1">
  <tr>
    <th>Bulan</th>
    <th>Kegiatan</th>
  </tr>
  <tr>
    <td rowspan="3">APRIL</td>
    <td>Inventarisasi koleksi</td>
  </tr>
  <tr>
    <td>Audit rak baca</td>
  </tr>
  <tr>
    <td>Evaluasi layanan</td>
  </tr>
</table>
```

**Output:**
| Bulan | Kegiatan |
| --- | --- |
| APRIL | Inventarisasi koleksi |
|  | Audit rak baca |
|  | Evaluasi layanan |

### Contoh 3
Menggabungkan `colspan` dan `rowspan` secara bersamaan (kasus sederhana **2022 FIESTA** sebagai header gabungan di pojok kiri atas).
```html
<table border="1">
  <tr>
    <th colspan="2" rowspan="2">2022 FIESTA</th>
    <th>Sesi 1</th>
  </tr>
  <tr>
    <th>Sesi 2</th>
  </tr>
  <tr>
    <td>Booth A</td>
    <td>Booth B</td>
    <td>Dibuka</td>
  </tr>
</table>
```

**Output:**
| 2022 FIESTA |  | Sesi 1 |
| --- | --- | --- |
|  |  | Sesi 2 |
| Booth A | Booth B | Dibuka |

### Contoh 4
Menggabungkan sel pada baris data untuk menampilkan satu nomor telepon yang berlaku bagi dua kolom/label kontak.
```html
<table border="1">
  <tr>
    <th>Name</th>
    <td>Jill</td>
  </tr>
  <tr>
    <th rowspan="2">Phone</th>
    <td>555-1234</td>
  </tr>
  <tr>
    <td>555-8745</td>
  </tr>
</table>
```

**Output:**
| Name | Jill |
| --- | --- |
| Phone | 555-1234 |
|  | 555-8745 |

### Contoh 5
Menambahkan baris ringkasan di bagian bawah tabel menggunakan `colspan` agar label total sejajar dengan kolom nilai.
```html
<table border="1">
  <tr>
    <th>Item</th>
    <th>Jumlah</th>
  </tr>
  <tr>
    <td>Buku Referensi</td>
    <td>12</td>
  </tr>
  <tr>
    <td>Jurnal Cetak</td>
    <td>8</td>
  </tr>
  <tr>
    <td colspan="2">Total Koleksi: 20</td>
  </tr>
</table>
```

**Output:**
| Item | Jumlah |
| --- | --- |
| Buku Referensi | 12 |
| Jurnal Cetak | 8 |
| Total Koleksi: 20 |  |

## Security and Privacy
- **Sanitasi Isi Sel**: Atribut `colspan` dan `rowspan` tidak memproses skrip secara langsung, tetapi konten di dalam `<th>`/`<td>` tetap harus disanitasi jika berasal dari input pengguna untuk mencegah serangan *Cross-Site Scripting* (XSS).
- **Pembatasan Nilai Rentang**: Hindari nilai `colspan` atau `rowspan` yang sangat besar atau dihasilkan secara dinamis tanpa batas agar tidak memicu *layout thrashing* atau *Denial of Service* (DoS) ringan pada peramban.
- **Privasi Data Tabular**: Pastikan tabel yang memuat data pribadi (nama, nomor telepon, jadwal) tidak terekspos pada halaman publik atau terindeks tanpa izin.

## Technical Summary
- **Kalkulasi Grid Tabel**: Peramban menghitung matriks sel berdasarkan jumlah kolom maksimum pada baris dan mengompensasi sel yang tertutupi oleh `colspan`/`rowspan` sehingga baris berikutnya tidak perlu menulis ulang `<td>` pada posisi tersebut.
- **Tumpang Tindih Sel**: Jika rentang `colspan` atau `rowspan` melebihi batas baris/kolom yang tersedia, peramban akan menyesuaikan lebar/tinggi grid secara otomatis, yang dapat menggeser struktur visual.
- **Aksesibilitas Pembaca Layar**: Penggunaan `<th>` yang tepat serta atribut `scope` atau `headers` membantu *screen reader* memetakan relasi header ke sel data yang digabung.

## Spesifications
| Spesifikasi | Status / Standar | Keterangan |
| --- | --- | --- |
| **HTML Living Standard (WHATWG)** | Living Standard | Mendefinisikan `colspan` dan `rowspan` pada elemen `<td>` dan `<th>`. |
| **ARIA / Accessibility Guidelines** | Best Practice | Mendukung navigasi tabel multi-level melalui `scope`, `headers`, dan `id`. |

## Compability
| Teknologi / Peramban | `colspan` | `rowspan` | Catatan Kompatibilitas |
| --- | --- | --- | --- |
| **Google Chrome** | Didukung | Didukung | Dukungan penuh sejak rilis awal |
| **Mozilla Firefox** | Didukung | Didukung | Dukungan penuh sejak rilis awal |
| **Apple Safari** | Didukung | Didukung | Dukungan penuh sejak rilis awal |
| **Microsoft Edge** | Didukung | Didukung | Dukungan penuh sejak rilis awal |
| **Opera** | Didukung | Didukung | Dukungan penuh sejak rilis awal |
| **Internet Explorer** | Didukung | Didukung | Didukung sejak versi lama (IE6+) |

## Reference
- W3Schools. (2026). *HTML Table Colspan and Rowspan*. Diakses pada 28 Desember 2026 dari https://www.w3schools.com/html/html_table_colspan_rowspan.asp