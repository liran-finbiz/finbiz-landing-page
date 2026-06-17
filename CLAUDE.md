# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

FinBiz landing page — a single-page static site for an enterprise business funding company. The entire project is one HTML file with all CSS and JS inlined.

## Structure

```
index.html          — the entire site (HTML + CSS + JS, no build step)
images/             — video background, section images, logo assets
.vercel/            — Vercel project config (linked to finbiz-landing-page)
```

No package.json, no framework, no build tool. Open `index.html` directly in a browser to develop.

## Development

פרויקט סטטי — אין build. פותחים שרת מקומי עם:

```bash
npx serve . -p 3000
```

ואז פותחים http://localhost:3000 בדפדפן.

**אין לעשות `vercel --prod` אוטומטית אחרי כל שינוי. במקום זאת, להפעיל שרת מקומי ולאפשר למשתמש לבדוק לפני deploy.**

## Deployment

The project is linked to Vercel (`finbiz-landing-page`). Deploy only when explicitly requested:

```bash
vercel               # preview deployment
vercel --prod        # production
```

## Design System

All design tokens are CSS custom properties defined in `:root`:

| Variable | Value | Usage |
|---|---|---|
| `--gold` | `#C5A059` | Primary accent — CTAs, highlights |
| `--slate-dark` | `#273238` | Dark sections background |
| `--cream` | `#f9f6f1` | Light sections background |
| `--text` | `#1a2328` | Body text |

Fonts: **Cormorant Garamond** (serif, headings/display) + **DM Sans** (sans-serif, body/UI).

## Page Sections (in order)

1. **Nav** — fixed, `z-index: 100`, links to `#apply`
2. **Hero** (`#top`) — fullscreen with `videoBackground.mp4`, content reveals after video ends (4s fallback)
3. **Solutions** (`#solutions`) — 4-card product grid
4. **How It Works** (`#how`) — 3-step numbered list
5. **At a Glance** (`#about`) — stats bar + 4 alternating image/text rows
6. **Testimonials** (`#testimonials`) — asymmetric 3-card grid
7. **Application Form** (`#apply`) — client-side only, wired to `alert()` placeholder (no backend)
8. **Footer** — single-column layout with contact info

## Animation System

Scroll reveal via `IntersectionObserver`. Add a class to trigger on scroll:

- `.reveal` — fade up with slight skew
- `.reveal-left` / `.reveal-right` — slide from side
- `.reveal-scale` — scale up
- `.fade-text-left` / `.fade-text-right` / `.fade-img-left` / `.fade-img-right` — used in the glance section rows

Stagger with `.delay-1` through `.delay-4` (`.08s` increments).

Hero content uses a separate class-based animation: `video-done` is added to `#hero-content` after the video ends, triggering CSS `@keyframes fadeUp` sequences with hardcoded delays.

## Form

Client-side only. Validation in the inline `<script>` at the bottom of `index.html`:
- Rate-limited to 5 submits
- Sanitizes text with `sanitizeText()` (XSS-safe)
- Uses `textContent` (never `innerHTML`) for error display
- Currently resolves to `alert()` — wire to a real backend at the `// Placeholder` comment (~line 2282)

## Security Headers

Set via `<meta http-equiv>` tags in `<head>`. CSP restricts: no external scripts, no external connections (`connect-src 'none'`). If adding a form backend, update `connect-src` to allow the endpoint.
