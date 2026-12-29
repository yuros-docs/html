---
date: 2026-12-27T09:00:00+07:00
title: "HTML Browser Support"
group: "HTML"
sorts: 145
terms: "markup"
owner: Pasha Haikal Rabbaani
description: "The minimum browser versions that support each HTML element."
---

## General

Dokumentasi ini mencantumkan elemen HTML beserta versi minimum Chrome, Edge, Firefox, Safari, dan Opera yang mendukungnya. Tabel lengkapnya ada di bagian **Compatibility**.

## Attribute

| Atribut | Keterangan |
| :--- | :--- |
| Bahasa pemrograman | HTML |
| Tingkat | -- |
| Prasyarat | -- |
| Materi sebelumnya | HTML by Category |
| Materi lanjutan | HTML Attributes |
| Tags | -- |

## Example

### Code Snippet 1: Elemen `<details>` dan `<summary>`
```html
<details>
  <summary>Info Buku</summary>
  <p>Tersedia di rak lantai dua.</p>
</details>
```
**Output:**
```text
(Menampilkan "Info Buku"; teks detail muncul setelah diklik)
```

### Code Snippet 2: Elemen `<dialog>`
```html
<dialog open>
  <p>Data berhasil disimpan.</p>
</dialog>
```
**Output:**
```text
(Menampilkan kotak dialog berisi "Data berhasil disimpan.")
```

### Code Snippet 3: Elemen `<meter>`
```html
<label for="disk">Penyimpanan:</label>
<meter id="disk" value="0.6">60%</meter>
```
**Output:**
```text
(Menampilkan bilah pengukur yang terisi 60%)
```

### Code Snippet 4: Elemen `<progress>`
```html
<label for="unduh">Unduhan:</label>
<progress id="unduh" value="32" max="100">32%</progress>
```
**Output:**
```text
(Menampilkan bilah progres yang terisi 32%)
```

### Code Snippet 5: Elemen `<datalist>`
```html
<input list="bahasa" name="bahasa">
<datalist id="bahasa">
  <option value="HTML">
  <option value="CSS">
  <option value="JavaScript">
</datalist>
```
**Output:**
```text
(Kolom teks dengan saran HTML, CSS, dan JavaScript)
```
## Security and Privacy

Tidak ditemukan pada page HTML Tutorial Padding & Spacing

## Technical Summary

Tidak ditemukan pada page HTML Tutorial Padding & Spacing

## Spesifications

Tidak ditemukan pada page HTML Tutorial Padding & Spacing

## Compability

