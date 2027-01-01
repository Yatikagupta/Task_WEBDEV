# FreshFold — Laundry Services Hero

A responsive single-page hero layout for **FreshFold**, built with plain HTML5 and CSS3 (`index.html` and `style.css`)[cite: 2, 3]. It includes a top navigation bar (brand logo, section links, and user label) and a two-column hero section with a call-to-action button and laundry imagery[cite: 2, 3].

## Project Structure

- `index.html` — Semantic markup for the header navigation bar and main hero section[cite: 2].
- `style.css` — Desktop layout (using `inline-block` / viewport units) and responsive media queries[cite: 3].

## Features

- **Navigation Bar:** Displays `FreshFold`, navigation links (`Home`, `Services`, `About Us`, `Contact Us`), and `Yatika Gupta`[cite: 2].
- **Hero Section:** Pairs headline copy, service description, a `Book a Service Today` button, and a hero image[cite: 2].
- **Responsive Breakpoints (`<= 768px`):**
  - Switches `.navbar` to flex spacing and stacks `.hero` vertically in a column[cite: 3].
  - Hides `.nav-links` on viewports `768px` and narrower[cite: 3].

## Getting Started

No build step or dependencies are required:

1. Keep `index.html` and `style.css` in the same folder[cite: 2, 3].
2. Open `index.html` in any modern web browser (an internet connection is needed to load the external hero image URL)[cite: 2].

## Known Issues & Notes to Fix

- **Conflicting `@media (max-width: 768px)` rules:** `style.css` defines two rules at `768px` (`width<= 768px` and `max-width: 768px`), and the second one overrides `.nav-links { display: none; }`[cite: 3].
- **Image selector mismatch:** The media query targets `main>.hero>.hero-right>div>img`, whereas the image in `index.html` is a direct child of `.hero-right` (`.hero-right > img`)[cite: 2, 3].
- **Viewport clipping:** `html, body` sets `overflow: hidden` with `100vh` / `100vw`, which can clip content on shorter or stacked mobile screens[cite: 3].
- **Accessibility:** Add an `alt` attribute to the `<img>` element in `index.html`[cite: 2].