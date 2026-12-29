---
date: 2026-12-29T21:04:00+07:00
title: HTML Symbols
group: html
sorts: 91
terms: programing
owner: Ammadhita Aurelia Putri
description: An explanation regarding the use of HTML entities to display symbols and special characters on an HTML page.
---

## General

HTML Symbols merupakan cara untuk menampilkan simbol atau karakter khusus yang tidak tersedia secara langsung pada keyboard. Simbol tersebut dapat ditambahkan ke dalam halaman HTML menggunakan **HTML entities**.

HTML entities memiliki dua bentuk penulisan, yaitu menggunakan nama entity (*entity name*) atau nomor entity (*entity number*). Nomor entity dapat ditulis dalam bentuk desimal maupun heksadesimal. Ketiga bentuk tersebut dapat menghasilkan simbol yang sama.

Contohnya, simbol Euro (€) dapat ditampilkan menggunakan beberapa penulisan berikut:

- `&euro;` menggunakan nama entity.
- `&#8364;` menggunakan nomor desimal.
- `&#x20AC;` menggunakan nomor heksadesimal.

## Attribute

HTML Symbols tidak menggunakan atribut khusus. Simbol ditampilkan dengan menuliskan entity secara langsung di dalam elemen HTML. Penulisannya dapat menggunakan tiga bentuk berikut:

1. **Entity Name**: menggunakan nama khusus yang diawali tanda `&` dan diakhiri tanda `;`.
2. **Decimal Number**: menggunakan tanda `&#` diikuti nomor desimal dan diakhiri tanda `;`.
3. **Hexadecimal Number**: menggunakan tanda `&#x` diikuti nomor heksadesimal dan diakhiri tanda `;`.

Ketiga bentuk tersebut dapat digunakan untuk menampilkan karakter yang sama selama merujuk pada entity yang sesuai.

## Example

### Code Snippet 1 – Menampilkan Simbol Mata Uang

Contoh ini menggunakan entity untuk menampilkan simbol Euro (€), Pound (£), dan Bitcoin (₿) pada halaman HTML.

```html
<!DOCTYPE html>
<html>
<body>

<h2>Simbol Mata Uang</h2>

<p>Euro: &euro;</p>
<p>Pound: &pound;</p>
<p>Bitcoin: &#8383;</p>

</body>
</html>
```

**Output:**

Simbol Mata Uang

Euro: €

Pound: £

Bitcoin: ₿

### Code Snippet 2 – Menampilkan Simbol Panah

HTML entities juga dapat digunakan untuk menampilkan simbol arah seperti panah kiri, atas, kanan, dan bawah.

```html
<!DOCTYPE html>
<html>
<body>

<h2>Simbol Arah</h2>

<p>Kiri: &larr;</p>
<p>Atas: &uarr;</p>
<p>Kanan: &rarr;</p>
<p>Bawah: &darr;</p>

</body>
</html>
```

**Output:**

Simbol Arah

Kiri: ←

Atas: ↑

Kanan: →

Bawah: ↓

### Code Snippet 3 – Menampilkan Simbol Matematika

Contoh ini menggunakan entity matematika untuk menampilkan simbol seperti penjumlahan, keanggotaan himpunan, dan akar atau simbol terkait matematika lainnya.

```html
<!DOCTYPE html>
<html>
<body>

<h2>Simbol Matematika</h2>

<p>Jumlah: &sum;</p>
<p>Ada: &exist;</p>
<p>Anggota dari: &isin;</p>
<p>Kosong: &empty;</p>

</body>
</html>
```

**Output:**

Simbol Matematika

Jumlah: ∑

Ada: ∃

Anggota dari: ∈

Kosong: ∅

### Code Snippet 4 – Menampilkan Huruf Yunani

Huruf Yunani juga dapat ditampilkan menggunakan HTML entities. Contoh berikut menggunakan beberapa entity huruf Yunani seperti Alpha, Beta, Gamma, dan Delta.

```html
<!DOCTYPE html>
<html>
<body>

<h2>Huruf Yunani</h2>

<p>Alpha: &Alpha;</p>
<p>Beta: &Beta;</p>
<p>Gamma: &Gamma;</p>
<p>Delta: &Delta;</p>

</body>
</html>
```

**Output:**

Huruf Yunani

Alpha: Α

Beta: Β

Gamma: Γ

Delta: Δ

### Code Snippet 5 – Menggabungkan Beberapa Simbol

Contoh ini menggabungkan beberapa jenis entity dalam satu halaman HTML, yaitu simbol hak cipta, merek dagang, simbol hati, dan simbol kartu.

```html
<!DOCTYPE html>
<html>
<body>

<h2>Berbagai Simbol HTML</h2>

<p>Hak Cipta: &copy;</p>
<p>Merek Dagang: &trade;</p>
<p>Hati: &hearts;</p>
<p>Sekop: &spades;</p>
<p>Wajik: &diams;</p>

</body>
</html>
```

**Output:**

Berbagai Simbol HTML

Hak Cipta: ©

Merek Dagang: ™

Hati: ♥

Sekop: ♠

Wajik: ♦

## Security and Privacy

Penggunaan HTML entities pada dasarnya bertujuan menampilkan karakter khusus dalam halaman web, sehingga penulisannya perlu disesuaikan dengan entity yang tepat agar simbol dapat ditampilkan sebagaimana mestinya.

## Technical Summary

HTML Symbols memungkinkan pengguna menampilkan karakter khusus yang tidak tersedia pada keyboard melalui HTML entities. Penulisannya dapat menggunakan nama entity, nomor desimal, atau nomor heksadesimal. Halaman W3Schools juga memperlihatkan berbagai kelompok simbol, seperti simbol mata uang, panah, matematika, huruf Yunani, dan simbol lainnya.

## Spesifications

| Jenis Penulisan | Bentuk | Contoh | Hasil |
|---|---|---|---|
| Entity Name | `&nama;` | `&euro;` | € |
| Decimal Number | `&#nomor;` | `&#8364;` | € |
| Hexadecimal Number | `&#xnomor;` | `&#x20AC;` | € |

## Compability

HTML entities digunakan untuk menampilkan simbol dan karakter khusus dalam dokumen HTML. Halaman W3Schools menyediakan contoh entity berdasarkan nama maupun nomor karakter.

## Reference

W3Schools. (n.d.). *HTML Symbols*. https://www.w3schools.com/html/html_symbols.asp
