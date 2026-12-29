---
date: 2026-12-29T02:35:00+07:00
title: "HTML  Forms Code Challenge"
group: "HTML"
sorts: 31
terms: "Programing"
owner: Nayla Izzati
description: "Learning how to use HTML Forms to collect user input using various form elements"
---

## General
HTML Forms adalah tempat untuk mengumpulkan informasi atau input dari pengguna data. Data yang dimasukan oleh pengguna biasanya dikirimkan ke server untuk diprose. Selain itu, HTML Fors berisi berbagai elemen seperti kolom teks, radio butten, checkbox, dan tombol submit.

## Attribute
| Atribut | Keterangan |
|---|---|
| `type` | Menentukan jenis input yang digunakan |
| `id` | Memberikan identitas pada elemen input |
| `name` | Menentukan nama input untuk mengirimkan data |
| `value` | Menentukan nilai dari elemen input |
| `for` | Menghubungkan label dengan elemen input berdasarkan ID |
| `action` | Menentukan alamat tujuan pengirim data formulir |

## Example
###  code snipet 1
```html
   <form>
      <label for="name">Name:</label>
      <input type="text" id="name" name="name">
```
output yang ditampilkan adalah Name: [kolom input text]

###  code snipet 2
```html
   <form>
      <input type="checkbox" id="cake" name="vehicle" value="Cake">
      <label for="bike">I have a cake</label>
   </form>
```
output yang ditampilkan adalah terdapat checkbox dan text I have cake


## Reference
W3Schools. (n.d.). HTML forms. Retrieved 29 December 2026, from https://www.w3schools.com/html/html_forms.asp
