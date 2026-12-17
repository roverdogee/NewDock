[简体中文](../README.md) · [繁體中文](README.zh-Hant.md) · [English](../README.en.md) · [日本語](README.ja.md) · **Español** · [Português](README.pt.md) · [Français](README.fr.md) · [Deutsch](README.de.md)

# NewDock

<p align="center">
  <img src="../Design/AppIcon.png" alt="NewDock Icon" width="128" height="128" />
</p>

<p align="center">
  <strong>Utilidad nativa de vista previa y control rápido de ventanas en el Dock para Apple Silicon y macOS</strong><br />
  <sub>Version 0.7.6 · macOS 26+ · Swift 6 · SwiftUI + AppKit</sub>
</p>

<p align="center">
  <a href="../CHANGELOG.md">更新日志 (简体中文)</a> · <a href="../CHANGELOG.en.md">Changelog (English)</a>
</p>

---

## Descripción

**NewDock** es una utilidad ligera y 100 % nativa para la barra de menús de macOS. Pasa el puntero sobre cualquier icono del Dock para ver al instante todas las ventanas abiertas de esa aplicación —incluidas las minimizadas, ocultas o ubicadas en otros escritorios (Spaces) o pantallas completas— con cambio rápido, cierre directo, vista previa a tamaño completo, controles de Apple Music / Spotify y botón de cierre al pasar el ratón en Mission Control y App Exposé.

---

## Características principales

### Vistas previas y cambio de ventanas
- **Descubrimiento en todos los espacios**: Muestra ventanas del escritorio actual, otros Spaces, pantalla completa, minimizadas y ocultas con indicadores claros (`Escritorio N`, `Pantalla completa`, `Minimizada`).
- **Miniaturas en vivo progresivas**: Captura con ScreenCaptureKit ajustada exactamente al tamaño de cada tarjeta, con tamaño personalizable (115–320 pt), niveles de calidad y actualización periódica opcional.
- **Cuadrícula adaptativa con desplazamiento**: Ajusta automáticamente las columnas al ancho de pantalla disponible y activa desplazamiento vertical con seguimiento de foco por teclado cuando hay muchas ventanas.
- **Vista previa a tamaño completo (Quick Look)**: Se despliega tras una pausa al pasar el puntero o al instante pulsando `Space`.
- **Triángulo seguro de intención**: Evita cierres accidentales al mover el puntero en diagonal hacia las esquinas de burbujas anchas; compatible con Dock inferior, izquierdo y derecho en múltiples monitores.
- **Mission Control y App Exposé** — Pasa el puntero sobre una miniatura y haz clic en el botón rojo de la esquina superior izquierda para cerrar la ventana. NewDock distingue las ventanas con el mismo título por la posición y el tamaño de sus miniaturas.

### Controles rápidos y reproducción multimedia
- **Desplazamiento en iconos del Dock**: Desplaza sobre un icono del Dock para mostrar o minimizar sus ventanas respetando la dirección natural de cada dispositivo.
- **Controles de Apple Music y Spotify**: Muestra la canción actual y botones de Anterior / Reproducir-Pausar / Siguiente al pasar el puntero sobre Música o Spotify.
- **Menú contextual nativo y clic central**: Haz clic derecho en cualquier tarjeta para cambiar, minimizar/restaurar, ampliar, cerrar, abrir nueva ventana, ocultar/mostrar o salir; haz clic central para cerrar directamente esa ventana.
- **Navegación por teclado** (con la burbuja abierta):
  | Atajo | Acción |
  | --- | --- |
  | `←` / `→` / `↑` / `↓` | Mover el foco por filas y columnas (desplazamiento automático si hay scroll) |
  | `Return` | Cambiar a la ventana seleccionada |
  | `Space` | Alternar vista previa a tamaño completo |
  | `⌘W` | Cerrar la ventana seleccionada |
  | `⌘M` | Minimizar / restaurar la ventana seleccionada |
  | `⌘N` | Abrir nueva ventana de la aplicación |
  | `⌘H` | Ocultar / mostrar la aplicación |
  | `⌘Q` | Salir de la aplicación |
  | `Esc` | Cerrar la vista previa |

### Temas, idiomas y personalización
- **Cuatro temas nativos** (predeterminado: **Liquid Glass**): **Liquid Glass**, **Clásico** (burbuja oscura translúcida con marco translúcido de 3 pt en cada miniatura), **Translúcido claro** y **Translúcido oscuro**.
- **Vista previa interactiva en Ajustes**: Previsualiza tema, animación, tamaño y opciones en directo desde Ajustes → Apariencia.
- **8 idiomas y accesibilidad completa**: Incluye **简体中文, 繁體中文, English, 日本語, Español, Português, Français y Deutsch**. Usa automáticamente el idioma del sistema por defecto y permite cambiar al instante sin reiniciar. Compatible con Reducir transparencia, Reducir movimiento y VoiceOver.

---

## Requisitos y permisos

- **Sistema**: macOS 26.0 o posterior (Apple Silicon `arm64`)
- **Permisos**:
  - **Accesibilidad (obligatorio)**: Lee el Dock y Mission Control y ejecuta acciones de ventana.
  - **Grabación de pantalla (recomendado)**: Captura miniaturas en vivo y títulos completos de ventana.
  - **Automatización (opcional)**: Solo se solicita para los controles de Apple Music / Spotify.

> NewDock no recopila datos ni realiza conexiones de red; todo funciona localmente en memoria.

---

## Instalación

[Descargar la última versión](https://github.com/roverdogee/NewDock/releases/latest)

Abre el DMG, arrastra **NewDock.app** a **Aplicaciones** y abre la app desde esa carpeta. Si vas a actualizar, cierra NewDock primero.

---

## Registro de cambios

Las notas de versión se mantienen en chino simplificado e inglés: [Changelog (English)](../CHANGELOG.en.md) · [更新日志（简体中文）](../CHANGELOG.md).
