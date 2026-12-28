---

date: 2026-12-27T09:00:00+07:00

title: "HTML Language Codes"

group: "HTML"

sorts: 153

terms: "programing"

owner: Ghina Tsawab

description: "A reference for HTML language codes, explaining the lang attribute with a list of common codes and five example pages."

---

 

## General

 

HTML memakai kode bahasa dua huruf dari standar **ISO 639-1** untuk menyatakan bahasa sebuah halaman web. Kode tersebut ditulis pada atribut `lang` di tag `<html>`. Ini membantu browser dan mesin pencari mengenali bahasa halaman.

 

```html

<html lang="id">

```

 

### Beberapa Kode Bahasa

 

| Bahasa | Kode |

|---|---|

| Indonesia | `id` |

| Inggris | `en` |

| Arab | `ar` |

| Jepang | `ja` |

| Tionghoa (Cina) | `zh` |

| Prancis | `fr` |

| Jerman | `de` |

| Spanyol | `es` |

| Hindi | `hi` |

| Rusia | `ru` |

| Portugis | `pt` |

| Norwegia | `no` |

 

Daftar lengkapnya ada di halaman sumber.

 

## Attribute

 

| Atribut | Fungsi dalam dokumen |

|---|---|

| `lang` | Menyatakan bahasa halaman, ditulis di tag `<html>` |

| `dir="rtl"` | Membuat teks dibaca dari kanan ke kiri |

| `charset="UTF-8"` | Dipakai pada tag `<meta>` di setiap contoh |

 

## Example

 

### code snipet 1: Bahasa Indonesia

 

```html

<!DOCTYPE html>

<html lang="id">

<head>

<meta charset="UTF-8">

<title>Toko Buah</title>

</head>

<body>

<p>Selamat datang di toko buah.</p>

</body>

</html>

```

 

Kode `id` menandakan halaman berbahasa Indonesia.

 

### code snipet 2: Bahasa Inggris

 

```html

<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<title>Fruit Shop</title>

</head>

<body>

<p>Welcome to our fruit shop.</p>

</body>

</html>

```

 

Artinya: "Selamat datang di toko buah kami."

 

### code snipet 3: Bahasa Arab

 

```html

<!DOCTYPE html>

<html lang="ar" dir="rtl">

<head>

<meta charset="UTF-8">

<title>???????</title>

</head>

<body>

<p>??? ??? ??????.</p>

</body>

</html>

```

 

Artinya: "Saya suka apel." Atribut `dir="rtl"` membuat teks dibaca dari kanan ke kiri.

 

### code snipet 4: Bahasa Jepang

 

```html

<!DOCTYPE html>

<html lang="ja">

<head>

<meta charset="UTF-8">

<title>??</title>

</head>

<body>

<p>?????????</p>

</body>

</html>

```

 

Artinya: "Saya suka apel."

 

### code snipet 5: Bahasa Prancis

 

```html

<!DOCTYPE html>

<html lang="fr">

<head>

<meta charset="UTF-8">

<title>Fruits</title>

</head>

<body>

<p>J'aime les pommes.</p>

</body>

</html>

```

 

Artinya: "Saya suka apel."

 

## Security and Privacy

 

Dokumen sumber tidak memuat informasi tentang keamanan dan privasi.

 

## Technical Summary

 

- Kode bahasa dua huruf berasal dari standar ISO 639-1.

- Kode ditulis pada atribut `lang` di tag `<html>`.

- Halaman berbahasa Arab memakai `dir="rtl"`.

 

## Spesifications

 

| Item | Keterangan |

|---|---|

| Teknologi | HTML |

| Standar kode bahasa | ISO 639-1 |

| Atribut | `lang` |

 

## Compability

 

Dokumen sumber tidak memuat data versi browser. Hubungan dengan teknologi lain yang disebutkan:

 

| Teknologi | Peran |

|---|---|

| Browser | Mengenali bahasa halaman |

| Mesin pencari | Mengenali bahasa halaman |

 

## Reference

 

- *Referensi kode bahasa HTML* [Dokumen teks]. (n.d.). HTML_Language_Codes.txt.
