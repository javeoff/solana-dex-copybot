# Risk management

Set limits that prevent a single bad trade or a bad day from causing unacceptable losses.

Copy trading automates execution, which means losses can also accumulate automatically if you do not set boundaries. The controls on this page act as circuit breakers — they halt copying when a defined threshold is breached.

## Per-trade limits

### Maximum buy per trade

Cap the maximum SOL the bot will spend on any single copied trade, regardless of allocation settings:

```text
/settings whale_alpha max-buy 0.5
```

This is most useful when you use percentage-based allocation. If the target wallet makes an unusually large buy, this cap prevents your bot from spending more than you intend.

### Slippage tolerance

Set the maximum acceptable price deviation for a copied trade to execute:

```text
/settings whale_alpha slippage 3
```

Value is in percent. A setting of `3` means the bot will not execute a swap if the actual price has moved more than 3% from the quoted price. Transactions that exceed slippage tolerance are cancelled — you lose the priority fee but not the principal.

Tighter slippage (1–2%) reduces bad fills but increases the chance the trade is not executed at all. Looser slippage (5–10%) fills more reliably but on fast-moving tokens can result in poor entry prices. <!-- TODO: confirm default slippage setting when product is built -->

### Transaction retries

If a transaction fails due to network congestion or an RPC timeout, the bot can retry automatically:

```text
/settings whale_alpha retries 2
```

Set to `0` to disable retries. With retries enabled, each attempt uses a fresh priority fee quote. Cap at 2–3 retries to avoid being filled on a much older price.

## Daily limits

### Daily loss limit

Stop all copying for a target wallet if your total realized loss from that wallet's copied trades exceeds a threshold in a single day:

```text
/settings whale_alpha daily-loss-limit 0.3
```

Value is in SOL. When the limit is hit, the bot pauses that copy target and sends you a notification. You must manually resume with `/resume <tag>`.

### Daily trade count limit

Cap the number of trades the bot will copy per day for a target:

```text
/settings whale_alpha daily-trade-limit 10
```

Useful if a target wallet is very active and you want to limit overall exposure.

## Global controls

These settings apply across all copy targets, not per-wallet.

### Total daily loss limit

```text
/globalsettings daily-loss-limit 1
```

If your total realized losses across all copied trades in a day exceed this amount, the bot pauses all copy trades. This is your overall circuit breaker.

### Low balance warning

```text
/globalsettings low-balance-warning 0.2
```

The bot sends a Telegram alert when your trading wallet balance drops below this SOL amount. At very low balances, transactions will fail due to insufficient funds for priority fees.

## View current risk settings

```text
/settings whale_alpha
```

Shows all per-target settings in a single view.

## Recommended starting configuration

For a new copy target with an unproven strategy:

```text
Buy allocation: 0.05 SOL (fixed)
Max buy per trade: 0.1 SOL
Slippage: 5%
Daily loss limit: 0.2 SOL
Daily trade limit: 5
```

After the target demonstrates consistent results over several days, gradually increase allocation.

## What risk management does not protect against

- **Token-level risk** — a copied token can still go to zero after a successful copy trade. Use [token filters](./token-filters.md) to reduce exposure to the worst-quality tokens.
- **Target wallet error** — if the wallet you are copying makes bad decisions, risk controls limit your losses but do not make those trades profitable.
- **Network failure** — if Solana is congested or the RPC connection drops, some trades may not copy. Monitor `/status` regularly.
