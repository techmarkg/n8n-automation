# 01 - Daily Briefing

![Workflow canvas](screenshots/workflow.png)

Sends a daily weather summary to Telegram at 7:00 AM.

## Services used
- n8n (self-hosted, Docker)
- Open-Meteo API (free, no key)
- Telegram Bot API

## Workflow
Schedule Trigger -> HTTP Request -> Edit Fields -> Telegram

## Setup
1. Create a bot with @BotFather and copy the token.
2. Message your bot, then get your chat ID from the getUpdates endpoint.
3. In n8n, import `workflow.json`.
4. Create a Telegram credential with your token and set your chat ID.
5. Update the latitude, longitude, and timezone in the HTTP Request URL.
6. Publish the workflow.

## What I learned
- How triggers, items, and expressions work in n8n
- How to read API JSON and use array values like [0]
- How to connect a Telegram bot to a workflow