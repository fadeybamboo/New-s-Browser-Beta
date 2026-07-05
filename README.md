# New-s-Browser-Beta
A modern, feature-rich browser built with Electron, featuring WinUI 3 &amp; Fluent 2 design language with AI assistant, privacy protection, and extensive customization options.
# New's Browser

A modern, feature-rich browser built with Electron, featuring WinUI 3 & Fluent 2 design language.

![New's Browser Screenshot](https://raw.githubusercontent.com/NewBrowser/New-Browser/main/screenshot.png)

## Features

### Modern UI Design
- **Fluent 2 Design**: Beautiful, modern interface inspired by Microsoft's Fluent Design System
- **Acrylic Material**: Transparent effects with background blur
- **Light/Dark Theme**: Toggle between light and dark modes
- **Customizable Accent Color**: Choose from multiple accent colors

### Browser Core
- **Tab Management**: Full tab support with drag-and-drop, preview, and shortcuts
- **Bookmarks**: Organize and access your favorite sites
- **History**: Browse your browsing history
- **Downloads**: Manage your downloads
- **Reading List**: Save articles for later reading

### AI Assistant
- **Multiple Providers**: Support for OpenAI, Anthropic, DeepSeek, Zhipu AI, Moonshot, SiliconFlow
- **Custom API**: Connect to any OpenAI-compatible API or relay
- **Model Management**: Add and switch between AI models
- **Chat Interface**: Built-in chat panel with message history

### Privacy & Security
- **Tracker Blocking**: Block known tracking scripts
- **Third-party Cookie Blocking**: Prevent cross-site tracking
- **HTTPS-only Mode**: Only load secure connections
- **Password Vault**: Secure password storage with PIN protection
- **Fingerprinting Protection**: Prevent browser fingerprinting

### Settings & Customization
- **Appearance**: Customize theme, colors, transparency, animations
- **New Tab Page**: Configure clock, greeting, shortcuts, background
- **Tabs**: Adjust tab behavior, width, preview
- **Search**: Set default search engine, suggestions
- **Privacy**: Fine-grained privacy controls
- **Accessibility**: Various accessibility options

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+T` | New Tab |
| `Ctrl+W` | Close Tab |
| `Ctrl+1-9` | Switch to Tab |
| `Ctrl+R` | Reload Page |
| `Ctrl+B` | Toggle Sidebar |
| `Ctrl+L` | Focus Address Bar |
| `Ctrl+=` | Zoom In |
| `Ctrl+-` | Zoom Out |
| `Ctrl+0` | Reset Zoom |
| `Alt+Left` | Back |
| `Alt+Right` | Forward |

## Installation

### Pre-built Installer
Download the latest installer from the [Releases](https://github.com/NewBrowser/New-Browser/releases) page.

### Build from Source

```bash
# Clone the repository
git clone https://github.com/NewBrowser/New-Browser.git
cd New-Browser

# Install dependencies
npm install

# Run in development mode
npm start

# Build installer
npm run build
```

## Requirements

- Node.js 18+
- npm or yarn
- Windows 10/11 (for best experience)

## Tech Stack

- **Electron**: Desktop application framework
- **HTML/CSS/JavaScript**: Frontend
- **Electron Builder**: Application packaging

## Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.

## License

MIT License

## Credits

Icons from Microsoft Windows icons (shell32.dll, imageres.dll)
