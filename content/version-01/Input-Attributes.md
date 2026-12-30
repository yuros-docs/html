---
date: 2026-12-24 09:00:00 +0700
title: Input Attributes
group: HTML FORMS
sorts: 109
terms: Markup
owner: Intania Arzaqina
description: Controlling HTML form input behavior, validation, and states with input attributes.
---

## General
Attributes on `<input>` control data types, validation rules, defaults, and interaction states in forms.

## Attribute

### type
Defines the kind of input, such as text, email, or password.

```html
<input type="password" name="password">
```

### name
Identifies the input's data when the form is submitted.

```html
<input type="text" name="username">
```

### value
Sets the initial value of the input.

```html
<input type="text" name="city" value="Jakarta">
```

### placeholder
Shows a short hint while the input is empty.

```html
<input type="text" name="fullname" placeholder="Your full name">
```

### required
The input must be filled in before the form can be submitted.

```html
<input type="email" name="email" required>
```

### readonly
The value cannot be edited, but it is still submitted.

```html
<input type="text" name="code" value="A001" readonly>
```

### disabled
The input cannot be used, and its value is not submitted.

```html
<input type="text" name="country" value="Indonesia" disabled>
```

### pattern
Sets a regular expression that the value must match.

```html
<input type="text" name="zip" pattern="[0-9]{5}" title="Enter 5 digits">
```

## Example

```html
<form>
  <input type="email" name="email" placeholder="name@example.com" required>
  <button type="submit">Send</button>
</form>
```
