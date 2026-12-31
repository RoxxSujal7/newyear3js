# Phase 4 — Accessibility Audit

**Project:** Technoriti ’27 — Happy New Year 2027 (BCE Bhagalpur)
**Target:** [index.html](../index.html)
**Reviewers:** `@a11y-architect` (static text-only audit) + automated Playwright browser QA (`verify_phase4.py`)

> [!NOTE]
> Automated checks and static review cannot prove full WCAG 2.2 AA conformance. Unverified live checks (screen readers, real mobile Safari audio, dynamic contrast over active bursts, photosensitivity thresholds, 400% zoom) are documented honestly in §4.

---

## 1. Semantic Structure & Landmarks

| Check | Baseline (Phase 3) | Final (Phase 4) | Result |
|---|---|---|---|
| `<main>` count | `1` (hidden inside `.sr-only`) | `1` visible (`<main id="appMain">`) | **PASS** |
| `<header>` landmark | Inside `.sr-only` | Persistent `<header id="appHeader">` | **PASS** |
| `<h1>` count | `1` (`.sr-only`) | `1` (`.sr-only` inside `#appMain`) | **PASS** |
| Heading hierarchy | `h1 → h2 (sr-only) → h3 (modals)` | `h1 → h2` (Act II, Act III, both modals) | **PASS** |
| `#countdown` semantics | Plain `<div>` | `role="timer"` + `aria-label` (in-place `.big-num` updates) | **PASS** |
| Modal `aria-describedby` | Missing | `#letterModalDesc` and `#shareModalDesc` | **PASS** |
| Opener `aria-haspopup` / `aria-controls` | Missing | `dialog` + target overlay ID on all 3 triggers | **PASS** |

---

## 2. Modal Accessibility (Read Letter & Share Wishes)

- Both overlays (`#letterModalOverlay`, `#shareModalOverlay`) are siblings of `<header id="appHeader">` and `<main id="appMain">`, with `role="dialog"`, `aria-modal="true"`, `aria-labelledby`, and `aria-describedby`.
- `setBackgroundInert(true)` applies both `el.inert = true` and `aria-hidden="true"` to `#appHeader` and `#appMain` when either modal opens; cleared before `restoreFocus()` on close.
- `openShareModal()` focuses `#senderNameInput` synchronously (removed `120ms` `setTimeout` escape race). `openLetter()` focuses `#closeLetterModal` synchronously.
- Keyboard trap handles `Tab` / `Shift+Tab` wrapping using `getClientRects().length > 0` (fixes `offsetParent === null` for `position: fixed` controls) and pulls focus back inside if focus escapes to `document.body`.
- `Escape` calls `e.preventDefault()`, closes the active modal, clears `inert`/`aria-hidden`, and restores focus (with fallback to `#openShareBtnCel` / `#triggerBtn` if the opener was hidden during a transition).
- Share preview container (`.share-preview-box`) includes `tabindex="0"`, `role="region"`, and `aria-label="Share message preview"` for keyboard scrolling.
- `.letter-modal` (`padding: 50px 26px 24px`) and `.modal-title` (`padding: 0 40px`) prevent overlap with the `40×40` close button.
- `.input-wrapper input:focus-visible` uses `outline-offset: -2px` so the `#e5c678` focus ring is never clipped by `.liquid-glass { overflow: hidden; }`.

**Verified:** Share & Letter modal open/close, synchronous focus, `inert`/`aria-hidden`, `Shift+Tab` wrap (`closeShareModal → copyLinkBtn`), `Escape` close + focus restore all **PASS** in `verify_phase4.py`.

---

## 3. Touch Targets (Measured in Chromium)

WCAG 2.2 AA minimum target size (SC 2.5.8) is `24×24 CSS px` (with `44×44 px` recommended on mobile).

| Control | Desktop `1440×900` | Mobile `390×844` | Notes |
|---|---|---|---|
| `#audioToggleBtn` | `44 × 44 px` | `44 × 44 px` | Meets AA + 44px |
| `#audioHint` (`Tap for sound`) | `97.9 × 26 px` | — (shown only if autoplay blocked) | Meets AA; `<44px` mobile |
| `#skipCosmicBtn` | `134.6 × 38 px` | `min-height: 44px` (CSS) | Meets AA + 44px mobile |
| `#triggerBtn` | `304 × 44 px` | `294.8 × 44 px` | Meets AA + 44px |
| `#openShareBtnWinter` | `304 × 42 px` | `294.8 × 44 px` | Meets AA + 44px mobile |
| `#replayIntroBtn` | `136.2 × 36 px` | `136.2 × 44 px` | Meets AA + 44px mobile |
| `#closeShareModal` | `38.2 × 38.2 px` | `44 × 44px` (CSS) | Meets AA + 44px mobile |
| `#senderNameInput` | `330.8 × 42.1 px` | — | Meets AA (`min-height: 44px` inner box) |
| `#shareWhatsAppBtn` / `#shareXBtn` | `163.5 × 42.1 px` | — | Meets AA |
| `#copyLinkBtn` | `334.7 × 42.1 px` | — | Meets AA |
| `.action-btn` (Act III × 4) | `98.8–145.5 × 40 px` | `166 × 44 px` (2×2 grid) | Meets AA + 44px mobile |
| `.quote-ctrl-btn` (Prev / Next / Pause) | `28 × 28 px` | `28 × 28 px`\* | Meets AA (`≥24px`); `<44px` mobile |
| `.quote-dot` (4 dots) | `24 × 24 px` (CSS) | `32 × 32 px` (CSS) | Meets AA |

