---
date: "2026-12-29T01:50:00+07:00"
title: "HTML Global Attributes"
group: "HTML"
sorts: "38"
terms: "Programing"
owner: "Nayla Izzati"
description: "Explains HTML global attributes that can be used on all HTML elements to provide additional information and control element behavior"
---

## General
HTML Global Attributes adalah atribut yang digunakan pada satu elemen HTML, global attributes yang dibahas
meliputi ``hidden, data-*``, ``contenteditable``, ``spellcheck``, ``translate ``, dan ``dir``. 
Selain itu, terdapat juga atribut lain seperti ``tabindex``, ``draggable``, ``popover``, dan ``inert``.
## Attribute
| Atribut | Keterangan |
|---|---|
| `hidden` | Menyembunyikan elemen dari tampilan browser |
| `data-*` | Menyimpan informasi sendiri pada suatu elemen HTML |
| `contenteditable` | Memungkinkan pengguna mengubah teks secara langsung pada halaman |
| `spellcheck` | Mengaktifkan atau menonaktifkan pemeriksaan ejaan pada teks yang diketik pengguna |
| `translate` | Menentukan teks yang tidak boleh diterjemahkan oleh alat penerjemah browser |
| `dir` | Mengatur arah penulisan teks |
| `tabindex` | Mengatur urutan elemen ketika mendapatkan fokus keyboard |
| `draggable` | Memungkinkan pengguna menyeret elemen menggunakan mouse |
| `popover` | Mengubah elemen menjadi popover |
| `inert` | Membuat elemen beserta isinya tidak dapat diklik atau mendapatkan fokus |

## Example
###  code snipet 1
    <p>This paragraph is visible.</p>
    <p hidden>This paragraph is hidden.</p>

###  code snipet 2
    <li data-color="red">Apple</li>
    <li data-color="yellow">Banana</li>
    <li data-color="orange">Orange</li>
  </ul>

###  code snipet 3
    <textarea spellcheck="true">
    Spellcheck is on
    </textarea>

    <textarea spellcheck="false">
    Spellcheck is off
    </textarea>

###  code snipet 4
        <p contenteditable="true">
        Click here and change this text.
    </p>

###  code snipet 5
    <p>This text goes from left to right.</p>
    <p dir="rtl">
        This text goes from right to left!
    </p>

## Security and Privacy
Selain itu, atribut ``data-*`` menyimpan informasi pada elemen HTML yang nilainya tidak ditampilkan oleh browser

## Technical Summary
HTML Global Attributes memungkinkan pengembang memberikan informasi dan mengatur perilaku elemen HTML melalui atribut yang dapat digunakan secara umum. Atribut seperti ``hidden``, ``data-*``, ``contenteditable``, ``spellcheck``, ``translate``, dan ``dir`` memiliki fungsi yang berbeda sesuai kebutuhan penggunaannya.

## Spesifications
Tidak terdapat spesifikasi teknis khusus yang ditetapkan dalam dokumentasi

## Compability
HTML Global Attributes tidak memiliki kompabilitas dengan teknologi lain

## Reference
W3Schools. (n.d.). HTML global attributes. Retrieved December 29, 2026, from https://www.w3schools.com/html/html_global_attributes.asp
