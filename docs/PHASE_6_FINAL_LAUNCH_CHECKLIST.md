# Phase 6 — Final Launch Checklist & Readiness Verdict

**Project:** Technoriti ’27 — Happy New Year 2027 (BCE Bhagalpur)
**Workspace:** repository root
**Final Verdict:** **READY WITH LIMITATIONS** *(all domain-independent checks pass; **BLOCKED** solely on confirmed microsite HTTPS domain for absolute SEO/social metadata & live deploy verification)*

---

## 1. Gate Status Summary

| Gate | Status | Evidence |
|---|---|---|
| Repository & Git preservation | **READY** | Branch `main` at `1208fd2`; all Phase 1–6 edits preserved uncommitted; `git diff --check` exit `0` |
| Static syntax & asset integrity | **READY** | `node --check` `6/6`, SVG XML `4/4`, TOML valid (`7` header blocks), `12/12` assets valid, `0` secrets, `0` leftover upstream refs |
| Phase 6 production-header & CSP smoke (`verify_phase6.py`) | **READY** | `12 PASS`, `1 EXPECTED_ABORT` (HTTP `206` metadata read), **`0 FAIL`**, **`0` CSP-Report-Only violations** |
| Accessibility (Phases 4–5 closure) | **READY WITH LIMITATIONS** | `axe-core@4.10.2`: **`0` violations** on Act II & Act III; `0` overflow across `7` viewports (`1440×900` → `320×256`); physical devices & live screen readers `NOT TESTED` |
| Visual baseline (Phase 3–5) | **READY** | Obsidian/champagne-gold editorial identity & official Technoriti/BCE assets preserved across all screenshots |
| Security hardening | **READY WITH LIMITATIONS** | Zero Critical, zero XSS, zero secrets; HSTS, COOP, tightened `Permissions-Policy`, `X-XSS-Protection: 0`, and `CSP-Report-Only` added; SRI/self-hosting & `publish = "dist"` recommended |
| Performance & lifecycle | **READY WITH LIMITATIONS** | `index.html` `42.1 KB` gzip; 2-cycle stress test `0` leaks/duplicate canvases; `lighthouse` CLI `NOT TESTED` |
| Production domain / SEO / social URLs | **BLOCKED** | Microsite HTTPS domain unconfirmed (do **not** substitute `https://technoritibce.in` unless explicitly authorized) |
| Live deployment, HTTPS/TLS & social scraper tests | **BLOCKED** | Requires confirmed domain + user deployment authorization |

---

## 2. Exact Steps Once the Real Production Domain Is Confirmed

Replace `<DOMAIN>` with the actual confirmed HTTPS microsite host (no trailing slash):

1. **`index.html` `<head>`:**
   - Add `<link rel="canonical" href="https://<DOMAIN>/">`
   - Add `<meta property="og:url" content="https://<DOMAIN>/">`
   - Update `og:image` and `twitter:image` to `https://<DOMAIN>/docs/assets/social_preview.png`
2. **`robots.txt`:**
   - Uncomment and update line 39: `Sitemap: https://<DOMAIN>/sitemap.xml`
3. **`sitemap.xml`:**
   - Uncomment `<url>` block and set `<loc>https://<DOMAIN>/</loc>`
4. **Before wide campus sharing (recommended):**
   - Switch `netlify.toml` from `publish = "."` to a clean `dist/` allowlist (~`12.68 MB` instead of `158.46 MB`) so internal `docs/PHASE_*.md` reports and the `139.35 MB` walkthrough MP4 are not served publicly.
   - Verify SHA-384 SRI hash on `gsap.min.js` (or self-host JS modules under `/vendor/`).
   - After confirming zero CSP-Report-Only violations in production DevTools across Acts I–III, promote `Content-Security-Policy-Report-Only` → `Content-Security-Policy`.
5. **Post-deploy smoke checks (manual):**
   - Test `https://<DOMAIN>/` and `https://<DOMAIN>/?from=ROXX` on **real iOS Safari** and **Android Chrome** (audio unlock, mute, Share to WhatsApp/X, notch/safe-area).
   - Run **WhatsApp / X / Open Graph** card debugger to confirm `1200×630` preview renders.
   - Run **Lighthouse** (mobile & desktop) against the live HTTPS URL.
   - Optional: NVDA / VoiceOver / TalkBack check, Windows Forced Colors check, and 60 fps hardware PEAT flash check.

---

## 3. Files Modified & Created in Phase 6

- **Modified:**
  - [index.html](../index.html) (`sanitizeSenderName` NFC + extra invisible-char stripping, Black Hole `catch` clean disposal, `openShareWindow` neutral status removing false-positive popup error)
  - [netlify.toml](../netlify.toml) (HSTS, `X-XSS-Protection: 0`, COOP, tightened `Permissions-Policy`, `CSP-Report-Only`, non-immutable MP3 cache, removed dead `/*.avif`, nested `/assets/**` cache rules)
  - [llms.txt](../llms.txt) (typography list aligned to actual loaded fonts)
- **Created:**
  - [PHASE_6_BASELINE.md](PHASE_6_BASELINE.md)
  - [PHASE_6_SECURITY_AUDIT.md](PHASE_6_SECURITY_AUDIT.md)
  - [PHASE_6_DEPLOYMENT_AUDIT.md](PHASE_6_DEPLOYMENT_AUDIT.md)
  - [PHASE_6_FINAL_LAUNCH_CHECKLIST.md](PHASE_6_FINAL_LAUNCH_CHECKLIST.md)

---

## 4. Explicitly `NOT TESTED` Items
- `lighthouse` (not installed locally)
- `netlify` CLI local deploy emulation (not installed locally)
- Live **NVDA**, **JAWS**, **VoiceOver**, **TalkBack** screen readers
- Physical **iOS Safari** & **Android Chrome** devices
- **Windows Forced Colors** mode & **60 fps hardware PEAT** photosensitivity testing
- Offline source audit of CDN `threejs-components@0.0.30/build/backgrounds/tunnel1.min.js`
- Live HTTPS/TLS certificate, redirects, and social-card scrapers (blocked on domain confirmation)

---

## 5. Git & Deployment Safety Confirmation
- **No commits, pushes, tags, releases, Netlify account edits, or deployments were performed.**
- All Phase 1–6 uncommitted changes are intact.
