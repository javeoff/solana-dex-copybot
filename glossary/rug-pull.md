---
title: "What is a Rug Pull?"
description: "A rug pull is when a token's creator removes liquidity or mints unlimited tokens, causing the price to collapse. Learn how to identify and avoid them."
keywords: ["what is rug pull", "rug pull meaning", "rug pull solana", "crypto scam"]
date: 2026-05-28
---

# What is a Rug Pull?

A **rug pull** is a cryptocurrency scam where the token's creator or early investors abruptly remove all liquidity from a pool or mint unlimited tokens, causing the price to crash to zero. Investors are left holding worthless tokens.

The term comes from the phrase "pulling the rug out from under someone" — creators make off with funds while everyone else loses.

## How a rug pull works

1. **Creators launch a token** and add liquidity to a DEX pool (e.g., Raydium)
2. **Token price rises** as other traders buy, attracted by hype or marketing
3. **Creators remove liquidity** — they withdraw all SOL and tokens from the pool and leave with the proceeds
4. **Token price collapses** — no more liquidity in the pool, no one can sell
5. **Investors are left holding worthless tokens**

Example:
- Creators add 100 SOL + 100M tokens to Raydium
- Traders buy, price rises, market cap reaches $10M
- Creators remove liquidity (steal all 100 SOL + the remaining tokens)
- Pool is empty, traders cannot sell anymore
- Token price: $0

## Types of rug pulls

### Liquidity removal

Creators drain the liquidity pool entirely. Most common and immediate type.

### Unlimited minting

The token's smart contract allows the creator to mint unlimited tokens. They mint billions, dump them on the market, and the price crashes.

### Wallet transfer

The creator's wallet had no minting ability, but they hold a massive token balance. They dump it, collapsing the price.

## Red flags on Solana

### Mint authority not renounced

The creator can mint new tokens at any time. This is a major rug-pull vector. Check if the mint authority has been "renounced" (surrendered permanently).

```
Renounced: yes  = creator cannot mint more tokens (good)
Renounced: no   = creator can mint unlimited tokens (risky)
```

### Very low liquidity

A token with only $10,000 in liquidity can have a rug pull triggered by a single whale's sell. Higher liquidity ($100k+) makes rugs harder to execute.

### Concentrated token ownership

If 80% of the token supply is in the creator's or a small group of wallets, a rug pull is likely.

### Recent launch + immediate dumps

If a token launched 1 hour ago and already went 100x, the creator may be taking profits (rug pull).

### Unverified contract

If the smart contract is unverified (you cannot read the code), it might contain hidden minting or admin functions.

## How Solana DEX Copybot filters rug pulls

Token filters reduce (but do not eliminate) rug-pull exposure:

### Renouncement requirement

```
Renounced: yes
```

Only copy tokens whose mint authority has been renounced. This eliminates the "unlimited minting" rug-pull vector (but not liquidity removal).

### Minimum market cap

```
Min market cap: 50000 USD
```

Skip tokens with very low market cap. Requires some maturity and adoption, which reduces (but doesn't eliminate) rug risk.

### Minimum liquidity

```
Min liquidity: 5000 USD
```

Skip tokens with thin liquidity. A whale cannot rug a $100k-liquidity pool as easily as a $5k pool.

### Exclude Pump.fun

```
Exclude Pump.fun: yes
```

Pump.fun tokens are bonding curve launches, extremely high-risk category with frequent rugs.

## Can you avoid rug pulls entirely?

No. Even established tokens can be rugged:

- Tokens on Raydium with $1M+ liquidity have been rugged
- Tokens with renounced mint can still have liquidity removed
- Community-run projects can be abandoned or compromised

**Rug pulls are a token-level risk. No filter can detect them with certainty before they happen.**

## Best practices

1. **Use token filters** — renouncement, minimum market cap, minimum liquidity
2. **Avoid brand-new tokens** — wait 1–7 days for a token to mature
3. **Copy wallets with proven track records** — if a smart wallet copies a token, it may have done more due diligence
4. **Accept losses gracefully** — even with filters, some rugs will slip through. Limit your exposure per trade
5. **Diversify targets** — don't put all capital behind one wallet's strategy

## Related terms

- **Mint authority:** the ability to create new tokens; usually held by the creator
- **Renouncement:** permanently surrendering the mint authority
- **Liquidity:** the amount of tokens available in a trading pool
- **MEV:** profit extracted by reordering transactions; related to sandwich attacks, not rugs

## Recovery

If you bought a rugged token:

1. You cannot recover the token (it is worthless)
2. You may be able to recover a small amount if liquidity was only partially removed, but this is rare
3. Focus on risk management to avoid large losses in the future

The best protection is avoiding rugs in the first place through token filters and target wallet selection.
