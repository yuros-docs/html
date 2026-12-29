---
date: 2026-12-29T21:04:00+07:00
title: HTML Country Codes
group: html
sorts: 149
terms: programing
owner: Ammadhita Aurelia Putri
description: Explanation of ISO country codes and their use with language codes in the lang attribute in HTML.
---

## General

HTML Country Codes merupakan kode negara yang dapat digunakan sebagai tambahan pada kode bahasa di dalam atribut `lang`. Penggunaan kode ini membantu menunjukkan bahasa sekaligus negara yang berkaitan dengan halaman web.

Kode bahasa dan kode negara memiliki susunan yang berbeda. Dua karakter pertama menunjukkan bahasa yang digunakan pada halaman web, sedangkan dua karakter terakhir menunjukkan negaranya.

Sebagai contoh, penulisan `lang="en-US"` menunjukkan bahwa bahasa yang digunakan adalah bahasa Inggris dengan kode negara Amerika Serikat.

Selain itu, setiap negara memiliki kode ISO tersendiri yang umumnya terdiri dari dua huruf. Beberapa contohnya adalah:

| Negara | Kode ISO |
|---|---|
| Indonesia | ID |
| United States (Amerika Serikat) | US |
| United Kingdom (Britania Raya) | GB |
| Japan (Jepang) | JP |
| Australia | AU |
| Malaysia | MY |
| Singapore (Singapura) | SG |
| France (Prancis) | FR |
| Germany (Jerman) | DE |
| Canada (Kanada) | CA |

## Attribute

Atribut yang digunakan dalam materi ini adalah `lang`. Atribut tersebut berfungsi untuk menentukan bahasa pada elemen HTML, termasuk bahasa utama dokumen.

Kode negara dapat ditambahkan setelah kode bahasa dengan menggunakan tanda hubung (`-`). Bentuk penulisannya adalah:

```html
<html lang="kode-bahasa_kode-negara">
```

Contoh penulisan yang terdapat pada W3Schools:

```html
<html lang="en-US">
...
</html>
```

Kode `en` menunjukkan bahasa Inggris, sedangkan `US` menunjukkan negara Amerika Serikat.

## Example

### Code Snippet 1 – Menentukan Bahasa Inggris untuk Amerika Serikat

Contoh ini menggunakan kode `en-US` untuk menunjukkan bahwa halaman web menggunakan bahasa Inggris dengan kode negara Amerika Serikat.

```html
<!DOCTYPE html>
<html lang="en-US">
<head>
    <title>United States</title>
</head>
<body>

    <h1>Welcome</h1>
    <p>This page uses English for the United States.</p>

</body>
</html>
```

**Output:**

Welcome

This page uses English for the United States.

### Code Snippet 2 – Menentukan Kode Negara Indonesia

Contoh ini menggunakan kode `en-ID`. Kode `en` menunjukkan bahasa Inggris, sedangkan `ID` merupakan kode ISO untuk Indonesia.

```html
<!DOCTYPE html>
<html lang="en-ID">
<head>
    <title>Indonesia</title>
</head>
<body>

    <h1>Welcome to Indonesia</h1>
    <p>This is an example of a country code.</p>

</body>
</html>
```

**Output:**

Welcome to Indonesia

This is an example of a country code.

### Code Snippet 3 – Menentukan Kode Negara Britania Raya

Contoh ini menggunakan kode `en-GB`, yaitu kode bahasa Inggris yang ditambahkan dengan kode negara Britania Raya.

```html
<!DOCTYPE html>
<html lang="en-GB">
<head>
    <title>United Kingdom</title>
</head>
<body>

    <h1>United Kingdom</h1>
    <p>Country code: GB</p>

</body>
</html>
```

**Output:**

United Kingdom

Country code: GB

### Code Snippet 4 – Menentukan Kode Negara Jepang

Contoh ini menggunakan kode `en-JP`. Dua karakter pertama menunjukkan bahasa Inggris, sedangkan `JP` merupakan kode negara Jepang.

```html
<!DOCTYPE html>
<html lang="en-JP">
<head>
    <title>Japan</title>
</head>
<body>

    <h1>Japan</h1>
    <p>Country code: JP</p>

</body>
</html>
```

**Output:**

Japan

Country code: JP

### Code Snippet 5 – Menentukan Kode Negara Australia

Contoh terakhir menggunakan kode `en-AU` untuk menunjukkan bahasa Inggris dengan kode negara Australia.

```html
<!DOCTYPE html>
<html lang="en-AU">
<head>
    <title>Australia</title>
</head>
<body>

    <h1>Australia</h1>
    <p>Country code: AU</p>

</body>
</html>
```

**Output:**

Australia

Country code: AU

## Security and Privacy

Penggunaan kode negara pada atribut `lang` membantu memberikan informasi mengenai bahasa dan negara yang ditetapkan pada dokumen HTML, sehingga penulisannya perlu disesuaikan dengan kode yang tepat.

## Technical Summary

HTML Country Codes digunakan untuk menambahkan informasi negara pada kode bahasa melalui atribut `lang`. Dua karakter pertama menunjukkan bahasa, sedangkan dua karakter terakhir menunjukkan negara. W3Schools menyediakan daftar kode ISO dua huruf untuk berbagai negara yang dapat digunakan sebagai referensi dalam penulisan HTML.

## Spesifications

| Keterangan | Penjelasan |
|---|---|
| Atribut | `lang` |
| Kode bahasa | Dua karakter pertama |
| Kode negara | Dua karakter terakhir |
| Pemisah | Tanda hubung (`-`) |
| Format contoh | `en-US` |
| Kode negara | Menggunakan kode ISO dua huruf |

## Compability

Kode negara dapat ditambahkan pada atribut `lang` dalam dokumen HTML. Penulisannya mengikuti susunan kode bahasa terlebih dahulu, kemudian diikuti kode negara.

## Reference

W3Schools. (n.d.). *HTML ISO Country Code Reference*. https://www.w3schools.com/tags/ref_country_codes.asp
