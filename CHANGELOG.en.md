# Changelog

<p>
  <a href="CHANGELOG.md">简体中文</a> · <strong>English</strong>
</p>

> Back to project overview: [README (English)](README.en.md) · [README (简体中文)](README.md)

---

## v0.7.6

**Build 13** · [Download and checksum](https://github.com/roverdogee/NewDock/releases/tag/v0.7.6)

- **Better matching for windows with identical titles** — In Mission Control and App Exposé, NewDock now compares the live positions and sizes of windows from the same app first. This helps identify two Finder windows showing the same folder, Chrome windows with the same tab title in different profiles, and windows with no title.
- **Close buttons on smaller thumbnails** — The minimum window width and height have dropped from 80 × 60 pt to 60 × 45 pt. More thumbnails qualify for close buttons when many windows share the screen.

When positions are unavailable or too similar, NewDock still considers titles and aspect ratios. If you cannot tell two windows apart, switch to the one you want and confirm it before closing.

---

## v0.7.5

**Build 12** · [Download and checksum](https://github.com/roverdogee/NewDock/releases/tag/v0.7.5)

This release includes the App Exposé improvements from 0.7.4, which was not published separately.

- **App Exposé** — On macOS 27, swipe down with three fingers to see the current app’s windows. Hover over a recognized window or a minimized thumbnail at the bottom to reveal its red close button.
- **Window matching** — App Exposé compares windows across Spaces and minimized windows together, prioritizes full titles, and prefers live titles when cached titles conflict. A previous Mission Control scan can no longer interrupt a new session.
- **Dock menus** — Right-clicking a Dock icon cancels pending previews. NewDock checks the menu state again before showing a preview to reduce overlap.
- **Unsaved documents** — The preview card dims briefly and stays in place until the window closes. Cancelling the save prompt keeps the card in the grid.
- **Previews and motion** — Switching apps moves the preview directly to the new Dock icon. Choosing None disables sliding and reflow animations for the panel, pointer, and cards. A stationary mouse no longer takes focus during keyboard scrolling.
- **Media controls** — When Music or Spotify stops playing, the next refresh dismisses an empty preview. It also dismisses a single-window preview if you enabled the option to skip it.
- **Performance and privacy** — Scrollable rows load on demand. NewDock checks the owning process before reusing a thumbnail, reduces window queries and player polling, and skips thumbnail capture without Screen Recording permission. Mission Control diagnostics omit window titles.

**Known limitation** — If multiple Chrome profiles show pages with the same short title, the close button in Mission Control or App Exposé may target a different window. In that case, switch to Chrome and verify the window before closing it.

---

## v0.7.3

**Build 10** · [Download and checksum](https://github.com/roverdogee/NewDock/releases/tag/v0.7.3)

- **Eight interface languages** — Added Traditional Chinese, Japanese, Spanish, Portuguese, French, and German alongside Simplified Chinese and English. Follow the system language or switch instantly in Settings → About → Language. Selecting English now updates menus that previously kept the system language.
- **Mission Control** — Close buttons disappear sooner when you click a window or the background, switch apps or Spaces, or press `Esc` or `Return`.
- **Chrome windows** — Matching uses live window titles, filters out hidden helper windows, and favors full titles. It also handles truncated titles and profile suffixes when switching tabs.
- **Documentation** — Added guides in eight languages and a changelog in Chinese and English.

---

## v0.7.2

**Build 9** · [Download and checksum](https://github.com/roverdogee/NewDock/releases/tag/v0.7.2)

- **Dock hover** — Fixed previews appearing late, opening over gaps between icons, or failing to appear after moving quickly across the Dock.
- **Window actions** — Mission Control no longer guesses across apps by title or relies on aspect ratio when titles conflict. Middle-click and context menus target the card under the pointer.
- **Layout** — Preview rows adapt to screen width and scroll vertically when needed. Portrait thumbnails are captured at the size used by the card.
- **Media controls** — When Music or Spotify has already stopped playing, the initial preview respects the preference to skip apps with a single window.
- **Build checks** — Local signing checks also verify the integrity of the app bundle and its resources.

---

## v0.7.1

### Reliability & Performance
- **Eliminated Accidental Wrong-Window Actions (P1)**:
  - Scoped Mission Control proxy resolution strictly to the owning application and refused ambiguous ties between indistinguishable untitled windows.
  - Resolved middle-click close, right-click context menus, and card scroll gestures strictly by pointer hit coordinates, independent of keyboard focus.
  - Mission Control checks that a window has closed before recording it as closed, reducing false positives when a save dialog is cancelled.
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
