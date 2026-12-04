# DERIV PULSE

DERIV PULSE is an independent Deriv market-analysis and paper-trading terminal built with HTML, CSS and vanilla JavaScript. It replaces the previous BETZONE sports-prediction demo in this repository.

## Features

- Live public market data from Deriv's WebSocket API.
- Discovers active instruments dynamically rather than hard-coding a short symbol list.
- Market filters for synthetic indices, forex, stock indices, commodities, cryptocurrencies, stocks and basket indices (where supplied by Deriv).
- Historical candle chart with 1-minute, 5-minute, 15-minute and 1-hour intervals.
- Technical analysis using EMA 9/21, RSI 14, MACD, recent volatility and recent support/resistance.
- Transparent rules-based BUY / SELL / WAIT signal explanations and heuristic signal-strength score.
- Local paper-trading bot with configurable risk per trade, maximum open positions, virtual stop distance and target distance.
- Virtual account starts at USD 10,000. Paper trades are stored in the current browser only.
- Open positions, manual close, trade journal, basic performance metrics and CSV export.
- Responsive dark trading-terminal layout.

## Run locally

Open `index.html` in a modern browser, or serve this folder with a static web server.

## Deploy to Render

This remains a static site. Use the repository root as the publish directory and leave the build command empty. Existing Render Static Site deployments connected to this repository should auto-deploy after a push to `main`.

## Deriv API

The application connects to Deriv's public WebSocket endpoint:

`wss://api.derivws.com/trading/v1/options/ws/public`

It requests active symbols, historical candles and live ticks. Public market data does not require a Deriv account login. Refer to the official [Deriv API documentation](https://developers.deriv.com/docs/) for current request schemas and API terms.

## Important safety and implementation limitations

- **Paper trading only:** the bot simulates directional positions locally using live public quotes. It does not send orders to Deriv, even to a Deriv demo account.
- No real-account connection, live order execution, deposits, withdrawals, wallet access or payment features are implemented.
- The virtual P/L model is an educational approximation. It does not reproduce Deriv contract payouts, spreads, slippage, execution latency, margin, fees or all product-specific rules.
- Technical signals are deterministic indicator rules, not a trained AI model and not investment advice. They can be wrong and do not guarantee profits.
- The active-symbol catalogue is controlled by Deriv and can vary by region, account eligibility and product availability. The interface displays instruments returned by the public API.
- Settings, open positions, trade history and virtual balance use browser local storage. They are not shared across devices and can be edited or cleared by the browser user.
- No credentials or API tokens are required for the public data feed. Do not put Deriv personal access tokens or other secrets into this static frontend.

## Next steps for a real Deriv demo-account integration

A separate secure authentication flow is required before the app can place even demo-account contracts. Deriv's current API uses authenticated account access and an OTP-issued WebSocket URL for demo trading. Any future integration must be explicitly restricted to a demo account, keep authorization tokens out of browser source, and add order confirmations, server-side risk checks, audit logs and a reliable stop mechanism. Real-account execution should remain disabled unless separately designed and explicitly requested.
