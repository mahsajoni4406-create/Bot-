# Gemini Hinglish Telegram Bot

## Files

- bot.py — main bot
- requirements.txt — Python dependencies
- render.yaml — Render Web Service configuration
- .env.example — example environment variables

## Render setup

1. Create a Render Web Service from this project.
2. Build Command:
   pip install -r requirements.txt
3. Start Command:
   python bot.py
4. Add these Environment Variables:
   BOT_TOKEN = 8751509620:AAHvRDC6TLFh6c_xWiNufCvZbtKVx1XhzVI
   GEMINI_API_KEY = AQ.Ab8RN6JihomLRRNOKTuZ9vmnhkpAB0P9pIGAz-MKqWbgAIftRA
5. Keep the service at 1 instance.
6. Deploy.

This version uses Telegram Webhooks rather than getUpdates polling, which avoids the common 409 Conflict caused by multiple polling instances.

## Important

Do not put real API keys or Telegram tokens into GitHub.
Do not paste your tokens into chat.

If an old version of the same bot is running elsewhere, stop it before testing the new deployment.

## Commands

/start
/help
/reset
