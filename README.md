# AI-Powered Stock Market Summary Bot

An n8n automation that collects a configurable sample of NSE-listed stocks from Yahoo Finance, calculates daily percentage movers and sample-based sector proxies, asks OpenAI for neutral commentary, and sends a formatted report to Telegram.

> **Rebuild note:** This repository contains a newly recreated implementation based on the project description. It is not the recovered original workflow. Verify and test every node before describing it as production-ready.

## Workflow

1. Manual test trigger or weekday schedule (10:30 AM, Asia/Kolkata).
2. Build a configurable NSE watchlist.
3. Fetch 5-day daily price history from Yahoo Finance.
4. Calculate latest available close versus previous available close.
5. Rank the top five gainers and losers.
6. Calculate average percentage change for the selected sample stocks in each sector.
7. Request concise, neutral commentary from OpenAI.
8. Send the report to Telegram.

## Repository structure

```text
ai-stock-market-summary-bot/
├── workflow/
│   └── ai_stock_market_summary_bot.json
├── docs/
│   └── setup-guide.md
├── .gitignore
└── README.md
```

## Requirements

- An n8n instance (cloud or self-hosted)
- OpenAI API key with API access/billing enabled
- Telegram bot token and destination chat ID
- Internet access from n8n to Yahoo Finance, OpenAI, and Telegram

## Import the workflow

1. Download `workflow/ai_stock_market_summary_bot.json`.
2. In n8n, create a new workflow.
3. Open the workflow menu and choose **Import from File**.
4. Select the JSON file.
5. Keep the workflow inactive while configuring and testing.

## Configure API credentials

For a first local test, replace the two placeholders in the imported workflow UI only:

- In **Generate AI Market Commentary**, replace `REPLACE_WITH_OPENAI_API_KEY` in the Authorization header with your OpenAI API key.
- In **Send Telegram Market Update**, replace `REPLACE_WITH_TELEGRAM_BOT_TOKEN` in the URL with your Telegram bot token.
- In that same Telegram node, replace `REPLACE_WITH_TELEGRAM_CHAT_ID` in the JSON body with your chat ID.

**Never commit real API keys, bot tokens, chat IDs, or credential exports to a public repository.** After testing, restore placeholders in the exported copy before committing, or preferably move secrets into n8n Credentials and reference those credentials. Rotate any secret that was accidentally exposed.

## Test

1. Save the workflow.
2. Click **Execute Workflow** using the Manual Test Trigger.
3. Inspect the output of **Fetch Yahoo Finance Data** and **Calculate Movers & Sector Proxies**.
4. Check the OpenAI node response.
5. Confirm that the Telegram message arrives.
6. Only after successful testing, enable the schedule trigger/workflow.

## Schedule

The schedule is set to 10:30 AM Monday–Friday in `Asia/Kolkata`. Change the Schedule Trigger if you want a different time. This is a clock schedule, not an exchange-calendar check; holidays and special sessions are not automatically detected.

## Data and methodology limitations

- Yahoo Finance's chart endpoint is an unofficial data interface and may change, rate-limit, delay, or fail. It is not an exchange-certified feed.
- The watchlist is a small configurable sample, not the full NSE market. Add/remove symbols in **Build NSE Watchlist**.
- “Top gainers” and “top losers” mean the top/bottom performers within this configured sample only.
- Sector figures are averages of the selected sample stocks assigned to each sector. They are not official NSE sector indices or a comprehensive sector performance measure.
- The latest available daily candle may be from the prior trading session, depending on the time the workflow runs.
- The workflow does not currently fetch or calculate news sentiment. AI commentary is generated from the numerical snapshot only. Do not claim news-based sentiment analysis unless you add and test a news source and sentiment step.
- This is an educational automation, not investment advice.

## Suggested future improvements

- Add official/ licensed market data source and exchange holiday calendar.
- Add retry/error handling and a failure notification branch.
- Add more symbols and validate symbol mappings.
- Add a news API and a separately labeled sentiment-analysis step.
- Store daily snapshots in Google Sheets or a database.
- Add unit tests for percentage calculations and message formatting.

## License

Choose a license only if you are comfortable making the repository's code reusable by others.
