# Hero Banner – Implementation Audit

Audit date: 2026-12-25
Audited version: `1.0.18.0` (AssemblyVersion/FileVersion and manifest in sync)

## Scope

Reviewed:
- `Plugin.cs`
- `WebClientInjector.cs`
- `HeroBannerController.cs`
- `Configuration/PluginConfiguration.cs`
- `Configuration/configPage.html`
- `Web/heroBanner.js`
- `Web/heroBanner.css`
- `README.md`, `manifest.json`, `build.yaml`

No runtime Jellyfin instance was available for live browser/server testing during this audit. Findings below are based on source inspection and project metadata.

## Implemented (from TODO)

### 1. Review Existing Implementation
- [x] Source audit completed (this report).
- [x] Existing features, gaps, and risks identified (see sections below).
- [ ] Compatibility checked against current Jellyfin Web versions (not runtime-tested; code contains 12.x routing/DOM handling but no explicit version matrix/test evidence).
- [x] Existing features were accounted for to avoid duplicate work.

### 2. Improve Plugin Stability and Compatibility
- [x] DOM checks before modifying the interface are present in key paths:
  - `WebClientInjector.Inject` checks `index.html` exists, finds existing markers, and only inserts before `</head>` when found.
  - `WebClientInjector.Remove` checks file/markers before removal.
  - JS checks for active home page (`homePage()` ignores hidden cached pages), finds target container (`findHomeTab()`), and only mounts when a target exists.
  - JS guards rendering (`state.el` checks, empty slides hide banner, image preload token prevents stale renders).
- [x] Initialization is idempotent / duplicate-safe in main flows:
  - Injection replaces the existing marker block when present (`WebClientInjector.Inject`).
  - Banner mount avoids reinserting when already at the correct position (`mount()`), and `buildBanner()` is only created once.
  - Config page binds delegated handlers once via `window.__heroBannerConfigBound`.
- [~] Resilience against Jellyfin interface updates is partial:
  - Uses multiple home selectors (`#indexPage.homePage`, `.homePage`), `#homeTab` fallback to page root, MutationObserver, and `hashchange/viewshow/viewhide/pageshow` listeners.
  - Still depends on Jellyfin DOM structure and `ApiClient` behavior (not a stable public home-widget API).
- [~] Diagnostic logs exist but are minimal:
  - Server logs injection refresh/success/failure and cleanup errors.
  - Client logs load/fallback/empty-source/failure cases with `[HeroBanner]` prefix.
- [~] JS/CSS injection is separated by responsibility (injector/controller/static assets), but not modularized into smaller JS components or feature modules.
- [ ] No Jellyfin Web version compatibility checks in code.
- [ ] No automated install/update/rollback test procedure.

### 3. Add More Content Strategies
- [x] Random recommendations/pick: `Random` source implemented (`fetchRandom`, per-library random query).
- [x] Per-user content personalization: `ContinueWatching` and `NextUp` are per-user sources.
- [x] Fallback behavior when no suitable content is available:
  - Empty result hides banner (`display: none`).
  - Per-library/per-source request failures return empty arrays (`ignoreFailure()`), preventing one failure from breaking the whole banner.
  - Missing artwork falls back to gradient/background; missing logo falls back to text title.
- [ ] Trending content.
- [ ] Top Rated content.
- [ ] Recently Played content (distinct from Continue Watching).
- [ ] Most Watched content.

### 4. Add Background Trailers
- [ ] Not implemented (no trailer/video preview logic in JS/CSS/controller).

### 5. Add Media Actions
- [x] Resume and Play functionality:
  - `Play` button opens details with autoplay.
  - Part-watched items show `Resume` label and progress bar.
- [~] More Info exists (navigates to details page), but no expanded metadata/action panel.
- [~] Jellyfin user permissions are respected indirectly by using authenticated `ApiClient` calls and `[Authorize]` on settings endpoint; no explicit action-permission UI checks.
- [ ] Watchlist button.
- [ ] Favorite button.
- [ ] Mark as Watched action.
- [ ] Recommendation feedback actions.

### 6. Add Admin Customization
- [x] Configurable settings already available:
  - Content source (`Latest`, `ContinueWatching`, `NextUp`, `Random`)
  - Rotation interval (3-60s)
  - Items per library/total (1-20)
  - Included library names
  - Excluded library names
  - Show overview toggle
- [~] Section enable/disable control exists only for overview text (`ShowOverview`), not for other sections/elements.
- [ ] Banner height setting.
- [ ] Gradient/overlay customization.
- [ ] Title/description positioning settings.
- [ ] Animation speed settings (separate from rotation interval).
- [ ] Title logo size settings.
- [ ] Mobile layout customization controls.

