# Deep Focus Blue

A carefully designed dark blue theme optimized for deep concentration and reduced eye strain.

![Deep Focus Blue Theme](./images/preview.png)

## Philosophy

This theme is based on a color combination discovered to enhance focus during extended reading sessions:

- **Text**: `#b0c4de` (Light Steel Blue)
- **Background**: `#0d223a` (Deep Navy)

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

- **Monochromatic Blue Syntax Highlighting**: All syntax colors stay within the blue spectrum
- **Unified UI**: Sidebar, tabs, and status bar blend seamlessly
- **Semantic Highlighting**: Enhanced support for TypeScript, JavaScript, and other languages
- **Carefully Tuned Contrasts**: Each element is distinguishable while maintaining harmony

## Color Palette

| Element | Color | Usage |
|---------|-------|-------|
| Background | `#0d223a` | Editor, terminal |
| Text | `#b0c4de` | Default text, variables |
| Comments | `#4a6a8c` | Subdued, non-intrusive |
| Strings | `#87ceeb` | Sky blue for visibility |
| Keywords | `#7eb8da` | Control flow, storage |
| Functions | `#9ac0cd` | Function names, methods |
| Types | `#8fb8d0` | Classes, interfaces |
| Numbers | `#7ec8e3` | Numeric literals |
| Constants | `#a4d3ee` | Constant values |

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

## License

MIT License
