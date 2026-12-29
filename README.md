# Muhammad Hassaan — Portfolio

Live site: **https://hassaan-tau.vercel.app/**

A static portfolio built with plain HTML, CSS and JavaScript. Use `npm run dev` for local
preview, and `npm run build` for deployment.
No third-party mapping or animation service is required at runtime.

## Structure

```
index.html                 markup, SEO meta, JSON-LD, all content
genai.html                 GenAI case study page — overview, features, tech, AI flow,
                           screenshot gallery and project links
style.css                  dark/light theme, layout, responsive + motion rules
portfolio.css              ordered base + redesign CSS entry for consistent builds
studio.css                 portfolio palette, typography, globe layout and scroll effects
script.js                  theme, navigation, typewriter, filters, lightbox, contact form
scripts/
  capture-projects.mjs     re-captures the live screenshots for every project card
  capture-genai-shots.mjs  re-captures the live screenshots for the GenAI app
assets/
  cv/                      Muhammad_Hassaan_CV.pdf (all CV buttons point here)
  img/                     favicon.svg, og-image.png, og-image.svg
  projects/                one WebP screenshot set per project (name-N.webp)
public/
  images/projects/genai/   genuine GenAI app screenshots: login, home, resume upload,
                           report, technical, behavioral and roadmap screens
```

## Project screenshots

The Next.js filter includes **School Management SaaS** (owner-confirmed), **HCM Lite — HR Management** and **SetTube — Video Platform**,
verified against their local source manifests. Journey Route is React + Vite. SetTube's
current local code uses Next.js App Router + TypeScript and an Express/SQLite API; its UI
preview link and screenshots represent the earlier frontend version.

The first three projects retain the order School Management SaaS → Journey Route → Khidmat.
On larger screens they form a sticky card stack. Chapter headings and project media use
native CSS scroll timelines where supported, with existing reveal behavior as a fallback.
Reduced motion disables decorative text, scroll and city animations. The hero uses the owner-provided portrait. The full-width footer illustration is inspired by Memon Goth, with moving cars and an airplane.

Projects with captured application screens show real screenshots inside a browser frame.
School Management SaaS and Khidmat use designed covers, while Journey Route has a route
illustration. Screenshot cards cross-fade between available images on hover and open a
lightbox with all their captured screens.

The images are generated, not hand-drawn:

```bash
npm install          # once
npm run shots        # capture every project
npm run shots -- hcm # capture a single project by slug
```

`scripts/capture-projects.mjs` drives the locally installed Chrome (via `puppeteer-core`, so
no browser download) at 1280×800 and writes `assets/projects/<slug>-N.webp`. Some projects are
behind a login, so the script signs in first:

- **HCM Lite** — real login with the demo admin account defined at the top of the script
- **MaintainIQ** — clicks the public demo account on the login screen

Add or reorder frames in the `SHOTS` array at the bottom of that file. After changing the
number of frames, update the matching `<img class="shot-frame">` tags in `index.html`.

## Before publishing

1. Keep **`assets/cv/Muhammad_Hassaan_CV.pdf`** in place — every CV button points at that path.
2. Re-run `npm run genai-shots` when the GenAI app changes — it recaptures 7 genuine
   screenshots of the deployed application into `public/images/projects/genai/`.
3. Re-run `npm run shots` whenever a project's live UI changes.
4. The contact form has no backend: it validates, then opens the visitor's own email app via
   `mailto:`. Nothing is sent to a server, and the page says so.

## Editing content

- Text, project cards, skills and links: `index.html`
- GenAI case study text, features, tech list and gallery: `genai.html`
- Colours, spacing, breakpoints: the `:root` custom properties at the top of `style.css`
- Reveal animations are opt-in per element via the `reveal` / `reveal-stagger` classes. They
  only hide content when JavaScript is available, so the page stays readable without it.
- Everything respects `prefers-reduced-motion` — the screenshot slideshow, marquee and
  typewriter all switch off.

## Deploying

```bash
npm run build     # → dist/
npm run preview   # sanity-check the build locally
```

Upload `dist/` to Vercel, Netlify, GitHub Pages or any static host. `base: './'` in
`vite.config.js` keeps the build portable to a sub-path.

> The site loads `script.js` as a classic script so `index.html` still works when opened from
> disk. Vite only bundles module scripts, so `vite.config.js` includes a tiny plugin that copies
> `script.js` into `dist/` — without it the build would ship a page with no JavaScript.

If you change the domain, update the `canonical` link, `og:url`, `sitemap.xml`, `robots.txt`
and the JSON-LD `url` in `index.html`.

Project stack audit: School Management SaaS — Next.js (owner confirmed); HCM Lite and SetTube — Next.js (local manifests); Journey Route, GenAI, E-Commerce and Todo — React/Vite (local manifests); HealthMate, MaintainIQ and UserPanel — JavaScript/Firebase (source scripts). Khidmat remains Web only until its source stack can be verified.

Latest visual direction: static, readable headings; compact-on-scroll navigation; owner-provided Saylani Modern Web Application Development (Batch 18) completion photograph. No award claims. The Naya Nazimabad IT Park footer illustration references the angular cream portal, repeated roof fins and glass frontage shown in the public campus rendering: https://www.instagram.com/p/DfSsWilE8D1/ . The reference portfolio was reviewed for navigation and scrolling: https://muhammadkaif.karvanx.com/ .
