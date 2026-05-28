---
title: "MEV and Sandwich Attacks on Solana: What You Need to Know"
description: "Understand MEV, sandwich attacks, and how Jito bundles and priority fees protect your copy trades."
keywords: ["mev solana", "sandwich attack", "jito bundles", "mev protection"]
date: 2026-05-28
---

# MEV and Sandwich Attacks on Solana: What You Need to Know

MEV (Maximal Extractable Value) is profit extracted by reordering, inserting, or censoring transactions in the blockchain. On Solana, the most common attack is a sandwich attack. Understanding it helps you protect your capital.

## What is MEV?

MEV is the extra profit available to miners or validators by changing the order of transactions in a block. Solana validators can reorder transactions, so MEV attacks are possible.

Example:
- You submit a transaction to buy 100 tokens at $10
- An attacker sees your transaction in the mempool
- The attacker submits their own transaction *before* yours, buying tokens too (pushing the price up)
- Your transaction executes at $10.50 instead of $10
- The attacker's transaction executes *after* yours, selling at the inflated price
- The attacker pockets the $50 difference

This is called a **sandwich attack** — your transaction is sandwiched between the attacker's buy and sell.

## How sandwich attacks work on Solana

Solana processes transactions in parallel, but validators still see the mempool. When you submit a transaction:

1. It enters the mempool (visible to all validators and attackers)
2. Validators collect pending transactions
3. Validators order transactions (often by priority fee, but not always)
4. Validators include transactions in a block

An attacker monitoring the mempool can:
- See your buy transaction
- Submit their own buy *before* yours with a higher priority fee
- Their transaction gets included first, pushing the price up
- Your transaction executes at a worse price
- Attacker sells, profiting from the price movement you caused

## Impact on copy trading

Copy traders are particularly vulnerable because:

1. **Mempool visibility:** your copy trade is visible in the mempool, advertising your intent
2. **Predictable size:** attackers know the likely size of your trade (based on your target wallet's trade)
3. **Latency lag:** your transaction executes after the target's, so there's a window for front-running

If you copy a wallet that triggers large price movements, attackers can extract significant MEV from your trades.

## Protection mechanisms

### Jito bundles

Solana DEX Copybot uses **Jito bundles** when available. A Jito bundle is a way to submit multiple transactions as an atomic unit that the Jito validator will include together. The key benefit: your transaction is not visible in the public mempool until it is confirmed.

This makes sandwich attacks much harder because the attacker cannot see your transaction in advance.

**Limitation:** Jito bundles are available only when Jito validators are producing blocks. On other validators, bundles are not possible. Typical coverage: ~30–40% of Solana blocks in high-traffic periods.

### Priority fees

A higher priority fee increases the chance your transaction is included quickly, reducing the window for attacks.

- **Low priority fee:** slow inclusion, more time for attacks
- **High priority fee:** fast inclusion, less attack window

**Tradeoff:** higher fees cost money, especially on active days. Balance speed with cost.

### MEV-aware routing

Some DEXs (e.g., Jupiter Aggregator) try to minimize MEV exposure by routing through pools that are less likely to be sandwich-attacked.

Solana DEX Copybot uses Jupiter for multi-pool routing, which provides some MEV protection by default.

## What you cannot avoid

**Private mempool transactions:** even with Jito bundles, if an attacker has access to the validator's private mempool or runs a custom validator, they might still see your transaction before inclusion.

**Atomic transaction decomposition:** some MEV attacks can decompose your transaction into multiple steps and reorder them. Bundles protect against this, but not 100%.

## Best practices to minimize MEV

### 1. Accept reasonable slippage

Set slippage tolerance high enough (5–10%) to absorb MEV impact. Trades with tight slippage (1–2%) are more likely to fail, forcing retries and further delays.

### 2. Avoid ultra-volatile tokens

If you copy a wallet that snipes new launches within seconds of going live, MEV impact is highest. These tokens move 50%+ in the first block. Accept that sandwich attacks are inevitable on ultra-new tokens.

### 3. Use auto priority-fee mode

Let the bot estimate the right priority fee for current network conditions. Manual fixed fees may be too low during congestion or too high during calm periods.

### 4. Monitor trade frequency

If a target wallet makes more than 20 trades per day, you will see MEV impact accumulate. Consider limiting daily trade count to reduce exposure.

### 5. Pair with token filters

Use minimum liquidity filters (5,000+ USD) to avoid ultra-thin pools where MEV impact is percentage-wise larger.

## Example: MEV impact calculation

Assume you copy a wallet buying 1 SOL of a token at $10 per unit.

- **Without MEV:** you buy 100 tokens at $10 = 1,000 USDC spend
- **With MEV (2% front-run sandwich):** you buy 100 tokens at $10.20 = 1,020 USDC spend
- **Cost: 20 USDC + priority fee**

On a single trade, MEV cost seems small. Over 100 trades, if MEV averages 2% per trade, that is 2% of your total trading volume lost to MEV.

## Is MEV avoidable?

No, not completely. MEV is an inherent feature of any blockchain where validators can see and reorder transactions.

What you can do:
- Use Jito bundles to make attacks harder
- Set appropriate slippage tolerance
- Avoid ultra-volatile tokens where MEV % impact is highest
- Accept MEV as a cost of trading on Solana (1–3% is typical)

## Next steps

- Review your [slippage tolerance settings](https://github.com/javeoff/solana-dex-copybot/tree/main/docs/guides)
- Configure Jito bundle integration (if supported by your copy-trading bot)
- Avoid copying wallets that snipe new token launches within the first 5 seconds — copy lag + MEV make replication unreliable
- [Learn about copy trading mechanics](./how-copy-trading-works.md) to understand the full execution flow
