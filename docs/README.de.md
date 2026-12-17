[简体中文](../README.md) · [繁體中文](README.zh-Hant.md) · [English](../README.en.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Português](README.pt.md) · [Français](README.fr.md) · **Deutsch**

# NewDock

<p align="center">
  <img src="../Design/AppIcon.png" alt="NewDock Icon" width="128" height="128" />
</p>

<p align="center">
  <strong>Natives Dock-Fenstervorschau- und Schnellsteuerungs-Tool für Apple Silicon und macOS</strong><br />
  <sub>Version 0.7.6 · macOS 26+ · Swift 6 · SwiftUI + AppKit</sub>
</p>

<p align="center">
  <a href="../CHANGELOG.md">更新日志 (简体中文)</a> · <a href="../CHANGELOG.en.md">Changelog (English)</a>
</p>

---

## Überblick

**NewDock** ist ein schlankes, vollständig natives Menüleisten-Hilfsprogramm für macOS. Fahre über ein beliebiges Dock-Symbol, um sofort alle geöffneten Fenster dieser App zu sehen – einschließlich minimierter, ausgeblendeter sowie Fenster auf anderen Schreibtischen (Spaces) oder im Vollbildmodus – inklusive Direktwechsel, Schnellschließen, Großvorschau, Apple-Music-/Spotify-Steuerung und Hover-Schließen-Taste in Mission Control und App-Exposé.

---

## Kernfunktionen

### Fenstervorschauen & Wechsel
- **Alle Spaces im Blick**: Zeigt Fenster vom aktuellen Schreibtisch, anderen Spaces, Vollbild-Spaces sowie minimierte und ausgeblendete Fenster mit klaren Hinweisen (`Schreibtisch N`, `Vollbild`, `Minimiert`).
- **Progressive Live-Miniaturen**: ScreenCaptureKit-Erfassung exakt passend zum Seitenverhältnis jeder Karte, anpassbare Größe (115–320 pt), Qualitätsstufen und optionale periodische Live-Aktualisierung.
- **Adaptives Mehrzeilen-Raster mit Scrollen**: Passt die Spaltenzahl automatisch an die nutzbare Bildschirmbreite an und aktiviert sanftes vertikales Scrollen samt automatischem Tastaturfokus-Nachlauf bei vielen Fenstern.
- **Großvorschau (Quick Look)**: Vergrößert Karten nach konfigurierbarer Verweilzeit oder sofort per `Space`.
- **Safe-Triangle-Hover-Intent**: Hält breite Vorschaublasen bei diagonalen Mausbewegungen zu äußeren Karten stabil; unterstützt Dock unten, links und rechts auch auf Multi-Monitor-Setups.
- **Mission Control und App Exposé** — Bewege den Zeiger über eine Vorschau und klicke oben links auf die rote Taste, um das Fenster zu schließen. NewDock unterscheidet gleichnamige Fenster anhand der Position und Größe ihrer Vorschauen.

### Schnellsteuerung & Medien
- **Scrollen auf Dock-Symbolen**: Direkt auf einem Dock-Symbol scrollen, um Fenster hervorzuholen oder zu minimieren (berücksichtigt automatisch die Scrollrichtung jedes Geräts).
- **Apple Music & Spotify**: Zeigt aktuellen Titel und Zurück / Wiedergabe-Pause / Weiter beim Überfahren von Musik oder Spotify.
- **Natives Kontextmenü & Mittelklick**: Rechtsklick auf eine Karte bietet Wechseln, Minimieren/Wiederherstellen, Zoomen, Schließen, Neues Fenster, Ausblenden und Beenden; Mittelklick schließt gezielt das Fenster unter dem Mauszeiger.
- **Tastaturnavigation** (bei geöffneter Vorschau):
  | Kurzbefehl | Aktion |
  | --- | --- |
  | `←` / `→` / `↑` / `↓` | Fokus durch Zeilen und Spalten bewegen (scrollt automatisch mit) |
  | `Return` | Zum fokussierten Fenster wechseln |
  | `Space` | Großvorschau für das fokussierte Fenster umschalten |
  | `⌘W` | Fokussiertes Fenster schließen |
  | `⌘M` | Fokussiertes Fenster minimieren / wiederherstellen |
  | `⌘N` | Neues Fenster der App öffnen |
  | `⌘H` | App ausblenden / einblenden |
  | `⌘Q` | App beenden |
  | `Esc` | Vorschau schließen |

### Designs, Sprachen & Anpassung
- **Vier native Designs** (Standard: **Liquid Glass**): **Liquid Glass**, **Klassisch** (rauchig-transluzente dunkle Blase mit 3 pt transluzentem Rahmen um jede Miniatur), **Milchglas Hell** und **Milchglas Dunkel**.
- **Interaktive Live-Vorschau in den Einstellungen**: Änderungen an Design, Animation, Größe und Optionen sind unter Einstellungen → Erscheinungsbild sofort sichtbar.
- **8 Sprachen & Barrierefreiheit**: Enthält **简体中文, 繁體中文, English, 日本語, Español, Português, Français und Deutsch**. Standardmäßig auf **Wie System** eingestellt und jederzeit ohne Neustart manuell umschaltbar. Volle Unterstützung für „Transparenz reduzieren“, „Bewegung reduzieren“ und VoiceOver.

---

## Voraussetzungen & Berechtigungen

- **System**: macOS 26.0 oder neuer (Apple Silicon `arm64`)
- **Berechtigungen**:
  - **Bedienungshilfen (erforderlich)**: Liest Dock und Mission Control und steuert Fenster.
  - **Bildschirmaufnahme (empfohlen)**: Liefert Live-Miniaturen und vollständige Fenstertitel.
  - **Automation (optional)**: Wird nur bei Nutzung der Apple-Music-/Spotify-Steuerung angefragt.

> NewDock sammelt keinerlei Daten und baut keine Netzwerkverbindungen auf – alle Vorgänge laufen lokal im Arbeitsspeicher.

---

## Installation

[Aktuelle Version herunterladen](https://github.com/roverdogee/NewDock/releases/latest)

Öffne die DMG-Datei, ziehe **NewDock.app** nach **Programme** und starte die App von dort. Beende NewDock vor einem Update.

---

## Änderungsprotokoll

Das Änderungsprotokoll wird auf vereinfachtem Chinesisch und Englisch gepflegt: [Changelog (English)](../CHANGELOG.en.md) · [更新日志（简体中文）](../CHANGELOG.md).
