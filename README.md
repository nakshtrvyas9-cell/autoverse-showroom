# AutoVerse

Premium Car & Bike Showroom / Marketplace Website — **frontend only** (HTML5 + CSS3).

**Design:** Sporty Red & Black · **Showcase:** Cars + Bikes

## Run locally

Open `index.html` in any modern browser. No build step, server or installation needed.
Google Fonts and Font Awesome load from CDN, so an internet connection is required for those.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Home — hero, categories, featured vehicles, brands, why us, CTA |
| `cars.html` | All cars listing with category chips |
| `bikes.html` | All bikes listing with category chips |
| `car-details.html` | BMW M4 Competition — CSS gallery, specs, features, enquiry |
| `bike-details.html` | Kawasaki Ninja ZX-10R — CSS gallery, specs, features, enquiry |
| `about.html` | Company story, stats, mission & vision, values |
| `contact.html` | Contact details, UI-only enquiry form, showroom card |

## Structure

```
AutoVerse/
├── index.html, cars.html, bikes.html,
│   car-details.html, bike-details.html,
│   about.html, contact.html
├── css/style.css                 # single shared stylesheet
└── assets/
    ├── images/
    │   ├── cars/                 # vehicle photography
    │   ├── bikes/
    │   └── banners/              # hero / section backgrounds
    └── icons/README.txt          # icons via Font Awesome CDN
```

## Implemented with HTML + CSS only

- Multi-page navigation with a consistent navbar and footer
- CSS dropdown menus and a CSS-only mobile hamburger menu (checkbox technique)
- CSS-only image gallery on both details pages (radio inputs + labels)
- Hover animations, keyframe animations, brand marquee
- Responsive breakpoints at 1100 / 900 / 700 / 480 px
- Vehicle cards, category chips, stats, enquiry form UI

## Deliberate limitations

No JavaScript, backend, database, login, real search/filters, dynamic pricing or form submission.
All prices and specifications are illustrative UI content, not verified figures.
