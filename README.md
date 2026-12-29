# GOLD SNIPER XAUUSD

Android-friendly H1 swing scanner starter for XAU/USD. It shows BUY, SELL or WAIT using an H1 liquidity-sweep / candle-pattern / RSI / EMA ruleset.

## Important data-feed setup

1. Create a Twelve Data account and obtain an API key. Check that your plan supports the XAU/USD time-series endpoint and understand its request limits/delay.
2. Deploy this site on GitHub Pages (or another static host).
3. Open the site on your phone, paste the API key into the app and tap CONNECT FEED.
4. The key is stored in that browser's local storage; it is not written into these source files. Do not paste your key into GitHub or share it.

## GitHub upload

Upload `index.html`, `manifest.json`, `sw.js`, and `README.md` to the root of your `gold_sniper_xauusd` repository. Commit to `main`. Then open Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, and save.

## Strategy notes

- Timeframe: H1; market: XAU/USD.
- BUY: bullish liquidity sweep or bullish engulfing/rejection candle, RSI below 48, and EMA20 above EMA50.
- SELL: bearish liquidity sweep or bearish engulfing/rejection candle, RSI above 52, and EMA20 below EMA50.
- The app refreshes candle data every 60 seconds.
- Stop/target are illustrative structure-based references, not broker order instructions.

This is a starter scanner, not a verified profitable strategy. Forex volume is not included in the current signal rules because feed volume availability varies. Test on demo and verify data, spread, candle timing, and signals before any live trade.