| Elemen | Chrome | Edge | Firefox | Safari | Opera |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<a>` | 4 | 6 | 2 | 3.1 | 15 |
| `<abbr>` | 4 | 7 | 2 | 4 | 15 |
| `<address>` | 4 | 11 | 2 | 3.1 | 15 |
| `<area>` | 4 | 11 | 2 | 3.1 | 15 |
| `<article>` | 5 | 9 | 4 | 5 | 11.5 |
| `<aside>` | 5 | 9 | 4 | 5 | 11.5 |
| `<audio>` | 4 | 9 | 3.5 | 3.1 | 11.5 |
| `<b>` | 4 | 6 | 2 | 3.1 | 15 |
| `<base>` | 4 | 6 | 2 | 3.1 | 15 |
| `<bdi>` | 16 | 79 | 10 | 6 | 15 |
| `<bdo>` | 15 | 11 | 10 | 4 | 15 |
| `<blockquote>` | 4 | 6 | 2 | 4 | 15 |
| `<body>` | 4 | 6 | 2 | 3.1 | 15 |
| `<br>` | 4 | 6 | 2 | 3.1 | 15 |
| `<button>` | 4 | 6 | 2 | 3.1 | 15 |
| `<canvas>` | 4 | 9 | 3.6 | 4 | 10 |
| `<caption>` | 4 | 6 | 2 | 4 | 15 |
| `<cite>` | 4 | 6 | 2 | 4 | 15 |
| `<code>` | 4 | 6 | 2 | 4 | 15 |
| `<col>` | 4 | 6 | 2 | 4 | 15 |
| `<colgroup>` | 4 | 6 | 2 | 4 | 15 |
| `<data>` | 62 | 14 | 22 | 10 | 49 |
| `<datalist>` | 69 | 79 | 110 | 12.1 | 64 |
| `<dd>` | 4 | 6 | 2 | 4 | 15 |
| `<del>` | 4 | 6 | 2 | 4 | 15 |
| `<details>` | 36 | 79 | 49 | 12 | 15 |
| `<dfn>` | 15 | 11 | 2 | 6 | 15 |
| `<dialog>` | 37 | 79 | 98 | 15.4 | 24 |
| `<div>` | 4 | 6 | 2 | 3.1 | 15 |
| `<dl>` | 4 | 6 | 2 | 4 | 15 |
| `<dt>` | 4 | 6 | 2 | 4 | 15 |
| `<em>` | 4 | 6 | 2 | 4 | 15 |
| `<embed>` | 4 | 6 | 2 | 4 | 12.1 |
| `<fieldset>` | 4 | 6 | 2 | 4 | 15 |
| `<figcaption>` | 8 | 9 | 4 | 5.1 | 11.5 |
| `<figure>` | 8 | 9 | 4 | 5.1 | 11.5 |
| `<footer>` | 5 | 9 | 4 | 5 | 11.5 |
| `<form>` | 4 | 6 | 2 | 3.1 | 15 |
| `<h1>` - `<h6>` | 4 | 6 | 2 | 3.1 | 15 |
| `<head>` | 4 | 6 | 2 | 3.1 | 15 |
| `<header>` | 5 | 9 | 4 | 5 | 11.5 |
| `<hr>` | 4 | 6 | 2 | 3.1 | 10 |
| `<html>` | 4 | 6 | 2 | 3.1 | 10 |
| `<i>` | 4 | 6 | 2 | 3.1 | 15 |
| `<iframe>` | 4 | 6 | 2 | 4 | 15 |
| `<img>` | 4 | 6 | 2 | 3.1 | 15 |
| `<input>` | 15 | 10 | 4 | 5.1 | 12.1 |
| `<ins>` | 4 | 6 | 2 | 4 | 15 |
| `<kbd>` | 4 | 6 | 2 | 4 | 15 |
| `<label>` | 4 | 6 | 2 | 4 | 15 |
| `<legend>` | 4 | 6 | 2 | 3.1 | 10 |
| `<li>` | 4 | 6 | 2 | 3.1 | 10 |
| `<link>` | 4 | 6 | 2 | 3.1 | 10 |
| `<main>` | 26 | 12 | 21 | 7 | 16 |
| `<map>` | 4 | 6 | 2 | 3.1 | 15 |
| `<mark>` | 7 | 9 | 4 | 5.1 | 11.5 |
| `<menu>` | 4 | 6 | 2 | 3.1 | 10 |
| `<meta>` | 4 | 6 | 2 | 3.1 | 10 |
| `<meter>` | 8 | 13 | 16 | 6 | 11.5 |
| `<nav>` | 5 | 9 | 4 | 5 | 11.5 |
| `<noscript>` | 4 | 6 | 2 | 3.1 | 15 |
| `<object>` | 4 | 6 | 2 | 3.1 | 15 |
| `<ol>` | 4 | 6 | 2 | 3.1 | 15 |
| `<optgroup>` | 4 | 6 | 2 | 3.1 | 15 |
| `<option>` | 4 | 6 | 2 | 3.1 | 15 |
| `<output>` | 10 | 13 | 4 | 7 | 11.5 |
| `<p>` | 4 | 6 | 2 | 3.1 | 15 |
| `<param>` | 4 | 6 | 2 | 3.1 | 15 |
| `<picture>` | 38 | 13 | 38 | 9.1 | 25 |
| `<pre>` | 4 | 6 | 2 | 3.1 | 15 |
| `<progress>` | 8 | 10 | 14 | 6 | 11.5 |
| `<q>` | 4 | 6 | 2 | 3.1 | 15 |
| `<rp>` | 5 | 6 | 38 | 5 | 15 |
| `<rt>` | 5 | 6 | 38 | 5 | 15 |
| `<ruby>` | 5 | 6 | 38 | 5 | 15 |
| `<s>` | 4 | 6 | 2 | 4 | 15 |
| `<samp>` | 4 | 6 | 2 | 3.1 | 15 |
| `<script>` | 4 | 6 | 2 | 3.1 | 12.1 |
| `<search>` | 118 | 118 | 118 | 17 | 104 |
| `<section>` | 5 | 9 | 4 | 5 | 11.5 |
| `<select>` | 4 | 6 | 2 | 3.1 | 10 |
| `<slot>` | 53 | 79 | 63 | 10 | 40 |
| `<small>` | 4 | 6 | 2 | 3.1 | 15 |
| `<source>` | 4 | 9 | 3.5 | 3.1 | 15 |
| `<span>` | 4 | 6 | 2 | 3.1 | 15 |
| `<strong>` | 4 | 6 | 2 | 4 | 15 |
| `<style>` | 4 | 6 | 2 | 3.1 | 10 |
| `<sub>` | 4 | 6 | 2 | 3.1 | 15 |
| `<summary>` | 12 | 79 | 49 | 6 | 15 |
| `<sup>` | 4 | 6 | 2 | 3.1 | 15 |
| `<svg>` | 4 | 9 | 3 | 3.2 | 10.1 |
| `<table>` | 4 | 6 | 2 | 3.1 | 10 |
| `<tbody>` | 4 | 6 | 2 | 3.1 | 10 |
| `<td>` | 4 | 6 | 2 | 3.1 | 10 |
| `<template>` | 35 | 15 | 22 | 9 | 22 |
| `<textarea>` | 4 | 6 | 2 | 3.1 | 10 |
| `<tfoot>` | 4 | 6 | 2 | 3.1 | 10 |
| `<th>` | 4 | 6 | 2 | 3.1 | 10 |
| `<thead>` | 4 | 6 | 2 | 3.1 | 10 |
| `<time>` | 62 | 14 | 22 | 7 | 49 |
| `<title>` | 4 | 6 | 2 | 3.1 | 15 |
| `<tr>` | 4 | 6 | 2 | 3.1 | 10 |
| `<track>` | 23 | 10 | 31 | 6 | 12.1 |
| `<u>` | 4 | 6 | 2 | 3.1 | 15 |
| `<ul>` | 4 | 6 | 2 | 3.1 | 15 |
| `<var>` | 4 | 6 | 2 | 3.1 | 15 |
| `<video>` | 4 | 9 | 3.5 | 3.1 | 11.5 |
| `<wbr>` | 4 | 12 | 2 | 3.2 | 10 |

## Reference

- W3Schools. (n.d.). *HTML reference - browser support*. Retrieved December 27, 2026, from https://www.w3schools.com/tags/ref_html_browsersupport.asp
