# Roamly — Travel Agency Website

**Capstone theme:** Travel Agency Website  
**Student:** Harshit Tripathi  
**Course/Section:** B.Tech CSE Core, Section C
**Roll Number:** 2601010092

## Project description

Roamly is a responsive static landing page for a small-group travel agency. It introduces the brand, explains its travel style, presents three sample tour packages, shares a traveler testimonial, outlines the trip experience, and includes an inquiry form.

## Sections and features

- Semantic header and primary navigation with a skip-to-content link
- Hero banner with a call to action and travel illustration
- Travel approach and three service highlights
- CSS Grid destination cards with sample details and visual category labels
- Traveler testimonial and trip-planning overview
- Accessible inquiry form with associated labels and required fields
- Contact links, footer navigation, and copyright note
- Local SVG illustrations in `images/`; no JavaScript is required
- Hover transitions, a subtle hero animation, and reduced-motion support

## Layout and breakpoints

- CSS custom properties in `:root` define the color palette, fonts, and layout width.
- Flexbox arranges the navigation, actions, footer, and card details.
- CSS Grid structures the hero, destination cards, highlights, and content sections.
- Relative units (`rem`, `em`, `%`, `vw`, `clamp()`, and `min()`) support flexible sizing.
- Breakpoints: **1024 px** (desktop/tablet adjustment), **768 px** (tablet/single-column behavior), and **560 px** (mobile layout).
- At 768 px and below, the hero and major content stacks vertically; destination cards reduce to two columns, then one column on narrow screens.

## How to open

1. Keep `index.html`, `style.css`, and the `images/` folder together.
2. Double-click `index.html` to open the site in a browser. No build step or server is required.
3. Resize the browser or use its device toolbar to inspect the 1024 px, 768 px, and 560 px layouts.

Google Fonts load when an internet connection is available; local fallback fonts are provided. The inquiry form is a front-end demo and does not send or store submissions. Tour prices, destinations, testimonials, and contact details are sample content for the student project.

## Submission

The capstone brief asks for a GitHub repository named `capstone-StudentName-lab5`. For this project, a suitable repository name is `capstone-Harshit-Tripathi-lab5`. Upload `index.html`, `style.css`, the complete `images/` folder, and this `README.md`. The brief also mentions screenshots as optional. Share the repository link with the faculty.
