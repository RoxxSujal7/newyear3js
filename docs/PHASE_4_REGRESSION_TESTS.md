# Phase 4 — Regression Tests

**Project:** Technoriti ’27 — Happy New Year 2027 (BCE Bhagalpur)
**Test Script:** `scratch/verify_phase4.py` (Playwright headless Chromium + ANGLE SwiftShader WebGL)
**Machine-Readable Report:** `scratch/phase4_after/phase4_report.json`
**Static Checks:** Inline JS (`node --check`), SVG XML (`xml.etree.ElementTree`), PNG header inspection, `git diff --check`

---

## 1. Static Validation Results

| Check | Result | Details |
|---|---|---|
| Inline JavaScript (`node --check`) | **6 / 6 PASS** | `0` syntax errors (`.mjs` for module scripts, `.js` for classic) |
| SVG XML (`ET.parse`) | **4 / 4 PASS** | `banner.svg`, `technoriti-emblem.svg`, `technoriti-wordmark.svg`, `technoriti-favicon.svg` |
| Social preview image | **PASS** | `docs/assets/social_preview.png` (`1200×630` PNG, `418,581` bytes) |
| `git diff --check` | **PASS** | Exit code `0`, zero trailing whitespace / conflict markers |

---

## 2. Browser Functional & Accessibility Regression Suite (`29 / 30 PASS`)

| # | Test | Status | Evidence |
|---|---|---|---|
| 1 | Single visible `<main>` landmark | **PASS** | `main_count: 1`, `main_sr_only: 0`, `header_count: 1` |
| 2 | Single `<h1>` & modal `<h2>` hierarchy | **PASS** | `h1=1`, `h2=4` (Act II, Act III, Letter, Share) |
| 3 | Modal `aria-describedby` & opener `aria-haspopup` | **PASS** | `letterModalDesc`, `shareModalDesc`, `dialog` on 3 openers |
| 4 | Countdown `role="timer"` | **PASS** | `timer_role: 'timer'` |
| 5 | Header brand emblem loaded | **PASS** | `complete && naturalWidth > 0` |
| 6 | Act I single Black Hole & Tunnel canvas | **PASS** | `bhCanvasCount: 1`, `tunnelCanvasCount: 1` |
| 7 | Act I `"Drag to orbit"` hint visible on desktop | **PASS** | `orbitHintVisible: True` |
| 8 | Audio starts unmuted (`aria-pressed="false"`), `Tab` safe | **PASS** | `muted: False`, `paused: True`, `pressed: 'false'` |
| 9 | Mute syncs `aria-pressed`/title/label, hides hint, skips tactile ctx | **PASS** | `muted: True`, `pressed: 'true'`, `title: 'Mute audio'`, `hintVisible: False`, `ctxAfterMutedClick: None` |
| 10 | Act II active, Black Hole disposed, focus on `#triggerBtn` | **PASS** | `winterActive: True`, `focusedId: 'triggerBtn'`, `bhCanvasCount: 0` |
| 11 | `Replay Intro` → Act I reload-free, mute preserved, 1 BH canvas | **PASS** | `cosmicDisplay: 'block'`, `mutedPreserved: True`, `bhCanvasCount: 1`, `focusedId: 'skipCosmicBtn'` |
| 12 | Share modal synchronous focus & `inert` background | **PASS** | `focusedId: 'senderNameInput'`, `headerInert: True`, `mainInert: True`, `aria-hidden: 'true'` |
| 13 | Share preview matches WhatsApp & Copy (sanitized, 40-char cap) | **PASS** | Exact equality; bidi/zero-width stripped |
| 14 | Share preview updates live for `'ROXX'` with `?from=ROXX` | **PASS** | Live DOM sync verified |
| 15 | Share modal `Shift+Tab` wraps to last control | **PASS** | `closeShareModal -> copyLinkBtn` |
| 16 | `Escape` closes share modal, clears `inert`, restores focus | **PASS** | `focusedId: 'openShareBtnWinter'`, `inert: False` |
| 17 | Act III active, 2 fireworks canvases, official logos loaded, actions revealed | **PASS** | `actionsVis: 'visible'`, `actionsOpacity: '1'`, `fwCanvases: 2`, `imgsLoaded: True` |
| 18 | Quote controls advance, jump to dot 4, and pause cleanly | **PASS** | `start=2, next=3, dot3=true, pause=true` |
| 19 | Letter modal opens, traps focus, sets `inert`, verbatim copy | **PASS** | `focusedId: 'closeLetterModal'`, `mainInert: True`, `hasCopy: True` |
| 20 | Live `prefers-reduced-motion` toggles `body.reduced-motion` & pause state | **PASS** | `on={'bodyClass': True, 'quotePausedPressed': 'true'}`, `off=False` |
| 21 | Quote pause button stays decoupled from OS reduced motion | **PASS** | `disabled: False`, `pressed: 'true'` |
| 22 | `Back to Countdown` stops fireworks, preserves mute, focuses `#triggerBtn` | **PASS** | `fwCanvases: 0`, `mutedPreserved: True`, `focusedId: 'triggerBtn'` |
| 23 | Act III `360×640` zero overlap (top & bottom) | **PASS** | `topGap: 19px`, `quoteBottom: 384`, `actionsTop: 530`, `gap: 146px` |
| 24 | Zero horizontal overflow across all 6 viewports (Act II & III) | **PASS** | `sw === iw` at `1440×900`, `1280×800`, `768×1024`, `390×844`, `360×640`, `844×390` |
| 25 | Re-entering Act III creates exactly 2 fireworks canvases | **PASS** | `fw_canvases: 2` across all 6 viewports |
| 26 | Act III `Replay` → Act I reload-free, 0 FW canvases, no stale fallback | **PASS** | `fwCanvases: 0`, `bhCanvases: 1`, `fallbackDisplay: 'none'`, `mutedPreserved: True` |
| 27 | `?from=ROXX` greeting & letter badge + IST post-midnight/`NaN` guard | **PASS** | `arrived: True` for `2027-01-02T00:00+05:30`; `arrived: False` for `NaN` |
| 28 | Zero console errors | **PASS** | `[]` |
| 29 | Zero page errors | **PASS** | `[]` |
| 30 | Zero failed network requests | **NOTE (FAIL)** | `3 × net::ERR_ABORTED` on local MP3 byte-range prefetches (`start.mp3`, `celebration.mp3`) when pages closed/aborted audio probes; zero HTTP 4xx/5xx |

