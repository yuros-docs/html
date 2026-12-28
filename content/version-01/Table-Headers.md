---
date: 2026-12-24 09:00:00 +0700
title: Table Headers
group: HTML TUTORIAL
sorts: 98
terms: programming
owner: Intania Arzaqina
description: Defining column and row header cells in HTML tables using the th element.
---

## General
The `<th>` element defines header cells in an HTML `<table>` to label columns or rows.

## Attribute
- `scope="col"`, `scope="row"`, `colspan`, `rowspan`

## Example
```html
<table>
  <thead>
    <tr>
      <th scope="col">Topic</th>
      <th scope="col">Count</th>
    </tr>
  </thead>
</table>
