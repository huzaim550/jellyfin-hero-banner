# Hero Banner – Bug Report & Fix Log

## BUG-001: Long full-width resume progress bar beside short slide indicators

- **Reported:** 2026-12-25
- **Branch:** `banner/feature`
- **Affected versions:** `1.0.17.0` – `1.0.19.0` (pre-fix)
- **Fixed in:** `1.0.19.0` (unreleased source at time of fix)

### Symptom

When a part-watched item was displayed, the banner rendered a long full-width progress bar along the bottom of the artwork beside the short slide-indicator pills, producing an ugly, mismatched "long progress bar alongside the shorter ones" appearance.

### Root cause

1. **CSS (`Web/heroBanner.css`):** `.heroBannerPlugin-progress` was positioned absolutely with `left: 0; right: 0; bottom: var(--heroBannerPlugin-fade)`, so the resume progress track stretched across the entire banner width instead of matching the compact slide-dot pills in the content column.
2. **JavaScript (`Web/heroBanner.js`, `renderProgress()`):** When an item was not resumed, the code only set `bar.hidden = !resumed` and did not reset the inner `<i>` fill width to `0%`, leaving stale fill state that could appear when the bar was shown again.

### Fix

- Moved `.heroBannerPlugin-progress` into the content column inside a new `.heroBannerPlugin-indicators` row alongside `.heroBannerPlugin-dots` (`Web/heroBanner.js`, `buildBanner()`).
- Restyled `.heroBannerPlugin-progress` as a compact `40px × 2px` pill matching the active slide dot (rounded track, white fill, `overflow: hidden`) instead of a full-bleed bar; updated the stylesheet header comment and mobile breakpoint selector (`Web/heroBanner.css`).
- Updated `renderProgress()` to reset the fill width to `0%` for non-resumed items and to guard against missing `.heroBannerPlugin-progress` / `.heroBannerPlugin-play` elements (`Web/heroBanner.js`).
- Updated README wording and the `1.0.19.0` changelog in `manifest.json` and `build.yaml`.

### Validation

- `node --check Web/heroBanner.js` passed.
- `dotnet build -nologo` could not be run in the development environment (`dotnet` CLI unavailable).

---

## BUG-002: Stray resume bar/line flickering in and out across slides

- **Reported:** 2026-12-26
- **Branch:** `banner/feature`
- **Affected versions:** `1.0.17.0` – `1.0.19.0`
- **Fixed in:** `1.0.20.0`

### Symptom

A bar/line appeared unexpectedly on part-watched banner slides and disappeared on other slides, making the banner look broken. Because the banner rotates between watched and unwatched titles, the line would suddenly appear and vanish from one slide to the next.

### Root cause

The separate resume progress indicator (`.heroBannerPlugin-progress`) was still rendered for any item with `PlaybackPositionTicks > 0` and `RunTimeTicks > 0`. That left any resume indicator (full-width in older versions; a 40px pill in `1.0.19.0`) toggling visible/hidden as the rotation moved between resumed and non-resumed items. Any separate progress line is susceptible to this inconsistent flicker and duplicates the existing **Resume** button label.

### Fix

- Removed the `.heroBannerPlugin-progress` element from `buildBanner()` and removed the progress-bar handling from `renderProgress()`; `renderProgress()` now only switches the Play/Resume button label and aria-label (`Web/heroBanner.js`).
- Removed all `.heroBannerPlugin-progress` CSS rules and its header documentation (`Web/heroBanner.css`).
- The `.heroBannerPlugin-indicators` wrapper is now hidden when there are fewer than 2 slides, so no empty gap or stray line remains when rotation dots aren't needed (`Web/heroBanner.js`, `Web/heroBanner.css`).
- Updated README wording, `manifest.json`, and `build.yaml` changelog for `1.0.20.0`.

### Validation

- `node --check Web/heroBanner.js` passed.
- `dotnet build -nologo` could not be run in the development environment (`dotnet` CLI unavailable).
