---
date: 2026-12-29T02:35:00+07:00
title: "HTML Entities Code Challenge"
group: "HTML"
sorts: 31
terms: "Programing"
owner: Nayla Izzati
description: "Learning how to use HTML Entities to display special characters on HTML pages"
---

## General
HTML Entities digunakan untuk menampilkan karakter khusus yang memiliki fungsi dalam HTML, contohnya adalah karakter kurang dari (<),
lebih dari(>), dan ampersand (&). Krakter khusus ditulis menggunakan nama entitas atau nomor entitas agara dapat ditampilkan pada halaman HTML.

## Attribute
| Atribut | Keterangan |
|---|---|
| `&lt;` | Menampilkan karakter kurang dari (`<`) |
| `&gt;` | Menampilkan karakter lebih dari (`>`) |
| `&amp;` | Menampilkan karakter ampersand (`&`) |
| `&quot;` | Menampilkan tanda kutip ganda (`"`) |
| `&apos;` | Menampilkan tanda kutip tunggal (`'`) |
| `&copy;` | Menampilkan simbol hak cipta (`©`) |
| `&reg;` | Menampilkan simbol merek dagang terdaftar (`®`) |
| `&trade;` | Menampilkan simbol merek dagang (`™`) |
| `&nbsp;` | Menampilkan spasi yang tidak terputus |
| `&euro;` | Menampilkan simbol mata uang Euro (`€`) |

## Example
###  code snipet 1
   <p>1290 &lt; 1728</p>
output: 1290 < 1728

###  code snipet 2
   <p>&copy; 2026</p>
output: © 2026

###  code snipet 3
   <p>100&nbsp;km/h</p>
output: 100 km/h

###  code snipet 4
   <p>Price Pizza: &euro;30</p>
output: Price Pizza: €30

###  code snipet 5
   <p>DDC &amp; Library</p>
output: DDC & Library

## Reference
W3Schools. (n.d.). HTML entities. Retrieved 29 December 2026, from https://www.w3schools.com/html/html_entities.asp
