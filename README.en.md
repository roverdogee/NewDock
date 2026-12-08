[简体中文](README.md) · **English**

# NewDock

What I wanted to keep from HyperDock was a small part of my daily routine: hover over an app in the Dock, see which windows are open, and click the one I want. I built NewDock as a personal **vibe coding** project for Apple Silicon Macs. It’s an independent alternative for the core HyperDock features I use, with a few additions, like closing windows in Mission Control and controlling music from the Dock.

## Find a window from the Dock

- **Hover to preview, click to switch.** If you have several Finder folders open, hover over Finder’s Dock icon to see a card for each window. Click a card to bring that window forward. Cards wrap into rows, and you can scroll when they no longer fit on the screen.
- **See across Spaces.** Include windows from other desktops and full-screen Spaces, minimized windows, and windows of hidden apps. Badges identify the desktop, full-screen state, or minimized state. You can limit the list to the current desktop or show its windows first.
- **Take a closer look.** When two documents have similar titles, select a card with the arrow keys and press Space for a full-size preview. Press it again to return to the cards. Hover-to-enlarge is also available, with separate delays for the first preview and subsequent ones.
- **Use your preferred Dock position.** Previews follow the Dock on the bottom, left, or right, including on setups with multiple displays. The panel stays open as you move diagonally from the icon toward a card at the far end.

## Control windows and playback

| Where | What you can do |
| --- | --- |
| Preview card | Click to switch or middle-click to close. Right-click to minimize, restore, zoom, or close the window. The same menu offers app actions such as opening a new window, hiding the app, or quitting it. |
| Dock icon | Scroll up to bring a window forward or restore it. Scroll down to minimize a visible window, or hide the app if none are visible. This gesture has its own setting. |
| Mission Control / App Exposé | Hover over a window thumbnail and click the red close button that appears. Stay in the overview to continue sorting through other windows. |
| Music / Spotify | Hover over the active player’s icon to see the track and artist, pause or resume playback, or skip to the previous or next track. |

With the panel open, use the **arrow keys** to choose a window, **Return** to switch, **Space** to toggle the full-size preview, and **Esc** to dismiss the panel. **⌘W** closes the selected window and **⌘M** minimizes or restores it. **⌘N**, **⌘H**, and **⌘Q** open a new window, hide or show the app, and quit the app, respectively.

## Appearance and preferences

Choose Liquid Glass (the default), Classic, Vibrant Light, or Vibrant Dark. The live preview in Appearance lets you compare card sizes, cards per row, desktop badges, and opening animations. You can also adjust the hover delay, thumbnail quality, and refresh interval. Exclude individual apps or skip the preview whenever an app has only one window.

## Installation

Requires an **Apple Silicon (M-series) Mac running macOS 26 or later**. [Download NewDock 0.7.2 (DMG)](https://github.com/roverdogee/NewDock/releases/download/v0.7.2/NewDock-0.7.2-macOS-arm64.dmg)

1. If you’re upgrading, quit NewDock from its menu bar icon.
2. Open the DMG and drag **NewDock.app** onto **Applications** in the same window. Choose **Replace** when upgrading.
3. Eject the DMG and open NewDock from Applications. The welcome window opens on first launch. You can return to Settings from the menu bar icon.

The app inside the disk image is signed with **HAO WANG**’s Developer ID and notarized by Apple. [Release page and SHA-256 checksum](https://github.com/roverdogee/NewDock/releases/tag/v0.7.2)

## Permissions

Open the relevant settings from the welcome window or go to **System Settings → Privacy & Security**.

| Permission | When you need it | How to enable it |
| --- | --- | --- |
| Accessibility | **Required** to identify the Dock icon under the pointer and switch, minimize, or close other apps’ windows. | Turn on NewDock under Accessibility. If it’s missing, click **+** and select NewDock.app in Applications. |
| Screen Recording | **Optional** for displaying images of windows. | Allow NewDock under Screen & System Audio Recording. If macOS asks you to quit and reopen the app, follow that prompt. |
| Automation | **Optional** for Music and Spotify controls. | Hover over a player’s Dock icon while a track is playing and allow control when macOS asks. You can change access for each player under Automation → NewDock. |
