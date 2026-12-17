# CyberShield

CyberShield is a responsive, static cybersecurity SaaS landing-page project developed for the Phase 1 assignment, **CSS Architecture and Design Tokens**.

It is built with HTML5 and CSS3 only — no JavaScript frameworks, external fonts, or runtime dependencies. It demonstrates modern CSS architecture, reusable design tokens, responsive layouts, accessibility practices, and performance optimization.

## Live website

- **Live demo (Cloudflare Pages):** https://cybershield-landing.pages.dev
- **GitHub Pages:** https://ameerqasim615.github.io/CyberShield/
- **Netlify:** https://cyber-shieldproject.netlify.app/
- **GitHub repository:** https://github.com/ameerqasim615/CyberShield

## Project structure

```text
CyberShield/
├── index.html    # Landing page (hero, features, platform, pricing, FAQ)
├── login.html    # Sign-in UI demonstration
├── signup.html   # Account-creation UI demonstration
├── 404.html      # Not-found page
├── style.css     # Design tokens + all component/layout styles
├── _headers      # Security headers (Cloudflare Pages / Netlify)
└── README.md
```

## Technologies used

- HTML5
- CSS3 (custom properties, Grid, Flexbox, `clamp()` fluid type, animations)
- Responsive web design
- Git and GitHub
- Cloudflare Pages, GitHub Pages, Netlify (static hosting)

## Implemented features

- Reusable CSS custom-property tokens for colors, typography, spacing, containers, shadows, radii, transitions, and z-index layers.
- Fluid typography using `clamp()`.
- Responsive layouts using CSS Grid, Flexbox, and `minmax()`.
- CSS-only mobile navigation using the checkbox hack.
- Smooth scrolling and load-in animations, with `prefers-reduced-motion` support.
- Keyboard-accessible navigation, visible focus indicators, skip links, and accessible labels.
- Print stylesheet for print-friendly layouts.
- Responsive pricing cards, dashboard sections, testimonials, and FAQs.
- Local inline SVG icons and data-URI favicons (no external requests).

## Authentication and sample content

The login and signup pages are UI demonstrations only. No authentication service or backend is connected, and the submit buttons remain disabled, so no credentials can be submitted.

Pricing, dashboard statistics, and customer testimonials are illustrative sample content. No real customer accounts or social profiles are connected.

## Run locally

No dependencies or build step are required. Clone the repository, then serve the folder with any static web server:

```bash
git clone https://github.com/ameerqasim615/CyberShield.git
cd CyberShield
python3 -m http.server 8000
```

On Windows, use `py -m http.server 8000` instead. Then open http://localhost:8000 in your browser. Stop the server with `Ctrl+C`.
