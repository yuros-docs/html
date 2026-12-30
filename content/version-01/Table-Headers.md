---
date: 2026-12-24 09:00:00 +0700
title: Table Headers
group: HTML TUTORIAL
sorts: 98
terms: Markup
owner: Intania Arzaqina
description: Defining column and row header cells in HTML tables using the th element.
---

## General
The `<th>` element defines header cells in an HTML `<table>` to label columns or rows. Browsers usually display its text bold and centered. Header cells also help screen readers understand which data belongs to which column or row, so tables are more accessible.

## Attribute

### scope
Specifies which cells a header applies to, such as `col` for a column, `row` for a row, or `colgroup` for a group of columns.

### colspan
Makes a cell span more than one column.

### rowspan
Makes a cell span more than one row.

## Example

```html
<table>
  <thead>
    <tr>
      <th scope="col" rowspan="2">Name</th>
      <th scope="colgroup" colspan="2">Score</th>
    </tr>
    <tr>
      <th scope="col">Math</th>
      <th scope="col">English</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Alya</th>
      <td>90</td>
      <td>85</td>
    </tr>
    <tr>
      <th scope="row">Budi</th>
      <td>80</td>
      <td>88</td>
    </tr>
  </tbody>
</table>
```
