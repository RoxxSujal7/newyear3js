# Phase 6 — Production Security Audit

**Project:** Technoriti ’27 — Happy New Year 2027 (BCE Bhagalpur)
**Scope:** Static read-only review of [index.html](../index.html), [netlify.toml](../netlify.toml), [robots.txt](../robots.txt), [sitemap.xml](../sitemap.xml), [llms.txt](../llms.txt), `.gitignore`, `.gitattributes`, plus automated secret/upstream scans and live `Content-Security-Policy-Report-Only` Chromium verification (`verify_phase6.py`).
**Reviewer:** `@security-reviewer` + `@silent-failure-hunter`

---

## 1. Automated Scan Summary

- **Hardcoded secrets / keys / tokens:** **`0` found** (`secret_scan: []`, zero `.env` files in repo).
- **Leftover upstream branding in active files:** **`0` found** (`upstream_scan: []` for `yrphappynewyearcoep27`, `coep`, `marathi`, `pune`).
- **Dangerous DOM sinks:** Zero `outerHTML`, `document.write`, `insertAdjacentHTML`, `eval`, or `new Function`. Only 1 non-empty `innerHTML` assignment (countdown rows, strictly zero-padded `Math.floor` integers).
- **External protocols:** All runtime external URLs are **HTTPS-only** (`cdn.jsdelivr.net`, `cdnjs.cloudflare.com`, `fonts.googleapis.com`, `fonts.gstatic.com`, `api.whatsapp.com`, `twitter.com`). Only inert XML namespaces (`w3.org`) use `http://`.
- **DOM XSS via `?from=` / `?name=`:** **Safe** — rendered solely via `createTextNode` / `textContent`, encoded with `encodeURIComponent()` on share links.

---

## 2. Findings & Phase 6 Disposition

| ID | Severity | Finding | Status |
|---|---|---|---|
| **H-1** | High | Third-party JS (`gsap@3.12.2`, `three@0.163.0`, `threejs-components@0.0.30`) loaded without Subresource Integrity (SRI) or offline self-hosting (all exact-version pinned, HTTPS-only). | **Documented** — recommended future hardening: verify SHA-384 hash for `gsap.min.js` or vendor ES modules under `/vendor/`. *(Do not guess hashes.)* |
| **H-2** | High | Missing `Content-Security-Policy` header. | **Mitigated (Non-Breaking)** — Added `Content-Security-Policy-Report-Only` in [netlify.toml](../netlify.toml). Verified **`0` violations** across Acts I–III & Share modal in Chromium (`verify_phase6.py`). Ready to promote to enforcing after verifying live deploy. |
| **M-1** | Medium | `publish = "."` exposes internal `docs/PHASE_*.md` reports (with local Windows paths & session UUID), `139.35 MB` walkthrough MP4, `12.68 MB` GIF, and legacy upstream assets. | **Documented (`READY WITH LIMITATIONS`)** — Switch to a `dist/` publish step before wide public promotion (see `PHASE_6_DEPLOYMENT_AUDIT.md`). Left untouched in Phase 6 to avoid altering deploy structure without approval. |
| **M-2** | Medium | Missing `Strict-Transport-Security` (HSTS) header. | **Fixed** — Added `max-age=31536000; includeSubDomains` in `netlify.toml`. |
| **M-3** | Medium | `?from=` allows arbitrary text/Zalgo/invisible chars (brand-impersonation risk, not XSS). | **Partially Hardened** — Added `.normalize('NFC')`, lone-surrogate fallback, and `\u034F\u061C\u180E\u2061-\u2064\u3164` stripping in `sanitizeSenderName()` (verified in `verify_phase6.py`). |
| **L-1** | Low (Real UX Bug) | `window.open(..., 'noopener,noreferrer')` always returns `null` per WHATWG spec, triggering false-positive `"Pop-up blocked"` red error on every WhatsApp/X share click. | **Fixed** — Replaced with neutral status message (`"Opening WhatsApp… if a new tab didn't open, use Copy Wish & Link below."`). Verified `isError: false`. |
| **L-2** | Low | Deprecated `X-XSS-Protection = "1; mode=block"` & minimal `Permissions-Policy`. | **Fixed** — Set `X-XSS-Protection = "0"` and tightened `Permissions-Policy` (preserving audio, clipboard, and `fullscreen=(self)`). |
| **L-3** | Low | Missing `Cross-Origin-Opener-Policy`. | **Fixed** — Added `Cross-Origin-Opener-Policy = "same-origin"` (safe with `noopener` external tabs). *Did NOT add `COEP: require-corp` to avoid breaking CDNs/fonts.* |
| **L-4** | Low | Older pinned deps (`three@0.163.0`, `gsap@3.12.2`, `threejs-components@0.0.30`). | **Documented** — Plan a visually tested upgrade post-event; no CVEs verified offline. |
| **L-5** | Low | `fallbackCopy()` async Safari gesture limitation & raw `err` logging. | **Documented** — Graceful user error message already present; no secrets/PII exist client-side. |
| **I-1** | Info | Google Fonts CSS should **not** use SRI (UA-dependent response breaks loading). | **Confirmed** — No SRI placed on Google Fonts stylesheet. |

---

## 3. Not Tested in Security Review
- Remote CDN bundle source code (`threejs-components@0.0.30/build/backgrounds/tunnel1.min.js`) was not audited offline.
- No live staging/production penetration test (`strix` / DAST) was run because no deployed staging/production URL exists yet.
- `npm audit` is N/A (zero `package.json` / build toolchain).
