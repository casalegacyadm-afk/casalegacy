# Casa Legacy — Shopify Theme

A custom **Online Store 2.0** theme for Casa Legacy, a private house of bespoke
tailoring in Business Bay, Dubai. Built as a **non-selling brand site**
(ecommerce disabled). Tone: *"luxury is not displayed — it is lived."*

👉 **Start here: [`SETUP.md`](./SETUP.md)** — plan choice, disabling ecommerce,
deployment, navigation, pages, metaobjects (the CMS) and form routing.

## What's in the box
```
assets/        base.css (full design system) · theme.js (nav, accordion, reveal)
config/        settings_schema.json + settings_data.json (brand tokens)
layout/        theme.liquid · password.liquid (coming-soon)
locales/       en.default.json
sections/      header, footer, hero, editorial-split, measure-grid,
               category-grid, mill-grid, quote, testimonials-grid, faq,
               cta-band, rich-text, page-hero, page-content, gallery,
               journal-grid, main-article, appointment-form, static-message
templates/     index · page (+ 11 page.* templates) · blog · article · 404
               · product/collection/cart/search/list-collections (disabled-store
               fallbacks) · password
```

## Design system
- **Palette:** Charcoal `#15120F`, Ink `#0B0A08`, Alabaster `#F3EEE5`,
  Bronze `#B08D57`, Stone `#B7B0A4`, Hairline `#2A2620`, Pearl `#FBF9F4`.
- **Type:** Cormorant Garamond (headings) · Inter (body/UI).
- **Tokens** are theme settings → editable in Customize, emitted as CSS
  variables in `layout/theme.liquid`.

## Pages
Home · About · The Bespoke Process · Services · Garment Categories ·
Fabric Collection · Wedding & Formalwear · Gallery · Client Stories · FAQ ·
Book an Appointment · Contact · Journal (blog).

## Content (the "CMS")
Fabric Mills, Testimonials and FAQ are **Shopify metaobjects** (`fabric_mill`,
`testimonial`, `faq_item`); garment categories and the 70-point process are
section blocks. See `SETUP.md` §5 for field schemas and seed data.

---
*Note: this Shopify theme is an alternative to the in-progress Webflow build of
the same site. It does not require Webflow.*
