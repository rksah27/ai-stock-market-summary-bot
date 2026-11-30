# Setup guide

## 1. Create Telegram bot
1. Open Telegram and message `@BotFather`.
2. Use `/newbot` and follow the prompts.
3. Copy the bot token privately.
4. Open your bot chat and press Start.
5. Obtain your chat ID using a trusted method. Keep both values private.

## 2. Get OpenAI API access
1. Create or open your OpenAI API platform account.
2. Create an API key.
3. Keep the key private; ChatGPT subscription and API billing are separate.

## 3. Import and configure n8n workflow
Follow the import and credential steps in the repository README. Do not paste real credentials into a public workflow JSON file.

## 4. First run
Use the Manual Test Trigger. If the Yahoo request fails, inspect its HTTP status and response. Yahoo's chart endpoint is unofficial and can change or rate-limit requests.

## 5. Validate the calculations
For each returned symbol, the workflow uses the two latest available non-null daily close values:
percentage change = ((latest close - previous close) / previous close) * 100.

The selected stock list and sector mapping are examples. Verify symbols and mappings before relying on the output.
