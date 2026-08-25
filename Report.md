# Task 1 Report — Responsive Navbar

**Internship:** Aptura Tech Solution — Batch 3, Frontend Development
**Task:** Task 1 — Responsive Navbar
**Submitted by:** Muhammad Kaif

## Objective

Build a simple, responsive navigation bar following industry best practices, with the logo positioned on the left and navigation links on the right, adapting cleanly to mobile screen sizes.

## What Was Built

A navbar component with:
- A logo/brand on the left and a horizontal list of navigation links on the right (desktop view)
- A sticky position so the navbar remains visible while scrolling
- A responsive breakpoint at 768px that switches the layout to a mobile-friendly hamburger menu
- An animated dropdown menu with a smooth open/close transition
- A hamburger icon that morphs into an "X" when the menu is open
- Auto-closing of the mobile menu after a link is clicked, for better usability

## Tools & Technologies Used

- **HTML5** for semantic page structure (`<nav>`, `<ul>`, `<button>`)
- **CSS3** for layout and responsiveness — Flexbox for alignment, media queries for the mobile breakpoint, and CSS transitions for animation
- **Vanilla JavaScript** for toggling the mobile menu state via class manipulation and event listeners

## Approach

1. Structured the HTML first: a `<nav>` containing a logo link, an unordered list of nav links, and a hamburger button (three `<span>` elements).
2. Styled the desktop layout using Flexbox with `justify-content: space-between` to push the logo and links to opposite ends of the container.
3. Added a `max-width` and `margin: 0 auto` to the container so the navbar stays centered and doesn't stretch edge-to-edge on large screens.
4. Wrote a media query for screens 768px and below, which hides the horizontal link row, shows the hamburger button, and repositions the links into a full-width vertical dropdown.
5. Used `max-height` with a CSS transition (rather than `display`) to animate the mobile menu open and closed smoothly.
6. Added JavaScript to toggle an `active` class on click, which drives both the menu's open/close animation and the hamburger-to-X icon animation.
7. Included basic accessibility attributes (`aria-label`, `aria-expanded`) on the hamburger button.

## Challenges Faced

- Getting the mobile menu to animate smoothly required using `max-height` instead of `display: none/block`, since `display` changes can't be transitioned by CSS.
- Balancing simplicity (per task requirements — "simple navbar") with good practice, like accessibility attributes and centering the container on wide screens.

## What I Learned / Reinforced

- How Flexbox properties (`justify-content`, `flex-direction`, `align-items`) control layout direction and alignment.
- How media queries layer on top of default styles to create responsive breakpoints.
- How `margin: 0 auto` centers a fixed/max-width block element.
- How to toggle UI state cleanly using `classList.toggle()` in JavaScript rather than manually adding/removing classes.

## Deliverables

- Source files: `index.html`, `style.css`, `script.js`
- Report: this document
- Screenshots: attached separately
- README: included in project folder

