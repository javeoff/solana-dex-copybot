# Token filters

Control which tokens the bot will copy-trade based on on-chain metadata and market conditions.

Without filters, the bot mirrors every swap the target wallet makes — including tokens with no liquidity, unverified contracts, or characteristics associated with rugs. Filters let you apply criteria so that only trades matching your standards get copied.

## Open the filter menu

```text
/filters <tag>
```

Replace `<tag>` with the label you assigned to the target wallet. To view filters for `whale_alpha`:

```text
/filters whale_alpha
```

The bot shows the current filter state. All filters are off by default.

## Available filters

### Minimum market cap

Skip tokens with a market cap below a threshold at the time of the copy:

```text
Min market cap: 100000
```

Value is in USD. Tokens that have not yet accumulated this market cap when the target buys will be skipped.

### Minimum liquidity

Skip tokens with insufficient pool liquidity, which makes your copy trade more likely to suffer high slippage:

```text
Min liquidity: 10000
```

Value is in USD. Recommended: at least 10,000 USD for any non-memecoin strategy.

### Renounced only

Only copy tokens whose mint authority has been renounced (the creator can no longer mint new supply):

```text
Renounced: yes
```

This filter blocks a large class of rug-pull vectors. Enable it for strategies focused on slightly more established tokens. Turn it off if you are copying a wallet that operates primarily on new launches.

### Exclude Pump.fun

Skip all tokens that originated on the Pump.fun bonding curve:

```text
Exclude Pump.fun: yes
```

Pump.fun tokens are extremely high risk — high volatility, frequent rugs, and competitive sniping. Enable this filter if you want the bot to focus on tokens that have already graduated to standard DEX pools.

### Maximum copy per token

Cap the number of times the bot will copy a buy of the same token:

```text
Max copies per token: 1
```

Setting this to `1` means the bot copies only the first buy the target makes for any given token and ignores subsequent buys of the same token. This avoids averaging into a position the target is accumulating at multiple price levels without your explicit intent.

### Minimum target buy size

Only copy a trade if the target wallet spent at least a threshold amount. This filters out small test buys or dust transactions:

```text
Min target buy: 0.2
```

Value is in SOL. A target must spend at least this much for the bot to copy the trade.

### Token blacklist

Block specific tokens from ever being copied, regardless of other filters:

```text
/blacklist add <token_mint_address>
```

To view your blacklist:

```text
/blacklist list
```

To remove a token from the blacklist:

```text
/blacklist remove <token_mint_address>
```

## Combining filters

Filters are evaluated together with AND logic — a trade must pass all active filters to be copied. A useful starting configuration for a moderate-risk strategy:

```text
Min market cap: 50000
Min liquidity: 5000
Renounced: yes
Max copies per token: 1
Min target buy: 0.1
```

## Resetting filters

To clear all filters for a target wallet and return to unfiltered copying:

```text
/filters whale_alpha reset
```

## Notes on filter timing

Filters are evaluated at the moment the bot detects the target's transaction, not at the time of your execution. On a fast-moving token, market cap and liquidity can change significantly between the target's trade and yours. Use conservative thresholds and pair filters with [slippage settings](../reference/configuration.md) to protect against execution degradation.
