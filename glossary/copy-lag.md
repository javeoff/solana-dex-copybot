---
title: "What is Copy Lag?"
description: "Copy lag is the price difference between a target wallet's trade and your copy trade execution. Understand why it happens and how to manage it."
keywords: ["what is copy lag", "copy lag meaning", "copy trading delay"]
date: 2026-05-28
---

# What is Copy Lag?

**Copy lag** is the price difference between the time a target wallet executes a trade and the time your copy trade fills. Because your transaction executes after the target's, you will always pay a slightly worse price (or receive less profit on sells).

## Example

Target wallet buys at $10:
- Token price: $10.00
- Target buys: 1 SOL for 100 tokens

Your copy executes 500 milliseconds later:
- Token price: $10.50 (other buyers moved the market up)
- You buy: 1 SOL for 95 tokens instead of 100

The 5-token difference is your copy lag cost.

## Why copy lag exists

Copy lag is structural and unavoidable. The reasons:

1. **Time delay** — your bot must detect the target's transaction, decode it, evaluate filters, fetch a price quote, build a transaction, and submit it. This takes 200–800ms.
2. **Price movement** — during that window, other traders move the token price.
3. **Network congestion** — if Solana is busy, your transaction waits in a queue. Traders with higher priority fees jump ahead.
4. **Competitive pressure** — if multiple copy-trading bots watch the same wallet, they all submit transactions simultaneously. Network picks the ones with highest fees first.

## How to measure copy lag

Compare your executed fills to the target wallet's original price:

- Target wallet bought at: $10.00
- You bought at: $10.25
- Copy lag cost: 2.5%

Over 20 trades, if your average copy lag is 2%, that is 2% of your trading capital lost to timing.

## Managing copy lag

### 1. Accept it

Copy lag is not a bot failure. It is a feature of all copy-trading systems on any blockchain. Don't try to eliminate it; plan for it.

### 2. Set realistic slippage tolerance

If average copy lag is 2–3%, set slippage tolerance to 5–8% to account for it:

```
Slippage tolerance: 5%
```

Too tight (1–2%), and many trades fail to execute. Too loose (15%+), and you accept very poor fills.

### 3. Avoid ultra-fast sniping wallets

If a target wallet buys tokens within 5 seconds of launch, copy lag will be severe (10–50% worse price than target). Copy lag compounds with the token's volatility on new launch.

Prefer wallets with 10–60 second delay between target buys and network propagation.

### 4. Use Jito bundles

Solana DEX Copybot submits via Jito bundles when available. Bundles reduce the mempool visibility window, shortening the execution queue and reducing copy lag slightly.

### 5. Increase priority fees during congestion

Higher priority fees push your transaction into the next block faster, reducing the time window for copy lag to accumulate.

## Related terms

- **Slippage:** the difference between quoted price and actual fill price
- **MEV:** profit extracted by reordering transactions; a major source of copy lag on high-volume tokens
- **Priority fee:** payment to validators to include your transaction faster
- **Copy trading:** mirroring trades from a target wallet automatically

## Is there a solution?

No perfect solution exists. MEV-resistant chains (like some Sequencer-ordered systems) can reduce but not eliminate copy lag. On Solana:

- Faster RPC nodes reduce detection latency (marginal improvement)
- Jito bundles reduce mempool exposure (modest improvement)
- Higher priority fees get you in faster blocks (helps but costs money)
- Avoiding ultra-volatile tokens avoids worst-case scenarios

**Plan for 2–5% copy lag on stable token positions and accept 8–15% on volatile tokens.**
