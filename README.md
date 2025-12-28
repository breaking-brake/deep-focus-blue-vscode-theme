# Deep Focus Blue

A carefully designed dark blue theme optimized for deep concentration and reduced eye strain.

![Deep Focus Blue Theme](./images/preview.png)

## Philosophy

This theme is based on a color combination discovered to enhance focus during extended reading sessions:

- **Text**: `#dde1e6` (Light Steel Blue)
- **Background**: `#071c30` (Deep Navy)

### Why This Works

1. **Moderate Contrast Ratio (~6:1)**
   - Avoids the harsh glare of pure white on black
   - Maintains readability without straining your eyes

2. **Blue Color Harmony**
   - Both colors share the same blue hue
   - Creates visual coherence that reduces cognitive load
   - Blue is scientifically associated with calm focus

3. **Low Saturation**
   - Muted, grayish tones minimize visual noise
   - Allows content to stand out without distraction

4. **Dark Mode Benefits**
   - Reduces screen light emission
   - Suitable for extended coding sessions and low-light environments

## Features

- **Deep Blue UI**: Custom background (`#071c30`) and text (`#dde1e6`) colors optimized for focus
- **Night Owl Syntax Highlighting**: Beautiful and well-tested syntax colors from the popular Night Owl theme
- **Unified UI**: Sidebar, tabs, and status bar blend seamlessly with the deep blue background
- **Wide Language Support**: Comprehensive syntax highlighting for many programming languages

## Color Palette

### UI Colors (Custom - Focus Optimized)
| Element | Color | Description |
|---------|-------|-------------|
| Background | `#071c30` | Deep navy for reduced eye strain |
| Text | `#dde1e6` | Light steel blue for comfortable reading |

### Syntax Colors (from Night Owl)
| Element | Color | Description |
|---------|-------|-------------|
| Comments | `#637777` | Muted gray-green |
| Strings | `#ecc48d` | Warm tan/gold |
| Keywords | `#c792ea` | Soft magenta |
| Functions | `#82AAFF` | Bright blue |
| Numbers | `#F78C6C` | Orange |
| Variables | `#addb67` | Light green |

## Installation

### From VS Code Marketplace
1. Open VS Code
2. Go to Extensions (Ctrl+Shift+X / Cmd+Shift+X)
3. Search for "Deep Focus Blue"
4. Click Install

### Manual Installation
1. Clone this repository
2. Copy to your VS Code extensions folder:
   - Windows: `%USERPROFILE%\.vscode\extensions\`
   - macOS: `~/.vscode/extensions/`
   - Linux: `~/.vscode/extensions/`
3. Restart VS Code
4. Select the theme: Preferences > Color Theme > Deep Focus Blue

### Development
```bash
# Install vsce
npm install -g @vscode/vsce

# Package the extension
vsce package

# Install the generated .vsix file
code --install-extension deep-focus-blue-1.0.0.vsix
```

## Recommended Settings

For the best experience, consider these VS Code settings:

```json
{
  "editor.fontFamily": "'JetBrains Mono', 'Fira Code', Consolas, monospace",
  "editor.fontSize": 14,
  "editor.lineHeight": 1.6,
  "editor.letterSpacing": 0.5,
  "editor.cursorBlinking": "smooth",
  "editor.smoothScrolling": true,
  "workbench.colorTheme": "Deep Focus Blue"
}
```

## Acknowledgments

This theme uses syntax highlighting colors from the excellent [Night Owl](https://github.com/sdras/night-owl-vscode-theme) theme by [Sarah Drasner](https://github.com/sdras). Thank you for creating such a beautiful and well-designed color scheme!

## License

MIT License

See [LICENSE](./LICENSE) for details.
