me# Phase 4 — Baseline and Scope

**Project:** Technoriti ’27 — Happy New Year 2027 (BCE Bhagalpur)
**Baseline commit:** `1208fd2` (`main`) with uncommitted Phase 1–3 working tree preserved.
**Protected visual baseline:** Phase 3 (`docs/PHASE_3_DESIGN_CRITIQUE.md`, `docs/assets/social_preview.png`, `banner.svg`, `assets/brand/*`).

---

## 1. Git State Before Phase 4

```text
## main...origin/main
 M README.md
 M banner.svg
 M docs/assets/social_preview.png
 M index.html
 M llms.txt
 M robots.txt
 M sitemap.xml
?? assets/
?? docs/PHASE_3_DESIGN_CRITIQUE.md
```

- `index.html`: 2,893 lines (modified across Phases 1–3).
- No commits, pushes, or deployments performed.

---

## 2. Measured Baseline (`phase4_baseline.py`, headless Chromium + SwiftShader)

- **Console errors:** `0`
- **Page errors:** `0`
- **Failed network requests:** `0`
- **Requests:** `23` total (`4` font, `12` script, `2` image, `4` media)
- **Overflow across 6 viewports:** `0/18` checks failed (`1440×900`, `1280×800`, `768×1024`, `390×844`, `360×640`, `844×390` × Acts I–III)

### Semantics Snapshot

- `<main>` count: `1`, **all hidden inside `.sr-only`** (`main_sr_only: 1`) — active UI lives outside `<main>`
- Headings: `h1=1` (sr-only), `h2=2` (sr-only), `h3=2` (modals jump past `h2`)
- `inert` support: `true`

### Baseline Interactive Control Sizes (`1440×900`)

| Control | Width × Height (px) | Target Status |
| --- | --- | --- |
| `#audioToggleBtn` | `40 × 40` | Raise to `44 × 44` |
| `#skipCosmicBtn` | `132.9 × 28` | Raise (`min-height: 36px` desktop / `44px` mobile) |
| `#triggerBtn` | `304 × 42` | Raise to `44px` |
| `#openShareBtnWinter` | `304 × 40` | Raise (`min-height: 44px` mobile) |
| `#closeShareModal` | `32 × 32` | Raise to `40 × 40` desktop / `44 × 44` mobile |
| `#senderNameInput` | `346 × 36` | Raise to `44px` |
| `#shareWhatsAppBtn` / `#shareXBtn` | `171 × 40` | Raise to `44px` |
| `#copyLinkBtn` | `350 × 40` | Raise to `44px` |
| `#openLetterBtn` / `#openShareBtnCel` / `#replayBtn` | `139.8 / 148.7 / 101.4 × 36` | Raise (`min-height: 40px` desktop / `44px` mobile) |

---

## 3. Approved Phase 4 Scope

### In Scope

1. **Accessibility hardening:** Single semantic `<main id="appMain">` + `<header>`, proper heading hierarchy (`h1` sr-only inside main, `h2` for acts & modals), modal `inert` + `aria-hidden` fallback + synchronous focus + `aria-describedby`, `role="timer"` on `#countdown`, WCAG target-size improvements (`44×44` on touch/mobile, crisp proportions), live `prefers-reduced-motion` listener across Three.js/tunnel/fireworks/quotes/CSS, and `visibilitychange` loop pause.
2. **Scoped UX completion:**
   - Subtle `"Tap for sound"` cue when autoplay is blocked (plus removing `Tab`/generic `keydown` autoplay trigger).
   - Act I subtle `"Drag to orbit"` hint (dismissed on drag/reduced-motion/fallback).
   - Act II restrained drifting aurora ribbon (`::after` pseudo-element, paused under reduced-motion) + `"Replay Intro"` action.
   - Act III faster action-bar reveal (`5.6s → 2.8s`, badge `4.6s → 2.2s`, still `visibility: hidden` while invisible), minimal rotating quote controls (Prev / 4 dots / Next / Pause-Resume), `"Countdown"` back button, and clean reload-free Replay.
   - Share modal compact live message preview synced to the single `buildShareMessage()` source of truth.
3. **Regression protection:** Repeatable Playwright QA script testing all 3 acts, modals, audio cue/toggle, quote controls, personalization, Share preview, navigation transitions, focus trapping, `inert`, reduced-motion live toggling, official logo loading, and 6 viewports (`1440×900`, `1280×800`, `768×1024`, `390×844`, `360×640`, `844×390`).
4. **Production metadata audit:** Keep unresolved production URL placeholders documented without inventing a domain; verify `docs/assets/social_preview.png` (`1200×630`).

### Out of Scope

- Visual redesign of Phase 3 editorial aesthetic, `docs/assets/social_preview.png`, or `banner.svg`.
- Redrawing or recoloring official Technoriti/BCE Bhagalpur assets.
- Replacing legacy root `favicon-16x16.png` / `apple-touch-icon.png` / `favicon.ico` (no official sources published on `technoritibce.in`).
- Inventing a production domain URL.
- Git commits, pushes, or deployments.
