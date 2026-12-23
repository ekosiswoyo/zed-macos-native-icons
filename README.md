# macOS Native Icons for Zed

A clean macOS Finder & Xcode inspired icon theme for [Zed](https://zed.dev/), crafted to pair seamlessly with [macOS Native & Liquid Glass Theme](https://github.com/ekosiswoyo/zed-macos-liquid-glass).

## Features

- **Light & Dark Variants** (`macOS Native Icons (Light)` and `macOS Native Icons (Dark)`) with automatic system mode switching.
- **macOS Finder Blue Folders** with embossed SF-Symbols-inspired badges for common project directories (`src`, `app`, `backend`, `frontend`, `config`, `.zed`, `docs`, `scripts`, `tests`, `public`/`assets`, `database`/`sql`, `.git`, and dimmed folders for `node_modules`/`vendor`/`build`/`dist`).
- **Apple Document File Icons** with crisp paper/slate silhouettes and Apple HIG accents for PHP, JS, TS, React, Vue, HTML, CSS, Rust, Java, Python, Go, Swift, C/C++, Ruby, JSON, YAML, TOML, XML, SQL, Markdown, Shell, Docker, Git, `.env`, Config, Lock, License, Images, Fonts, PDF, Archives, and Tests.
- **Minimal macOS Chevrons** tuned for frosted vibrancy sidebars.

---

## Installation

### Option 1: Zed Extensions Marketplace *(once published)*
1. Open Zed and press `Cmd+Shift+X` (`zed: extensions`).
2. Search for **macOS Native Icons**.
3. Click **Install**.

### Option 2: Install as Dev Extension (Any Mac)
1. Clone this repository:
   ```bash
   git clone https://github.com/ekosiswoyo/zed-macos-native-icons.git
   ```
2. In Zed, open the Command Palette (`Cmd+Shift+P`) and run **`zed: install dev extension`**.
3. Select the cloned `zed-macos-native-icons` folder.

---

## Recommended `settings.json`

```json
{
  "theme": {
    "mode": "system",
    "light": "macOS Native Light",
    "dark": "macOS Native Dark"
  },
  "icon_theme": {
    "mode": "system",
    "light": "macOS Native Icons (Light)",
    "dark": "macOS Native Icons (Dark)"
  }
}
```

---

## License

MIT © [Eko Siswoyo](https://github.com/ekosiswoyo)
