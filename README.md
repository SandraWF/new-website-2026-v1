# WorkFlex — Homepage & Global Navigation

A redesigned marketing homepage and restructured global navigation for **WorkFlex**, a B2B SaaS platform for international travel-compliance management. Desktop-first, built to the WorkFlex brand (Open Sans, teal `#00826E`, deep teal `#064946`, mint fills, pink `#EB3B81` as the primary highlight).

> **Live preview:** open `WorkFlex Homepage.dc.html` in any modern browser — no build step, no server required.

---

## What's in here

| Section | Notes |
| --- | --- |
| **Global navigation** | Sticky header with five hover mega-menus — Platform, WorkFlex SOS, Solutions, Resources, About us — plus Pricing. Each menu carries a right-hand highlight (e.g. the Güntner success story). |
| **Hero** | Animated trips counter, headline with teal accent, dual CTAs (pink *Book a demo* + *Download handbook*), real travel photo with an overlaid live compliance card, and an above-the-fold scrolling customer-logo strip. |
| **Platform capabilities** | Stripe-style bento grid with mini product-UI visuals (compliance assessment, A1/CoC, PWD, visa, audit/integrations). |
| **Product showcase** | Real admin-dashboard screenshot. |
| **Trip journey** | Interactive *before / during / after* segmented timeline. |
| **Expert story** | Max Goulnik — a WorkFlex SOS duty-of-care case (Dubai), positioning in-house expertise alongside the platform. |
| **Testimonials** | Stat-led customer cards. |
| **Final CTA + footer** | Dotted-world-map background, full sitemap footer. |

### Information architecture
The navigation encodes a deliberate model: **Platform** and **WorkFlex SOS** are two *products*; **Solutions** answers "is this for me?" by **use case** (Business travel, Work from anywhere, Assignments) and **industry** — it is **not** a product tier. Use cases surface on the homepage but link into the Solutions section.

---

## File structure

```
.
├── WorkFlex Homepage.dc.html   # The page (entry point)
├── support.js                  # Design Component runtime (required; loaded by the HTML)
├── image-slot.js               # Drag-and-drop image placeholder web component
├── assets/
│   ├── logo.svg                # WorkFlex wordmark (light bg)
│   ├── logo-dark.svg           # WorkFlex wordmark (dark bg, used in footer)
│   ├── favicon.png
│   ├── case-guntner.png        # Güntner case-study thumbnail (mega-menu)
│   ├── max-goulnik.jpeg        # Expert portrait
│   ├── ppt-traveller.jpg       # Hero photo
│   ├── ppt-dashboard.jpg       # Product-showcase screenshot
│   ├── ppt-map.jpg             # Dotted world-map graphic (dark panels)
│   └── ppt-handshake.jpg       # Spare team photo (not currently placed)
└── README.md
```

---

## Running locally

It's a static page. Either:

- **Double-click** `WorkFlex Homepage.dc.html`, or
- Serve the folder (recommended, avoids any `file://` quirks):
  ```bash
  python3 -m http.server 8000
  # then visit http://localhost:8000/WorkFlex%20Homepage.dc.html
  ```

---

## Technical notes

- **Format.** This is a *Design Component* (`.dc.html`). The markup is a streaming template; `support.js` is the small runtime that mounts it. Logic (animated counter, mega-menu state, tabbed journey, scroll reveals) lives in a `Component` class inside the file.
- **Styling.** All styling is **inline** (brand tokens defined as CSS variables in the `<style>` block at the top). No external CSS framework.
- **Type.** Open Sans, loaded from Google Fonts.
- **Trips counter.** Starts at `12,375`, increments once after 2 seconds, then **+1 every 5 seconds**. The base is exposed as the `tripCount` prop.
- **Motion.** Logo marquee, floating hero accents, card hover-lift, and reveal-on-scroll — kept subtle, Stripe-inspired.

### External dependencies (require internet at view time)
- **Google Fonts** — Open Sans.
- **Testimonial portraits** — currently loaded from `randomuser.me` placeholder URLs. Swap these for licensed headshots before production; see the `<img src="https://randomuser.me/...">` tags in the testimonials section.

### Asset provenance
`assets/ppt-*.jpg` were extracted from the WorkFlex company presentation for layout purposes. Confirm usage rights / swap for production-approved imagery before publishing. The `randomuser.me` testimonial photos are placeholders and are **not** licensed for production.

---

## Status & next steps

- [ ] Responsive / mobile breakpoints (desktop-first today)
- [ ] Replace placeholder testimonial portraits with licensed headshots
- [ ] Wire remaining mega-menu links (`href="#"`) to live destinations
- [ ] Build out the Solutions use-case tab-slider section

---

© 2026 WorkFlex International B.V. Brand assets and imagery are property of WorkFlex. Internal design artefact.
