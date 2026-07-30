# Setup

## 1. Clone & install

```bash
pip install -r requirements.txt
```

## 2. Create your Telegram bot

1. Open Telegram → search **@BotFather**
2. Send `/newbot` → follow the steps → copy the **token**

## 3. Configure

```bash
cp .env.example .env
# Edit .env and paste your token
```

`.env.example` expects:

```
TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
TRADOVATE_USER=your_tradovate_username
TRADOVATE_PASS=your_tradovate_password
```

## 4. Run

```bash
export TELEGRAM_BOT_TOKEN="your_token_here"
python bot.py
```

## Notes

- Uses **Yahoo Finance** by default (free, no API key needed)
- Futures data may have a slight delay (~15 min outside RTH)
- For live RTH data, consider upgrading to the **Tradovate API** or **Rithmic**
- Run 24/7 on a VPS (DigitalOcean, AWS EC2, etc.) for continuous monitoring

Never commit your `.env`, `chat_ids.json`, or any file containing a real token/password — they're excluded via `.gitignore` for a reason.
