# Phase 3 — Anti-AI-Slop Visual Audit & Design Critique

**Project:** Technoriti ’27 — Happy New Year 2027 (BCE Bhagalpur)
**Target surfaces:** `docs/assets/social_preview.png` (`1200×630`), `banner.svg` (`1200×520`), and live experience (`index.html`)
**Methodology:** Direct visual inspection of rendered PNGs (including `600×315` and `300×157` social-thumbnail downscales), live viewport captures (`1440×900`, `1280×800`, `768×1024`, `390×844`, `360×640`), mathematical sRGB contrast audit (`@a11y-architect`), and static GPU/asset performance audit (`@performance-optimizer`).

---

## Creative Direction (Unslop 5-Line Read)

- **Product:** A cinematic Happy New Year 2027 greeting created for the Technoriti family and crew at BCE Bhagalpur.
- **Character:** Editorial, astronomical, warm, restrained.
- **World:** Deep observatory night sky (`#060914`), crisp hairline geometry, metallic champagne gold (`#e5c678`), and the official indigo/cyan Technoriti ’27 vector identity.
- **Moments:** (1) The relativistic Three.js black hole in Act I, and (2) the animated calligraphy + golden `2027` fireworks finale in Act III. Everything around those moments stays quiet.
- **Signature:** Official Technoriti ’27 orbital swoosh echoed through restrained hairline arcs and authentic brand lockups.

---

## Discovered Issues (Classified by Severity)

| # | Surface | Severity | Evidence | Problem | Smallest Corrective Fix |
|---|---|---|---|---|---|
| 1 | `social_preview.png` | **Major** | `social_before_1200x630.png`, `social_before_300x157.png` | Nested `1080×520` rounded glass card inside `1200×630` frame ("box inside a box") wastes margins, reads like a UI modal screenshot, and shrinks focal type by ~15% in WhatsApp/X thumbnails. | Remove the inner card frame; use a full-bleed `#060914` editorial canvas with clean edge padding and a single bottom hairline divider. |
| 2 | `social_preview.png` | **Major** | `social_before_1200x630.png` | Dead-center 5-tier stacked symmetry (`Logo → Headline → Year → Italic → Pill`) resembles a generic Canva/AI festival poster. | Shift to an intentional asymmetric left-aligned editorial layout with a calm right-side orbital meridian arc echoing the Technoriti emblem swoosh. |
| 3 | `social_preview.png` | **Major** | `social_before_300x157.png` | BCE Bhagalpur seal wrapped inside a white circle inside a dark pill looks like a pasted sticker and turns illegible at `300×157`. | Remove the pill wrapper; place the official seal cleanly on an un-pilled footer line beside `Bhagalpur College of Engineering · Estd. 1960`. |
| 4 | `social_preview.png` | **Major** | `social_before_1200x630.png` | Competing 3-stop green/purple corner aurora blobs + 7 scattered floating dots + heavy 34px yellow drop-shadow bloom on `2027`. | Replace blobs/dots with one restrained diagonal obsidian light plane and flat-to-subtle champagne gold (`#f4e6c0 → #d8b464`) with zero blurry bloom. |
| 5 | `social_preview.png` | **Moderate** | `social_before_1200x630.png` | Four competing type voices (`Cinzel`, `Instrument Serif` italic, `Plus Jakarta Sans`, plus the official geometric wordmark). | Drop `Instrument Serif` from the poster; use only `Cinzel` (`2027` numeral only) + `Plus Jakarta Sans` + the official verbatim wordmark. |
| 6 | `banner.svg` | **Moderate** | `banner_preview_v2.png` | Large static `feGaussianBlur` circles (`r=280`/`r=190`, `stdDev=20`) create a muddy brownish-blue smudge behind `2027` and increase rasterization cost; top pill dot reads template-like; `rgba()` attrs fail strict SVG 1.1 renderers. | Replace blurred circles with crisp `<radialGradient>` atmospheric depth, replace the top yellow-dot pill with a clean hairline-flanked label, reduce random dots to 3 restrained accent glints, and use hex + `*-opacity`. |
| 7 | `index.html` (Act II & III) | **Moderate** | `before_1280x800_act2.png`, `before_1280x800_act3.png` | Emojis inside UI action pills (`🎁`, `💌`, `🔄`) clash with the crisp line-icon `#audioToggleBtn` and read as generic AI decoration. | Replace button emojis with uniform `14px`, `1.6px`-stroke inline SVG line icons matching `#audioToggleBtn`. |
| 8 | `index.html` (Act II & III) | **Moderate** | `before_1280x800_act3.png`, `before_1280x800_act2.png` | Radioactive yellow shimmer halo on `.year-num` (up to `72px` blur) and bright outer gold glow on `#triggerBtn`. | Refine `.year-num` to champagne metallic gradient (`#fff7e2 → #e4c67a → #c4963f`) with restrained depth shadow; soften `#triggerBtn` outer glow. |
| 9 | `index.html` (Share Modal) | **Critical (a11y)** | `@a11y-architect` static math | WhatsApp button white text on `#1bd760 → #17ab4c` measures **`1.92:1`–`3.02:1`** (`1.72:1` hover), failing WCAG AA `4.5:1`. | Darken WhatsApp button gradient to `#0f7a38 → #0b5d2b` (`>5.3:1` white text contrast). |
| 10 | `index.html` (Modals & Chrome) | **Major (a11y)** | `@a11y-architect` static audit | `#senderNameInput` `outline: none` suppresses focus ring; placeholder contrast `~3.28:1`; control borders `1.69–2.04:1`; `#technoritiBrand`/`.action-btn` transparent glass dips below `4.5:1` over bright aurora/fireworks; `#audioToggleBtn` swaps verb label alongside `aria-pressed`; `#skipCosmicBtn` `aria-label` mismatches visible text; `.celebration-actions` tabbable while `opacity: 0`. | Restore focus ring, raise placeholder/subtext/border contrast, add `rgba(6,10,22,0.72)` backing on persistent pills/action buttons, stabilize `aria-label="Mute audio"` + `aria-pressed`, fix `#skipCosmicBtn` label, gate `.celebration-actions` with `visibility: hidden` during fade delay, add `role="img"` on `#new-year-svg`, `aria-hidden="true"` on decorative canvas wrappers, and `role="status"` on `#copyFeedback`. |
| 11 | `index.html` (`360×640`) | **Moderate** | `before_360x640_act3.png` | `.celebration-org` wraps awkwardly as `BCE BHAGALPUR · WHERE INNOVATION` / `MEETS IMAGINATION` on narrow phones. | Use clean intentional break/spacing (`BCE Bhagalpur` and `Where Innovation Meets Imagination`) or balanced wrapping with calmer tracking. |
| 12 | `index.html` (Perf, low-risk) | **Minor** | `@performance-optimizer` audit | `filter: blur(20px)` on `.modal-glow-orb` is redundant over radial fade; `Inter` & unused font weights waste requests; `starPalette[...].clone()` allocates 120k temporary objects at startup. | Remove redundant orb blur, trim Google Fonts from 19 → ~10 used variants, and multiply `.r/.g/.b` directly without `.clone()`. |

---

## Explicitly Out of Scope (Not Changed in Phase 3)

Per Phase 3 boundaries: no logo redraw/recoloring, no Three.js shader/camera architecture rewrite, no audio/autoplay redesign, no new feature additions (no quote dot controls, no share preview card UI, no Act II back button), no Act III reveal delay changes (`4.6s`/`5.6s`).
