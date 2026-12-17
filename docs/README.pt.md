[简体中文](../README.md) · [繁體中文](README.zh-Hant.md) · [English](../README.en.md) · [日本語](README.ja.md) · [Español](README.es.md) · **Português** · [Français](README.fr.md) · [Deutsch](README.de.md)

# NewDock

<p align="center">
  <img src="../Design/AppIcon.png" alt="NewDock Icon" width="128" height="128" />
</p>

<p align="center">
  <strong>Utilitário nativo de pré-visualização e controle rápido de janelas no Dock para Apple Silicon e macOS</strong><br />
  <sub>Version 0.7.6 · macOS 26+ · Swift 6 · SwiftUI + AppKit</sub>
</p>

<p align="center">
  <a href="../CHANGELOG.md">更新日志 (简体中文)</a> · <a href="../CHANGELOG.en.md">Changelog (English)</a>
</p>

---

## Sobre

**NewDock** é um utilitário leve e 100% nativo para a barra de menus do macOS. Passe o cursor sobre qualquer ícone do Dock para visualizar instantaneamente todas as janelas abertas daquele aplicativo — incluindo minimizadas, ocultas e janelas em outras mesas (Spaces) ou em tela cheia — com troca rápida, fechamento com um clique, pré-visualização em tamanho real, controles para Apple Music e Spotify e botão de fechar ao passar o cursor no Mission Control e App Exposé.

---

## Principais recursos

### Pré-visualização e troca de janelas
- **Descoberta em todos os espaços**: Lista janelas da mesa atual, de outros Spaces, de tela cheia, minimizadas e ocultas com selos claros (`Mesa N`, `Tela Cheia`, `Minimizada`).
- **Miniaturas progressivas ao vivo**: Capturas via ScreenCaptureKit ajustadas às dimensões exatas de cada cartão, com tamanho personalizável (115–320 pt), níveis de qualidade e atualização automática opcional.
- **Grade adaptativa com rolagem**: Ajusta as colunas à largura útil da tela e ativa rolagem vertical suave com rolagem automática do foco do teclado quando há muitas janelas.
- **Pré-visualização em tamanho real (Quick Look)**: Amplia ao pausar sobre o cartão ou instantaneamente pressionando `Space`.
- **Triângulo seguro de intenção**: Mantém balões largos abertos ao mover o cursor na diagonal em direção aos cantos; compatível com Dock inferior, esquerdo e direito em múltiplos monitores.
- **Mission Control e App Exposé** — Passe o cursor sobre uma miniatura e clique no botão vermelho no canto superior esquerdo para fechar a janela. O NewDock usa a posição e o tamanho das miniaturas para distinguir janelas com o mesmo título.

### Controles rápidos e mídia
- **Rolagem nos ícones do Dock**: Role sobre um ícone do Dock para trazer ou minimizar suas janelas respeitando a direção natural de cada dispositivo.
- **Controles do Apple Music e Spotify**: Exibe a faixa atual e botões Anterior / Reproduzir-Pausar / Próxima ao passar o cursor sobre Música ou Spotify.
- **Menu de contexto nativo e clique do meio**: Clique com o botão direito em qualquer cartão para alternar, minimizar/restaurar, ampliar, fechar, abrir nova janela, ocultar/mostrar ou encerrar; clique com o botão do meio para fechar diretamente aquela janela.
- **Navegação pelo teclado** (com o balão aberto):
  | Atalho | Ação |
  | --- | --- |
  | `←` / `→` / `↑` / `↓` | Mover foco pela grade de cartões (rolagem automática quando necessário) |
  | `Return` | Alternar para a janela focada |
  | `Space` | Alternar pré-visualização em tamanho real |
  | `⌘W` | Fechar a janela focada |
  | `⌘M` | Minimizar / restaurar a janela focada |
  | `⌘N` | Abrir nova janela do aplicativo |
  | `⌘H` | Ocultar / mostrar o aplicativo |
  | `⌘Q` | Encerrar o aplicativo |
  | `Esc` | Fechar o balão de pré-visualização |

### Temas, idiomas e personalização
- **Quatro temas nativos** (padrão: **Liquid Glass**): **Liquid Glass**, **Clássico** (balão escuro translúcido com borda translúcida de 3 pt nas miniaturas), **Translúcido claro** e **Translúcido escuro**.
- **Pré-visualização interativa nos Ajustes**: Teste temas, animações, tamanho e opções ao vivo em Ajustes → Aparência.
- **8 idiomas e acessibilidade**: Inclui **简体中文, 繁體中文, English, 日本語, Español, Português, Français e Deutsch**. Usa automaticamente o idioma do sistema por padrão e permite trocar manualmente sem reiniciar. Compatível com Reduzir Transparência, Reduzir Movimento e VoiceOver.

---

## Requisitos e permissões

- **Sistema**: macOS 26.0 ou posterior (Apple Silicon `arm64`)
- **Permissões**:
  - **Acessibilidade (obrigatória)**: Lê ícones do Dock e do Mission Control e executa ações nas janelas.
  - **Gravação de Tela (recomendada)**: Captura miniaturas ao vivo e títulos completos de janelas.
  - **Automação (opcional)**: Solicitada apenas ao usar controles do Apple Music / Spotify.

> O NewDock não coleta nem envia dados; toda inspeção e captura ocorre localmente em memória.

---

## Instalação

[Baixar a versão mais recente](https://github.com/roverdogee/NewDock/releases/latest)

Abra o DMG, arraste **NewDock.app** para **Aplicativos** e abra o app por essa pasta. Antes de atualizar, encerre o NewDock.

---

## Registro de alterações

As notas de versão são mantidas em chinês simplificado e inglês: [Changelog (English)](../CHANGELOG.en.md) · [更新日志（简体中文）](../CHANGELOG.md).
