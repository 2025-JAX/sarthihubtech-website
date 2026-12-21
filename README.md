# SarthiHub Tech Website

Single-page marketing site for **SarthiHub Tech**, a software studio in Ahmedabad, Gujarat, India that builds websites, web and mobile apps, AI agents, business automation and custom software.

The whole site is **one self-contained HTML file** (`index.html`). HTML, CSS and JavaScript live together, and the PGWalla background photo is embedded as base64, so there is no build step and no asset folder to keep in sync.

Canonical URL currently in the file: https://sarthihubtech-website-kocf.vercel.app/ — update it, along with the JSON-LD `@id` URLs, to the final live domain before publishing.

## What is in this version

- Original design, layout and sections preserved.
- Added SEO / AEO / GEO content around the existing copy.
- Added a text-only **Founders** section (no photos).
  - Yash Thakkar — Founder & CEO
  - Nidhi Borad — Co-Founder & CTO
- Expanded the FAQ from 9 to **15 answer-style questions**, including founder, founding date, DPIIT recognition, products, services and contact questions.
- Added a **Quick answers** card for answer engines and AI summaries.
- Removed all Vebbo references. **PGWalla** is the only own product listed.
- Tuned hero typography spacing: `Space Grotesk` headings use looser line boxes so lines never collide, including “Big ideas deserve better software.” and the “Ideas in. / Software out.” card text.
- Smooth first load: fonts are embedded, 3D init is deferred until the browser is idle, and the CSS laptop crossfades into the WebGL laptop only after its first frame is painted.

## Sections

| Section | Anchor | Notes |
|---------|--------|-------|
| Intro (hero) | `#home` | Animated 3D hero |
| The Craft | `#forge` | Scroll scene |
| The Idea | `#story` | Scroll scene |
| Process | `#approach` | Step timeline |
| Capabilities | `#services` | Service cards with cursor-follow highlight |
| Products | `#products` | PGWalla product card |
| Contact | `#contact` | Project brief form, dark theme |
| FAQs | `#faq` | 15 expandable questions |
| Founders | `#founders` | Text-only founder cards + quick answers |

Extras: a "Play film" button that auto-plays the story, chapter dots, a scroll progress bar, a skip link for keyboard users, and nav/footer links to the Founders section.

## Run it locally

No install needed. Either:

- Double-click `index.html` to open it in a browser, or
- Serve the folder: `python3 -m http.server 8000`, then open http://localhost:8000

DM Sans and Space Grotesk are embedded in `index.html` as base64 WOFF2, so the typeface is correct from the first paint with no font swap. An internet connection is only needed for the three.js CDN; without it the page uses the CSS laptop fallback.

## Deploy

It is a static file, so any static host works (Vercel, Netlify, GitHub Pages, Cloudflare Pages). `index.html` is already at the root, so it is served automatically.

For GitHub Pages: **Settings → Pages → Deploy from a branch → main → / (root)**.

Remember to update the canonical link and JSON-LD `@id` URLs to the final domain.

## Contact form

The form is wired up but not connected. In the script at the bottom of the file:

```js
const FORM_ENDPOINT = ''; // paste your Formspree / Web3Forms / API URL here
```

Paste your endpoint URL there. Submissions are sent as `multipart/form-data` via `fetch` with `Accept: application/json`, and the form shows success and error messages itself. While `FORM_ENDPOINT` is empty, the form only validates and shows a "connect this form" message, so **no enquiries are received yet**.

## PGWalla product card

The card in `#products` shows PGWalla, SarthiHub's own housing product:

- Background: an IIM Ahmedabad brick-architecture photo, converted to greyscale, embedded as a base64 JPEG in the `/* PGWalla card ... */` CSS block, with a dark gradient overlay for text contrast.
- Animation: a small skyline whose windows light up at staggered times, a location pin that drops in then bobs gently, a ripple ring, and a gold underline that draws under "home."
- Reduced motion: the page's `prefers-reduced-motion` rule switches these animations off.

To change the photo, replace the `url(data:image/jpeg;base64,...)` value in the `.mock-window` rule. To change the overlay strength, edit the `rgba(8,8,8,...)` values in `.mock-window::before`.

## Design tokens

Colours and fonts are CSS variables at the top of the stylesheet (`:root`).

| Token | Value | Use |
|-------|-------|-----|
| `--accent` | `#ce9d3a` | Gold accent |
| `--accent-deep` | `#9f7728` | Darker gold for text and lines |
| `--ink` | `#1b1916` | Main text |
| `--page` | `#f8f5f1` | Page background |
| `--soft` | `#f4ede2` | Section tint |
| `--line` | `#e5e0d8` | Borders |
| `--display` | Space Grotesk | Headings |
| body font | DM Sans | Body text |

## Dependencies

- [three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js) via cdnjs (hero visuals)
- Fonts embedded in the HTML: DM Sans and Space Grotesk variable WOFF2 (no Google Fonts request)

## SEO / AEO / GEO

- Meta: title, description, keywords, author, `geo.region`, `geo.placename`, `geo.position`, `ICBM`, `og:locale`, Open Graph and Twitter tags.
- JSON-LD `@graph`: `Organization` (legal name, founding date, full Ahmedabad address, contact details, founders), two `Person` founder nodes, `WebSite`, service `ItemList` and `FAQPage` with 15 questions.
- AEO: concise question-and-answer copy in the FAQ and a "Quick answers" definition list for AI/answer engines.
- GEO: Ahmedabad / Gujarat / India location copy, local meta tags and local address structured data.

Update these if the business name, founders, location, services or domain change.

## Project info

SarthiHub Tech LLP  
Founders: Yash Thakkar (Founder & CEO), Nidhi Borad (Co-Founder & CTO)  
DPIIT-recognised startup · Ahmedabad, Gujarat, India  
Email: contact@sarthihubtech.com · Phone: +91-7043740396
