# SarthiHub Tech Website

Single-page marketing website for **SarthiHub Tech**, a custom software development company based in Ahmedabad, Gujarat, India. The site presents the company's services, explains how projects work, and collects project enquiries through a contact form.

The whole site lives in one self-contained file: `sarthihub-final-layout.html` (HTML, CSS and vanilla JavaScript, no build step, no frameworks).

## Features

- **Cinematic intro**: animated text sequence over a moving road grid, skippable with the "Skip intro" button or the `Esc` key. Skipped automatically for users who prefer reduced motion or who load the page already scrolled.
- **Hero section** with a short company pitch and calls to action.
- **3D card carousel** ("Seven ways we build"): drag to spin, scroll to speed it up, tap a card to prefill the enquiry form.
- **"A to Z" scroll-driven infinity-loop** of service cards, with a progress bar.
- **Interactive project-size slider** ("How big is your idea?"): a 3D stack of layers that grows from a single webpage up to AI agents, with a descriptive panel and an example for each size.
- **How a project works**: four-step process.
- **Products section** featuring PGWalla and Vebbo, with a tilt-on-hover effect.
- **FAQ** built with native `<details>` elements.
- **Lead form** that posts to a form service and shows a success or error message.
- **Full-screen mobile menu**, animated gradient background, and scroll-reveal effects.
- **Light and dark mode** via `prefers-color-scheme`.
- **Accessibility**: respects `prefers-reduced-motion`, uses semantic landmarks, ARIA labels, and a screen-reader-only list of services.

## Services Presented

1. AI solutions and agents
2. Websites and landing pages
3. Web applications
4. Mobile apps
5. Business automation
6. Custom software
7. IT training

## Tech Stack

- HTML5, CSS3 (custom properties, 3D transforms, `color-mix`, `backdrop-filter`)
- Vanilla JavaScript (IntersectionObserver, `requestAnimationFrame`, Pointer Events)
- Google Fonts: Instrument Sans, Playfair Display, Instrument Serif

## Getting Started

No installation is required.

1. Clone or download the repository.
2. Open `sarthihub-final-layout.html` in a modern browser.

Or serve it locally:

```bash
# Python
python3 -m http.server 8000

# or Node
npx serve .
```

Then visit `http://localhost:8000/sarthihub-final-layout.html`.

> For production, rename the file to `index.html` so it is served at the site root.

## Configuration (Required Before Launch)

The file contains TODO markers that must be completed:

1. **Form endpoint**: in the `#lead` form, replace `REPLACE_WITH_FORM_ENDPOINT` in the `action` attribute with your form service URL (Formspree, Web3Forms, or your own API). The form sends a `POST` with `FormData` and expects a successful (2xx) response; it sends an `Accept: application/json` header.
2. **Contact details**: add the real email, phone/WhatsApp number and address in the footer (see the `TODO` comment).
3. **Legal pages**: the footer "Privacy policy" and "Terms" links currently point to `#`. Link them to real pages.

## Customisation

| What | Where |
| --- | --- |
| Colours, fonts, light/dark theme | `:root` variables at the top of the `<style>` block |
| Accent (gold) colour | `#B98A2E` / `#D9AE50` used throughout the CSS |
| Intro text and timing | `.it` markup and the `at(...)` timers in the intro script |
| Service cards | `.cd` (carousel) and `.c2` (A to Z loop) markup, plus the screen-reader `<ul class="sr">` |
| Project-size slider content | the `D` array in the size-slider script |
| FAQ entries | `<details>` blocks inside `#faq` |
| Products | `.prod` section |
| Page title, meta description, canonical URL | `<head>` |

Keep the service lists consistent: the carousel, the A to Z loop, the form's "What do you need?" options and the FAQ all reference the same services.

## Page Structure

```
Intro overlay        (#it)
Header + menu        (header, #nav)
Hero                 (.hero2)
Card carousel        (#belt)
About                (.about)
Services A to Z      (#services)
Project sizes        (#sizes)
How we work          (#how)
Products             (.prod)
FAQ                  (#faq)
Contact form         (#start)
Footer               (footer)
```

## SEO

- Descriptive `<title>` and meta description
- Canonical URL set to `https://sarthihub.com/` equivalent: `https://sarthihubtech.com/`
- Question-and-answer FAQ content and a plain-text services list written for search engines and AI answer engines

## Browser Support

Modern evergreen browsers (Chrome, Edge, Firefox, Safari). The design relies on CSS 3D transforms, `color-mix()`, CSS `mask`, and `IntersectionObserver`; older browsers may show a degraded layout.

## Performance Notes

- Several `requestAnimationFrame` loops run continuously (carousel, size slider, A to Z loop). The A to Z loop pauses when off-screen; consider the same for the others if performance matters on low-end devices.
- Fonts are loaded from Google Fonts; self-host them if you need to avoid third-party requests.

## Deployment

It is a static file, so it works on any static host: Netlify, Vercel, GitHub Pages, Cloudflare Pages, or a plain web server. Upload the file (as `index.html`) and point the domain `sarthihubtech.com` at it.

## License

All rights reserved, SarthiHub Tech. Add a licence here if you plan to open-source the code.
