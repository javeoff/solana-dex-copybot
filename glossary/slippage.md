---
title: "What is Slippage?"
description: "Slippage is the difference between the quoted price and the actual execution price on a trade. Learn why it happens and how to control it."
keywords: ["what is slippage", "slippage meaning", "slippage tolerance", "price slippage"]
date: 2026-05-28
---

# What is Slippage?

**Slippage** is the difference between the price you expect (quoted price) and the price you actually get (execution price). It happens because token prices move between the moment you request a price and the moment your transaction confirms.

## Example

You submit a buy order:
- Quoted price: 1 SOL = 100 tokens
- Expected cost: 1 SOL for 100 tokens

By the time your transaction confirms, the price has moved:
- Execution price: 1 SOL = 95 tokens
- Actual cost: 1 SOL for only 95 tokens

You paid 1 SOL but got 5 fewer tokens. The 5% gap is your slippage.

## Why slippage happens

1. **Time delay** — between quoting and execution, the token's price changes
2. **Price impact** — your transaction moves the market (you are buying, so price goes up)
3. **Network congestion** — if Solana is busy, your transaction waits in the mempool, and prices shift while you wait
4. **Large order size** — bigger trades have larger price impact on thin liquidity pools

## Slippage is different from copy lag

- **Slippage:** quote-to-execution price difference on a single trade
- **Copy lag:** price difference between target wallet's execution and your execution

They are related but distinct. Copy lag is a structural delay in copy trading; slippage is a price-movement issue on any trade, including manual trades.

## How to calculate slippage percentage

```
Slippage % = (Quoted Tokens - Actual Tokens) / Quoted Tokens × 100
```

Example:
- Quoted: 100 tokens
- Actual: 95 tokens
- Slippage: (100 - 95) / 100 × 100 = 5%

## Slippage on different liquidity levels

| Pool Liquidity | Typical Slippage | Trade Size Sensitivity |
|---|---|---|
| High (>$1M) | 0.1–0.5% | Small (orders < $10k) |
| Medium ($100k–$1M) | 0.5–3% | Medium (orders $1–10k) |
| Low ($10–100k) | 3–15% | High (any order is significant) |
| Ultra-thin (<$10k) | >15% | Extremely high |

## Setting slippage tolerance

Configure maximum acceptable slippage before execution:

```
Slippage tolerance: 5%
```

If actual slippage exceeds 5%, the transaction is cancelled. You lose the priority fee but not the principal.

### Choosing the right tolerance

**1–2% slippage:**
- Best for: stable tokens, high-liquidity pools
- Risk: many trades fail because market moves more than 2%
- Cost: high transaction fee waste from failed attempts

**3–5% slippage:**
- Best for: mid-cap tokens, established pools
- Risk: reasonable balance between fill rate and price quality
- Cost: moderate, acceptable for most copy trading

**8–10% slippage:**
- Best for: volatile tokens, new launches, thin pools
- Risk: you accept poor entry prices but trades almost always fill
- Cost: low (fewer failed transactions) but you get worse prices

**>15% slippage:**
- Best for: emergency trades only; indicates liquidity crisis
- Risk: very high price impact; typically only on rug-pull tokens

### Best practice

For Solana DEX Copybot copy trading:

- **Stable/established tokens:** 2–3% tolerance
- **Mid-cap tokens:** 5% tolerance (recommended default)
- **Volatile/new tokens:** 8–10% tolerance
- **Sniping/ultra-new:** 15% (but expect poor fills)

## How to reduce slippage

1. **Use higher liquidity pools** — trade on pairs with $1M+ liquidity, not $10k pools
2. **Increase block space** — higher priority fees get you into a faster block (smaller time delay)
3. **Trade smaller sizes** — your order has less price impact on thin pools
4. **Avoid peak congestion** — trade during calmer network periods if possible
5. **Use aggregated routing** — Jupiter Aggregator splits large orders across multiple pools, reducing per-pool impact

## Related terms

- **Copy lag:** the delay between target wallet execution and your copy execution
- **MEV:** profit extracted by reordering transactions; a major source of slippage on high-volume tokens
- **Price impact:** the amount a trade moves the token price
- **Liquidity:** the total value of tokens available in a pool

## Can slippage be zero?

No. Any transaction moves the market slightly. Even on the highest-liquidity pools, slippage is typically 0.1–0.5%. On Solana, you should expect:

- Stable tokens: 0.1–1% slippage
- Mid-cap tokens: 1–5% slippage
- Volatile tokens: 5–20% slippage

Plan your trades with slippage in mind.
