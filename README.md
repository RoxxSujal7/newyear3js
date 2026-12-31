<div align="center">

<img src="banner.svg" alt="Technoriti ’27 — Happy New Year 2027" width="100%" style="max-width: 1000px;" />

<br />

# Technoriti ’27 — Happy New Year 2027

**BCE Bhagalpur · Where Innovation Meets Imagination**

[![Three.js](https://img.shields.io/badge/3D%20Engine-Three.js%20%2F%20WebGL-black?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org)
[![GSAP 3](https://img.shields.io/badge/Timeline-GSAP%203.12-88CE02?style=for-the-badge&logo=greensock&logoColor=white)](https://greensock.com)
[![Web Audio API](https://img.shields.io/badge/Audio-Web%20Audio%20API-FF4088?style=for-the-badge)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

<p align="center">
  A cinematic, interactive Happy New Year 2027 experience dedicated to the entire <b>Technoriti family</b> — core team, organizing crew, volunteers, coordinators, participants and friends at <b>BCE Bhagalpur</b>.
</p>

</div>

---

## Overview

This is a **Technoriti ’27 adaptation** built as a zero-build static web experience (`index.html`). It pairs genuine official Technoriti ’27 and BCE Bhagalpur brand assets with a restrained obsidian and champagne-gold editorial visual direction, accessible controls, and personalized wish sharing.

**Repository:** [https://github.com/RoxxSujal7/newyear3js](https://github.com/RoxxSujal7/newyear3js)

## The Three Cinematic Acts

1. **Act I — The Cosmic Journey:** Three.js WebGL spacetime tunnel and relativistic black hole with gravitational lensing, bloom, aurora-gold-violet shaders, Technoriti kinetic opening phrases, a subtle `"Drag to orbit"` hint, WebGL fallback, and a Skip-to-Countdown control.
2. **Act II — The New Year Chronometer:** Pure-CSS aurora borealis backdrop with a Liquid Glass countdown card targeting **January 1, 2027 00:00:00 IST (`Asia/Kolkata`, `UTC+05:30`)**, automatic post-midnight transition, `"← Replay Intro"` navigation, and a personalized `?from=Name` greeting capsule (defaulting to `TECHNORITI CREW`).
3. **Act III — The Grand Celebration:** HiDPI resize-safe Canvas 2D particle fireworks (gold, cosmic violet, aurora teal, cyan), animated SVG calligraphy, shimmering `2027` + official `TECHNORITI ’27` emblem/wordmark lockup, four rotating messages with Prev/Dots/Next/Pause controls, `"← Countdown"` and reload-free `"Replay"` navigation, and a **Read Letter** modal containing the full Team Technoriti New Year note.

## Official Branding

- `assets/brand/technoriti-emblem.svg` — Official Technoriti emblem
- `assets/brand/technoriti-wordmark.svg` — Official Technoriti wordmark
- `assets/brand/technoriti-favicon.svg` & `technoriti-favicon-32x32.png` — Official favicons
- `assets/brand/bce-bhagalpur-seal.webp` — Official BCE Bhagalpur seal (integrated in social preview)
- `docs/assets/social_preview.png` — `1200 × 630` Open Graph / X preview poster
- `banner.svg` — Repository hero banner

## Accessibility & Interaction Highlights

- Semantic `<header>`, single visible `<main>`, clean `<h1> → <h2>` hierarchy, `role="timer"` countdown, and `#phaseStatus` polite live announcer for Act transitions only.
- Modal dialogs (`Read Letter`, `Share Wishes`) with background `inert` + `aria-hidden`, synchronous focus, `Tab`/`Shift+Tab` trap, `Escape` dismissal, and focus restoration.
- Persistent global **Pause Motion** (`#motionToggleBtn`, SC 2.2.2) and **Mute Audio** (`#audioToggleBtn`) toggles, autoplay-safe `"Tap for sound"` cue (`#audioHint`), and live `prefers-reduced-motion` + `visibilitychange` handling.
- Verified with `axe-core@4.10.2` (`0` violations across Act II & Act III) and zero horizontal overflow across `1440×900`, `1280×800`, `768×1024`, `390×844`, `360×640`, `844×390`, and `320×256`.

## Personalized Sharing & Audio

- Append `?from=YourName` (e.g., `?from=ROXX` or `?from=Technoriti%20Crew`) to personalize the countdown greeting and letter badge.
- Includes a live **Message Preview** synced with **WhatsApp**, **X (Twitter)** (with `(opens in a new tab)` SR hints), and **Copy Wish & Link** controls, plus safe input sanitization (NFC normalization, invisible/bidi stripping, 40-code-point cap).
- Audio respects browser autoplay policies (`start.mp3`, `celebration.mp3`, and Web Audio tactile feedback).

## Tech Stack

- **3D & Graphics:** Three.js (`v0.163.0` via ES module import map), `threejs-components` (`v0.0.30`), Canvas 2D particle engine, GLSL shaders, SVG calligraphy
- **Animation:** GSAP (`v3.12.2`), CSS keyframes, live `prefers-reduced-motion`
- **Typography:** Cinzel, Instrument Serif, Plus Jakarta Sans
- **Audio:** Dual-stream HTML5 Audio (`start.mp3`, `celebration.mp3`) + Web Audio API synthesizer
- **Runtime:** Zero-jQuery, zero-build vanilla HTML/CSS/JS

## Running Locally

Serve the repository root with any static HTTP server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/`.

## Deploying on Vercel

This is a **zero-build static HTML application** (`index.html` at the repository root). When importing `RoxxSujal7/newyear3js` into Vercel:

- **Framework Preset:** `Other`
- **Root Directory:** `./` (repository root)
- **Install Command:** *(leave empty / None)*
- **Build Command:** *(leave empty / None)*
- **Output Directory:** `.` (repository root)

> **Post-deploy metadata note:** Once your final HTTPS production domain is confirmed, update `og:image`, `twitter:image` (plus `og:url` / `<link rel="canonical">`) in `index.html`, and uncomment the production URL in `robots.txt` and `sitemap.xml`.

*(Note: `netlify.toml` is kept for optional Netlify compatibility with security/cache headers; Vercel does not automatically read `netlify.toml`.)*

## Quality & Audit Reports

Detailed documentation from the adaptation and QA phases lives under [`docs/`](docs/):
- `docs/PHASE_3_DESIGN_CRITIQUE.md`
- `docs/PHASE_4_REPORT.md`
- `docs/PHASE_5_FINAL_QUALITY_GATE.md`
- `docs/PHASE_6_FINAL_LAUNCH_CHECKLIST.md`

## Credits & License

Adapted for **Technoriti ’27 (BCE Bhagalpur)** from the open-source [Happy-New-Year-2027](https://github.com/Morningstar777-star/Happy-New-Year-2027) project created by **Yashraj Patil (`Morningstar777-star`)**.

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for full copyright and attribution details.
