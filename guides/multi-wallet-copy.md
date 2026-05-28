# Multi-wallet copy trading

Track and copy multiple target wallets simultaneously, each with independent settings.

## Why copy multiple wallets

Diversifying across several target wallets reduces reliance on a single trader's decisions. If one wallet has a losing streak, other targets may offset it. You can also run different strategies in parallel — one target for established tokens, another for new launches.

## Add a second target wallet

The process is identical to your first copy trade:

```text
/copytrade <wallet_address>
```

Each target wallet gets its own tag, allocation, filters, and risk settings. There is no shared state between targets. <!-- TODO: confirm maximum concurrent copy targets when product is built -->

## View all active targets

```text
/dashboard
```

The dashboard lists every active target with a summary row:

```text
Tag           Wallet       Status   Trades  PnL (SOL)
whale_alpha   AbCd...1234  Active   12      +0.42
dex_top       EfGh...5678  Active   3       -0.08
test_wallet   IjKl...9012  Paused   0       0.00
```

## Copy the settings from one target to another

When you find configuration that works well for one wallet, apply it as a starting point for a new target:

```text
/copytrade <new_wallet> --clone whale_alpha
```

This duplicates all settings from `whale_alpha` to the new target. Adjust as needed for the new wallet's trading style. <!-- TODO: confirm --clone flag syntax when product is built -->

## Manage allocation across targets

Your trading wallet balance is shared across all active targets. If multiple targets fire trades at the same time, the bot queues them in order of detection and submits sequentially. This means:

- Your balance needs to cover the sum of maximum allocations across all active targets
- Simultaneous trades from different targets do not fail silently — you receive a notification if a trade is skipped due to insufficient balance

A practical rule: hold at least `number_of_targets × max_buy_per_trade × 5` SOL in your trading wallet to handle bursts of simultaneous activity.

## Pause and resume individual targets

Pause a specific target without affecting others:

```text
/pause whale_alpha
```

Pause all targets at once:

```text
/pauseall
```

Resume all:

```text
/resumeall
```

## Remove a target wallet

```text
/remove whale_alpha
```

This stops monitoring and deletes the configuration. Open positions from that target's copied trades remain in your wallet — they are not automatically sold.

## Position overview

To see all token positions currently held as a result of copy trades (across all targets):

```text
/positions
```

Output:

```text
Token       Amount        Value (SOL)  Source
$TOKEN1     1,200,000     0.18         whale_alpha
$TOKEN2     85,000        0.06         dex_top
```

## Close all positions

To sell all token positions currently held by the trading wallet: <!-- TODO: confirm close-all behavior and confirmation flow when product is built -->

```text
/closeall
```

The bot asks for confirmation before submitting any sell transactions. Each sell is executed via Jupiter for best available routing.
