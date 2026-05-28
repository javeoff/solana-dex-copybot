# FAQ

## Setup

**Do I need to connect a Phantom or Solflare wallet?**

No. The bot creates its own Solana wallet for you on first start. You send SOL to that address to fund trades. You can export the private key and import it into any Solana wallet at any time.

**Is it safe to give the bot my private key?**

You do not need to provide a private key — the bot generates a new wallet. If you choose to import an existing key, use a dedicated wallet with only the funds you intend to trade. Never import your main holdings wallet.

**What is the minimum SOL required to start?**

There is no hard minimum, but you need enough to cover at least one trade plus priority fees. A practical starting balance is 0.5–1 SOL. At lower balances, priority fees can consume a significant fraction of your capital.

---

## Copy trading

**How long after the target wallet trades does my trade execute?**

Typically 200–800 milliseconds under normal Solana network conditions. This varies with network congestion and RPC node latency. See [how copy trading works](./concepts/how-copy-trading-works.md) for details.

**Will I always get the same price as the target wallet?**

No. Your transaction executes after the target's, so the price will have moved — usually slightly worse for you. This is normal. Use slippage settings to control how much worse is acceptable, and avoid copying wallets that trade ultra-new launches where the price impact is steepest.

**Can I copy a wallet that uses a custom Solana program?**

No. The bot only copies standard DEX swaps on supported protocols (Raydium, Orca, Jupiter, Pump.fun, Meteora). Custom program interactions are not parsed or copied. This is a safety constraint — custom programs can be engineered to generate fake swap signals that exploit copy trading systems.

**What happens if my trading wallet runs out of SOL mid-trade?**

The transaction fails and the bot sends you a low-balance alert. The target's trade is not retroactively copied. You receive a notification to fund your wallet.

**Can I copy a wallet's sell trades but not its buys?**

Not directly — the bot expects you to copy the full cycle of a target. If you want to manage entries manually, you can copy a wallet's buys and set `copy-sells: no`, then exit positions yourself. <!-- TODO: confirm if selective copy mode is available when product is built -->

---

## Fees

**What fees does the bot charge?**

<!-- TODO: confirm fee structure when product is built -->
The bot charges a percentage fee on profitable trades. Standard DEX protocol fees (Raydium, Orca, etc.) apply on top of this.

**What are priority fees?**

Priority fees are payments to Solana validators to include your transaction sooner. They are separate from the bot's fees. In `auto` mode the bot estimates the right priority fee for current network conditions.

---

## Risk and security

**Can I lose more than I put in?**

No. The bot only spends SOL from your trading wallet balance. It cannot borrow, leverage, or spend funds you have not deposited. Your maximum loss is your wallet balance.

**What is a rug pull and does the bot protect against it?**

A rug pull is when a token's creator drains liquidity, sending the token price to zero. The bot does not prevent rugs — no tool can detect one with certainty before it happens. Token filters (renounced mint, minimum liquidity) reduce exposure to high-risk tokens but do not eliminate it.

**Can someone else access my trading wallet through the bot?**

The bot requires no personal identity. Access is through your Telegram account. Protect your Telegram account with two-factor authentication. If you believe your Telegram account is compromised, export your trading wallet private key immediately and move funds to a new wallet.

---

## Troubleshooting

**My copy trades are failing with "slippage exceeded"**

The token price moved more than your slippage tolerance between the quote and execution. Options: increase your slippage tolerance for this target, or stop copying this target if the token is too volatile for reliable execution.

**The bot is not detecting trades from my target wallet**

Check `/status` to confirm the bot is connected. If connected, the target wallet may not have traded since you added it. Verify the wallet address on Solscan to confirm it is active. If trades are visible on Solscan but the bot is not detecting them, contact support. <!-- TODO: add support contact when available -->

**I see "RPC timeout" errors frequently**

RPC node availability varies. In `auto` priority fee mode, the bot selects from multiple RPC endpoints. If timeouts persist, the Solana network may be under heavy load — reduce trade frequency or wait for congestion to clear.

**My position shows a token I did not intentionally buy**

This is a copy trade from an active target. Check `/dashboard` to see which target copied that trade. If you want to exit the position, use `/sell <token> all`.
