# DNR Clinic Website

A responsive, multilingual marketing website for **DNR Clinic**, a hair transplant clinic in Türkiye. Built with plain HTML, CSS and JavaScript, with no frameworks and no build step.

**Live site:** https://kaancanbaydar.github.io/dnr-clinic-website/

## Features

- **Four languages:** Turkish, English, Arabic and Polish, switchable without a page reload. Arabic uses a right-to-left layout.
- **Hero section** with a blurred background slider
- **Treatment process** explained in three steps (planning, operation, recovery)
- **Before & after gallery** with horizontal drag/scroll, labelled by technique (FUE, Sapphire FUE, DHI) and graft count
- **FAQ accordion** covering aftercare questions
- **Hair transplant guide** section with educational content
- **WhatsApp contact** buttons and a floating chat button for direct booking
- Fully responsive layout for mobile, tablet and desktop

## Tech Stack

- HTML5
- CSS3 (custom properties, flexbox, grid)
- Vanilla JavaScript (translation dictionary, slider, gallery scroll, accordion)

## Running Locally

No installation is needed. Clone the repository and open `index.html`:

```bash
git clone https://github.com/kaancanbaydar/dnr-clinic-website.git
cd dnr-clinic-website
start index.html        # Windows
open index.html         # macOS
xdg-open index.html     # Linux
```

Or serve it locally:

```bash
npx serve .
```

## Editing Content

| What | Where |
|---|---|
| Page text in every language | `langData` object at the top of `script.js` (`tr`, `en`, `ar`, `pl`) |
| Before & after photos | `images/` and the gallery section of `index.html` |
| Colors, fonts, hero blur | `style.css` |
| Phone, email, WhatsApp link | Top bar and contact section of `index.html` |

To add a language, copy one of the objects in `langData`, translate its values and add a matching option to the language selector.

## Project Structure

```
.
├── index.html      # Page markup
├── style.css       # Styles
├── script.js       # Translations and interactions
└── images/         # Before & after gallery photos
```

## Deployment

The site is published with GitHub Pages from the `main` branch root. Any static host (Netlify, Cloudflare Pages, Vercel, a VPS) works the same way.

## License

Code © 2026 Kaan Can Baydar. The clinic name, text content and patient photos belong to DNR Clinic and may not be reused. All rights reserved.
