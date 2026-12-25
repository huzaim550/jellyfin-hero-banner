Jellyfin Hero Banner – Todo List

Status note (2026-12-25 audit): see `implemented.md` for evidence and notes.

1. Review Existing Implementation
- [x] Audit the current source code and identify already implemented features.
- [x] Identify bugs, missing functionality, and possible improvements.
- [ ] Check compatibility with current Jellyfin Web versions.
- [x] Avoid duplicating features that already exist.
2. Improve Plugin Stability and Compatibility
- [ ] Make JavaScript and CSS injection more modular.
- [ ] Add Jellyfin Web version compatibility checks.
- [x] Add DOM element checks before modifying the interface.
- [x] Make initialization idempotent to prevent duplicate elements.
- [ ] Improve resilience against Jellyfin interface updates.
- [ ] Add useful diagnostic logs.
- [ ] Test installation, updates, and rollback procedures.
3. Add More Content Strategies
- [ ] Add Trending content.
- [ ] Add Top Rated content.
- [ ] Add Recently Played content.
- [ ] Add Most Watched content.
- [x] Add Random Recommendations.
- [x] Add per-user content personalization.
- [x] Add fallback behavior when no suitable content is available.
4. Add Background Trailers
- [ ] Add optional background video trailers.
- [ ] Support muted autoplay.
- [ ] Add trailer duration settings.
- [ ] Add controls to enable or disable trailers.
- [ ] Use static backdrops when trailers are unavailable.
- [ ] Ensure trailers do not negatively affect performance.
5. Add Media Actions
- [ ] Add a Watchlist button.
- [ ] Add a Favorite button.
- [ ] Add a Mark as Watched action.
- [ ] Improve the More Info button.
- [x] Add Resume and Play functionality.
- [ ] Consider recommendation feedback actions.
- [ ] Respect Jellyfin user permissions.
6. Add Admin Customization
- [ ] Add banner height settings.
- [ ] Add gradient and overlay customization.
- [ ] Add title and description positioning settings.
- [ ] Add animation speed settings.
- [ ] Add title logo size settings.
- [ ] Add mobile layout customization.
- [ ] Provide controls for enabling or disabling individual sections.
7. Improve Accessibility and Performance
- [ ] Improve keyboard navigation.
- [x] Add visible focus indicators.
- [x] Support reduced-motion preferences.
- [ ] Optimize backdrop and logo images.
- [ ] Prevent unnecessary layout shifts.
- [x] Improve mobile responsiveness.
- [ ] Test missing images and network failures.
- [ ] Test empty content libraries.
8. Testing and Quality Assurance
- [ ] Test with multiple Jellyfin users.
- [ ] Test user-specific watch history and resume progress.
- [ ] Test different screen sizes.
- [ ] Test different browsers.
- [ ] Test compatibility with other Jellyfin plugins.
- [ ] Test installation and configuration from scratch.
- [ ] Verify that existing Jellyfin functionality remains unaffected.
9. Documentation
- [x] Update the README with all available features.
- [x] Document installation and configuration.
- [ ] Document supported Jellyfin versions.
- [ ] Add screenshots and demonstrations.
- [ ] Document known limitations.
- [x] Add troubleshooting instructions.
Suggested Development Order
1. Review existing implementation.
2. Improve stability and compatibility.
3. Add more content strategies.
4. Add admin customization.
5. Add media actions.
6. Implement background trailers.
7. Improve accessibility and performance.
8. Complete testing and documentation.
