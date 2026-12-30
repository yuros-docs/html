---
date: 2026-12-29T02:35:00+07:00
title: "HTML  Forms Code Challenge"
group: "HTML"
sorts: 31
terms: "Markup"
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
Output yang ditampilkan adalah Name: [kolom input text]

###  code snipet 2
```html
   <form>
      <input type="checkbox" id="cake" name="vehicle" value="Cake">
      <label for="bike">I have a cake</label>
   </form>
```
Output: Menampilkan checkbox dengan teks "I have a cake"

###  code snipet 3
```html
   <form>
     <input type="radio" id="male" name="gender" value="Male">
     <label for="male">Male</label>
     <input type="radio" id="female" name="gender" value="Female">
     <label for="female">Female</label>
   </form>  
```
Output: Menampilkan dua pilihan radio button, yaitu Male dan Female

###  code snipet 4
```html
   <form>
     <label for="email">Email:</label>
     <input type="email" id="email" name="email">
     <input type="submit" value="Submit">
   </form>
```
Output: Menampilkan kolom email dan tombol Submit

###  code snipet 5
```html
   <form action="/action_page.php">
     <label for="fname">First name:</label>
     <input type="text" id="fname" name="fname">
     <input type="submit" value="Submit">
   </form>
```
Output: Menampilkan formulir HTML yang berisi kolom input untuk First name dan tombol Submit

## Security and Privacy
HTML Forms mengumpulkan data yang dimasukkan oleh pengguna. Data tersebut dapat dikirimkan ke server untuk diproses. Penggunaan formulir perlu memperhatikan keamanan data yang dikirimkan.

## Technical Summary
HTML Forms digunakan untuk membuat formulir pada halaman web. Elemen ini menyediakan berbagai jenis input, seperti text, email, radio button, checkbox, dan submit button untuk mengumpulkan data pengguna.

## Specifications
HTML Forms menggunakan elemen `<form>` sebagai wadah formulir dan elemen `<input>` untuk menerima data pengguna. Atribut seperti `type`, `id`, `name`, `value`, dan `action` digunakan untuk mengatur fungsi serta pengiriman data formulir.

## Compatibility
| Teknologi | Kompatibilitas |
| --- | --- |
| - | Tidak dibahas dalam materi |

## Reference
W3Schools. (n.d.). HTML forms. Retrieved 29 December 2026, from https://www.w3schools.com/html/html_forms.asp
