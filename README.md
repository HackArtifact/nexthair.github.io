# Next Hair — Salon & Color Studio

A bright, artistic single-page website for **Next Hair**, a hair salon in Fourways, Sandton.
The site is a self-contained static page with a warm, joyful aesthetic — cream canvas, tangerine/raspberry/marigold accents, hand-drawn touches, and gentle motion.

![Next Hair](https://img.shields.io/badge/status-live-3E8E63) ![Built with](https://img.shields.io/badge/built%20with-HTML%20%2B%20CSS%20%2B%20JS-FF6B35) ![License](https://img.shields.io/badge/license-MIT-E5397B)

## ✦ Features

- **Services & pricing** — Cuts, Color, Styling and Treatments laid out in colorful cards, with a note that prices may vary by hair length/thickness and may be outdated (call for an exact quote).
- **Gallery ("The Looks")** — a masonry-style grid of real salon photography with sticker-style captions, and a graceful gradient fallback if any image fails to load.
- **Review slideshow** — auto-rotating client testimonials with arrows, dots, and pause-on-hover.
- **Location** — address, opening hours, and a custom hand-illustrated SVG map (no third-party embed) with an animated pin.
- **Contact (call-only)** — a large tap-to-dial phone number; every call-to-action across the site uses `tel:` links.
- **Polish** — staggered page-load animations, scroll reveals, a tilted marquee, and a `prefers-reduced-motion` fallback for accessibility.
- **Responsive** — works from wide desktop down to mobile.

## ✦ Tech

- A single [`index.html`](index.html) — no build step, no dependencies, no framework.
- Fonts: [Fraunces](https://fonts.google.com/specimen/Fraunces) (display) + [Karla](https://fonts.google.com/specimen/Karla) (body), loaded from Google Fonts.
- Gallery photos are hotlinked from [Unsplash](https://unsplash.com).

## ✦ Running locally

Because everything lives in one file, you can simply open `index.html` in a browser.
To serve it over HTTP (recommended, so fonts and images load consistently):

```bash
# Node
npx serve .

# or Python
python -m http.server 4173
```

Then visit `http://localhost:4173`.

## ✦ Deploying

This is a static site, so it can be hosted anywhere that serves HTML:

- **GitHub Pages** — push to a repo, then enable Pages (Settings → Pages → deploy from branch, root).
- **Netlify / Vercel / Cloudflare Pages** — drag-and-drop the folder or connect the repo; no build command needed.

## ✦ Customizing

| What | Where |
| --- | --- |
| Colors & theme | `:root` CSS variables at the top of `index.html` |
| Services & prices | the `#services` section |
| Gallery photos | the `#gallery` section (swap the `<img src>` values) |
| Reviews | the `.slide` blocks in the `#reviews` section |
| Address, hours, map labels | the `#location` section |
| Phone number | search for `tel:` and `+27` (appears in nav, hero, contact, footer) |

## ✦ Contact details

- **Address:** 6 Robin Drive, Fourways, Sandton, South Africa
- **Phone:** +27 (83) 253-9305
- **Hours:** Tue – Sat, 7am – 5pm · Closed Sunday & Monday

## ✦ License

Released under the [MIT License](LICENSE).

> Note: the bundled gallery images are served from Unsplash under the
> [Unsplash License](https://unsplash.com/license) and are not covered by this project's MIT license.
