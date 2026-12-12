# CyberShield

CyberShield is a responsive, static cybersecurity SaaS landing-page demo for the Phase 1 assignment, “CSS Architecture and Design Tokens.” It uses HTML5 and CSS only; there are no JavaScript frameworks, external fonts, or runtime dependencies.

## Project files

```text
Cyber_Security_SaaS_project/
├── index.html
├── login.html
├── signup.html
├── style.css
└── README.md
```

## Implemented

- Shared CSS custom properties for the brand palette, typography, fluid type scale, spacing, containers, radii, shadows, transitions, animation timing, and z-index layers.
- Responsive layouts using Grid, Flexbox, `clamp()`, and `minmax()`.
- A checkbox-based mobile navigation with a CSS transition and a keyboard-operable toggle.
- Native HTML testimonial popovers, accessible labels, visible focus styles, skip links, reduced-motion support, and print rules.
- Short load-in motion and compositor-friendly transform/opacity effects; reduced-motion preferences disable non-essential movement.
- Mobile performance tuning: shorter entrance animations, finite decorative motion, and no sticky-header backdrop blur on narrow screens.
- Section links and pricing actions that navigate to their matching sections or the signup page.
- Local inline SVG icons and data-URI favicons; the project does not request external assets.

## Authentication and sample content

The login and signup pages are UI demonstrations only. No authentication service or secure backend is connected, so the submit buttons remain disabled. The forms use native input types and required-field validation attributes, but do not submit or store credentials.

Pricing, dashboard values, and customer reviews are illustrative. No social profiles are connected.

## Run locally

Open a terminal in this folder and start a static server:

```powershell
py -m http.server 8000
```

Then visit `http://localhost:8000` in Chrome. Stop the server with `Ctrl+C`.
https://ameerqasim615.github.io/CyberShield/

## Manual checks

- Resize Chrome to **320, 375, 430, 600, 768, 900, 1024, 1366, and 1920 px** and check for clipped content or horizontal scrolling.
- Use `Tab`, `Shift+Tab`, `Enter`, and `Space` to inspect focus indicators, the mobile menu toggle, FAQ disclosures, review popovers, and links.
- In Chrome DevTools, open **Rendering** and emulate `prefers-reduced-motion: reduce`; verify that non-essential motion stops.
- Open **Print** (`Ctrl+P`) and check legibility, section breaks, the dashboard table, FAQ answers, and review text.
- Try the login and signup fields with empty values and malformed email addresses. The pages are demos; the disabled submit actions do not authenticate.

## Verification performed

- Chrome viewport checks at all nine requested widths found no document-level horizontal overflow on the landing, login, or signup pages. The pricing grid uses four columns at desktop widths and two columns below the desktop breakpoint.
- After mobile motion tuning, the landing page was rechecked at all nine widths; the CSS-only menu still opened and closed by keyboard, and reduced-motion preferences disabled animations.
- The mobile checkbox menu opened and closed with the keyboard `Space` key; its focus indicator and reduced-motion behavior were checked.
- Landing-page section targets, unique IDs, link names, form labels, and ARIA ID references passed browser smoke checks. Testimonial popovers opened, closed, and replaced one another as expected.
- Chrome print emulation hid navigation and the back-to-top control, showed review text, and switched to a readable light palette. Native email/required-field validation was also checked.
- These are manual/browser smoke checks, not a formal WCAG conformance audit. Screen-reader testing and Lighthouse scoring have not been performed.

## Lighthouse

No Lighthouse scores are claimed in this project. To collect actual results in Chrome:

1. Serve the project locally using the command above.
2. Open `http://localhost:8000` in Chrome and open DevTools.
3. Select **Lighthouse**, choose Mobile or Desktop, and run Accessibility, Best Practices, Performance, and SEO audits.
4. Repeat for `/login.html` and `/signup.html` if those pages are part of the submission.
5. Save the generated reports and record the date, device mode, scores, and any remaining audit findings in the assignment report.

## Submission checklist

### PDF report (4–5 pages)

- [ ] Project objective, assignment scope, and CyberShield overview.
- [ ] Landing-page section screenshots and a short description of each section.
- [ ] CSS token examples: color, typography, spacing, layout, motion, and responsive breakpoints.
- [ ] Accessibility features and the manual keyboard/reduced-motion checks performed.
- [ ] Responsive screenshots at mobile, tablet, and desktop sizes.
- [ ] Actual Lighthouse reports and scores, or a note that audits are pending.
- [ ] Authentication demo limitation and project conclusion.

### MP4 demo (4–6 minutes)

- [ ] Show the landing page and navigate through its sections.
- [ ] Demonstrate the mobile menu, pricing links, testimonial popovers, FAQ, and back-to-top control.
- [ ] Resize the page to mobile, tablet, and desktop widths.
- [ ] Show a keyboard-focus check and reduced-motion setting.
- [ ] Open the login and signup pages and explain that authentication is not connected.
- [ ] Run Lighthouse in Chrome and show the actual results; do not report unrun scores.
