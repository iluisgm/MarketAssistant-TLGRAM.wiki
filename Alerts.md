# Alerts and scheduled messages

## Level alerts

After `/start`, the bot checks MES and MNQ every 20 seconds. When price comes within **0.5 points** of a classic pivot level (PP, R1 to R3, S1 to S3) or of VWAP, it sends a message to every subscribed chat. The same level doesn't alert twice in a row.

Alerts pause from midnight to 6:00 AM ET. `/stop` pauses them for one chat without stopping the bot.

## Scheduled messages (weekdays, Eastern Time)

- **7:00 AM:** pre-market report with index futures, market news, the day's high-impact USD events from Forex Factory, VIX and VXN, and the Fear and Greed index.
- **9:20 and 9:30 AM:** reminders before and at the open.
- **3:50 and 4:00 PM:** reminders before and at the close, with a session summary.
- **Before high-impact releases:** a reminder ahead of each event on the calendar.

Market data comes from Yahoo Finance and can lag by a few minutes. Treat alerts as a heads-up, not an execution signal.
