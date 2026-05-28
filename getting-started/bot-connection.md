# Bot connection

Verify that the bot is active and connected to the Solana network before you start copying trades.

## Find the bot on Telegram

Search Telegram for **@SolanaDEXCopybot** or use the direct link from the project site. <!-- TODO: confirm bot handle and link when product is built -->

Make sure you are talking to the official bot — check the verified checkmark and the exact username. Scam bots with similar names exist. When in doubt, use only the link published on the official site.

## Send /start

Sending `/start` initializes your account. You receive:

- Your trading wallet address
- A summary of your current settings (all defaults on first run)
- A link to this documentation

## Check bot status

```text
/status
```

The bot responds with its current connection state:

```text
Status: Online
Network: Solana mainnet-beta
RPC: Connected (latency: 42ms)
Monitored wallets: 0
Pending transactions: 0
```

If the bot reports `Offline` or `RPC: Disconnected`, wait a few minutes and try again. Solana RPC nodes occasionally rotate. <!-- TODO: add escalation path when product support channels are known -->

## Enable advanced mode

Some configuration options are hidden by default. Enable advanced mode to access token filters, duplicate buy controls, and retry settings:

```text
/advanced on
```

You can turn it off at any time to return to the simplified interface:

```text
/advanced off
```

## Notifications

The bot sends you a Telegram message for every:
- Detected trade from a target wallet
- Copy-trade execution (success or failure)
- Daily summary of copied trades and P&L
- System alerts (connectivity issues, low balance warnings)

To adjust notification verbosity: <!-- TODO: confirm notification settings commands when product is built -->

```text
/notifications
```

## Next step

With the bot confirmed online, proceed to [First copy trade](./first-copy-trade.md) to add your first target wallet.
