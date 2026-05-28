# Solana DEX Copybot

Automatically mirror trades from profitable Solana wallets — without writing code or monitoring charts.

Solana DEX Copybot is a Telegram-native copy-trading bot that watches on-chain activity from wallets you choose, then executes the same swaps in your own wallet in real time. When a tracked wallet buys a token on Raydium, Orca, Jupiter, or Pump.fun, your wallet buys it too — proportionally, instantly, and with the risk controls you configured.

## Who this is for

You want the return profile of a skilled Solana trader without spending hours in front of a terminal. You may be:

- A crypto investor who has found wallets with strong track records and wants to follow them systematically
- An active trader who wants to run copy strategies in parallel with manual trading
- A team managing multiple wallets and automating allocation across tracked targets

## What the bot does

**Copy trades from smart wallets.** You provide one or more target wallet addresses. The bot monitors every on-chain swap those wallets execute and mirrors each one in your wallet within the same block window, using Jito bundles for MEV-protected execution.

**Filter before you copy.** Not every trade from a smart wallet is one you want. Configure minimum buy size, market cap floor, liquidity thresholds, token renouncement requirements, and token blacklists so the bot only copies trades that match your criteria.

**Manage risk per target.** Each tracked wallet gets its own allocation: a fixed SOL amount per trade or a percentage of what the target wallet spent. Set daily loss limits and max-per-trade caps so a single bad trade cannot blow your position.

**Control from Telegram.** No web app to log into. Add a wallet, pause a copy target, or close all positions with a single message in the bot.

## Key concepts

| Term | What it means |
|---|---|
| Target wallet | The on-chain address whose trades you follow |
| Copy allocation | How much SOL to spend per copied trade |
| Slippage tolerance | Maximum acceptable price deviation on execution |
| Priority fee | Additional fee to get your transaction included faster on Solana |
| MEV protection | Routing that reduces exposure to sandwich attacks |
| Token filter | Rule that blocks or allows tokens based on on-chain metadata |

## Supported DEXs

<!-- TODO: confirm exact list when product is built -->
- Raydium (AMM v4 and CLMM)
- Orca (Whirlpools)
- Jupiter (aggregated routes)
- Pump.fun (bonding curve and migration)
- Meteora

## Documentation map

- [Quick start](./quick-start.md) — be copying trades in under 10 minutes
- [Getting started](./getting-started/) — wallet setup, bot connection, first copy trade
- [Guides](./guides/) — copy strategy configuration, filters, risk controls, multi-wallet
- [Concepts](./concepts/) — how copy trading works on Solana, MEV protection, wallet scoring
- [Reference](./reference/) — command reference and configuration parameters
- [FAQ](./faq.md) — common questions and troubleshooting
