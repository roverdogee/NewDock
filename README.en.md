[简体中文](README.md) · [繁體中文](docs/README.zh-Hant.md) · **English** · [日本語](docs/README.ja.md) · [Español](docs/README.es.md) · [Português](docs/README.pt.md) · [Français](docs/README.fr.md) · [Deutsch](docs/README.de.md)

# NewDock

HyperDock hadn’t had an update in years, so I tried my hand at reverse engineering it. I put that work [on GitHub](https://github.com/roverdogee/hyperdock) and, to my surprise, it even picked up a few stars.

As I kept tinkering with it, I started wondering what I’d build if I let go of the original HyperDock pieces and wrote my own Dock utility from scratch. That’s how NewDock started. It’s a personal project I built with vibe coding.

NewDock brings back the parts of HyperDock I used most, especially window previews and switching, with a new interface and more settings to play with.

I’ll keep updating NewDock as I find things I’d like to change and hear what you think. It’ll stay free and ad-free. For now, I’m only sharing the installer here and keeping the source code private. I haven’t decided whether I’ll open source it someday. Either way, I hope you enjoy using it.

## Using NewDock

### See which windows an app has open

Say you have three Finder windows open, one for Downloads, one for Documents, and one for an external drive. Hover over Finder in the Dock and you’ll see a thumbnail for each. Click the one you want. If you have a lot of windows, the previews wrap into rows and you can scroll through them.

When two thumbnails look alike, pick one with the arrow keys and press Space for a full-size look. Press Space again to put it away. If you prefer the mouse, you can have previews enlarge on hover and choose how long to wait for the first one and for the next.

You can include windows on other desktops, full-screen and minimized windows, and windows belonging to hidden apps. Badges tell you which desktop a window is on and whether it’s full screen or minimized. You can put the current desktop’s windows first or show just those. Previews follow the Dock along the bottom or either side, including on an external display. The panel stays open while you move the pointer diagonally from the icon to a preview at the far end.

### Tidy up a few windows

- Middle-click a preview to close that window. Right-click for more options, including minimize, restore, and zoom. You can also open a new window, hide the app, or quit it from the same menu.
- Scroll up on a Dock icon to bring a window forward or restore it. Scroll down to minimize a visible window. If none are visible, scrolling down hides the app. You can turn this gesture off in Settings.
- In Mission Control or App Exposé, hover over a thumbnail and click the red button in its top-left corner to close the window. NewDock uses the thumbnails’ positions and sizes to tell windows with the same title apart.

If you prefer the keyboard, use the **arrow keys** to pick a window, **Return** to switch to it, and **Esc** to dismiss the previews. **⌘W** closes the selected window and **⌘M** minimizes or restores it. **⌘N** opens a new window for that app, **⌘H** hides or shows the app, and **⌘Q** quits it.

### Skip a song

When you’re listening in Music or Spotify, hover over the player in the Dock to see the track and artist. You can pause, resume, or skip to the previous or next track without leaving the window you’re working in.

### Make it feel right for you

Liquid Glass is the default, with Classic, Vibrant Light, and Vibrant Dark as alternatives. If you’d like bigger previews, fewer cards in each row, or a different opening animation, you can see how each change looks right in Appearance settings. You can also adjust the hover delay, thumbnail quality, and refresh interval. If previews get in the way for a particular app, you can exclude it or have NewDock skip apps with just one window.

NewDock follows your system language. You can switch to any of the eight supported languages in Settings → About → Language. The change takes effect immediately. [Read the changelog](CHANGELOG.en.md)

## Installation

Requires an **Apple Silicon (M-series) Mac running macOS 26 or later**. [Download NewDock 0.7.6 (DMG)](https://github.com/roverdogee/NewDock/releases/download/v0.7.6/NewDock-0.7.6-macOS-arm64.dmg)

1. If you’re upgrading, quit NewDock from its menu bar icon.
2. Open the DMG and drag **NewDock.app** onto **Applications** in the same window. Choose **Replace** when upgrading.
3. Eject the DMG and open NewDock from Applications. The welcome window opens on first launch. You can return to Settings from the menu bar icon.

NewDock.app in the disk image is signed with a Developer ID certificate and notarized by Apple. [Release page and SHA-256 checksum](https://github.com/roverdogee/NewDock/releases/tag/v0.7.6)

## Permissions

Open the relevant settings from the welcome window or go to **System Settings → Privacy & Security**.

| Permission | When you need it | How to enable it |
| --- | --- | --- |
| Accessibility | **Required** to identify the Dock icon under the pointer and switch, minimize, or close other apps’ windows. | Turn on NewDock under Accessibility. If it’s missing, click **+** and select NewDock.app in Applications. |
| Screen Recording | **Optional** for displaying images of windows. | Allow NewDock under Screen & System Audio Recording. If macOS asks you to quit and reopen the app, follow that prompt. |
| Automation | **Optional** for Music and Spotify controls. | Hover over a player’s Dock icon while a track is playing and allow control when macOS asks. You can change access for each player under Automation → NewDock. |
