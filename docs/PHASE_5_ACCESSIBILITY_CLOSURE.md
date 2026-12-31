# Phase 5 — Accessibility Closure

**Project:** Technoriti ’27 — Happy New Year 2027 (BCE Bhagalpur)
**Target:** [index.html](../index.html)
**Automated Scanner:** `axe-core@4.10.2` (`wcag2a`, `wcag2aa`, `wcag22aa`) in headless Chromium
**Static Reviewer:** `@a11y-architect` (text-only) + `@code-reviewer`

> [!NOTE]
> `0` axe-core violations do **not** equal full WCAG 2.2 AA certification. Physical devices, native screen readers, real mobile Safari audio, dynamic shader contrast, and full PEAT/W3C flash analysis remain honestly marked `NOT_TESTED`.

---

## 1. Closed Phase 4 Gaps

| Gap | Fix Applied in [index.html](../index.html) | Verified Measurement |
|---|---|---|
| `.quote-ctrl-btn` mobile cascade (`28×28px`) | Removed shadowed early rule; placed `@media (max-width: 768px), (pointer: coarse)` and `@media (max-width: 340px)` after base `.quote-ctrl-btn` | `390×844`: **`38×38px`**; `360×640`: **`38×38px`**; `320×256`: **`32×36px`**; dots `32×32px` / `28×32px` |
| `#audioHint` mobile height (`26px`) | `min-height: 36px` desktop, `min-height: 44px` on `≤768px`/coarse; repositioned bottom-left at `≤340px` height to prevent overlap | `390×844`: **`98.8×44px`** (`PASS`) |
| Global motion pause (SC 2.2.2) | Added `#motionToggleBtn` (`44×44px`, constant `aria-label="Pause motion"`, `aria-pressed`) wired to `userMotionPaused` + `effectiveReducedMotion()` across Act I WebGL/text/dive, Act II aurora/colorCycle, Act III fireworks/calligraphy/transitions/quotes (keeps countdown ticking & preserves `quoteUserPaused`). Added `body.motion-paused .animate .stroke-fill` & `.celebration-year-badge`/`.celebration-actions` instant overrides | Pauses & resumes cleanly; countdown ticks during pause; paused Act III reveals & focuses `#openLetterBtn`; live OS reduced-motion disables `#motionToggleBtn` cleanly |
| Phase transition announcements (SC 4.1.3) | Added `<div id="phaseStatus" class="sr-only" role="status" aria-live="polite" aria-atomic="true"></div>` with `phaseStatusRafId` cancellation; announced only on real transitions (never countdown ticks) | Verified `"Countdown to 2027"` and `"Happy New Year 2027 celebration"` |
| External new-tab SR hints | Added space outside `<span class="sr-only">(opens in a new tab)</span>` inside `#shareWhatsAppBtn` & `#shareXBtn` | Both buttons expose `"WhatsApp (opens in a new tab)"` / `"X (Twitter) (opens in a new tab)"` |
| `320×256` narrow reflow (SC 1.4.10) | Added `@media screen and (max-height: 340px)` scrollable layout, `scroll-padding-top: calc(64px + env(safe-area-inset-top, 0px))`, safe-area-aware margins/paddings, and bottom-left `#audioHint` | `sw === iw` (`320/320`) on both Act II & Act III; screenshots inspected |

---

## 2. Automated `axe-core@4.10.2` Results (`wcag2a`, `wcag2aa`, `wcag22aa`)

| State | Critical | Serious | Moderate | Minor | Total Violations |
|---|---|---|---|---|---|
| **Act II (Countdown)** | `0` | `0` | `0` | `0` | **`0`** |
| **Act III (Celebration)** | `0` | `0` | `0` | `0` | **`0`** |

---

## 3. Photosensitivity & Animation Safety Findings (SC 2.3.1 / SC 2.2.2)

- **Sampling method:** Offscreen `32×18` luminance sampling of `#jsi-fireworks-container canvas` (6 samples across active Act III playback in headless Chromium + SwiftShader).
- **Measured values:** `sample_count: 6`, `min_lum: 0.0267`, `max_lum: 0.0267`, `max_step_delta: 0`, `deltas_ge_0_10: 0`.
- **Static & visual assessment:**
  - Deep midnight-blue sky (`luminance 4%–17%`) keeps whole-screen mean luminance very low (`~0.027`).
  - Fireworks use localized sparse particles rather than full-screen high-luminance strobing.
  - Act I → Act II `#white-flash` is a single one-shot transition (`0.22s` in, `1.35s` out), not a repeating flash; bypassed completely under `prefers-reduced-motion` and global Motion Pause.
- **Explicit limitation:** Headless SwiftShader CPU rendering lowers frame capture cadence (`27.1s` wall-clock span for 6 samples) and cannot substitute for **60 fps hardware-accelerated video + W3C/PEAT red-flash & spatial-area analysis**. Therefore, automated flash sampling is **advisory only**, not formal SC 2.3.1 certification.

---

## 4. Remaining Minor Static Notes & `NOT_TESTED` Live Checks

### Minor Deferred Notes (Non-Blocking)
1. **Native `disabled` vs. `aria-disabled="true"`** on `#motionToggleBtn` / `#quotePauseBtn` when OS reduced motion is active (prevents focusing to inspect explanatory `title`).
2. **External `tunnel1.min.js`** (`cdn.jsdelivr.net`) has no documented public pause API; only `uSpeed.value = 0.0` is set when motion is paused.
3. **Sighted new-tab arrow** on WhatsApp/X share buttons (SC 3.2.5 is AAA, not AA; SR hint is already present).
4. **Act I `startBlackHoleDive()` / `activeDiveTl`:** Global motion pause freezes `activeDiveTl`, while OS `prefers-reduced-motion` triggers `triggerWinterArrival(false)`.

### Physical-Device / AT Checks `NOT_TESTED`
- **NVDA**, **JAWS**, **VoiceOver (iOS/macOS)**, **TalkBack (Android)** live speech/focus verification.
- Physical **iOS Safari** and **Android Chrome** autoplay, touch, and notch/safe-area testing.
- Live dynamic contrast sampling across brightest animated shader/firework frames.
- Windows Forced Colors Mode rendering of `.text-gold` / `.year-num`.
- Full-speed 60 fps **PEAT** photosensitivity test.
