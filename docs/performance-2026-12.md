# Mobile LCP work — 2026-12-07

Baseline supplied by the user: Lighthouse mobile performance **73**, LCP **9.4 s**.
No new Lighthouse measurement was possible in this environment. Asset reductions below are measured file sizes, not measured LCP improvements.

All changes are uncommitted working-tree edits on `perf/lcp-2026-12`. No branch creation, staging, commit, push, or deployment was performed. Read both README files; no CLAUDE.md was found.

## Logical commit 1 — Render hero copy immediately

Files: `site/index.html`, `site/css/styles.css`, `site/js/script.js` (reduced-motion hunk).

- Remove reveal classes and stagger delays from all hero text, buttons and rating. Hero content no longer depends on JavaScript, IntersectionObserver, or an opacity transition to become visible.
- Preserve reveal classes, timing, observer and fallback below the hero.
- Disable reveal transitions under prefers-reduced-motion; honor that setting for the back-to-top action. Existing reduced-motion overrides for hero zoom, marquee and smooth anchor scrolling remain.
- Copy, translations, links, forms, booking configuration, and placeholder values are unchanged.

## Logical commit 2 — Serve responsive images

Files: `site/index.html`, `site/404.html`, `site/css/styles.css` (about image height), plus 47 new WebP files under `site/assets/` and `site/assets/img/`.

- Generate photos at 480, 800, 1200 and original width where applicable; no upscaling or cropping. Photo WebP quality 68–78; logos use lossless WebP encoding after resizing. Original JPEGs/PNGs are retained, including social preview and structured-data image URLs.
- Add srcset/sizes and intrinsic dimensions. Preserve existing CSS object-fit, image positioning, and aspect ratios. Explicit height:auto on the about photos preserves their CSS-defined crop after adding HTML dimensions.
- Hero has a matching responsive image preload and fetchpriority=high. The sizes expression accounts for the panoramic image covering a tall mobile hero; it avoids selecting an undersized source based only on viewport width. Mobile portrait screens may correctly select the largest source.
- All below-fold photos and the footer emblem are lazy-loaded; below-fold photos use asynchronous decoding. Header images remain eager. The CTA photo was previously eager.
- Resize emblem to 128 pixels and full logo to 240/480 pixels. The 404 page uses the optimized emblem with explicit dimensions.

Exact sizes in bytes; “after largest” is the highest-resolution replacement, not the sum of all responsive variants. Each image request selects one variant. The 480px column illustrates a smaller candidate, not a guaranteed mobile selection.

| Original asset | Before | After largest | After 480px |
|---|---:|---:|---:|
| `beach-palms.jpg` | 238,122 | 219,414 | 35612 |
| `beach-tree.jpg` | 283,262 | 261,562 | 81988 |
| `cta-sunset.jpg` | 233,665 | 48,958 | 19554 |
| `extra-1.jpg` | 80,952 | 41,176 | 15088 |
| `extra-4.jpg` | 117,408 | 70,822 | 14828 |
| `extra-5.jpg` | 122,886 | 77,416 | 15368 |
| `group-lesson.jpg` | 302,879 | 245,796 | 31760 |
| `hero-surf.jpg` | 341,062 | 99,018 | 12358 |
| `lesson-beach.jpg` | 138,455 | 113,664 | 23402 |
| `paddle-practice.jpg` | 264,167 | 248,870 | 48098 |
| `popup-practice.jpg` | 243,866 | 230,768 | 43542 |
| `sunset-boats.jpg` | 67,261 | 57,860 | 13826 |
| `logo-emblem.png` | 185,012 | 18,890 | — |
| `logo-full.png` | 368,523 | 44,772 | — |
| **Unique referenced image total** | **2,987,520** | **1,778,986** | — |

Full-width hero reduction: **71.0%**. Unique referenced image total at largest variants: **40.5% smaller**. Totals count the shared emblem once and exclude icons, fonts, unreferenced photos and responsive alternatives. Retaining original assets increases repository/deployment storage; they are no longer requested by page img elements.

