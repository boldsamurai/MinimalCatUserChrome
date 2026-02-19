# Minimal Cat userChrome

A minimal, keyboard-driven Firefox userChrome theme with [Catppuccin Macchiato](https://github.com/catppuccin/catppuccin) colors.

![Catppuccin Macchiato](https://raw.githubusercontent.com/catppuccin/catppuccin/main/assets/palette/macchiato.png)

## Features

- **Catppuccin Macchiato** color scheme (lavender accent)
- **Auto-hiding navbar** — appears only on `Ctrl+L`, styled as a floating Ulauncher-like search bar
- **macOS-style window buttons** — colored circles (close, minimize, maximize) with icons on hover
- **Animated tabs** — selected tab expands, inactive tabs are dimmed
- **Monospace font** — JetBrainsMono Nerd Font across the entire UI
- **Minimal UI** — back/forward buttons, titlebar spacers and other clutter removed

## Prerequisites

- [JetBrainsMono Nerd Font](https://www.nerdfonts.com/font-downloads)
- Firefox with `toolkit.legacyUserProfileCustomizations.stylesheets` set to `true` in `about:config`

## Installation

1. Open `about:support` in Firefox and find your **Profile Directory**
2. Create a `chrome` folder inside it (if it doesn't exist)
3. Copy `userChrome.css` into the `chrome` folder
4. Restart Firefox

## Keyboard Navigation

| Shortcut | Action |
|----------|--------|
| `Ctrl+L` | Open URL bar |
| `Ctrl+T` | New tab |
| `Ctrl+W` | Close tab |
| `Ctrl+Tab` | Next tab |
| `Escape` | Hide URL bar |
