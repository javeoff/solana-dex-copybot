# First copy trade

Add a target wallet and see your first copied transaction execute.

## Find a wallet to copy

You need the on-chain address of a Solana wallet with a trading history you want to follow. Common ways to find wallets:

- Use a wallet analytics tool (Birdeye, GMGN, Solscan) to browse top-performing addresses by PnL
- Copy the wallet address from a trade alert in a community you trust
- Use your own second wallet for a test run before copying a real target

A good target wallet for testing has:
- Recent activity (at least one trade in the past 7 days)
- Publicly visible trade history on Solscan
- A mix of buy and sell transactions (not just buys)

## Add the target wallet

```text
/copytrade <wallet_address>
```

Replace `<wallet_address>` with the full Solana address. The bot replies with a setup wizard.

### Step 1 — Tag your target

Choose a short label for this wallet. You will see this label in every notification and in your dashboard. Example: `whale_alpha` or `target_1`.

### Step 2 — Set buy allocation

Choose how much of your trading wallet to spend each time the target buys:

**Fixed amount** — spend the same SOL amount regardless of what the target spent:
```text
0.1
```

**Percentage** — spend a fraction of what the target spent:
```text
50%
```

With percentage mode, if the target buys with 2 SOL, your wallet buys with 1 SOL (50%). If the target buys with 0.2 SOL, you spend 0.1 SOL.

Start with a small fixed amount (0.05–0.1 SOL) while you validate the target's strategy.

### Step 3 — Copy sells

Choose whether to mirror the target's sell transactions:

- `yes` — when the target sells X% of a token, you sell the same percentage of your position
- `no` — you manage exits manually

For your first copy trade, select `yes` so you have a complete mirror of the strategy.

### Step 4 — Confirm

The bot shows a summary of your configuration:

```text
Target: AbCd...1234 (whale_alpha)
Buy allocation: 0.1 SOL (fixed)
Copy sells: Yes
Token filters: None (add with /filters)
Status: Active

Confirm? [yes / no]
```

Send `yes` to activate.

## Monitor the copy trade

Once active, the bot watches every transaction the target wallet signs. When a qualifying swap occurs, you receive:

```text
[whale_alpha] BUY: 1.4 SOL → $TOKEN
Copied: 0.1 SOL → 42,000 $TOKEN
TX: https://solscan.io/tx/abc123...
Execution: 180ms after target
```

If execution fails (slippage exceeded, insufficient balance, RPC timeout), you receive a failure notice with the reason.

## View your active copy trades

```text
/dashboard
```

The dashboard lists every active target with:
- Tag and wallet address
- Total copied trades this session
- Current open positions from copied trades
- Unrealized PnL

## Pause or stop a copy trade

Pause without deleting settings:
```text
/pause whale_alpha
```

Resume:
```text
/resume whale_alpha
```

Remove permanently:
```text
/remove whale_alpha
```

## Next steps

- [Configure token filters](../guides/token-filters.md) to block low-quality tokens
- [Set risk controls](../guides/risk-management.md) to protect your capital
- [Add more target wallets](../guides/multi-wallet-copy.md)
