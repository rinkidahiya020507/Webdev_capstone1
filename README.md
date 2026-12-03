# Voyara — Travel Agency Website 🌍

**Capstone Project — Web Dev I Lab Assignment 5 (Responsive Website Project)**
**Student:** Mehul Sharma

## Project Title & Theme

**Theme chosen:** Travel Agency Website — tour packages with banners, reviews,
itinerary sections, and an inquiry form.

**Voyara** is a fully responsive, static travel-agency landing page built with
**only HTML5 and CSS3** (no JavaScript). It demonstrates real-world layout,
semantic structure, and visual design: a hero banner, destination cards, a
filterable tour-packages section with day-by-day itineraries, traveller
reviews, and a trip inquiry form.

## Sections Implemented

| # | Section | Details |
|---|---------|---------|
| 1 | **Header / Navigation** | Sticky header with SVG logo, brand name, primary navigation (internal links with animated underline) and a "Book Now" CTA. Includes a **"Skip to main content"** accessibility link. |
| 2 | **Hero / Banner** | Full-width image banner with title, tagline, two CTA buttons and quick stats. Staggered **fade-up keyframe animation** and a subtle hero image zoom. |
| 3 | **Popular Destinations** | CSS Grid of 6 destination cards (image, description, starting price, tour count) with hover lift + image zoom effects. |
| 4 | **Tour Packages + Filter Sidebar** | `<aside>` filter panel (month dropdown, budget / trip-length radio groups, experience-style checkboxes — visual only, no JS) beside a 2-column Grid of 4 package cards. Each card has a **`<details>` day-by-day itinerary accordion**, trip facts, price and CTA. |
| 5 | **Why Voyara** | Split layout with image + floating "15+ years" badge and a feature checklist with SVG icons. |
| 6 | **Traveller Reviews** | Grid of 3 testimonial cards with star ratings, quotes and reviewer avatars. |
| 7 | **Trip Inquiry Form** | Semantic form with required-field validation, labels, placeholders, select, date, number and textarea inputs, plus office/phone/email details. |
| 8 | **Footer** | 4-column footer with brand blurb, internal links, SVG social icons (with `aria-label`s) and a copyright bar. |

## Breakpoints & Layout Techniques

**Mobile-first-friendly desktop styles with three media-query breakpoints:**

| Breakpoint | Behaviour |
|------------|-----------|
| Desktop (base, ≥1025px) | Full multi-column layouts, sticky filter sidebar |
| `≤ 1024px` (small desktop) | Destination & review grids → 2 columns; filter sidebar moves above packages as a 3-column panel; footer → 2 columns |
| `≤ 768px` (tablet) | **All card grids become single-column**; header items stack vertically; story/contact sections stack |
| `≤ 520px` (mobile) | Single-column filter panel and form rows; full-width hero buttons; footer → 1 column |

**Main layout techniques:**

- **CSS Grid** — destination cards, package cards, reviews grid, packages
  sidebar layout, story/contact splits, footer columns, form rows
- **Flexbox** — header/navbar alignment, hero content and stats, card meta
  rows, footer social icons, button groups
- **CSS custom properties** (`:root`) for colors, fonts, spacing, radii and shadows
- **Relative units** (`rem`, `em`, `%`, `vw`, `clamp()`) with a `100%` root font-size
- **One keyframe animation** (`fade-up`, reused with staggered delays) plus a
  hero image zoom, `transition: all 0.25s ease` hover effects throughout
- **Accessibility** — skip link, semantic landmarks (`header/nav/main/section/article/aside/footer`),
  meaningful `alt` text, `aria-label`s, associated `<label>`s for every field,
  visible `:focus-visible` outlines, high-contrast palette,
  `prefers-reduced-motion` support, lazy-loaded images

## How to Open / Run

No build step or dependencies — it is a pure static site.

**Locally:**
1. Download or clone this repository.
2. Open `index.html` directly in any modern browser (double-click), *or*
   run a local server for a cleaner experience:
   ```bash
   # from the project folder — any one of these:
   python -m http.server 8000
   npx serve .
   ```
3. Visit `http://localhost:8000` (if using a server).

**Live deployment (Vercel):**
https://capstone-mehulsharma-lab5.vercel.app

**Optional — GitHub Pages:**
After enabling GitHub Pages on this repository (Settings → Pages → deploy from
`main`), the site can also be viewed at:
`https://mehul00000.github.io/capstone-MehulSharma-lab5/`

## Screenshots

- `screenshot-desktop.png` — desktop view (1280px)
- `screenshot-mobile.png` — mobile view (390px)

## Project Structure

```
capstone-MehulSharma-lab5/
├── index.html          # Semantic HTML5 markup
├── style.css           # All styling: variables, Flexbox/Grid, media queries
├── images/             # Optimized site images + SVG favicon
│   └── ...
├── screenshot-desktop.png
├── screenshot-mobile.png
└── README.md
```

## Credits

- Photos: [Unsplash](https://unsplash.com) (free to use under the Unsplash License)
- Fonts: [Google Fonts](https://fonts.google.com) — Poppins & Inter
