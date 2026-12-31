# Phase 5 — Baseline & Scope

**Project:** Technoriti ’27 — Happy New Year 2027 (BCE Bhagalpur)
**Workspace:** repository root
**HEAD Commit:** `1208fd2` (`docs(readme): streamline documentation...`) with uncommitted Phase 1–4 working tree preserved.
**Protected Baseline:** Phase 3 visual identity + Phase 4 accessibility/UX hardening (`docs/PHASE_3_DESIGN_CRITIQUE.md`, `docs/PHASE_4_REPORT.md`).

---

## 1. Current Git State

```text
 M README.md
 M banner.svg
 M docs/assets/social_preview.png
 M index.html
 M llms.txt
 M robots.txt
 M sitemap.xml
?? assets/
?? docs/PHASE_3_DESIGN_CRITIQUE.md
?? docs/PHASE_4_ACCESSIBILITY_AUDIT.md
?? docs/PHASE_4_BASELINE_AND_SCOPE.md
?? docs/PHASE_4_FINAL_REPORT.md
?? docs/PHASE_4_REGRESSION_TESTS.md
?? docs/PHASE_4_REPORT.md
```

- `index.html`: 3,830 lines (zero syntax errors; 6/6 inline JS checks pass; 4/4 SVGs valid XML; `git diff --check` exit code `0`).

---

## 2. Phase 4 Reconciliation & Unresolved Findings

### Confirmed Actionable Accessibility / QA Gaps
1. **`.quote-ctrl-btn` CSS cascade conflict (Minor–Moderate):** `@media (max-width: 768px), (pointer: coarse)` sets `min-width/height: 36px` around L647, but the base rule declared later (~L850) overrides it back to `28×28px` on mobile.
2. **`#audioHint` touch target (Minor):** Measures `97.9×26px` when visible on autoplay block. Can keep its understated pill look while expanding interactive height (`min-height: 36px` desktop / `44px` coarse or clean `::after` / flex padding).
3. **Global motion pause control (WCAG 2.2.2):** Continuous decorative motion (Act I WebGL/text, Act II aurora drift & color cycle, Act III fireworks, quote rotation) currently honors OS `prefers-reduced-motion` and `visibilitychange`, but lacks an in-page Pause/Resume Motion control.
4. **Phase transition announcements (SC 4.1.3):** Switching Act I → Act II → Act III emits no concise polite screen-reader announcement.
5. **External new-tab indication:** `#shareWhatsAppBtn` and `#shareXBtn` open `_blank` tabs without `"(opens in a new tab)"` SR text.
6. **320×256 narrow reflow / 400% zoom equivalent:** Not yet tested in the Playwright matrix.
7. **Automated accessibility scan (`axe-core`):** Not yet executed.
8. **Photosensitivity / luminance flash sampling (SC 2.3.1):** Not yet measured on `#white-flash` and Act III firework bursts.

### Unexplained Test Failure to Investigate
- **Phase 4 `verify_phase4.py` result:** `29/30 PASS` (`1 FAIL`: `3 × net::ERR_ABORTED` on `start.mp3` and `celebration.mp3`).
- Root cause must be instrumented (timestamps, HTTP status, initiating action vs. teardown) rather than globally suppressed.

### Expected Environmental Limitations
- Physical mobile devices (iOS Safari, Android Chrome) and native screen readers (NVDA, JAWS, VoiceOver, TalkBack) are not available in this headless Windows automation environment and will be disclosed honestly as `NOT_TESTED`.
- Production HTTPS domain remains unconfirmed (`netlify.toml` publishes `.` with no configured domain). No URL will be invented.

---

## 3. Approved Phase 5 Scope

1. Fix `.quote-ctrl-btn` mobile cascade (`36–40px` touch target without overlap on `360×640` / `390×844`).
2. Improve `#audioHint` touch target while preserving subtle `"Tap for sound"` styling.
3. Add a subtle, accessible global motion toggle (`#motionToggleBtn`, constant `aria-label="Pause motion"` + `aria-pressed`) in `<header id="appHeader">` wired cleanly to `prefers-reduced-motion`, `visibilitychange`, Act I–III animation engines, and quote auto-rotation (without conflicting with `#quotePauseBtn` or stopping the countdown).
4. Add a single polite `<div id="phaseStatus" class="sr-only" role="status" aria-live="polite" aria-atomic="true"></div>` for Act transitions only.
5. Add `(opens in a new tab)` SR spans to `#shareWhatsAppBtn` and `#shareXBtn`.
6. Test `320×256` narrow reflow and apply minimal fixes only if genuine clipping/overlap occurs.
7. Run `axe-core` (if reachable/available), luminance flash sampling, 5-cycle navigation/lifecycle stress test, and instrumented media request classification (`PASS` / `EXPECTED_ABORT` / `FAIL` / `NOT_TESTED`).
8. Re-run reviews (`@code-reviewer`, `@a11y-architect`, `@silent-failure-hunter`, `@performance-optimizer`) and write Phase 5 closure documentation.

**Strictly Out of Scope:** Visual redesign of any Act, logo/banner/social-preview edits, speculative refactoring, inventing a production URL, commits, pushes, or deployments.
