# TD View — TradingView-Style Desktop Charting Studio

An independent Electron desktop charting project with a TradingView-inspired dark workspace, multi-market charts, drawing tools, Bar Replay, a local Pine Script v5 editor/transpiler, paper trading, alerts and strategy testing.

> **Project type:** Electron desktop application. This repository is not the TradingView product and is not affiliated with TradingView. The browser link below is a project landing page; the full application currently runs as a desktop app.

## Quick links

- **[Open project website](https://premsai841.github.io/TD-view/)**
- **[View source code](https://github.com/premsai841/TD-view)**
- **[Download repository ZIP](https://github.com/premsai841/TD-view/archive/refs/heads/main.zip)**

## Features

- Dark chart workspace with symbol search, timeframes and multiple chart styles
- Drawing tools: trend lines, horizontal/vertical lines, Fibonacci, rectangles, brush, text and position tools
- Bar Replay with playback controls and speed options
- Pine Script v5 editor/transpiler with a supported subset of common functions
- Custom script manager and local settings
- Paper-trading and strategy-testing interfaces
- Alerts, watchlist, object tree and data window
- Market data integrations and fallback behavior described in the application

## Requirements

- Node.js 18 or newer
- Windows, macOS or Linux

## Run locally

Clone or download the repository, extract it, and open a terminal in the folder containing `package.json`:

```bash
npm install
npm start
```

## Build installers

```bash
npm run build:win
npm run build:mac
npm run build:linux
```

Installers are generated in `dist/`.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl/Cmd + K` | Symbol search |
| `/` | Indicators and custom scripts |
| `Alt + R` | Toggle Bar Replay |
| `Alt + P` | Toggle Pine Editor |
| `Space` | Play/pause during replay |
| `→` | Step forward during replay |
| `Ctrl/Cmd + Z` | Undo drawing |
| `Ctrl/Cmd + Y` | Redo drawing |

## Project structure

```text
TD-view/
├── main.js
├── preload.js
├── package.json
├── Start_Windows.bat
├── Start_Mac.command
├── start_linux.sh
└── src/
    ├── index.html
    ├── app.js
    ├── styles.css
    ├── data-feeds.js
    ├── drawing-engine.js
    └── pine-engine.js
```

## Important notes

- TD View is an independent, TradingView-inspired project. TradingView is a trademark of its respective owner.
- It is not a 1:1 replacement for TradingView and does not provide TradingView accounts, paid features, broker access or guaranteed exchange-grade market data.
- Data availability and functionality depend on upstream providers, network access and any optional API keys configured by the user.
- The GitHub Pages site is a lightweight project homepage. Electron-only capabilities (local persistence, the desktop network proxy and native PNG saving) require the desktop application.

## Contributing

Bug reports and focused pull requests are welcome. Include reproduction steps, operating system and Node.js version when reporting an issue.

## License

No open-source license has been added. Unless a license is added, all rights are reserved by the copyright holder. Do not assume permission to redistribute or modify this project.
