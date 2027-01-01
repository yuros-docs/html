---
date: 2026-12-29T02:55:00+07:00
title: "HTML Lists Code Challenge"
group: "HTML"
sorts: 66
terms: "programing"
owner: Pajrian Dzaky Ramadhan
description: "Coding challenge practicing unordered lists (ul) and ordered lists (ol) with li items in HTML."
---

## General
Tantangan ini menguji pemahaman tentang cara membuat daftar tidak berurutan (`<ul>`) dan daftar berurutan (`<ol>`) di HTML.

Langkah yang diminta:
1. Buat *unordered list* (`<ul>`) dengan tiga item: Coffee, Tea, Milk.
2. Buat *ordered list* (`<ol>`) dengan tiga item: Wake up, Eat breakfast, Go to work.

## Attributes
| Tag | Fungsi |
|---|---|
| `<ul>` | Daftar berpoin (*unordered list*) |
| `<ol>` | Daftar bernomor (*ordered list*) |
| `<li>` | Item di dalam daftar |

## Example
**1. Daftar tidak berurutan (Shopping List)**
```html
<ul>
  <li>Coffee</li>
  <li>Tea</li>
  <li>Milk</li>
</ul>
```
**2. Daftar berurutan (Morning Routine)**
```html
<ol>
  <li>Wake up</li>
  <li>Eat breakfast</li>
  <li>Go to work</li>
</ol>
```
**3. Menggunakan heading untuk memisahkan daftar**
```html
<h1>My Day</h1>
<h2>Shopping List</h2>
<!-- ul di sini -->
<h2>Morning Routine</h2>
<!-- ol di sini -->
```
**4. Item daftar tunggal**
```html
<li>Coffee</li>
```
**5. Dokumen HTML lengkap**
```html
<!DOCTYPE html>
<html>
<body>
  <h1>My Day</h1>
  <h2>Shopping List</h2>
  <ul>
    <li>Coffee</li>
    <li>Tea</li>
    <li>Milk</li>
  </ul>
  <h2>Morning Routine</h2>
  <ol>
    <li>Wake up</li>
    <li>Eat breakfast</li>
    <li>Go to work</li>
  </ol>
</body>
</html>
```

## Security dan Privacy
Tidak ada dampak keamanan langsung pada daftar HTML statis.

## Technical Summary
Penggunaan `<ul>`, `<ol>`, dan `<li>` untuk mengelompokkan item secara rapi.

## Specification
Standar HTML5.

## Compatibility
Didukung semua browser.

## Referensi
W3Schools, *HTML Lists Code Challenge*: https://www.w3schools.com/html/html_challenges_lists.asp