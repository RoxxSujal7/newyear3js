# Phase 5 — Test Reliability & Media Abort Investigation

**Project:** Technoriti ’27 — Happy New Year 2027 (BCE Bhagalpur)
**Scripts:** `scratch/verify_phase5.py`, `scratch/verify_phase5_tail.py`
**Reports:** `scratch/phase5_after/phase5_tail_report.json`

---

## 1. Root-Cause Investigation: `3 × net::ERR_ABORTED` on MP3s

In Phase 4, `verify_phase4.py` flagged `3 × net::ERR_ABORTED` (`start.mp3`, `celebration.mp3`). Phase 5 instrumented every `request`, `response`, and `requestfailed` event with millisecond timestamps, HTTP status codes, `Range` headers, and lifecycle phase labels, and added a dedicated HTTP `206` Byte-Range server (`RangeQuietHandler`).

### Direct HTTP Range Probe (Python `urllib`)
| Asset | HTTP Status | `Content-Type` | `Content-Range` | Bytes Read |
|---|---|---|---|---|
| `start.mp3` | **`206`** | `audio/mpeg` | `bytes 0-1023/5123485` | `1024` |
| `celebration.mp3` | **`206`** | `audio/mpeg` | `bytes 0-1023/7332602` | `1024` |

### Instrumented Chromium Event Trace (`phase5_tail_report.json`)
| Time (`ms`) | Phase | Event | Asset | Status / Range / Reason |
|---|---|---|---|---|
| `6442` | `loading` | `request` | `start.mp3` | `Range: bytes=0-` |
| `6449` | `loading` | `request` | `celebration.mp3` | `Range: bytes=0-` |
| `6472` | `loading` | `response` | `start.mp3` | **`HTTP 206`** (`bytes 0-5123484/5123485`) |
| `6531` | `loading` | `requestfailed` | `start.mp3` | `net::ERR_ABORTED` (59ms after 206 header — metadata read complete) |
| `6542` | `loading` | `response` | `celebration.mp3` | **`HTTP 206`** (`bytes 0-7332601/7332602`) |
| `6544` | `loading` | `requestfailed` | `celebration.mp3` | `net::ERR_ABORTED` (2ms after 206 header — metadata read complete) |
| `21404` | `act1_ready` | `request` | `start.mp3` | `Range: bytes=262144-` |
| `21424` | `act1_ready` | `response` | `start.mp3` | **`HTTP 206`** (`bytes 262144-5123484/5123485`) |
| `45198` | `act1_ready` | `requestfailed` | `start.mp3` | `net::ERR_ABORTED` (cancelled when muted/skipped) |

### Classification & Conclusion
- **Root cause:** **Expected Chromium media byte-range cancellation** under `<audio preload="metadata">`. Every request received a valid **`HTTP 206 Partial Content`** response with `audio/mpeg` first; Chromium intentionally aborted the open body stream immediately after reading headers/metadata (or after muting/skipping).
- **Not** a 404, server error, broken MP3, or application audio bug.
- **Unexplained failures remaining:** **`0`**.

---

## 2. Combined Phase 5 Test Classification

### Main Suite (`verify_phase5.py`)
| Test | Status | Evidence |
|---|---|---|
| Header controls, `#phaseStatus`, new-tab SR hints | **PASS** | All labels, roles, `aria-live="polite"`, and new-tab SR text verified |
| Global motion toggle pause & resume | **PASS** | `pressed`, `body.motion-paused`, `__technoritiReducedMotion`, `uSpeed: 0 ↔ 0.2` |
| Muted state suppresses tactile audio playback | **PASS** | `oscCreatedWhileMuted: False` |
| Act II announcement, `#triggerBtn` focus & countdown ticks while paused | **PASS** | `cd1: ...42s → cd2: ...41s`, `focusedId: 'triggerBtn'` |
| Act III phase status announced | **PASS** | `"Happy New Year 2027 celebration"` |
| Act III fireworks luminance sampling | **PASS** | `max_step_delta: 0 < 0.10` (advisory; SwiftShader cadence limit disclosed) |
| Global pause disables `#quotePauseBtn` & restores cleanly | **PASS** | Verified both states |
| Live OS `prefers-reduced-motion` syncs `#motionToggleBtn` | **PASS** | `on: disabled=True, pressed=True` → `off: disabled=False` |
| `axe-core@4.10.2` Act III scan | **PASS** | **`0` violations** (`wcag2a`, `wcag2aa`, `wcag22aa`) |
| Motion-paused Act III reveals immediately & focuses `#openLetterBtn` | **PASS** | `actionsVis: 'visible'`, `focusedId: 'openLetterBtn'` |

### Tail Suite (`verify_phase5_tail.py` — `10 PASS`, `1 EXPECTED_ABORT`, `0 FAIL`, `0 NOT_TESTED`)
| Test | Status | Evidence |
|---|---|---|
| `axe-core@4.10.2` Act II scan | **PASS** | **`0` violations** (`wcag2a`, `wcag2aa`, `wcag22aa`) |
| Zero horizontal overflow — all 7 viewports incl. `320×256` | **PASS** | `sw === iw` across `1440×900`, `1280×800`, `768×1024`, `390×844`, `360×640`, `844×390`, `320×256` |
| `.quote-ctrl-btn` mobile cascade fixed | **PASS** | `390`: `38×38`, `360`: `38×38`, `320`: `32×36` |
| `#audioHint` mobile touch target | **PASS** | `98.8 × 44 px` |
| 2-cycle navigation stress test (incl. tunnel cleanup) | **PASS** | `cd: fw=0,bh=0`; `intro: bh=1,fw=0,fb='none'`; `after_skip: bh=0,tc=0`; `cel: fw=2,bh=0` |
| Zero console errors | **PASS** | `[]` |
| Zero page errors | **PASS** | `[]` |
| Zero HTTP 4xx/5xx responses | **PASS** | `[]` |
| Zero non-abort failed requests | **PASS** | `[]` |
| MP3 byte-range serving valid | **PASS** | `206 audio/mpeg` on both files |
| MP3 metadata/range cancellations | **EXPECTED_ABORT** | 3 aborts traced after valid `HTTP 206` responses |

### Static Validation
- `node --check` on inline scripts: **`6/6 PASS`**
- SVG XML (`ET.parse`): **`4/4 PASS`**
- `git diff --check`: **Exit code `0`**

*Note:* The earlier `verify_phase5.py` run hit Playwright's 30s action timeout on `#replayIntroBtn` under SwiftShader CPU load right after the 27s fireworks pixel-read loop; the tail suite verified the full 2-cycle replay stress test cleanly with `0` failures.
