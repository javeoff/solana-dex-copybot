# Quick start

Copy your first trade in under 10 minutes.

## Prerequisites

- Telegram account
- A Solana wallet with SOL for trading (see [Wallet setup](./getting-started/wallet-setup.md) if you need to create one)
- At least one target wallet address to copy

---

## Step 1 — Start the bot

Open Telegram and search for **@SolanaDEXCopybot** <!-- TODO: confirm bot handle when product is built --> or follow the invite link from the project site.

Send `/start`. The bot responds with a welcome message and your generated in-bot wallet address.

## Step 2 — Fund your trading wallet

The bot creates a non-custodial Solana wallet for you on first start. Copy your wallet address from the `/wallet` command and send SOL to it from any exchange or external wallet.

A minimum of **0.5 SOL** is recommended to cover transaction priority fees and leave room for actual trades. <!-- TODO: confirm minimum funding recommendation -->

Check your balance at any time:

```text
/balance
```

## Step 3 — Add a target wallet

Paste the address of the wallet you want to copy:

```text
/copytrade <wallet_address>
```

The bot prompts you through the configuration:

1. **Tag** — a short label so you can identify this target (e.g. `whale_1`)
2. **Buy allocation** — how much SOL to use per copied buy (e.g. `0.1` SOL fixed, or `50%` of what the target spent)
3. **Copy sells** — whether to mirror the target's sell transactions

Accept the defaults for your first setup. You can change every setting later.

## Step 4 — Confirm and activate

Review the summary the bot shows you and send `confirm` to activate. The bot replies:

```text
Copy trade active: whale_1 (AbCd...1234)
Monitoring on Raydium, Orca, Jupiter, Pump.fun
```

## Step 5 — Watch your first trade

When the target wallet executes a swap, the bot sends you a notification:

```text
[whale_1] BUY detected: 1.2 SOL → TOKEN
Copying with 0.1 SOL...
TX: https://solscan.io/tx/...
```

If the trade executes successfully, you receive a confirmation with the token amount received and effective price.

---

## What to do next

- [Configure token filters](./guides/token-filters.md) to skip tokens that don't meet your criteria
- [Set risk controls](./guides/risk-management.md) to cap daily losses per target
- [Add more wallets to copy](./guides/multi-wallet-copy.md) and manage them from a single dashboard
- Read [how copy trading works on Solana](./concepts/how-copy-trading-works.md) to understand execution timing and slippage
