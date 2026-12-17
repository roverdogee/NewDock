[简体中文](../README.md) · [繁體中文](README.zh-Hant.md) · [English](../README.en.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Português](README.pt.md) · **Français** · [Deutsch](README.de.md)

# NewDock

<p align="center">
  <img src="../Design/AppIcon.png" alt="NewDock Icon" width="128" height="128" />
</p>

<p align="center">
  <strong>Utilitaire natif d’aperçu de fenêtres et de contrôle rapide du Dock conçu pour Apple Silicon et macOS</strong><br />
  <sub>Version 0.7.6 · macOS 26+ · Swift 6 · SwiftUI + AppKit</sub>
</p>

<p align="center">
  <a href="../CHANGELOG.md">更新日志 (简体中文)</a> · <a href="../CHANGELOG.en.md">Changelog (English)</a>
</p>

---

## Présentation

**NewDock** est un utilitaire léger et 100 % natif pour la barre des menus macOS. Survolez n’importe quelle icône du Dock pour afficher instantanément toutes les fenêtres ouvertes de cette application — y compris celles réduites, masquées ou situées sur d’autres bureaux (Spaces) ou en plein écran — avec bascule directe, fermeture rapide, aperçu grande taille, commandes Apple Music / Spotify et bouton de fermeture au survol dans Mission Control et App Exposé.

---

## Fonctionnalités clés

### Aperçus et bascule de fenêtres
- **Découverte multi-espaces** : Regroupe les fenêtres du bureau courant, des autres espaces, du mode plein écran, réduites et masquées avec badges dédiés (`Bureau N`, `Plein écran`, `Réduite`).
- **Vignettes en direct progressives** : Capture via ScreenCaptureKit adaptée aux proportions réelles de chaque carte, taille personnalisable (115–320 pt), niveaux de qualité et actualisation périodique optionnelle.
- **Grille multi-lignes adaptative avec défilement** : Adapte automatiquement le nombre de colonnes à la largeur de l’écran et active le défilement vertical avec suivi du focus clavier dès que le nombre de fenêtres dépasse la hauteur disponible.
- **Aperçu grande taille (Quick Look)** : S’agrandit après un délai de survol ou instantanément avec `Space`.
- **Triangle sûr d’intention** : Maintient les larges bulles ouvertes lors d’un déplacement diagonal depuis le Dock ; compatible Dock en bas, à gauche ou à droite sur configurations multi-écrans.
- **Mission Control et App Exposé** — Survolez une vignette et cliquez sur le bouton rouge en haut à gauche pour fermer la fenêtre. NewDock utilise la position et la taille des vignettes pour distinguer les fenêtres qui portent le même titre.

### Contrôles rapides et média
- **Défilement sur les icônes du Dock** : Faites défiler sur une icône du Dock pour afficher ou réduire ses fenêtres (respecte automatiquement le sens de défilement de chaque périphérique).
- **Commandes Apple Music et Spotify** : Affiche le titre en cours et les boutons Précédent / Lecture-Pause / Suivant au survol de Musique ou Spotify.
- **Menu contextuel natif et clic central** : Clic droit sur une carte pour basculer, réduire/restaurer, agrandir, fermer, ouvrir une nouvelle fenêtre, masquer/afficher ou quitter ; clic central pour fermer directement la fenêtre pointée.
- **Navigation clavier** (bulle ouverte) :
  | Raccourci | Action |
  | --- | --- |
  | `←` / `→` / `↑` / `↓` | Déplacer le focus dans la grille (défilement automatique si nécessaire) |
  | `Return` | Basculer vers la fenêtre sélectionnée |
  | `Space` | Afficher / masquer l’aperçu grande taille |
  | `⌘W` | Fermer la fenêtre sélectionnée |
  | `⌘M` | Réduire / restaurer la fenêtre sélectionnée |
  | `⌘N` | Ouvrir une nouvelle fenêtre de l’application |
  | `⌘H` | Masquer / afficher l’application |
  | `⌘Q` | Quitter l’application |
  | `Esc` | Fermer la bulle d’aperçu |

### Thèmes, langues et personnalisation
- **Quatre thèmes natifs** (par défaut : **Liquid Glass**) : **Liquid Glass**, **Classique** (bulle sombre translucide avec bordure translucide de 3 pt autour des vignettes), **Verre dépoli clair** et **Verre dépoli sombre**.
- **Aperçu interactif en direct dans les Réglages** : Visualisez immédiatement thèmes, animations, tailles et options dans Réglages → Apparence.
- **8 langues et accessibilité** : Inclut **简体中文, 繁體中文, English, 日本語, Español, Português, Français et Deutsch**. Suit automatiquement la langue du système par défaut avec changement manuel instantané sans redémarrage. Prise en charge complète de Réduire la transparence, Réduire les animations et VoiceOver.

---

## Configuration requise et autorisations

- **Système** : macOS 26.0 ou ultérieur (Apple Silicon `arm64`)
- **Autorisations** :
  - **Accessibilité (requise)** : Lecture du Dock et de Mission Control, bascule et fermeture de fenêtres.
  - **Enregistrement de l’écran (recommandée)** : Capture des vignettes en direct et des titres complets.
  - **Automatisation (facultative)** : Demandée uniquement pour les commandes Apple Music / Spotify.

> NewDock ne collecte aucune donnée et n’effectue aucun trafic réseau : tout s’exécute localement en mémoire.

---

## Installation

[Télécharger la dernière version](https://github.com/roverdogee/NewDock/releases/latest)

Ouvrez le DMG, faites glisser **NewDock.app** dans **Applications**, puis lancez l’app depuis ce dossier. Quittez NewDock avant une mise à jour.

---

## Journal des modifications

Les notes de version sont maintenues en chinois simplifié et en anglais : [Changelog (English)](../CHANGELOG.en.md) · [更新日志（简体中文）](../CHANGELOG.md).
