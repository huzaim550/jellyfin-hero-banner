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
