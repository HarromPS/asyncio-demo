# Asyncio Examples — Touch-Friendly Replica

A static replica of the [coreyms.com/asyncio](https://coreyms.com/asyncio/) visual examples, adapted for iPad / CollaNote where browser navigation buttons and keyboard arrow keys are unavailable.

**Live site:** https://harromps.github.io/asyncio-demo/  
**Repository:** https://github.com/HarromPS/asyncio-demo

## What changed from the original

- Every example page has a fixed top control bar with:
  - `← Back` button linking back to `index.html` (the main examples page).
  - `→` Next button that advances the animation one step per tap.
  - A `Step X / Y` counter showing progress.
- The main page has a credit banner at the top linking to the original coreyms.com/asyncio examples.
- The Next button disables automatically when the animation reaches the end.
- Keyboard `ArrowRight` still works in desktop browsers.
- Removed external Google Fonts, favicon, and web-manifest references so pages work offline; the bundled `Excalifont-Regular.woff2` is included locally.
- Page layout and animation logic otherwise match the original site.

## Files

```
asyncio-demo/
├── index.html            # Examples list
├── example_1.html ... example_7.html
├── css/
│   ├── modern_normalize.css
│   ├── html5bp.css
│   └── main.css          # Original styles + control bar styles
├── js/
│   ├── shared.js         # Stepper now wires up on-screen Next button
│   └── example_1.js ... example_7.js
└── Excalifont-Regular.woff2
```

## Local preview

```bash
cd asyncio-demo
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## Free deployment

The site is plain static HTML/CSS/JS with no build step.

- **Netlify Drop** — drag the `asyncio-demo` folder onto Netlify Drop.
- **Cloudflare Pages** — direct upload or connect a Git repo; leave build command empty and set the output directory to `asyncio-demo`.
- **GitHub Pages** — publish the contents of `asyncio-demo` as a Pages site.
- **Vercel** — import the folder as a static project.

All links are relative, so the site works both at a domain root and a subpath.

## Status

- Created and verified locally with headless Chrome: all 7 examples step through to completion via the Next button, counters update, Next disables at the end, and Back points to `index.html`.
- Deployed on GitHub Pages: https://harromps.github.io/asyncio-demo/
