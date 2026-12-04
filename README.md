# BETZONE

BETZONE is a premium responsive sports-prediction simulator built with HTML, CSS and vanilla JavaScript.

## Current demo features
- Live sports data feed for football, basketball, cricket and tennis via the SportScore public API
- Match list filters for live, upcoming and finished games; team/league search; 60-second refresh
- Live scores and completed results when returned by the data provider
- Demo match markets (match result, double chance, totals, both teams to score, half-time, handicap and sport-specific examples)
- Single and accumulator virtual prediction slips
- KSh 10,000 starting virtual balance, stake validation and potential-return calculator
- Local demo account creation/sign-in, profile, virtual balance and prediction history
- Local demo admin panel for viewing demo accounts/bets and manually settling virtual predictions
- League standings and top-scorer views where the data provider has the selected competition data
- Responsive desktop and mobile interface

## Run locally
Open `index.html` in a browser, or serve this folder with any static web server.

## Deploy
This is a static site. Deploy the repository root as a Render Static Site. Build command: leave empty. Publish directory: `.`.

## Data provider
Sports fixtures, results, scores, standings and player statistics are requested from the SportScore public API. Keep the visible **Powered by SportScore** attribution link. API availability, coverage and response fields are controlled by the provider. BETZONE's displayed odds and extra markets are simulated examples, not real bookmaker prices.

## Important limitations
This is a front-end demo, not a production sportsbook:
- Accounts, balances, slips and bet history are stored in the current browser using local storage. They are not secure, shared across devices, or backed by a database.
- The demo admin sign-in is hard-coded in the front-end for demonstration only: `admin@betzone.demo` / `BetzoneDemo2026!`. Anyone can inspect front-end source; never use these credentials or this setup for a real admin account.
- Demo bet settlement is local-only and not authoritative.
- No real-money wagering, deposits, withdrawals, cash prizes, payment integrations, or real bookmaker odds are implemented.

A production service would require a secure backend, real authentication, database, audit logs, trusted odds/results feeds and appropriate legal/regulatory approvals before any real-money betting functionality.