*\*Honest note:* `.quote-ctrl-btn` measured `28×28 px` on `390×844` because the base rule declared later in CSS overrode the earlier `@media (max-width: 768px)` `min-width/height: 36px` declaration. It still satisfies WCAG 2.2 AA (`≥24×24 px`), and raising its cascade order is logged as a minor follow-up.

---

## 4. Audio, Quotes & Live Reduced-Motion

- **Audio toggle (`#audioToggleBtn`):** Fixed `@a11y-architect` High defect where `title` toggled `"Mute audio"` / `"Unmute audio"` while `aria-label` stayed `"Mute audio"` with `aria-pressed`. Both `aria-label` and `title` now remain `"Mute audio"` with synchronized `aria-pressed="true/false"`.
- **Autoplay safety:** Removed `keydown` from gesture unlock listeners (uses `click`/`pointerup` only so `Tab` never unexpectedly starts audio). Surfacing `"Tap for sound"` (`#audioHint`) triggers only on `NotAllowedError`, hides when muted/playing, and moves focus to `#audioToggleBtn` on click.
- **Rotating quote controls:** Fixed `#quotePauseBtn` `aria-label` / `aria-pressed` mismatch (`aria-label="Pause rotating messages"` stays constant), added `aria-controls="celebrationSubtitle"` on all quote buttons, dynamic `aria-live="off"|"polite"` on `#celebrationSubtitle`, and decoupled `quoteUserPaused` from `prefersReducedMotion` (`#quotePauseBtn` disables cleanly with explanatory `title` when OS reduced motion is active).
- **Live `prefers-reduced-motion`:** Kept `window.__technoritiRmQuery` strongly referenced and registered `change` listener toggling `body.reduced-motion`, updating Three.js `controls.autoRotate`, tunnel `uSpeed`, Black Hole RAF, fireworks `setFireworksReducedMotion()`, quote rotation, and snapping mid-fade subtitle text. Verified live in Chromium via `emulate_media('reduce')` → `emulate_media('no-preference')` after `BeginMainFrame`.
- **CSS transition focus bug caught & fixed:** `.glass-box` previously had `transition: all 0.3s ease`, which transitioned inherited `visibility: hidden → visible` and silently blocked `#triggerBtn.focus()` during Act II reveal. Narrowed to `transition: transform 0.3s ease, box-shadow 0.3s ease`.

---

## 5. Remaining Gaps & Unverified Live Checks

### Known Deferred Items
1. **SC 2.2.2 (in-page pause for continuous decorative motion):** Act I WebGL scene, Act II aurora drift, and Act III fireworks follow OS `prefers-reduced-motion` and tab visibility (`visibilitychange`), with no standalone in-page Motion Pause button (kept minimal to preserve Phase 3 aesthetic).
2. **`.quote-ctrl-btn` mobile cascade:** Measures `28×28 px` instead of `36×36 px` on `390×844` (still `≥24×24 px` AA).
3. **`#audioHint` mobile height:** Measures `26 px` tall when autoplay is blocked (meets AA `≥24px`, `<44px`).
4. **Act I/II/III automatic phase announcements & 400% zoom reflow (`320×256`):** Not yet implemented/verified.
5. **External new-tab hint:** `#shareWhatsAppBtn` / `#shareXBtn` open `_blank` tabs without `"(opens in a new tab)"` SR text.

### Not Verified in This Session
- Live screen readers: **NVDA**, **JAWS**, **VoiceOver (iOS/macOS)**, **TalkBack (Android)**.
- Physical mobile devices & Safari autoplay/audio behavior.
- Dynamic contrast sampling over active WebGL accretion disk & peak firework bursts.
- Photosensitivity flash-rate analysis (SC 2.3.1) on `#white-flash` and peak bursts.
- Automated `axe-core` / Lighthouse Accessibility audit.
