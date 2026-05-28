# MEV protection and priority fees

Two configuration levers — priority fees and MEV protection — have the largest effect on whether your copy trade executes at a good price.

## What is MEV?

MEV stands for Maximal Extractable Value. On Solana, the most common form relevant to copy trading is the **sandwich attack**:

1. An attacker detects your pending swap for token X
2. The attacker submits a buy for token X just before your transaction
3. Your transaction executes at a higher price (the attacker's buy pushed the price up)
4. The attacker immediately sells, pocketing the difference

Sandwich attacks are more likely on tokens with low liquidity, where a modest buy order causes a significant price impact.

## How the bot reduces MEV exposure

### Jito bundle submission

Jito is a validator infrastructure layer on Solana that allows transactions to be grouped into atomic bundles. When the bot submits your trade as a Jito bundle with a tip, the transaction is processed by Jito-enabled validators with reduced sandwich exposure because the bundle ordering is controlled.

Bundle submission does not eliminate MEV completely — the tip must be competitive — but it substantially reduces the attack surface compared to direct RPC submission.

### Slippage as a defense

Setting a tight slippage tolerance acts as a secondary defense: if a sandwich attacker moves the price beyond your tolerance, your transaction reverts. You lose the priority fee but not the principal.

The trade-off: tighter slippage means more failed executions on volatile tokens. A typical copy-trading setup uses 3–5% slippage as a balance between protection and fill rate.

## Priority fees

Solana validators process transactions in order of the total fee they carry. The **priority fee** (also called a compute unit price) is an additional micro-lamport fee on top of the base transaction fee. Paying a higher priority fee increases the probability that your transaction is included in the next block.

### When priority fees matter

- **New token launches** — many transactions compete simultaneously for the same new pool; higher fees win block space
- **Network congestion** — during peak trading periods (e.g., a major memecoin event), base fees spike and the network becomes selective
- **Time-sensitive copies** — if you are copying a wallet that trades fast-moving tokens, every additional second of delay means a worse price

### When priority fees are less important

- Established tokens with deep liquidity — price does not move significantly between blocks
- Low-frequency strategies — a few trades per day on liquid tokens do not require competitive fees

### Configuring priority fees

```text
/settings whale_alpha priority-fee auto
```

In `auto` mode, the bot estimates the current network fee environment and sets a fee likely to include your transaction in the next 1–2 blocks. <!-- TODO: confirm auto-fee algorithm when product is built -->

For manual control:

```text
/settings whale_alpha priority-fee 0.001
```

Value is in SOL per transaction. A fee of 0.001 SOL is aggressive; 0.0001 SOL is low. Check current network conditions on [solscan.io](https://solscan.io) to calibrate.

### Priority fee costs

Every transaction spends the priority fee whether it succeeds or fails. On a high-frequency copy target, priority fees can accumulate. Factor this into your PnL calculations — a strategy that copies 20 trades per day at 0.001 SOL per transaction spends 0.02 SOL per day (~$3–4 at $150/SOL) in fees before any trade outcome.

## Recommended settings by strategy type

| Strategy | Slippage | Priority fee mode |
|---|---|---|
| New token launches (high risk) | 10–15% | Manual high (0.001+ SOL) |
| Established DEX tokens | 2–3% | Auto |
| Conservative (liquid, established) | 1–2% | Auto or low |

These are starting points. Adjust based on your observed fill rate and slippage outcomes over time.
