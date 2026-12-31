# Phase 6 — Deployment & Asset Integrity Audit

**Project:** Technoriti ’27 — Happy New Year 2027 (BCE Bhagalpur)
**Hosting Config:** [netlify.toml](../netlify.toml)
**TOML Validation:** **PASS** (`tomllib.loads` valid, `7` header rule blocks)

---

## 1. Netlify Configuration Review (`netlify.toml`)

| Setting | Before Phase 6 | After Phase 6 | Status |
|---|---|---|---|
| `build.publish` | `"."` | `"."` (preserved) | **READY WITH LIMITATIONS** (`158.46 MB` exposed; see §2) |
| `X-Frame-Options` | `"DENY"` | `"DENY"` | **PASS** *(remove only if BCE Bhagalpur intends iframe embed)* |
| `X-XSS-Protection` | `"1; mode=block"` (deprecated) | `"0"` | **PASS** |
| `X-Content-Type-Options` | `"nosniff"` | `"nosniff"` | **PASS** |
| `Referrer-Policy` | `"strict-origin-when-cross-origin"` | `"strict-origin-when-cross-origin"` | **PASS** (prevents `?from=` leaking to CDNs/fonts) |
| `Strict-Transport-Security` | Missing | `"max-age=31536000; includeSubDomains"` | **PASS** |
| `Cross-Origin-Opener-Policy` | Missing | `"same-origin"` | **PASS** |
| `Permissions-Policy` | Camera/mic/geo only | Tightened (preserves audio, clipboard, `fullscreen=(self)`) | **PASS** |
| `Content-Security-Policy-Report-Only` | Missing | Added & verified (`0` violations across Acts I–III & Share) | **PASS** |
| `/*.mp3` caching | `max-age=31536000, immutable` (unhashed!) | `public, max-age=86400, must-revalidate` | **PASS** |
| `/*.avif` rule | Present (no `.avif` files exist) | Removed | **PASS** |
| Nested `/assets/**` caching | Missing (`/*.svg` only matched root!) | Added `/assets/**/*.svg`, `/assets/**/*.png`, `/assets/**/*.webp` (`604800s`) | **PASS** |
| `/llms.txt` | `text/plain; charset=utf-8`, `86400s` | Preserved | **PASS** |
| Redirect rules | None | None needed (single-page static site; `?from=` works on `/` & `/index.html`) | **PASS** |

---

## 2. Publish Footprint Warning (`publish = "."`)

Deploying `.` publishes **`158.46 MB`** including:
- `docs/assets/Happy-New-Year-2027-Walkthrough.mp4` (**`139.35 MB`**, real MP4 binary — bandwidth exhaustion risk on viral campus shares!)
- `docs/assets/demo_walkthrough.gif` (**`12.68 MB`**)
- `docs/PHASE_*.md` internal engineering/QA reports (contain local Windows paths & conversation UUID)
- Unreferenced legacy upstream branding (`chrono_nova_emblem.*`, `brand_hero.svg`, `hero_preview.png`, root `favicon.png`/`favicon.svg`/`favicon-32x32.png`)

**Recommended clean-publish allowlist (if moving to `publish = "dist"` before wide launch):**
`index.html`, `LICENSE`, `start.mp3`, `celebration.mp3`, `favicon.ico`, `favicon-16x16.png`, `apple-touch-icon.png`, `assets/brand/*`, `docs/assets/social_preview.png` *(keep exact path unless updating `og:image` & `twitter:image`)*, `robots.txt`, `sitemap.xml`, `llms.txt` — total **~`12.68 MB`**.

---

## 3. Production Asset Integrity (`phase6_asset_audit.py`)

| Asset | Format | Size | Dimensions / Header | Referenced in `index.html` | Status |
|---|---|---|---|---|---|
| `assets/brand/technoriti-emblem.svg` | SVG | `3,961 B` | `viewBox="195 140 650 515"` | Yes | **PASS** |
| `assets/brand/technoriti-wordmark.svg` | SVG | `9,055 B` | `viewBox="110 730 798 146"` | Yes | **PASS** |
| `assets/brand/technoriti-favicon.svg` | SVG | `3,637 B` | `64×64`, `viewBox="130 90 770 610"` | Yes | **PASS** |
| `assets/brand/technoriti-favicon-32x32.png` | PNG | `4,590 B` | `32×32` | Yes | **PASS** |
| `assets/brand/bce-bhagalpur-seal.webp` | WEBP | `19,118 B` | `224×224` (`VP8X`) | No (used in `social_preview.png`) | **PASS** |
| `docs/assets/social_preview.png` | PNG | `418,581 B` | `1200×630` | Yes (`og:image`, `twitter:image`) | **PASS** |
| `banner.svg` | SVG | `34,771 B` | `viewBox="0 0 1200 520"` | No (README banner) | **PASS** |
| `favicon-16x16.png` | PNG | `803 B` | `16×16` (legacy root) | Yes | **PASS** |
| `apple-touch-icon.png` | PNG | `37,446 B` | `180×180` (legacy root) | Yes | **PASS** |
| `favicon.ico` | ICO | `104,878 B` | Valid ICO header (legacy root) | Yes | **PASS** |
| `start.mp3` | MP3 | `5,123,485 B` | Valid `ID3` + HTTP `206 audio/mpeg` | Yes | **PASS** |
| `celebration.mp3` | MP3 | `7,332,602 B` | Valid `ID3` + HTTP `206 audio/mpeg` | Yes | **PASS** |

- `index.html`: `209,855 B` raw / **`43,059 B` gzipped**.
- `llms.txt`: Updated to match actual loaded fonts (`Cinzel`, `Instrument Serif`, `Plus Jakarta Sans`).

---

## 4. Production Metadata Readiness

- **Page title / description / theme-color / color-scheme / JSON-LD:** **READY** (valid, Technoriti ’27-branded).
- **Canonical URL:** **BLOCKED — DOMAIN REQUIRED** (do not add guessed URL).
- **`og:image` / `twitter:image`:** **BLOCKED — DOMAIN REQUIRED** (currently valid relative path `docs/assets/social_preview.png`; convert to `https://<confirmed-domain>/docs/assets/social_preview.png` once deployed).
- **`robots.txt` `Sitemap:` & `sitemap.xml` `<loc>`:** **BLOCKED — DOMAIN REQUIRED** (currently cleanly commented placeholders; no fake URLs emitted).
- **HTTPS / TLS certificate / live redirects / social-card scraper check:** **BLOCKED — DOMAIN REQUIRED**.

---

## 5. Architecture & Reliability Notes (Carried Forward)
- Static CDN imports (`three`, addons) share a `<script type="module">` with Act II/III navigation and countdown logic — if `cdn.jsdelivr.net` is totally blocked by a firewall, the whole module aborts before handlers bind (future resilience option: split core UI/countdown into classic script or dynamic `import()`).
- Fixed Black Hole `catch` block in Phase 6 so it calls `disposeBlackHole()` cleanly instead of leaving a detached zombie `window.tunnelApp` loop.
