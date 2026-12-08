# Changelog

<p>
  <a href="CHANGELOG.md">简体中文</a> · <strong>English</strong>
</p>

> Back to project overview: [README (English)](README.en.md) · [README (简体中文)](README.md)

---

## v0.7.3

### New & Improved
- **8-Language Localization**: Added **Traditional Chinese, Japanese, Spanish, Portuguese, French, and German** alongside Simplified Chinese and English. Defaults to **Match System** automatically, with instant live manual switching in Settings → About (no restart required). Also fixed an issue where switching to English on non-English macOS kept AppKit menus in the system language.
- **Multilingual READMEs & Bilingual Changelog**: Added switchable README docs in all 8 languages while maintaining changelogs in Simplified Chinese and English.
- **Instant Mission Control Close-Button Dismissal**: Clicking a window thumbnail or background in Mission Control, switching apps or Spaces, pressing `Esc` / `Return`, or swiping out now hides the red close orb immediately at 0 ms with zero linger.
- **Chrome Multi-Window & Multi-Profile Mission Control Hardening**: Enriched desktop window candidates with live per-app `AXWindows` and `AXTitle` reads, filtered out Chrome's hidden helper surfaces, and introduced two-tier matching (exact full-title match first, followed by normalized matching with strict browser-profile conflict rejection) so `" - Google Chrome"` suffixes, truncated long titles, and live tab switches resolve reliably while same-titled windows in different profiles (e.g. `Work` vs. `Personal`) are never confused or closed by mistake.

---

## v0.7.2

### Safety & Reliability Fixes
- **Tighter Mission Control Matching**: Refuses to match globally by title when an application identifier is missing, and never falls back to aspect-ratio matching when non-empty titles contradict each other.
- **Rapid Dock Sweep Fixes**: Fixed stale pending activation state and accidental gap popups during fast sweeps across Dock icons.
- **Single-Window Skip & Media Consistency**: Honored "Skip when an app has only one window" for Music and Spotify when playback is stopped.
- **Stricter Dev Script Verification**: `scripts/dev.sh check-sign` now runs `codesign --verify --strict` before checking fixed-certificate TCC requirements.

---

## v0.7.1

### Reliability & Performance
- **Eliminated Accidental Wrong-Window Actions (P1)**:
  - Scoped Mission Control proxy resolution strictly to the owning application and refused ambiguous ties between indistinguishable untitled windows.
  - Resolved middle-click close, right-click context menus, and card scroll gestures strictly by pointer hit coordinates, independent of keyboard focus.
  - Shared live window-disappearance confirmation between Dock previews and Mission Control so cancelling a Save dialog never hides the window prematurely.
- **Responsive Multi-Window Layout & Scrolling (P2)**:
  - Treated "Previews per row" as a ceiling that adapts columns to the active display's visible width, with vertical scrolling and automatic keyboard-focus scroll-into-view when rows exceed screen height.
- **Performance & Polish**:
  - Sized ScreenCaptureKit requests to each card's fitted bounds (eliminating ~9.5× oversampling on tall portrait windows) and added a 48 MB total cache byte budget.
  - Presented Music / Spotify window cards immediately while loading Now Playing controls asynchronously and keeping playback state synced during periodic refresh.
  - Dismissed stale full-size preview images when the next target fails capture; added bounded retry backoff if initial Dock geometry reads empty at startup.

---

## v0.7

### Initial Feature Milestone
- Cross-Space window previews (current desktop, other Spaces, Full Screen Spaces, minimized and hidden windows) with progressive live thumbnails.
- Full-size preview (on hover or via `Space`), Safe Triangle hover-intent, multi-row keyboard navigation, and bubble keyboard shortcuts.
- Hover-only Mission Control / App Exposé window close button and refined macOS-style traffic-light close orb.
- Apple Music & Spotify Now Playing controls, native card right-click menu, middle-click close, Dock icon scroll control, and excluded applications list.
- Four native visual themes (default Liquid Glass, Classic with translucent thumbnail bezels, Vibrant Light, Vibrant Dark), interactive Settings live preview, and luminous Liquid Glass app icon.
