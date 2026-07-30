# Architecture

```
trading_bot/
├── bot.py          ← Main bot logic & Telegram command handlers
├── data_feed.py    ← yfinance price data
├── pivots.py       ← Classic pivot-point calculations
├── chart.py        ← mplfinance chart generator
├── requirements.txt
└── .env.example
```

- **bot.py** wires up the Telegram command handlers (`/start`, `/chart`, `/pivots`, etc.) and the background alert loop, reading `TELEGRAM_BOT_TOKEN` from the environment.
- **data_feed.py** pulls OHLC price data (Yahoo Finance by default).
- **pivots.py** computes the classic pivot levels (PP, R1–R3, S1–S3) from the prior period's high/low/close.
- **chart.py** renders the candlestick chart with pivot levels overlaid, using mplfinance.

See [Setup](Setup) for configuration and [Commands](Commands) for the user-facing interface.
