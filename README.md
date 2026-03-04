# Confluence Trading App (Netlify-ready static HTML)

This project is a single-page HTML app using React (via CDN + Babel), Tailwind, and Firebase.

## Features
- Ingests OHLCV historical candles from Stooq (with proxy fallback handling).
- Supports 1D / 4H / 15M analysis modes.
- Calculates indicators: MACD, RSI, ADX, EMA(20/50/200), Volume-vs-average, Bollinger Bands, Stochastic, VWAP, MFI, and MFI divergence.
- Computes bullish/bearish confluence score with transparent indicator-level breakdown.
- Detects support/resistance zones from pivot highs/lows with clustering and touch-count filtering.
- Generates explainable long/short/wait trade ideas with entry, stop, targets, and risk/reward.
- Stores ticker watchlist in Firebase Firestore (anonymous auth).
- Provides scenario validation tests for bullish, bearish, range, and reversal conditions.
- Shows structured JSON output suitable for API-style responses.

## Run locally
Because this file uses ES module imports from CDNs and Babel in-browser, serve from a local web server:

```bash
python3 -m http.server 4173
```

Then open: `http://localhost:4173`.

## Deploy to Netlify
- Publish directory: repository root.
- Build command: none required.