---

## 3. Responsive Matrix (`Act II` & `Act III`)

| Viewport | Act II Overflow | Act III Overflow | Fireworks Canvases | Screenshot Inspected |
|---|---|---|---|---|
| `1440×900` | `false` (`1440/1440`) | `false` (`1440/1440`) | `2` | Yes (`act1`, `act2`, `act3`, `share`, `letter`) |
| `1280×800` | `false` (`1280/1280`) | `false` (`1280/1280`) | `2` | Verified via overflow check |
| `768×1024` | `false` (`768/768`) | `false` (`768/768`) | `2` | Yes (`act3_768x1024.png`) |
| `390×844` | `false` (`390/390`) | `false` (`390/390`) | `2` | Yes (`act2`, `act3`) |
| `360×640` | `false` (`360/360`) | `false` (`360/360`) | `2` | Yes (`act3_360x640.png` — `19px` top / `146px` bottom gap) |
| `844×390` | `false` (`844/844`) | `false` (`844/390` = `844/844`) | `2` | Yes (`act3_844x390.png` — single-row bar) |

---

## 4. Production Metadata Audit (Unchanged Placeholders)

- **Production HTTPS URL:** Still unconfirmed (`netlify.toml` publishes `.` with no configured domain). No URL was invented.
- `robots.txt`: Contains commented `# Sitemap: https://<your-production-domain>/sitemap.xml` placeholder.
- `sitemap.xml`: Contains commented `<loc>https://your-production-domain.example/</loc>` placeholder.
- `index.html`: Relative `og:image` / `twitter:image` reference to `docs/assets/social_preview.png` (`1200×630` PNG, verified valid) should be updated to an absolute HTTPS URL once hosted.

---

## 5. How to Re-run

```powershell
python -u "scratch/verify_phase4.py"
```

*Requires Python Playwright (`chromium`) and Node.js (`node`) on PATH.*
