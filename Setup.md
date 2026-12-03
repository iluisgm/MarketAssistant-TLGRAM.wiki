# Setup

## 1. Install

```bash
git clone https://github.com/iluisgm/MarketAssistant-TLGRAM.git
cd MarketAssistant-TLGRAM
pip install -r requirements.txt
```

## 2. Create your Telegram bot

1. In Telegram, open [@BotFather](https://t.me/BotFather).
2. Send `/newbot`, follow the steps, and copy the token.

## 3. Configure

```bash
cp .env.example .env
```

Paste the token into `TELEGRAM_BOT_TOKEN`. That's the only value the bot uses today; the Tradovate lines in `.env.example` are placeholders for a possible live data feed and can stay as they are.

## 4. Run

```bash
python bot.py
```

Then send `/start` to your bot from the chat that should get alerts.

## Notes

- Data comes from Yahoo Finance: free, no key, but it can lag by a few minutes.
- The bot only works while it's running, so keep it on a machine that stays on.
- Never commit `.env` or `chat_ids.json`. Both are in `.gitignore`.
