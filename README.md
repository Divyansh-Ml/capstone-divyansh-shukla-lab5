# Foodie — Responsive Food Delivery Web Interface

**Author:** Divyansh Shukla (`2601010097`)  
**Course:** Web Dev I — Lab Assignment 5 (Capstone: Responsive Website Project)  
**Theme:** Food Delivery App (`Foodie`)  
**Live Demo (GitHub Pages):** [https://divyansh-ml.github.io/capstone-divyansh-shukla-lab5/](https://divyansh-ml.github.io/capstone-divyansh-shukla-lab5/)

---

## Project Overview

**Foodie** is a semantic, responsive static website built strictly with **HTML5** and **CSS3** (no JavaScript). It models a modern food delivery storefront with clean visual hierarchy, accessible forms, custom illustrations, optimized photography, hover transitions, and responsive breakpoints.

## Sections Implemented

1. **Header & Navigation (`<header>`, `<nav>`):** Sticky header with skip-to-main-content link, `Foodie` brand mark, primary section links, and `Login` / `Sign Up` CTA buttons.
2. **Hero Banner & Location Search (`<section class="hero-section">`):** Two-column hero with `heroFadeUp` keyframe animation, CTA button, and an overlapping location/category search form.
3. **Browse by Category (`#categories`):** 6-card CSS Grid with custom SVG category icons (`Pizza`, `Burgers`, `Sushi`, `Indian`, `Chinese`, `Desserts`).
4. **Featured Restaurants (`#restaurants`):** 4-column responsive CSS Grid of `<article>` restaurant cards (`Pizza Palace`, `Burger Hub`, `Sushi World`, `Spice Route`) with ratings and delivery times.
5. **Popular Menu & Filter Sidebar (`#menu`, `<aside>`):** Two-column layout pairing an `<aside>` visual filter sidebar (cuisine checkboxes, dietary radio buttons, delivery speed) with a 6-dish CSS Grid menu.
6. **Promo Offers (`#offers`):** Full-width soft blush band highlighting 3 promotional deal cards.
7. **Customer Testimonials (`#testimonials`):** 3-column customer review cards with SVG avatars and 5-star ratings.
8. **Express Order & Inquiry Form (`#contact`):** Accessible `<form>` with associated `<label>` elements, `required` validation, placeholders, `<select>`, and `<textarea>`.
9. **Footer (`<footer>`):** Multi-column footer with navigation links, support contact info, inline SVG social icons, and copyright notice.

## Layout Techniques & Breakpoints

- **Layout Techniques:** CSS custom properties (`:root`), **Flexbox** (header navigation, search bar, promo cards, footer alignment), **CSS Grid** (hero, categories, restaurants, menu + sidebar, testimonials, inquiry form), relative units (`rem`, `em`, `%`, `vw`), `transition: all 0.25s ease`, and `@keyframes heroFadeUp`.
- **Breakpoints (`style.css`):**
  - **Desktop (`>= 1024px`):** 6-column categories, 4-column restaurants, 2-column sidebar + 3-column menu grid, 3-column promos & testimonials.
  - **Tablet (`<= 1023px`):** 3-column categories, 2-column restaurants, full-width stacked filter sidebar above 2-column menu grid, 2-column promos, testimonials, form, and footer.
  - **Mobile (`<= 768px`):** Stacked vertical header navigation, single-column layout (`1fr`) for hero, search bar, restaurants, menu, promos, testimonials, contact form, and footer, and 2-column category cards.
  - **Small Phones (`<= 480px`):** Compact section spacing and form padding.

## Project Structure

```text
capstone-divyansh-shukla-lab5/
├── index.html
├── style.css
├── README.md
└── images/
    ├── hero-food.jpg
    ├── pizza-palace.jpg
    ├── burger-hub.jpg
    ├── sushi-world.jpg
    ├── spice-route.jpg
    ├── cat-pizza.svg
    ├── cat-burgers.svg
    ├── cat-sushi.svg
    ├── cat-indian.svg
    ├── cat-chinese.svg
    ├── cat-desserts.svg
    ├── avatar-sarah.svg
    ├── avatar-james.svg
    └── avatar-priya.svg
```

## How to Open & View Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/Divyansh-Ml/capstone-divyansh-shukla-lab5.git
   cd capstone-divyansh-shukla-lab5
   ```
2. Open `index.html` directly in any modern browser, or run a local static server:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.
