# TD View — Browser Charting Workspace

TD View is an independent, TradingView-inspired charting project. The repository includes a browser-based charting interface and an Electron desktop application.

## Open the website

**[Launch TD View](https://premsai841.github.io/TD-view/)**

The GitHub Pages website loads the browser version directly. No desktop installation is required.

## Browser app

The homepage is the supplied XAUUSD charting interface, including:

- Multi-market symbol search and chart timeframes
- Candlestick and alternative chart styles
- Drawing tools and chart overlays
- Bar Replay controls
- Pine Script editor interface and built-in templates
- Strategy tester and paper-trading panels
- Watchlist, alerts, settings and data-provider configuration

Market data availability depends on the selected provider, network access and any API key you configure. The interface may use simulated/fallback data when a live provider is unavailable. Paper trading is simulated; it does not place real broker orders.

## Desktop application

The repository also contains the Electron desktop application and its native integrations.

### Run locally

Requirements: Node.js 18 or newer.

```bash
npm install
npm start
```

### Build installers

```bash
npm run build:win
npm run build:mac
npm run build:linux
```

Installers are generated in `dist/`.

## Quick links

- [Open TD View website](https://premsai841.github.io/TD-view/)
- [GitHub repository](https://github.com/premsai841/TD-view)
- [Download repository ZIP](https://github.com/premsai841/TD-view/archive/refs/heads/main.zip)

## Important notes

- TD View is an independent project inspired by common charting-workspace conventions. It is not the TradingView product and is not affiliated with TradingView.
- TradingView is a trademark of its respective owner.
- Market data may be delayed, simulated, incomplete or unavailable depending on the provider and configuration. Do not rely on this project as the sole source for financial decisions.
- The paper-trading panel is for simulation only and does not connect to a live brokerage account.
- No open-source license has been added. Unless a license is added, all rights are reserved by the copyright holder.

## Contributing

Bug reports and focused pull requests are welcome. Include reproduction steps, browser or operating system, and relevant console errors.
