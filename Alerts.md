# Real-Time Alerts

Once `/start` is called, the bot monitors prices **every 20 seconds**.

When price comes within **0.5 points** of any pivot level (PP, R1–R3, S1–S3), it sends an automatic Telegram message to the chat.

Use `/stop` to pause alerts for that chat without stopping the bot itself.
