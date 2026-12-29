---
date: 2026-12-27T09:00:00+07:00
title: "Responsive"
group: "HTML"
sorts: "84"
terms: "programming"
owner: "Divania Choirunnisa"
description: "This documentation talking about HTML Responsive web design"
---

## General
### HTML Responsive Web Design
Responsive Web Design merupakan teknik pembuatan halaman web agar tampilannya tetap baik ketika dibukan dengan berbagai perangkat. Desain ini memungkinkan halaman web menyesuaikan ukuran layar dan area tampilan secara otomatis.

Penerapannya memakai HTML dan CSS untuk mengatur ukuran elemen, dan menyesuaikan halamannya agar sesuai dengan berbagai perangkat.

### Mengatur Viewport
Supaya halaman web responsif, tambahkan tag <meta> pada setiap halaman HTML.  

`<meta name="viewport" content="width=device-width, initial-scale=1.0">` 

Kode tersebut mengatur viewport halaman sehingga browser dapat menyesuaikan dimensi dan skala tampilan berdasarkan perangkat yang digunakan.  
Berikut contoh halaman web dengan dan tanpa tag `<meta>`:
![Perbedaan tampilan halaman web](https://i.imgur.com/XnfZ3GU.png)

### Gambar Responsif
Gambar yang ukurannya dapat disesuaikan berdasarkan perangkat yang digunakan. 

**1. Menggunakan Properti Width**
Jika properti CSS `width` diatur menjadi 100%, ukuran gambar akan mengikuti lebar area browser, baik ketika diperbesar maupun diperkecil.
**Contoh:**
`<img src="img_girl.jpg" style="width:100%;">` 
Namun, penggunaan width: 100% memungkinkan gambar diperbesar melebihi ukuran aslinya. Sebab itu, dalam kondisi tertentu, properti max-width lebih disarankan.

**2. Menggunakan Properti Max-Width** 
Jika properti `max-width` 100% gambar dapat diperkecil sesuai kebutuhan, tetapi tidak akan diperbesar melebihi ukuran aslinya.
**Contoh:**
`<img src="img_girl.jpg" style="max-width:100%;height:auto;">`

**3. Menampilkan Gambar Berbeda berdasarkan Lebar Browser**
Elemen HTML `<picture>` memungkinkan penggunaan gambar yang berbeda berdasarkan ukuran jendela browser. Dengan mengubah lebar browser, gambar yang ditampilkan dapat ikut berubah sesuai kondisi yang ditentukan.
**Contoh:**
```
<picture>
  <source srcset="img_smallflower.jpg" media="(max-width: 600px)">
  <source srcset="img_flowers.jpg" media="(max-width: 1500px)">
  <source srcset="flowers.jpg">
  <img src="img_smallflower.jpg" alt="Flowers">
</picture>
```
### Ukuran Teks Responsif
Ukuran teks dapat diatur menggunakan satuan `VW` (viewport width). Dengan satuan ini, ukuran teks akan menyesuaikan lebar jendela browser.  
**Contoh:**
`<h1 style="font-size:10vw">Hello World</h1>`
Viewport adalah area tampilan browser. Satu `VW` sama dengan 1% dari lebar viewport. Contoh, lebar viewport adalah 50 cm, maka 1 `VW` bernilai 0,5 cm.

### Media Queries
Selain menyesuaikan ukuran gambar dan teks, halama web responsif juga bisa menggunakan *media queries* yang memungkinkan pengaturan gaya CSS yang berbeda berdasarkan ukuran jendela browser.
**Contoh:**
```
<style>
.left, .right {
  float: left;
  width: 20%; /* The width is 20%, by default */
}

.main {
  float: left;
  width: 60%; /* The width is 60%, by default */
}

/* Use a media query to add a breakpoint at 800px: */
@media screen and (max-width: 800px) {
  .left, .main, .right {
    width: 100%; /* The width is 100%, when the viewport is 800px or smaller */
  }
}
</style>
```
### Contoh Halaman Web Responsif
Halaman web responsif dirancang agar tampilannya tetap baik ketika dibuka melalui perangkat kecil maupun besar.

### Framework Responsive Web Design
Berbagai framework CSS populer mendukung desin responsif. Framework tersebut gratis dan mudah digunakan.
**1. W3.CSS**  
W3.CSS merupakan framework CSS modern yang secara bawaan mendukung tampilan untuk komputer, tablet, dan ponsel. Framework ini ukurannya lebih kecil dan kinerjanya lebih cepat dibanding framework sejenis. W3.CSS juga bisa digunakan tanpa bergantung pada jQuery maupun library JavaScript lainnya.

**Contoh kode:**
```
<!DOCTYPE html>
<html>
<head>
<title>W3.CSS</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="https://www.w3schools.com/w3css/4/w3.css">
</head>
<body>

<div class="w3-container w3-green">
  <h1>W3Schools Demo</h1> 
  <p>Resize this responsive page!</p> 
</div>

<div class="w3-row-padding">
  <div class="w3-third">
    <h2>London</h2>
    <p>London is the capital city of England.</p>
    <p>It is the most populous city in the United Kingdom,
    with a metropolitan area of over 13 million inhabitants.</p>
  </div>

  <div class="w3-third">
    <h2>Paris</h2>
    <p>Paris is the capital of France.</p> 
    <p>The Paris area is one of the largest population centers in Europe,
    with more than 12 million inhabitants.</p>
  </div>

  <div class="w3-third">
    <h2>Tokyo</h2>
    <p>Tokyo is the capital of Japan.</p>
    <p>It is the center of the Greater Tokyo Area,
    and the most populous metropolitan area in the world.</p>
  </div>
</div>

</body>
</html>
```
**2. Bootstrap**
Bootstrap merupakan salah satu framework CSS yang populer.  
**Contoh Kode:**
```
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Bootstrap 5 Example</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.3/dist/js/bootstrap.bundle.min.js"></script>
</head>
<body>

<div class="container-fluid p-5 bg-primary text-white text-center">
  <h1>My First Bootstrap Page</h1>
  <p>Resize this responsive page to see the effect!</p> 
</div>
  
<div class="container mt-5">
  <div class="row">
    <div class="col-sm-4">
      <h3>Column 1</h3>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit...</p>
      <p>Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris...</p>
    </div>
    <div class="col-sm-4">
      <h3>Column 2</h3>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit...</p>
      <p>Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris...</p>
    </div>
    <div class="col-sm-4">
      <h3>Column 3</h3>        
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit...</p>
      <p>Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris...</p>
    </div>
  </div>
</div>

</body>
</html>
```
## Attribute
| **Atribut** | **Fungsi** |
|---------|----------|
| `name` | Menentukan nama metadata, seperti `viewport`. |
| `content` | Mengatur lebar dan skala awal viewport. |
| `src` | Menentukan sumber gambar. |
| `srcset` | Menentukan sumber gambar alternatif. |
| `media` | Menentukan kondisi media untuk menampilkan gambar. |
| `alt` | Menyediakan teks alternatif untuk gambar. |
| `style` | Mengatur gaya elemen. |
| `width` | Mengatur lebar elemen. |
| `max-width` | Membatasi lebar maks elemen. |
| `height` | mengatur tinggi elemen. |
| `font-size` | Mengatur ukuran teks. |
| `class` | Mengelompokkan elemen. |

## Example
Berikut lima contoh HTML Responsive Web Design beserta hasil tampilannya untuk menunjukkan perubahan halaman web berdasarkan lebar browser.
###  code snipet 1 - Media Queries
**Contoh Kode:**
```
<style>
.left, .right {
  float: left;
  width: 20%; /* Lebar 20%(default) */
}
.main {
  float: left;
  width: 60%; /* Lebar 60% (default) */
}
/* Pakai media query untuk menambahkan breakpoint pada 800px: */
@media screen and (max-width: 800px) {
  .left, .main, .right {
    width: 100%; /* Lebarnya jadi 100% ketika viewport berukuran 800px atau kurang*/
  }
}
</style>
```
**Output:**
1. Ketiga kotak menjadi vertikal ketika lebar browser 800px atau kurang dari 800px.
![gambar](https://i.imgur.com/vcTcyzg.png)
2. Ketiga kotak menjadi horizontal ketika lebar browser 800px.
![gambar](https://i.imgur.com/a4ig7qb.png)


###  code snipet 2 - Gambar Responsif: Menggunakan Properti Width
```
<img src="https://i.imgur.com/temdVbE.jpeg" style="width:100%;">
```
**Output:**
1.
 ![gambar](https://i.imgur.com/CnHRZlI.png)  
2. 
![gambar](https://i.imgur.com/JvIWiJa.png)

Dari kedua contoh tersebut terlihat bahwa ukuran gambar tidak menyesuaikan lebar browser.

###  code snipet 3 - Gambar Responsif: Menggunakan Properti Max-Width
```
<img src="https://i.imgur.com/temdVbE.jpeg" style="max-width:100%;height:auto;">
```
**Output:**
1. 
![gambar](https://i.imgur.com/2s5aAiW.png)
2. 
![gambar](https://i.imgur.com/6rbVXU6.png)  
Dari kedua contoh tersebut terlihat bahwa gambar menyesuaikan lebar browser. Dan ketiks browser diperbesar, ukuran gambar tidak lebih besar dari ukuran aslinya.

###  code snipet 4 - Gambar Responsif: Menampilkan Gambar Berbeda berdasarkan Lebar Browser
```
<picture>
  <source srcset="https://i.imgur.com/u5nJl1j.jpeg" media="(max-width: 600px)">
  <img src="https://i.imgur.com/9ByiSCQ.jpeg" alt="myPics">
</picture>
```
**Output:**

1.
![gambar](https://i.imgur.com/BOGsPQt.png) 

2. 
![gambar](https://i.imgur.com/lh3SxOn.png)

Ketika lebar browser kurang dari atau sama dengan 600px, gambar yang ditampilkan seperti pada output pertama. Sedangkan, gambar pada output kedua muncul ketika lebar browser lebih dari 600px.

###  code snipet 5 - Ukuran Teks Responsif

`<h1 style="font-size:12vw">Life was like a box of chocolates</h1>`

**Output:**  
1. 
![gambar](https://i.imgur.com/C6STywK.png)
2. 
![gambar](https://i.imgur.com/3urzjuE.png)


## Security and Privacy
Halaman ini tidak membahas secara khusus mengenai keamanan dan privasi.

## Technical Summary
HTML Responsive Web Design mengkombinasikan HTML dan CSS untuk menyesuaikan tampilan halaman web. Penerapannya meliputi pengaturan viewport, penggunaan ukuran relatif, gambar responsif, dan media queries untuk mengatur tampilan berdasarkan lebar browser.

## Spesifications
Berikut beberapa spesifikasi teknisnya:
| **Spesifikasi** | **Keterangan** |
|----------------|-----------------|
| Teknologi | HTML dan CSS |
| Jenis desain | Responsive Web Design |
| Satuan Ukuran | `%`, `VW`, dan `px` |
| Pengaturan viewport | `<meta name="viewport"> |
| Pengaturan gambar | `width`, `max-width`, dan `<picture>` |
| Pengaturan teks | `font-size` |
| Pengaturan tata letak | Media queries |
| Framework pendukung | W3.CSS dan Bootstrap |

## Compability
| **Browser** | **Kompatibilitas** |
|-----|------|
| Google Chrome | Kompatibel |
Mozilla Firefox | Kompatibel
Microsoft Edge | Kompatibel
Safari | Kompatibel
Opera | Kompatibel

## Reference
- W3Schools. (n.d). *HTML responsive web design*. https://www.w3schools.com/html/html_responsive.asp 
