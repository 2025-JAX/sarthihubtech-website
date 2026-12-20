# SarthiHub Tech — Horizontal Storytelling Website

> **Ideas in. Software out.**
> A cinematic, horizontally-scrolling marketing site for SarthiHub Tech, an independent software studio in Ahmedabad, India — built with a single HTML file, vanilla JavaScript and a real-time 3D laptop rendered in Three.js.

**Live site:** https://sarthihubtech-website-kocf.vercel.app/

---

## Highlights

- **Horizontal scroll journey** — vertical scrolling drives a sticky horizontal track of 8 scenes (Intro → Craft → Idea → Process → Capabilities → Products → Contact → FAQs), with damped, frame-rate-independent motion.
- **Procedural 3D laptop (Three.js r128)** — a fully procedural laptop with brushed-aluminium materials, studio-lit environment map, ports, speaker grilles, hinge, glossy bezel, a live-animated canvas screen and a 6-row keyboard. No external models or textures.
- **Keycap-to-wordmark animation** — 13 hero keycaps lift off the keyboard, scatter, converge into **SARTHIHUB TECH**, ripple in a "snake wiggle" wave, and dock beneath the navbar as a wordmark.
- **▶ Play film mode** — one-click auto-scroll through the whole story; any manual input cancels it.
- **Cinema HUD** — scene counter, chapter pill, progress bar and caption beats that crossfade with scroll.
- **Adaptive theming** — header, HUD and docked wordmark switch to dark mode over the dark Contact panel.
- **Graceful fallbacks** — CSS-only 3D laptop when WebGL/Three.js is unavailable; fully stacked vertical layout on mobile (≤700px); `prefers-reduced-motion` support.
- **SEO-ready** — meta description, canonical URL, Open Graph and Twitter cards, and JSON-LD (`Organization`, `WebSite`, `ItemList`, `FAQPage`).
- **Accessible basics** — skip link, semantic landmarks, `aria-live` form status, keyboard-reachable navigation and `<details>` FAQs.

## Sections

| # | Scene | Purpose |
|---|-------|---------|
| 01 | Intro | Hero headline with 3D laptop |
| 02 | The Craft | Keycap → wordmark → snake-wave animation (WebGL only) |
| 03 | The Idea | Brand story and the "brief" |
| 04 | Process | Discover → Define → Create → Deliver |
| 05 | Capabilities | 7 service cards (AI, web, apps, mobile, automation, custom software, training) |
| 06 | Products | PGWalla (housing) and Vebbo (learning) |
| 07 | Contact | Project brief form |
| 08 | FAQs | Five common questions |

## Tech Stack

- **HTML5 / CSS3 / vanilla JS** — a single self-contained file, no build step
- **[Three.js r128](https://threejs.org/)** loaded from cdnjs (`defer`)
- **Google Fonts** — Space Grotesk (display) and DM Sans (body)
- **Canvas 2D** for procedural textures, the laptop screen UI and keycap legends

## Getting Started

No installation or build is required.

```bash
# Option 1: open directly
open "sarthihub-horizontal-storytelling (3).html"

# Option 2: serve locally (recommended)
npx serve .
# or
python3 -m http.server 8000
```

Then visit `http://localhost:8000` (or the port shown). An internet connection is needed for Three.js and Google Fonts.

> **Tip:** Rename the file to `index.html` for deployment on Vercel, Netlify, GitHub Pages, etc.

## Deployment

Because the site is a single static file, deploy it anywhere static hosting is supported:

```bash
# Vercel
npm i -g vercel
vercel --prod
```

After deploying, update the `canonical`, `og:url` and JSON-LD URLs if you move to a custom domain.

## Customisation

| What | Where |
|------|-------|
| Brand colours | `:root` CSS variables (`--accent`, `--ink`, `--page`, `--soft`) |
| Fonts | Google Fonts `<link>` and `--display` / `--body` variables |
| Copy, services, FAQs | The matching `<section>` blocks inside `#track` |
| FAQ structured data | The `FAQPage` entries in the JSON-LD `<script>` — keep in sync with visible FAQs |
| Wordmark text | `WORD` and `SOURCE_KEYS` in `initGL()` (must stay 13 keys) |
| Laptop screen UI | `paintScreen()` in `initGL()` |
| Animation timing | Scroll thresholds (e.g. `seg(s, 1.32, 1.76)`) and `snakePhase` in `render()` |
| Auto-play pace | `pace` values inside `frame()` |

## Hooking Up the Contact Form

The form currently validates input and shows a placeholder message — **it does not send data anywhere**. Connect it to your preferred endpoint in the `submit` handler at the bottom of the script:

```js
$('projectForm').addEventListener('submit', async e => {
  e.preventDefault();
  const f = e.currentTarget;
  if (!f.reportValidity()) return;
  const res = await fetch('https://your-endpoint.example/submit', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(Object.fromEntries(new FormData(f)))
  });
  $('formStatus').textContent = res.ok
    ? 'Thanks — we will be in touch soon.'
    : 'Something went wrong. Please try again.';
});
```

Good options: Formspree, Web3Forms, Getform, or a serverless function.

## Browser & Device Support

- **Desktop (>700px):** full WebGL experience in modern Chrome, Edge, Firefox and Safari.
- **Mobile (≤700px):** vertical stacked layout with the CSS laptop; WebGL, HUD and horizontal track are disabled for performance.
- **Reduced motion:** animations and the horizontal track are disabled.
- **No WebGL / Three.js blocked:** automatic fallback to the CSS laptop.

## Performance Notes

- Pixel ratio capped at 2; animation loop uses exponential damping.
- Keyboard keys are shared geometry; hero keys' textures are cached.
- Ambient motes are rendered as a single `Points` draw call.
- Progress bar uses `scaleX` transforms rather than layout-triggering widths.

## Project Structure

```
.
├── index.html   # the entire site (HTML + CSS + JS)
└── README.md
```

## Roadmap Ideas

- Connect the contact form to a real endpoint
- Add real product screenshots for PGWalla and Vebbo
- Add `sitemap.xml`, `robots.txt` and a social preview image (`og:image`)
- Self-host Three.js and fonts for offline use and privacy

## About SarthiHub Tech

SarthiHub Tech is an independent software studio based in **Ahmedabad, Gujarat, India**, building custom websites, web and mobile apps, AI agents, business automation and custom software — plus IT & AI training. Its own products include **PGWalla** (housing) and **Vebbo** (learning).

## License

© SarthiHub Tech. All rights reserved. Add a license file if you plan to open-source this project.
