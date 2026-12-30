---
date: 2026-12-24 09:00:00 +0700
title: HTML Colors
group: HTML REFERENCES
sorts: 148
terms: Markup
owner: Intania Arzaqina
description: Specifying HTML and CSS colors using keywords, HEX, RGB/RGBA, and HSL/HSLA.
---
## General
Colors are used to style text, backgrounds, and borders on a web page. In HTML, they are usually applied with CSS, either through the `style` attribute or a stylesheet. The same color can be written as a keyword, HEX, RGB, or HSL value.

## Attribute

### Keyword
A predefined color name, such as `red`, `blue`, or `tomato`.

```html
<p style="color: tomato;">Keyword color</p>
```

### HEX
Written as `#RRGGBB`, where each pair sets red, green, and blue from `00` to `FF`.

```html
<p style="color: #2563eb;">HEX color</p>
```

### RGB and RGBA
`rgb()` sets red, green, and blue from 0 to 255. `rgba()` adds an alpha value from 0 (transparent) to 1 (opaque).

```html
<p style="color: rgb(37, 99, 235);">RGB color</p>
<p style="color: rgba(37, 99, 235, 0.5);">RGBA color</p>
```

### HSL and HSLA
`hsl()` sets hue (0 to 360), saturation, and lightness in percent. `hsla()` adds an alpha value.

```html
<p style="color: hsl(221, 83%, 53%);">HSL color</p>
<p style="color: hsla(221, 83%, 53%, 0.5);">HSLA color</p>
```

## Example

```html
<div style="background-color: #eff6ff; border: 2px solid rgb(37, 99, 235);">
  <h2 style="color: hsl(221, 83%, 53%);">HTML Colors</h2>
  <p style="color: black;">Colors make a page easier to read.</p>
</div>
```
