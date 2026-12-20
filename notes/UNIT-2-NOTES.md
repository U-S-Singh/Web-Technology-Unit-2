# Unit 2 — HTML Fundamentals

## What is HTML?
HTML (HyperText Markup Language) describes the structure and meaning of web content. Elements are written using tags and may have attributes.

## Basic document
```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Page</title>
</head>
<body>
  <header><h1>Welcome</h1></header>
  <main><p>My first semantic page.</p></main>
  <footer>© 2026</footer>
</body>
</html>
```

## Core elements
- Headings: `<h1>` to `<h6>`
- Paragraph: `<p>`
- Link: `<a href="...">`
- Image: `<img src="..." alt="...">`
- Lists: `<ul>`, `<ol>`, `<li>`
- Tables: `<table>`, `<tr>`, `<th>`, `<td>`
- Forms: `<form>`, `<label>`, `<input>`, `<select>`, `<textarea>`, `<button>`

## Semantic HTML
Use elements such as `header`, `nav`, `main`, `section`, `article`, and `footer` according to their meaning. Semantic structure helps accessibility and maintainability.

## Forms and accessibility
- Connect every input to a visible `label`.
- Use the correct input type (email, password, date, number).
- Add useful alternative text to meaningful images.
- Use buttons for actions and links for navigation.
- Group related controls with `fieldset` and `legend`.

## Good practices
Use lowercase element names, consistent indentation, meaningful titles, valid nesting, and descriptive link text.