### 7. Improve Accessibility and Performance
- [x] Visible focus indicators for interactive controls (`:focus-visible` outline on buttons and dots).
- [x] Reduced-motion support (`prefers-reduced-motion: reduce` disables animations/transitions; active dot shows full state).
- [x] Mobile responsiveness (responsive layout, <=700px and short-viewport media queries).
- [~] Keyboard navigation is partial:
  - Real buttons are keyboard-accessible.
  - Slide dots support Enter/Space and have `role="button"` + `tabindex="0"`.
  - No arrow-key slide navigation or previous/next controls.
- [~] Image/performance handling is partial:
  - Uses `ApiClient.getScaledImageUrl(...)` with bounded size/quality.
  - Preloads next image before cross-fade.
  - No lazy-loading strategy beyond current behavior, no explicit image error telemetry/metrics.
- [~] Layout-shift mitigation is partial (fixed banner height/clamp, hidden when empty, pre-render structure), but not measured/tested.
- [ ] Missing-image/network-failure/empty-library cases are handled in code but not formally tested.

### 8. Testing and Quality Assurance
- [ ] No automated tests found.
- [ ] No documented/manual test matrix evidence for multi-user, browser/device, plugin-conflict, or clean-install scenarios.

### 9. Documentation
- [x] README includes feature overview, installation, configuration, content-source behavior, troubleshooting, manual injection, uninstall, and developer/build notes.
- [~] Supported Jellyfin versions are partially documented (dev notes mention Jellyfin 12.1/net10, manifest contains targetAbi history), but there is no clear support matrix.
- [~] Known limitations are partially documented across sections (DOM fragility, filter behavior for per-user sources), but not in a dedicated "Known limitations" section.
- [ ] Screenshots/demonstrations.
- [ ] Dedicated troubleshooting matrix (common failures + fixes) beyond current section.

## Bugs / Risks / Improvements Identified

1. **DOM coupling risk (high):** Banner placement depends on Jellyfin web DOM (`#indexPage.homePage`, `.homePage`, `#homeTab`). Future Jellyfin UI changes can break mounting.
2. **No explicit web-client version detection (medium):** Behavior relies on heuristics; no compatibility gate or fallback messaging by version.
3. **Global MutationObserver cost (low/medium):** Observes `document.body` subtree/attributes for all class changes; filtered, but still runs on broad DOM activity.
4. **No stale-request cancellation for data loads (medium):** Rapid config changes/navigation could race older `getItems()` responses; there is no request token like `renderToken` for data fetches.
5. **Accessibility gaps (medium):** Dots are clickable but lack a richer carousel pattern (no prev/next buttons, no aria-live/roledescription, no pause control, no keyboard arrow navigation).
6. **Config validation surface is minimal (low):** Server normalizes `contentSource`; numeric bounds are enforced client-side and by config UI but not explicitly clamped server-side.
7. **No automated tests/CI validation for plugin behavior (medium):** Regressions in DOM mounting/settings are likely to be caught late.
8. **README support/limitations clarity (low):** Useful docs exist, but supported versions and known limitations could be explicit.

## What Can Be Implemented Next (Recommended)

### Quick wins (low risk)
1. Add server-side clamping/normalization for `RotationSeconds` and `ItemsPerLibrary` in `HeroBannerController.GetSettings()` / config handling path.
2. Add a data-load request token/guard to ignore stale `loadBannerData()` responses after config/source changes.
3. Add explicit "Known limitations" and "Supported Jellyfin versions" sections to README.
4. Add a small diagnostics toggle/log-level strategy (or clearer debug prefixing) for mount/fetch decisions.

### Medium scope
5. Add content strategies: `TopRated`, `MostWatched`/`RecentlyPlayed` (define semantics clearly), and `Trending` (if API/source available).
6. Add admin customization for banner height, overlay strength, logo size, and animation speed.
7. Add accessibility improvements: previous/next controls, pause-on-hover/focus option, arrow-key navigation, better ARIA labels/live region.
8. Add "no results" UX options (hide/show placeholder) and per-source empty-state messaging in settings/help text.

### Larger scope
9. Add optional background trailers (muted autoplay, duration limit, fallback to backdrop, performance guardrails).
10. Add media actions (favorite/watchlist/mark watched) with permission-aware UI and safe API calls.
11. Add automated smoke tests/manual test checklist and a compatibility matrix for Jellyfin Web versions.
