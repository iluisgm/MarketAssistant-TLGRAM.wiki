# Architecture

```
bot.py        commands, alert loop, scheduled messages
data_feed.py  price bars from Yahoo Finance (yfinance), each fetch with a 30 s timeout
pivots.py     classic pivots, prior-day open/high/low/close, Fibonacci extensions
chart.py      candlestick charts with every level drawn, using mplfinance
premarket.py  news, Forex Factory calendar, VIX/VXN, Fear and Greed
test_close.py sends the 4 PM close summary once, for testing
```

- **bot.py** registers the Telegram commands (see [Commands](Commands)) and runs the background loops for level alerts, the pre-market report, bell reminders and event reminders. It reads `TELEGRAM_BOT_TOKEN` from `.env`.
- **Subscribers** are saved to `chat_ids.json` when a chat sends `/start`. That file and `.env` are in `.gitignore`.
- **pivots.py** works from the prior day's numbers: PP = (H + L + C) / 3, then R1 to R3 and S1 to S3 from it.

See [Setup](Setup) to run it.
