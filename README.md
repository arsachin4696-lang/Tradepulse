# TradePulse PWA starter
Configured: ₹25,000 capital, Nifty 500 target universe, simple BUY/SELL/WAIT advice, Zerodha Kite Connect integration point, entry/SL/three targets and P&L estimator.

## Status
This is a runnable demo starter, NOT a live market scanner. The included scanner data is clearly marked SAMPLE. Zerodha authentication, instrument-token refresh, live WebSocket ingestion, historical candle integration, production hosting, current charge validation and testing remain to be completed. Do not trade from demo signals.

## Run
Python 3.11+
```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
uvicorn backend.main:app --reload
```
Open http://127.0.0.1:8000

For iPhone PWA installation, deploy behind HTTPS, open in Safari, Share > Add to Home Screen. Service workers/PWA installation require a secure context.

## Live integration checklist
1. Create your own Kite Connect app and HTTPS redirect URL.
2. Keep API key/secret and access token server-side only. Never put secrets in frontend JS or share them in chat.
3. Complete Kite login/request-token/access-token exchange; access tokens expire and require a new login session.
4. Refresh NSE instrument master and map Nifty 500 constituents to instrument tokens.
5. Subscribe to live WebSocket quotes, build 1/5/15-minute OHLC candles, reconnect and heartbeat.
6. Reject signals on stale/missing data, market holidays, illiquid instruments or incomplete candles.
7. Validate charges against current Zerodha tariff and actual contract notes.
8. Backtest, then paper trade, before any real-money use.

Zerodha currently lists Connect at ₹500/month/API key with live WebSocket and historical candle data; Personal/free excludes live and historical data. Confirm current plan and terms before subscribing.
