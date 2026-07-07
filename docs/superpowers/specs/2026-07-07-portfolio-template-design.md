# Static Portfolio Template — Design

**Date:** 2026-07-07
**Status:** Approved pending user review
**Reference:** https://preview.treethemes.com/elementor/deep/freelancer/ (TreeThemes "Deep — Freelancer" demo)

## Goal

A one-page, static portfolio template (HTML + Tailwind CSS + vanilla JS) that closely matches the look, structure, and feel of the reference site. Built with placeholder demo content so it can be reused: swapping in real name, bio, projects, and contact details requires only editing text and replacing images.

## Constraints & decisions

- **Stack:** Static HTML/CSS/JS only. No build step, no backend.
- **Styling:** Tailwind CSS via the **Play CDN** (`<script src="https://cdn.tailwindcss.com">`), configured with an inline `tailwind.config` block (custom accent color, font families, breakpoints). A small `css/custom.css` covers what utilities can't: keyframe animations, Swiper/AOS style overrides, custom scrollbar, form focus states.
- **Libraries (all via CDN):**
  - **Tailwind Play CDN** — utility-first styling.
  - **AOS** (Animate On Scroll) — scroll-reveal fade/slide animations.
  - **Swiper** — touch-friendly testimonial slider.
  - **Google Fonts** — one display/serif face for headings, one clean sans for body.
- **Everything else is vanilla JS** (~150 lines): sticky header state, mobile menu, scroll-spy active nav links, animated stat counters, smooth anchor scrolling, form validation, back-to-top button.
- **Content:** Placeholder demo content ("Mia Anne"-style persona). Images are locally generated placeholders (SVG/gradient) in `assets/img/` — no hotlinking, works fully offline (except CDN libraries, which require internet on first load).
- **Contact form:** Front-end only — JS validation and a success message, with a clearly commented block showing where to plug in Formspree/EmailJS or a backend later.
- **Theme:** Dark, elegant, matching the reference — near-black background, light text, single accent color, large display headings, generous whitespace. All theme tokens (colors, fonts) live in the inline Tailwind config so re-theming is a one-block edit.
- **No portfolio filters** — the reference doesn't have them; matching the reference wins (YAGNI).

## File structure

```
dynamic-portfolio/
├── index.html          # entire page markup, Tailwind config block, CDN links
├── css/
│   └── custom.css      # keyframes, library overrides, bits Tailwind can't express
├── js/
│   └── main.js         # all interactivity (vanilla JS)
├── assets/
│   └── img/            # local placeholder images (hero portrait, about, 6 portfolio pieces, avatars)
└── docs/superpowers/specs/  # this design doc + implementation plan
```

## Page structure (single page, anchor navigation)

1. **Header** — fixed top bar: logo (text-based) left, nav links (Home, About Me, Services, Portfolio, Contacts) center, "Let's Work Together" CTA button right. Transparent over hero, gains solid background + subtle shadow on scroll. Mobile: hamburger toggling a slide-in menu.
2. **Hero** (`#home`) — oversized name headline, "Senior web / graphic designer" subtitle, tagline quote, large portrait image, and a 3-stat row (15+ years experience, 300+ satisfied clients, 500+ projects) with JS count-up animation triggered when scrolled into view.
3. **About Me** (`#about`) — section label, intro paragraphs, full-width image, "great design is about more than aesthetics" pull-quote.
4. **Services** (`#services`) — three large numbered rows (01 Branding, 02 Web Design, 03 Marketing) with short descriptions, hover effects (accent highlight / arrow slide), and a "Get a Proposal" button anchoring to contact.
5. **Portfolio** (`#portfolio`) — "My Work" heading; 6-item responsive image grid (Abstract Painting, Skin App, Interior Design, Minimalist Floral Logo, 3D Motion, Evano App) with hover overlay showing title + category. "Get in Touch" CTA below.
6. **Testimonials** — Swiper slider with 3 client quotes (name, role, avatar), pagination dots, autoplay with pause on hover.
7. **Contact** (`#contacts`) — two columns: (a) address, email, phone, social icons (inline SVG); (b) form with name, email, service `<select>`, message, submit. JS validation with inline error messages and a success state.
8. **Footer** — social links, copyright, back-to-top floating button (appears after scrolling).

## Behavior (js/main.js)

| Feature | Mechanism |
|---|---|
| Sticky header restyle | scroll listener toggles a class past ~50px |
| Mobile menu | button toggles slide-in panel; closes on link click / Escape |
| Scroll-spy | IntersectionObserver highlights nav link for section in view |
| Smooth scroll | CSS `scroll-behavior: smooth` + `scroll-margin-top` for header offset |
| Stat counters | IntersectionObserver triggers requestAnimationFrame count-up, runs once |
| Scroll reveals | AOS init (fade-up defaults, staggered delays) |
| Testimonial slider | Swiper init (1 slide, pagination, autoplay) |
| Form validation | submit handler: required checks + email regex, inline errors, fake-success message; commented Formspree/EmailJS hookup point |
| Back to top | button visible past one viewport height, smooth-scrolls to top |

## Responsiveness

Tailwind default breakpoints. Mobile-first: single column everywhere; portfolio grid 1 → 2 (`sm`) → 3 (`lg`) columns; hero stats stack then row; nav collapses under `lg`. No horizontal overflow at any width down to 320px.

## Error handling

- Form: client-side validation only; invalid fields get visible inline messages, focus moves to first invalid field.
- CDN failure: page content remains readable without JS/CSS libraries (semantic HTML, no content injected by JS). AOS elements must not stay hidden if AOS fails — animations are additive, not required for visibility.
- Images: explicit width/height attributes to avoid layout shift; `alt` text on all.

## Testing / acceptance

Manual verification in browser (no test framework for a static template):
1. All 8 sections render and match reference structure; nav anchors land on correct sections with header offset.
2. Responsive check at 320 / 768 / 1024 / 1440 px — no overflow, mobile menu works.
3. Counters animate once on scroll-into-view; slider swipes/auto-plays; AOS reveals fire.
4. Form: empty submit shows errors; invalid email shows error; valid submit shows success message.
5. Lighthouse sanity pass: no console errors, images have alt text, headings hierarchical.
