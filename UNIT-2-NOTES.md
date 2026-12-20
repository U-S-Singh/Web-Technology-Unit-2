# Unit 2 — HTML Fundamentals

HTML (HyperText Markup Language) describes the structure and meaning of web content. A valid page begins with `<!doctype html>` and contains `html`, `head`, and `body` elements.

## Basic structure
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
  <main><p>My first page.</p></main>
  <footer>© 2026</footer>
</body>
</html>
```

## Common elements
Headings `h1`–`h6`; paragraph `p`; link `a`; image `img`; lists `ul`, `ol`, `li`; tables `table`, `tr`, `th`, `td`; forms `form`, `label`, `input`, `select`, `textarea`, `button`.

## Semantic HTML
Use `header`, `nav`, `main`, `section`, `article`, and `footer` according to their meaning. Semantic markup improves structure and accessibility.

## Accessibility
Connect each input to a visible label, provide useful `alt` text for meaningful images, use descriptive link text, preserve heading order, and ensure keyboard navigation works.
