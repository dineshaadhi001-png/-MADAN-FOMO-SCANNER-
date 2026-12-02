MADAN FOMO SCANNER — iPhone/GitHub edition

WHAT IT DOES
- Scans recent DexScreener token profiles and boosts for Solana token addresses.
- Applies a simple liquidity/volume/transaction/price-change screen.
- Sends Telegram signal alerts when a pair passes the threshold.
- Signal-only: it does not connect to FOMO, a wallet, or place trades.

IMPORTANT RISKS
- This is an experimental scanner, not financial advice or a rug-pull detector.
- Token boosts may be paid promotions. Scores are only basic filters.
- Verify contract address, liquidity locks, holders, mint/freeze authority and risks independently.
- GitHub Actions schedules can be delayed and are not guaranteed to run exactly every 15 minutes.
- This version does not maintain a persistent paper-trading balance or model fees/slippage.
- Never put your Telegram bot token in source code or send it to anyone.

SETUP
1. Upload the files and folders from this ZIP to the root of your GitHub repository.
2. In GitHub repository: Settings > Secrets and variables > Actions > New repository secret.
3. Add TELEGRAM_BOT_TOKEN and TELEGRAM_CHAT_ID as separate secrets.
4. Open Actions > MADAN FOMO Scanner > Run workflow to test.
5. Scheduled scans are configured every 15 minutes (GitHub may delay scheduled runs).

Telegram:
- Create a bot with https://t.me/BotFather
- Keep the token private.
- To find your chat ID, message your bot and use a trusted Telegram bot/API method; never share your token in chat.

Free hosting note:
GitHub Actions free usage is subject to GitHub account limits and policies.
