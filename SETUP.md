# Casa Legacy — Shopify Theme Setup

A custom Online Store 2.0 theme for Casa Legacy, a private bespoke-tailoring
atelier. Built as a **content/brand site with ecommerce switched off** — no
products, no cart, no checkout. It ports the Casa Legacy design system
(charcoal/bronze palette, Cormorant Garamond + Inter, generous editorial
spacing) into native Shopify sections, templates and metaobjects.

---

## 1. Plan & "disabling" ecommerce

Shopify is an ecommerce platform — you can't literally remove the engine, but
you can run the store purely as a brand site:

- **Plan:** the cheapest plan that supports a full themed multi-page site is
  **Basic (~US$39/mo, less on annual)**. The $5 "Starter" plan does **not**
  support custom themes/templates, so it won't run this build.
- **Add no products and no collections.** The catalog simply stays empty.
- **Hide cart/checkout:** this theme already routes `/cart`, `/products/*`,
  `/collections/*` and `/search` to a graceful "by appointment only" message
  (`sections/static-message.liquid`), and the header has **no cart icon**.
- **Keep the storefront private while building:** Online Store → Preferences →
  **Password protection**. The included `layout/password.liquid` shows a branded
  "opening soon" page with a password prompt.
- Optionally disable customer accounts: Settings → Customer accounts → *Don't
  use accounts*.

> If you'd rather not pay for an ecommerce engine you're switching off, the
> **Webflow CMS plan** (already partially built) or **Framer** remain better-fit,
> cheaper options for a non-selling brand site. This theme exists so the Shopify
> route is fully on the table.

---

## 2. Deploy the theme

**Option A — Shopify CLI (recommended for devs)**
```bash
# from the repo root
npm i -g @shopify/cli @shopify/theme
shopify theme dev --store your-store.myshopify.com   # live local preview
shopify theme push                                   # upload to the store
```

**Option B — GitHub integration (no code)**
Online Store → Themes → Add theme → *Connect from GitHub* → pick this repo/branch.
The theme files must be at the **repo root** (they are).

**Option C — Zip upload**
Zip the repo contents (so `layout/`, `sections/`, etc. are at the zip root) and
upload via Online Store → Themes → Add theme → Upload zip.

---

## 3. Create the navigation menus
Online Store → **Navigation**. The header and footer read Shopify link lists.

**Main menu** (header) — curated:
`The House → /pages/about` · `The Process → /pages/the-bespoke-process` ·
`Services → /pages/services` · `Fabrics → /pages/fabric-collection` ·
`Wedding → /pages/wedding-formalwear` · `Journal → /blogs/journal`

**Footer — Explore:** About, The Bespoke Process, Services, Garment Categories,
Fabric Collection, Gallery, Journal.
**Footer — Appointments:** Wedding & Formalwear, Client Stories, FAQ,
Book an Appointment, Contact.

Then: Customize → **Header** → pick the Main menu and set the CTA link to
`/pages/book-an-appointment`. **Footer** → set the two menu columns.

---

## 4. Create the Pages (and assign templates)
Online Store → **Pages** → Add page. Set each page's **Theme template** (right
sidebar) to the matching template. Use these exact handles so the internal links
resolve:

| Page title              | Handle                  | Template                       |
|-------------------------|-------------------------|--------------------------------|
| About Casa Legacy       | `about`                 | `page.about`                   |
| The Bespoke Process     | `the-bespoke-process`   | `page.the-bespoke-process`     |
| Services                | `services`              | `page.services`                |
| Garment Categories      | `garment-categories`    | `page.garment-categories`      |
| Fabric Collection       | `fabric-collection`     | `page.fabric-collection`       |
| Wedding & Formalwear    | `wedding-formalwear`    | `page.wedding-formalwear`      |
| Gallery                 | `gallery`               | `page.gallery`                 |
| Testimonials            | `client-stories`        | `page.client-stories`          |
| FAQ                     | `faq`                   | `page.faq`                     |
| Book an Appointment     | `book-an-appointment`   | `page.book-an-appointment`     |
| Contact                 | `contact`               | `page.contact`                 |

The **Home page** uses `templates/index.json` automatically.

