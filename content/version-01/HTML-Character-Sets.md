---
date: 2026-12-24 09:00:00 +0700
title: HTML Character Sets
group: HTML REFERENCES
sorts: 147
terms: Markup
owner: Intania Arzaqina
description: Configuring UTF-8 character encoding in HTML documents for accurate browser rendering.
---

## General
A character set is a collection of characters, and a character encoding defines how those characters are stored as bytes. Browsers need the correct encoding to display text properly. If it is wrong, letters and symbols may appear as unreadable characters. UTF-8 is the standard encoding for HTML documents and supports almost all languages, symbols, and emoji.

## Attribute

### charset
The `charset` attribute of the `<meta>` element declares the document's encoding. Place it inside `<head>`, within the first 1024 bytes of the file.

```html
<meta charset="UTF-8">
```

## Common Character Sets

### ASCII
Contains 128 characters, including English letters, digits, and basic symbols.

### ISO-8859-1
Contains up to 256 characters and supports many Western European languages.

### UTF-8
Encodes all Unicode characters using one to four bytes. It is compatible with ASCII.

## Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Character Sets</title>
</head>
<body>
  <p>English: Hello</p>
  <p>Japanese: こんにちは</p>
  <p>Symbols: © € ✓ 😊</p>
</body>
</html>
```
