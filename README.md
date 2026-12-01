# Simple Page Stylesheet

A lightweight, dependency-free CSS stylesheet for a clean, minimal web page layout with a centered header, horizontal navigation, and a simple main content area with link lists.

No frameworks, no build tools, no JavaScript. Just plain CSS.

## Features

- Clean, readable `Arial` typography
- Centered header with a light gray background
- Horizontal navigation menu (inline list items, no bullets)
- Minimal main content area with unstyled link lists
- Easy to read, easy to customize

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/NawfalOxe/your-repo-name.git
cd your-repo-name
```

### 2. Link the stylesheet in your HTML

Add this inside the `<head>` of your HTML file:

```html
<link rel="stylesheet" href="style.css">
```

### 3. Use the expected HTML structure

The stylesheet targets the following elements, so your markup should look something like this:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Page</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header>
    <h1>My Website</h1>
    <nav>
      <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">About</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <h2>Section Title</h2>
    <ul>
      <li><a href="#">First link</a></li>
      <li><a href="#">Second link</a></li>
      <li><a href="#">Third link</a></li>
    </ul>
  </main>

</body>
</html>
```

## Style Reference

| Selector | What it does |
| --- | --- |
| `body` | Sets the base font to Arial (sans-serif fallback) |
| `header` | Light gray background (`#eee`), 10px padding, centered text |
| `nav ul` | Removes bullets and default padding from the nav list |
| `nav ul li` | Displays nav items inline with a 10px right margin |
| `nav ul li a` | Removes underlines and sets link color to black |
| `main` | Adds a 10px margin around the content area |
| `main h2` | Removes the default top margin from section headings |
| `main ul` | Removes bullets and default padding from content lists |
| `main ul li` | Adds 5px spacing below each list item |
| `main ul li a` | Removes underlines and sets link color to black |

## Customization

Want to change the look? Here are a few quick tweaks:

**Change the font**

```css
body {
  font-family: 'Helvetica Neue', Helvetica, sans-serif;
}
```

**Change the header color**

```css
header {
  background-color: #1a1a2e;
  color: #fff;
}
```

**Add a hover effect to links**

```css
nav ul li a:hover,
main ul li a:hover {
  text-decoration: underline;
}
```

## Project Structure

```
.
├── index.html
├── style.css
└── README.md
```

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge).

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to open an issue or submit a pull request.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m "Add my feature"`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a pull request

## License

This project is licensed under the [MIT License](LICENSE).