## Logical commit 3 — Defer non-critical work

Files: `site/index.html`, `site/js/script.js`, this report.

- Mark the site script defer and update CSS/JS cache query versions to 20261207.
- Keep the same Google font families, weights, optical sizes and display=swap. Preload the font stylesheet as a style resource, then activate it from the deferred site script. A noscript stylesheet preserves fonts when scripting is disabled. No inline onload handler is used, so this works with the existing script CSP.
- Start watching booking proximity only after window.load. Cal.com still loads when the booking section is near the viewport, once only; the no-IntersectionObserver path now also waits for load. The booking URL and embed configuration are unchanged.

## Verification

L1 = static checks; L2 = existing unit suite; L3 = real-browser integration; L4 = focused programmatic checks.

| AC | Criterion | L1 | L2 | L3 | L4 | Verdict / evidence |
|---|---|---|---|---|---|---|
| 1 | Hero has no hidden reveal state | PASS | N/A | BLOCKED | PASS | UNVERIFIED in browser; structural PASS: parsed hero has zero reveal classes; real paint unverified |
| 2 | Below-fold reveal and reduced motion preserved | PASS | N/A | BLOCKED | PASS | UNVERIFIED in browser; runtime PASS: observer and fallback exercised; visual motion unverified |
| 3 | Responsive images, priority, dimensions and lazy loading | PASS | N/A | BLOCKED | PASS | UNVERIFIED in browser; structural PASS: 15 homepage images, matching hero preload, every local reference/srcset width resolves; all 47 WebPs decode |
| 4 | Font activation and deferred booking | PASS | N/A | BLOCKED | PASS | UNVERIFIED in browser; runtime PASS: font activation; Cal before/after load, proximity, once-only, connected/placeholder and missing-observer cases |
| 5 | Pages preserve layout/content/behavior | PASS | N/A | BLOCKED | PARTIAL | UNVERIFIED visually: balanced HTML for index/404; exact visible-text and link/input/button/iframe/form attribute comparison passes; browser smoke test outstanding |

**0 of 5 criteria fully verified across all applicable layers: browser integration is blocked for every criterion. All available structural checks and focused runtime checks pass.** No build, lint, or existing unit-test commands are defined in package.json. `node --check site/js/script.js` and `git diff --check` pass. Thirteen focused Node VM cases pass, executing the changed font, scroll and booking sections and the preserved reveal code. These checks use lightweight DOM stubs, not a browser engine. Original/optimized hero, lesson photo and logo were inspected side by side as images.

Opened and parsed both HTML structures. Actual browser opening failed: local HTTP binding is denied, headless Chrome exits with SIGABRT/EPERM, and the connected browser reports “browser access host is unavailable.” Therefore computed layout at mobile/desktop sizes, real font swaps, CSP-served network reuse, external map/Cal/form integration, and a fresh Lighthouse run are **not verified**. Next verification: run npm run dev in a normal local session, inspect index and 404 at mobile/desktop widths, exercise EN/ES/menu/anchors/booking, then repeat Lighthouse mobile under the baseline settings. No deployment is required for this local check.

## Skipped / untouched

- No AVIF alternatives: WebP supplies the requested modern responsive format without adding a second set of format variants.
- No direct WOFF2 preload or self-hosting: Google Fonts is unreachable from the environment, so exact font file URLs and bytes could not be verified. The existing swap parameter is retained and font CSS is preloaded instead.
- No optimization of unreferenced photos/videos, social preview images, or icon PNGs; no content or production hosting/header changes.
- Web3Forms key, Instagram handle, Cal.com link, pricing, reviews and all other content remain unchanged.

Implementation references: [web.dev: optimize LCP](https://web.dev/articles/optimize-lcp), [MDN: preload](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/rel/preload).
