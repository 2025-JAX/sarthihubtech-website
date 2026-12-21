# SarthiHub Tech Website

Single-page marketing site for **SarthiHub Tech**, a software studio in Ahmedabad, Gujarat, India that builds websites, web and mobile apps, AI agents and business automation.

The whole site is **one self-contained HTML file** (`sarthihub_tech_pgwalla_animated.html`). HTML, CSS and JavaScript live together, and the PGWalla background photo is embedded as base64, so there is no build step and no asset folder to keep in sync.

Canonical URL: https://sarthihubtech-website-kocf.vercel.app/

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
| FAQs | `#faq` | Expandable questions |

Extras: a "Play film" button that auto-plays the story, chapter dots, a scroll progress bar and a skip link for keyboard users.

## Run it locally

No install needed. Either:

- Double-click the HTML file to open it in a browser, or
- Serve the folder: `python3 -m http.server 8000`, then open http://localhost:8000

An internet connection is needed for the Google Fonts and the three.js CDN. Without it the page falls back to system fonts and the 3D hero will not render.

## Deploy

It is a static file, so any static host works (Vercel, Netlify, GitHub Pages, Cloudflare Pages). Rename the file to `index.html` before deploying so it is served at the root, and update the `<link rel="canonical">` tag if the domain changes.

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
- Google Fonts: DM Sans and Space Grotesk

## SEO

The head contains a title, meta description, canonical link and JSON-LD structured data. Update these if the business name, location or services change.

## Project info

SarthiHub Tech, Ahmedabad, Gujarat, India
