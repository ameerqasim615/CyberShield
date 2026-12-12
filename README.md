# CyberShield

CyberShield is a responsive, static cybersecurity SaaS landing-page project developed for the Phase 1 assignment, **CSS Architecture and Design Tokens**.

The project is built using HTML5 and CSS3 without JavaScript frameworks, external fonts, or runtime dependencies. It demonstrates modern CSS architecture, reusable design tokens, responsive layouts, accessibility practices, and performance optimization.

## Live Website

- **Live Demo:** https://ameerqasim615.github.io/CyberShield/
- **GitHub Repository:** https://github.com/ameerqasim615/CyberShield
- **Netlify:** https://cyber-shieldproject.netlify.app/

## Project Structure

```text
Cyber_Security_SaaS_project/
├── index.html
├── login.html
├── signup.html
├── style.css
└── README.md
```

## Technologies Used

- HTML5
- CSS3
- CSS Custom Properties
- CSS Grid
- Flexbox
- Responsive Web Design
- CSS Animations
- Git and GitHub
- GitHub Pages
- Chrome DevTools

## Implemented Features

- Reusable CSS custom property tokens for colors, typography, spacing, containers, shadows, radii, transitions, and z-index layers.
- Fluid typography using `clamp()`.
- Responsive layouts using CSS Grid, Flexbox, and `minmax()`.
- CSS-only mobile navigation using the checkbox hack.
- Smooth scrolling and load-in animations.
- Keyboard-accessible navigation and visible focus indicators.
- Skip links and accessible HTML labels.
- Reduced-motion support using `prefers-reduced-motion`.
- Print stylesheet for print-friendly layouts.
- Responsive pricing cards, dashboard sections, testimonials, and FAQs.
- Local inline SVG icons and data-URI favicons.
- Mobile performance optimizations.

## Authentication and Sample Content

The login and signup pages are UI demonstrations only. No authentication service or secure backend is connected, and the submit buttons remain disabled.

Pricing, dashboard statistics, and customer testimonials are illustrative sample content. No real customer accounts or social profiles are connected.

## Run Locally

Open a terminal in the project folder and run:

```powershell
py -m http.server 8000
```

<<<<<<< HEAD
Then visit `http://localhost:8000` in Chrome. Stop the server with `Ctrl+C`.
https://ameerqasim615.github.io/CyberShield/
=======
Then open the following address in Chrome:
>>>>>>> b1f0487 (Update README with testing and deployment details)

`http://localhost:8000`

Stop the local server using `Ctrl + C`.

## Responsive Testing

The website was manually checked at the following viewport widths:

- 320px
- 375px
- 430px
- 600px
- 768px
- 900px
- 1024px
- 1366px
- 1920px

The landing, login, and signup pages were checked for horizontal overflow, clipped content, and responsive layout behavior.

## Accessibility Testing

Manual accessibility checks were completed, including:

- Keyboard navigation using Tab and Shift + Tab.
- Interactive controls using Enter and Space.
- Visible keyboard focus indicators.
- Mobile navigation keyboard operation.
- Reduced-motion preference testing.
- Form labels and native input validation.
- Skip links and accessible navigation.
- Print stylesheet behavior.

These checks represent manual browser testing and are not a formal WCAG conformance certification.

## Lighthouse Testing Results

Lighthouse audits were performed using Google Chrome DevTools on the deployed CyberShield website.

Both Desktop and Mobile Lighthouse reports were generated and saved.

### Desktop Lighthouse Results

- Performance: [Insert Desktop Score]
- Accessibility: [Insert Desktop Score]
- Best Practices: [Insert Desktop Score]
- SEO: [Insert Desktop Score]

### Mobile Lighthouse Results

- Performance: [Insert Mobile Score]
- Accessibility: [Insert Mobile Score]
- Best Practices: [Insert Mobile Score]
- SEO: [Insert Mobile Score]

**Testing Tool:** Google Chrome DevTools - Lighthouse

**Tested Website:** https://ameerqasim615.github.io/CyberShield/

The generated Lighthouse reports are retained as project testing evidence.

## Deployment

The CyberShield project is deployed using GitHub Pages.

- Repository: https://github.com/ameerqasim615/CyberShield
- Live Website: https://ameerqasim615.github.io/CyberShield/

## Assignment Submission

### PDF Documentation (4–5 Pages)

The documentation covers:

- Project introduction and objectives.
- CSS architecture and design token system.
- Fluid typography and responsive layouts.
- Accessibility and manual testing.
- Desktop and mobile Lighthouse results.
- Website screenshots and conclusion.

### MP4 Demo Video (4–6 Minutes)

The demonstration covers:

- Website introduction and main sections.
- Responsive design across different screen sizes.
- CSS-only mobile navigation.
- Accessibility and keyboard testing.
- Login and signup demonstration.
- Lighthouse testing process and results.

### Project ZIP

The complete frontend project is provided in ZIP format, including HTML, CSS, and README files.

## Conclusion

CyberShield demonstrates the practical application of modern CSS architecture and design tokens in a responsive cybersecurity SaaS landing page.

The project focuses on maintainable CSS, reusable design tokens, accessible interfaces, responsive layouts, fluid typography, animations, print styling, and Lighthouse testing.

---

**Project:** CyberShield

**Assignment:** CSS Architecture and Design Tokens

**Phase:** Phase 1 - Web Foundations and JavaScript Mastery

**Developer:** Ameer Qasim
