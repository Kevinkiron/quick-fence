# Quick Fence — website redesign

A redesign concept for [Quick Fence](https://quickfence.in) (Quickfence Secure Tech Pvt. Ltd., Kochi): a fast, single-page site with a filterable fence catalogue, detail views, client logos and smooth scroll animation.

## Run it

No build step. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

Static files only, so it can be deployed as-is to GitHub Pages, Vercel, Netlify or any web host. Upload `index.html` together with the `photos/` folder.

## What's inside

| Path | Contents |
| --- | --- |
| `index.html` | The whole site: markup, styles and scripts |
| `photos/qf-*.jpg` | Product and project photos from quickfence.in |
| `photos/qf-logo*.png`, `photos/qf-favicon.png` | Quick Fence logo (colour and white) and favicon |
| `photos/logo-*.png` | Client logos (CIAL, Indian Navy, NHAI, DLF, Prestige, CMRL and others) |

## Features

- Logo loading screen
- Full-screen hero with category tabs and a property/priority filter
- Photo grid of 22 fence systems with "best match" ranking
- Detail view with a frosted-glass panel of related systems
- Client logo marquee, process steps, projects (YouTube), FAQ and booking form
- Smooth scrolling ([Lenis](https://github.com/darkroomengineering/lenis)), parallax and scroll-triggered reveals
- Respects "reduce motion" settings; responsive down to small phones

## Editing content

Fence systems, clients and FAQs are plain arrays near the top of the `<script>` in `index.html` (`F`, `CLIENTS`, `FAQ`). Add a photo to `photos/` and reference it by name.

## Notes

- The booking form is a front-end demo; connect it to email, WhatsApp or a CRM before going live.
- Several product photos on quickfence.in are AI renders; replace them with real site photos where possible.
- Fonts: Playfair Display and Plus Jakarta Sans (Google Fonts).
