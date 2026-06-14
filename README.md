# VKPrecision Valuation & Advisory — Website

Static single-page React + TypeScript site built with Vite. Clean, modern, fully responsive — no backend required.

## Tech

- React 18 + TypeScript
- Vite 5
- Plain CSS with a small design-token system (no Tailwind, no UI library)
- Inline SVG icon set (no icon library dependency)

## Run locally

```bash
npm install
npm run dev
```

Then open http://localhost:5173

## Build for production

```bash
npm run build
npm run preview     # serve the built dist/ locally
```

The static output is generated in `dist/` — deploy it to Vercel, Netlify, Cloudflare Pages, GitHub Pages, or any static host.

## Type-check only

```bash
npm run typecheck
```

## Project structure

```
.
├── index.html
├── package.json
├── tsconfig.json
├── tsconfig.node.json
├── vite.config.ts
├── public/
│   └── favicon.svg
└── src/
    ├── main.tsx               # entry
    ├── App.tsx                # page composition
    ├── hooks/
    │   └── useScrollReveal.ts # IntersectionObserver-based fade-in
    ├── components/
    │   ├── Navbar.tsx
    │   ├── Hero.tsx
    │   ├── About.tsx
    │   ├── Services.tsx
    │   ├── Expertise.tsx
    │   ├── WhyChooseUs.tsx
    │   ├── Clients.tsx
    │   ├── Presence.tsx
    │   ├── OwnerProfile.tsx
    │   ├── Contact.tsx
    │   ├── Footer.tsx
    │   └── Icons.tsx          # inline SVG icon set
    └── styles/
        └── index.css          # global styles + design tokens
```

## Customisation

- **Colours / typography**: edit the CSS custom properties at the top of `src/styles/index.css` (`--color-navy`, `--color-gold`, `--font-display`, etc.).
- **Content**: each section is its own component in `src/components/`. Edit text, lists, and arrays at the top of each file.
- **Contact form**: the form in `src/components/Contact.tsx` is currently client-side only. Wire `handleSubmit` to your backend, EmailJS, Formspree, or a serverless function.

## Deployment notes

- The site is fully static — any CDN/static host works.
- For GitHub Pages or sub-path deployments, set `base` in `vite.config.ts`.
