# Odin Landing Page

A landing page built with HTML and CSS Flexbox for The Odin Project.

## Layout details

- Semantic structure using `<header>`, `<nav>`, `<main>`, `<section>`, and `<footer>`
- Shared `1024px` centered `.container` wrapper to line up the navigation bar and hero section
- Flexbox layouts for the header links, hero block, four info cards, quote section, and call-to-action banner
- `min-height: 100vh` flex column on `body` with `flex: 1` on `main` so the footer stays at the bottom on taller screens

## What I learned

I spent two days stuck trying to line up the header and hero section. The content kept splitting to the left and right edges with a blank space in the middle. Adding a `.container` div in the HTML with a `max-width` and `margin: 0 auto` finally solved it.

Taught me how much HTML structure matters. The right structure makes styling much easier, and if the HTML is wrong, fixing the layout in CSS alone is impossible.

## Built with

- HTML5
- CSS3