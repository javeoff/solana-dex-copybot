# Getting started

This section walks you through everything you need before your first copy trade executes.

## What you will set up

1. **Your trading wallet** — the in-bot Solana wallet that executes copied trades
2. **Bot connection** — linking the bot to Telegram and verifying it is live
3. **Your first copy target** — adding and configuring a wallet to follow

## Order of steps

| Step | Page | Time |
|---|---|---|
| Create or import your trading wallet | [Wallet setup](./wallet-setup.md) | 3 min |
| Connect the bot and verify it is running | [Bot connection](./bot-connection.md) | 2 min |
| Add your first target wallet | [First copy trade](./first-copy-trade.md) | 5 min |

Once you complete these steps you are ready to explore the [guides](../guides/) for advanced configuration.

## A note on security

The bot uses a non-custodial wallet architecture. Your private key is encrypted and stored only on your device or the bot's secure enclave — it is never transmitted in plain text. <!-- TODO: confirm key storage architecture when product is built -->

Always:
- Use a dedicated trading wallet, not your main holdings wallet
- Never share your private key or seed phrase with anyone, including support staff
- Start with a small SOL balance while you test your settings
