# Luxe Express

Static marketing website for Luxe Express, a mobile detailing business serving Sacramento and the Bay Area. The site presents six services with starting prices, a four-step process, a gallery, and a booking request form. It is built with HTML, CSS, and vanilla JavaScript, and it deploys to GitHub Pages.

Live site: [https://mrtrend001.github.io/luxeexpress/](https://mrtrend001.github.io/luxeexpress/)

## Features

- **Home page** with a hero, service cards, a pricing list, a four-step process, a gallery preview, a testimonial, and booking/call CTAs
- **Six service pages**: Full Detail, Interior Detail, Exterior Detail, Paint Correction, Ceramic Coating, and Window Tint. Each page includes a description, starting price, included items, process steps, and booking links
- **Gallery page** with captioned placeholder tiles
- **Contact page** with a booking form (name, phone, vehicle, service, address/ZIP, preferred date, notes) and a contact info card
- **Shared navigation** across pages, including in-page links to Services, Process, and Pricing on the home page
- **Responsive layout** with a desktop header, a mobile menu, and a sticky Book/Call bar on smaller screens
- **Client-side interactions** in `assets/main.js`: header style on scroll, mobile menu toggle, active nav highlighting, scroll-reveal animations, and form validation with an on-page confirmation message
- **Accessibility details**: skip-to-content link, `aria-expanded` on the menu button, visible focus styles, and reduced-motion handling
- Phone numbers use `tel:` links

The booking form is handled in the browser. Submitting a valid form shows a confirmation message and resets the fields.

## Tech stack & deployment

- HTML5
- CSS3 (custom properties, Grid, Flexbox, media queries)
- Vanilla JavaScript
- Google Fonts (Cormorant Garamond and Inter)
- GitHub Actions workflow in `.github/workflows/pages.yml`
- GitHub Pages

The workflow deploys the repository root on push to `claude/luxe-express-home-d5yr9k` and can also be run manually with `workflow_dispatch`.

## Project structure

```text
.
├── index.html                 # Home page
├── full-detail.html
├── interior-detail.html
├── exterior-detail.html
├── paint-correction.html
├── ceramic-coating.html
├── window-tint.html
├── gallery.html
├── contact.html
├── assets/
│   ├── style.css              # Shared styles and responsive layout
│   └── main.js                # Navigation, scroll effects, and form handling
└── .github/workflows/
    └── pages.yml              # GitHub Pages deploy workflow
```

## How to run locally

The site is a set of static files.

1. Clone the repository:

```bash
git clone https://github.com/mrtrend001/luxeexpress.git
cd luxeexpress
```

2. Open `index.html` in a browser, or serve the folder with a local static server:

```bash
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

An internet connection is needed to load the Google Fonts used by the pages.
