# CapitalRodeo market data

Public output of the CapitalRodeo SPY outlook, read by the widget on capitalrodeo.com.

Each barometer has its own folder, served at live.capitalrodeo.com/<folder>/.

- `spy/` SPY Barometer: `daily.json` after each US market close; `live.json` every 15 minutes from 3:00 AM to 4:00 PM Central on market days; `index.html` the barometer page; `widget.html` paste-in version.
- `day-trading/` Day Trading Barometer (SPY, QQQ): `premarket.json` every 15 min 2:00-8:30 AM CT (frozen at the open); `putcall.json` with open interest each morning and SPY/QQQ ratios every 5 min in session; `pc_log.csv` and `oi_log.csv` daily logs; `index.html` the page. Workflow: `day-trading.yml`.
- `iv/` Implied Volatility Barometer (SPY, QQQ, IWM, TLT, GLD, XLF): `iv.json` every 15 min 3:00 AM-4:10 PM CT (premarket estimates before 8:45 AM, live option chains in session); `iv_close.json` and `iv_history.csv` the daily closing snapshot (builds IV history for IWM and XLF); `index.html` the page. Workflow: `iv.yml`, script `iv_barometer.py` in the model repo.
- Planned: `swing/`, `long-term/`.

Educational only. Not financial advice. Market data from Yahoo Finance and Cboe.
