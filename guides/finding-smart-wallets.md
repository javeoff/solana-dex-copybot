# Finding smart wallets to copy

Identify wallets with a genuine edge before you commit capital to copying them.

"Smart wallet" is a shorthand for a Solana address whose historical trades show consistent profitability. Finding them requires on-chain analysis, not just social signals.

## What to look for in a target wallet

A strong candidate wallet typically shows:

- **Positive realized PnL over 30+ days** — unrealized gains are easy to manufacture by holding; realized gains require actual exits
- **Win rate above 50%** — the wallet closes more winning positions than losing ones
- **Reasonable trade frequency** — 2–20 trades per day is a workable range for copy trading; higher frequency increases the risk of missed or delayed copies
- **Consistent behavior** — the wallet uses a recognizable strategy rather than random token speculation
- **Sells positions** — a wallet that only buys and never sells may be accumulating or may be a test account; you want to copy a complete trading cycle

## Tools for wallet analysis

### Birdeye

Birdeye provides deep on-chain analytics for Solana wallets, including realized PnL, token history, and trade frequency. Search any wallet address at [birdeye.so](https://birdeye.so) to see its historical activity.

### GMGN

GMGN combines wallet tracking with smart-money labeling. It surfaces wallets with high win rates and lets you filter by strategy type and performance period.

### Solscan

For a raw transaction view without analytics, [solscan.io](https://solscan.io) shows every swap a wallet has made. Useful for verifying that a wallet's activity matches what analytics tools report.

## Red flags

Avoid copying wallets that show:

- **Sudden large unrealized gains with no sells** — likely holding illiquid tokens at inflated prices
- **Trades only on brand-new tokens within seconds of launch** — this is sniping. Copy trading cannot reliably replicate sub-second execution. The bot will copy these trades with significant delay, usually at much worse prices
- **Irregular activity** — months of inactivity followed by a burst of trades may indicate the wallet was sold or taken over
- **Buying tokens they are likely affiliated with** — if the wallet consistently buys tokens just before large volume spikes from other wallets, it may be an insider account. These strategies do not replicate reliably

## Validate before you scale

Before increasing allocation on a target wallet:

1. Copy it at a small fixed amount (0.05 SOL) for at least 7 days
2. Compare your executed fills to the target's original trades — note price divergence and slippage
3. Check whether your win rate matches the target's historical win rate
4. Only increase allocation if the strategy replicates well at small size

## Community sources

Traders often share wallet addresses in Telegram groups and Discord servers focused on Solana on-chain trading. Treat these as leads to research, not endorsements. Anyone publishing a wallet publicly may be doing so after the edge has already eroded.

## Maintaining a watchlist

You can add wallets to a watchlist without actively copying them. This lets you monitor behavior over time before committing:

```text
/watch <wallet_address> <tag>
```

The bot tracks the wallet and sends you alerts when it trades, but does not execute any copies. When you are ready to go live:

```text
/copytrade <wallet_address>
```

<!-- TODO: confirm /watch command availability when product is built -->
