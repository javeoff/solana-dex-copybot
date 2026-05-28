# Configuration parameters

All parameters that can be set via `/settings <tag> <param> <value>` or `/globalsettings <param> <value>`.

<!-- TODO: confirm parameter names, defaults, and accepted ranges when product is built -->

## Per-target parameters

These apply to individual copy targets and are set with `/settings <tag> <param> <value>`.

### `buy-mode`

How to calculate the buy amount for each copied trade.

| Value | Description |
|---|---|
| `fixed` | Spend a fixed SOL amount per trade |
| `percent` | Spend a percentage of what the target wallet spent |

**Default:** `fixed`

---

### `buy-amount`

Amount to spend per copied buy.

- When `buy-mode` is `fixed`: value in SOL (e.g., `0.1`)
- When `buy-mode` is `percent`: value as a percentage (e.g., `50`)

**Default:** `0.05`

---

### `max-buy`

Maximum SOL to spend on any single copied trade, regardless of `buy-amount`. Used as a cap when `buy-mode` is `percent`.

**Accepted:** SOL amount (e.g., `0.5`)  
**Default:** none (no cap)

---

### `copy-sells`

Whether to mirror the target wallet's sell transactions.

| Value | Description |
|---|---|
| `yes` | Mirror sells proportionally |
| `no` | Do not copy sells; manage exits manually |

**Default:** `yes`

---

### `slippage`

Maximum acceptable price deviation (in percent) between the quoted price and the executed price.

**Accepted:** `0.1` – `50`  
**Default:** `5`

---

### `priority-fee`

SOL amount added as a priority fee per transaction.

| Value | Description |
|---|---|
| `auto` | Bot estimates fee based on current network conditions |
| `<amount>` | Fixed SOL amount (e.g., `0.0005`) |

**Default:** `auto`

---

### `retries`

Number of times to retry a failed transaction before giving up.

**Accepted:** `0` – `5`  
**Default:** `2`

---

### `daily-loss-limit`

Pause this copy target when realized losses for the day exceed this SOL amount.

**Accepted:** SOL amount  
**Default:** none (no limit)

---

### `daily-trade-limit`

Maximum number of copied trades per day for this target.

**Accepted:** integer  
**Default:** none (no limit)

## Per-target filter parameters

Set with `/filters <tag>` interactive menu or `/settings <tag> <param> <value>`.

| Parameter | Description | Default |
|---|---|---|
| `min-marketcap` | Minimum token market cap in USD | none |
| `min-liquidity` | Minimum pool liquidity in USD | none |
| `renounced-only` | Only copy renounced mint tokens (`yes`/`no`) | `no` |
| `exclude-pumpfun` | Skip Pump.fun tokens (`yes`/`no`) | `no` |
| `max-copies-per-token` | Max times to copy the same token | none |
| `min-target-buy` | Minimum SOL the target must spend to trigger a copy | none |

## Global parameters

Set with `/globalsettings <param> <value>`.

| Parameter | Description | Default |
|---|---|---|
| `daily-loss-limit` | Total daily loss limit across all targets in SOL | none |
| `low-balance-warning` | Alert threshold for trading wallet SOL balance | `0.1` |
| `notification-level` | `verbose`, `normal`, or `quiet` | `normal` |
| `advanced-mode` | Enable advanced settings (`on`/`off`) | `off` |
