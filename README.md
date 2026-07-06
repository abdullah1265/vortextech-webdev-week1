# Personal Portfolio Page

A single-page personal portfolio website built with plain HTML and CSS, as part of the Web Development Internship Track (Beginner level).

## Live Preview

Open `index.html` in any web browser — no build steps or dependencies required.

## Project Structure

```
portfolio-week1/
├── index.html   # Page structure and content
├── style.css    # All styling (no inline styles)
└── README.md    # This file
```

## Features

- **Semantic HTML5** — `<header>`, `<main>`, `<section>`, and `<footer>` tags used throughout
- **Four content sections** — Header (name + title), About, Skills, and Contact
- **Flexbox layout** — used for the skills list and contact links so they wrap naturally on smaller screens
- **Responsive design** — adapts to both desktop and mobile widths, with a `@media (max-width: 600px)` breakpoint for smaller screens
- **Simple, consistent color scheme** — three colors (navy, gold, cream) defined once as CSS variables and reused across the page

## Customizing

1. Open `index.html` and replace the placeholder name, title, bio, skills, and contact links with your own.
2. Open `style.css` and adjust the color variables at the top of the file (`--navy`, `--gold`, `--cream`, `--charcoal`) to change the color scheme everywhere at once.
3. Fonts are loaded from Google Fonts via `<link>` tags in the `<head>` — swap the font names in both the `<link>` tag and the CSS `font-family` declarations to use different fonts.

## Testing Responsiveness

- Resize the browser window narrow, or
- Right-click → **Inspect** → toggle the device toolbar in Chrome DevTools to preview mobile widths.

## Author

Muhammad Abdullah — [abdulshad1265@gmail.com](mailto:abdulshad1265@gmail.com)
