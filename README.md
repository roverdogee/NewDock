# NewDock

将指针停在 macOS 程序坞的应用图标上，预览它的窗口，点击卡片即可切换。支持跨桌面窗口、全尺寸预览、调度中心关闭按钮，以及 Music 和 Spotify 播放控制。

**[下载 NewDock 0.7.2（DMG）](https://github.com/roverdogee/NewDock/releases/download/v0.7.2/NewDock-0.7.2-macOS-arm64.dmg)** · Apple Silicon · macOS 26 或更高版本 · 简体中文 / English

[版本说明与 SHA-256](https://github.com/roverdogee/NewDock/releases/tag/v0.7.2) · [历史版本](https://github.com/roverdogee/NewDock/releases) · [English instructions](#english)

### 安装与升级

1. 升级时，先从菜单栏的 NewDock 菜单退出旧版本。
2. 双击下载的 DMG，将 NewDock.app 拖到同一窗口中的 Applications（应用程序）文件夹。升级时选择“替换”。复制完成后推出磁盘映像。
3. 在访达中打开“应用程序”，双击 NewDock。首次启动会出现欢迎窗口；以后可从屏幕顶部菜单栏的 NewDock 图标进入设置。

此版本使用 Apple Development 证书签名，未经 Apple 公证。如果首次打开时 macOS 提示无法验证开发者，先确认 DMG 来自本项目的 GitHub Release，并核对发布页的 SHA-256。确认信任后，可在尝试打开 App 后前往“系统设置 → 隐私与安全性”，使用 macOS 提供的“仍要打开”。若系统明确提示存在恶意软件或文件已损坏，请停止安装。 [Apple 的首次打开说明](https://support.apple.com/zh-cn/102445)

### 授权

| 权限 | 用途 | 如何开启 |
| --- | --- | --- |
| 辅助功能 | 必需，用于识别 Dock 图标和切换、关闭窗口。 | 在欢迎窗口点“辅助功能”的设置按钮，或打开“系统设置 → 隐私与安全性 → 辅助功能”。开启 NewDock；如果列表里没有它，点“＋”选择“应用程序”中的 NewDock.app。 |
| 录屏与系统录音 | 可选，用于显示窗口缩略图和完整标题。 | 在欢迎窗口打开“屏幕录制”设置，开启 NewDock 的屏幕录制权限。若 macOS 提示退出并重新打开，请按提示操作。 |
| 自动化 | 可选，仅用于 Music（音乐）和 Spotify 播放控件。 | 让播放器播放一首歌，再将指针停在它的 Dock 图标上。如果系统询问是否允许 NewDock 控制该播放器，选择“允许”。之后可在“隐私与安全性 → 自动化 → NewDock”中按播放器调整。 |

### 验证是否生效

打开两个访达窗口，将指针停在 Dock 的“访达”图标上。出现两张卡片后，点击其中一张，对应窗口应切到前台。完全没有卡片时，检查“辅助功能”和 NewDock 设置中的“启用窗口预览”。有卡片但没有截图时，检查屏幕录制权限并重新打开 NewDock。

## English

Hover over an app in the Dock to see its windows, including windows on other desktops. Click a preview to switch to it. NewDock also offers full-size previews, close buttons in Mission Control, and playback controls for Music and Spotify.

**[Download NewDock 0.7.2 for Apple Silicon](https://github.com/roverdogee/NewDock/releases/download/v0.7.2/NewDock-0.7.2-macOS-arm64.dmg)** · Requires macOS 26 or later. [Release notes and checksum](https://github.com/roverdogee/NewDock/releases/tag/v0.7.2)

### Install or update

1. If you are upgrading, quit NewDock from its menu bar menu.
2. Open the DMG and drag NewDock.app onto Applications in the same window. Choose Replace if you are upgrading. When the copy finishes, eject the disk image.
3. In Finder, open Applications and double-click NewDock. The welcome window opens on first launch. Use the NewDock menu bar icon to reopen Settings later.

This build is Apple Development signed and has not been notarized by Apple. If macOS cannot verify the developer, confirm the DMG came from this GitHub release and compare its SHA-256 with the value on the release page. If you trust this copy, try opening it once, then use Open Anyway in System Settings → Privacy & Security if offered. Stop if macOS reports malware or a damaged file. [Apple’s opening instructions](https://support.apple.com/en-us/102445)

### Permissions

| Permission | Used for | How to enable it |
| --- | --- | --- |
| Accessibility | Required for detecting Dock icons and switching or closing windows. | Use the Accessibility button in the welcome window, or go to System Settings → Privacy & Security → Accessibility. Turn on NewDock. If it is missing, click + and select NewDock.app in Applications. |
| Screen & System Audio Recording | Optional for window thumbnails and full titles. | Use the Screen Recording button in the welcome window and allow NewDock to record the screen. If macOS asks you to quit and reopen the app, follow that prompt. |
| Automation | Optional for Music and Spotify playback controls. | Start playback and hover over the player’s Dock icon. If macOS asks whether NewDock may control that player, choose Allow. You can change this later in Privacy & Security → Automation → NewDock. |

### Check the installation

Open two Finder windows and hover over Finder in the Dock. Two cards should appear. Click one to bring that window forward. If no cards appear, check Accessibility and the Enable window previews setting. If the cards appear without screenshots, check Screen Recording and reopen NewDock.