**Journal:** Online Store → Blog posts → Manage blogs → add a blog with handle
`journal`. New posts there render through `blog.json` / `article.json`.

---

## 5. Content collections → Shopify **Metaobjects**
This replaces the Webflow CMS. Settings → **Custom data → Metaobjects** → Add
definition. For each, enable **Storefronts access** (Web) so the theme can read
them. Field *key* must match exactly.

### `fabric_mill`  (Fabric Mills)
| Field name        | Key                 | Type            |
|-------------------|---------------------|-----------------|
| Name              | `name`              | Single line text|
| Country           | `country`           | Single line text|
| House description | `house_description` | Rich text       |
| Category          | `category`          | Single line text (Suiting / Shirting) |
| Logo or swatch    | `logo`              | File            |

Seed (12): Loro Piana · Italy · Suiting; Ermenegildo Zegna · Italy · Suiting;
Scabal · England · Suiting; Dormeuil · England · Suiting; Thomas Mason · England
· Shirting; Drago · Italy · Suiting; Albini · Italy · Shirting; Brunello
Cucinelli · Italy · Suiting; Caccioppoli · Italy · Suiting; Holland & Sherry ·
England · Suiting; Vitale Barberis Canonico · Italy · Suiting; Ariston Napoli ·
Italy · Suiting.

### `testimonial`  (Client Stories)
| Field    | Key        | Type             |
|----------|------------|------------------|
| Quote    | `quote`    | Multi line text  |
| Client   | `client`   | Single line text |
| Location | `location` | Single line text |

### `faq_item`  (FAQ)
| Field    | Key        | Type             |
|----------|------------|------------------|
| Question | `question` | Single line text |
| Answer   | `answer`   | Rich text        |
| Category | `category` | Single line text (optional) |

> The `mill-grid`, `testimonials-grid` and `faq` sections render from these
> metaobjects automatically. Until you create them, the Fabric grid falls back
> to manual blocks and the FAQ to its fallback block (both editable in the
> Customizer). Seed copy for all of the above is in this repo's git history /
> the original brief if you want to paste it in.

Garment categories and the 70-point process are driven by **section blocks**
(already pre-filled in the templates), so no metaobject is required for them.

---

## 6. Appointment / contact form routing
The Book and Contact pages use Shopify's native **contact form**
(`{% form 'contact' %}`) with qualifying fields: name, phone, email, garment
type, occasion, preferred date, preferred slot, message.

- Submissions are emailed to **Settings → Store details → Sender email** (and the
  store owner). Set this to a monitored inbox (e.g. appointments@casa-legacy.ae).
- **Recommended upgrade:** route submissions into a CRM/booking flow. Easiest is
  **Shopify Flow** (free) on a *form/contact* trigger, or **Zapier/Make** watching
  the contact email → Google Sheet / HubSpot / WhatsApp. Decide the destination
  tool and we can wire it.

---

## 7. Asset specs to prepare
| Slot                         | Ratio | Suggested size      |
|------------------------------|-------|---------------------|
| Home hero background         | 16:9  | 2400×1350, <500 KB  |
| Interior page hero (optional)| 16:9  | 2000×1125           |
| Gallery / lookbook images    | 3:4   | 900×1200            |
| Journal cover images         | 3:2   | 1200×800            |
| Fabric mill logos/swatches   | 1:1   | 600×600 (PNG/JPG)   |

Compress before upload (Shopify serves responsive sizes via `image_url`).
All images use `loading="lazy"`.

---

## 8. Notes & limitations
- **Fonts** load from Google Fonts (Cormorant Garamond + Inter). To use Shopify's
  font library instead, swap the `<link>` in `layout/theme.liquid` and the
  `--font-*` vars.
- Colours, container width and section spacing are **theme settings** (Customize →
  Theme settings → Brand colours / Layout) — a single source of truth, mirroring
  the Webflow variables.
- Scroll-reveal, sticky-nav solidify-on-scroll, the mobile menu and the FAQ
  accordion are in `assets/theme.js` (respects reduced-motion).
- This is a **brand/brochure** theme: product, collection, cart and search routes
  intentionally show a "by appointment only" message.
