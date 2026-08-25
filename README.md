# Responsive Navbar

A simple, responsive navigation bar built with HTML, CSS, and JavaScript. Logo on the left, navigation links on the right, collapsing into an animated hamburger menu on mobile screens.

## Features

- Clean, sticky navbar that stays fixed to the top while scrolling
- Logo left / links right layout on desktop
- Fully responsive — collapses into a hamburger menu at 768px and below
- Smooth slide-down animation for the mobile menu
- Hamburger icon animates into an "X" when opened
- Menu auto-closes when a link is clicked (mobile)
- Accessible: uses semantic HTML, `aria-label`, and `aria-expanded`

## Tech Stack

- HTML5
- CSS3 (Flexbox, Media Queries, Transitions)
- Vanilla JavaScript (DOM manipulation, event listeners)

## Folder Structure

```
navbar/
├── index.html
├── style.css
├── script.js
└── README.md
```

## How to Run

1. Download or clone the project files.
2. Open `index.html` directly in any web browser.
3. No build tools, servers, or dependencies required.

## How It Works

- **Desktop (>768px):** `.navbar-container` uses `display: flex` with `justify-content: space-between` to position the logo on the left and nav links on the right.
- **Mobile (≤768px):** A media query hides the horizontal link row and reveals a hamburger button. Clicking it toggles an `active` class that animates `.nav-links` open using `max-height`, and transforms the hamburger bars into an X.

## Customization

- Update link text/hrefs inside the `<ul class="nav-links">` in `index.html`.
- Change colors by editing the hex values in `style.css` (`#1f2937` background, `#60a5fa` hover accent).
- Adjust the mobile breakpoint by changing `max-width: 768px` in the media query.

## Author

Muhammad Kaif — Frontend Development Intern, Aptura Tech Solution (Batch 3)