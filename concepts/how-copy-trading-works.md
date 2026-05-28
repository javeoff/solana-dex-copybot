# How copy trading works on Solana

Understanding the execution model helps you set realistic expectations and configure the bot correctly.

## The detection and execution cycle

When you activate a copy trade for a target wallet, the bot connects to a Solana RPC node and begins listening for transactions signed by that wallet. The sequence for each copied trade is:

1. **Detection** — the target wallet submits a transaction to the Solana mempool. The bot detects this via RPC subscription within milliseconds.
2. **Parsing** — the bot decodes the transaction to determine whether it is a DEX swap, which token is being bought or sold, and the amount.
3. **Filter evaluation** — the bot checks the transaction against your configured token filters and risk limits.
4. **Quote** — the bot fetches a current price quote from the relevant DEX (or Jupiter for aggregated routing).
5. **Execution** — the bot builds and signs a transaction from your trading wallet, then submits it to the network with your configured priority fee.
6. **Confirmation** — Solana confirms the transaction, typically within 1–2 seconds on mainnet. The bot notifies you of the result.

Total latency from target's transaction to your confirmed fill: typically **200–800 milliseconds** under normal network conditions. <!-- TODO: benchmark actual latency when product is built -->

## Why you will not get the same price as the target

Your copy trade always executes after the target's transaction. By the time your swap lands:

- The token's price may have moved (especially on low-liquidity tokens)
- Other copy-trading bots watching the same wallet may have also submitted transactions
- Network congestion may add additional delay

This price divergence is called **copy lag**. It is a structural feature of all copy-trading systems on any blockchain, not a bot defect. Managing it means:

- Accepting that your entry price will be slightly worse than the target's
- Using slippage tolerance to control how much worse is acceptable
- Avoiding target wallets that snipe tokens within the first few seconds of launch, where copy lag is most damaging

## Transaction structure on Solana

Solana processes transactions in parallel across its validator network. Each transaction includes:

- **Instructions** — the operations to execute (e.g., swap token A for token B on Raydium)
- **Signers** — the wallets authorizing the transaction (your trading wallet)
- **Priority fee** — a tip to validators to include the transaction faster

The bot competes for block space alongside every other transaction on the network. A higher priority fee increases the probability of faster inclusion. This matters most when the network is congested or when the token you are copying has attracted many simultaneous buyers.

## Jito bundles and MEV protection

Solana's validator network is susceptible to **MEV (Maximal Extractable Value)** — specifically sandwich attacks, where an attacker inserts transactions before and after yours to profit from price movement your trade causes.

The bot submits transactions via Jito bundles when available. Jito is a Solana validator client that allows transactions to be submitted as atomic bundles with a tip, reducing the window for sandwich attacks.

<!-- TODO: confirm Jito bundle integration details when product is built -->

## DEX routing

For tokens listed on a single pool, the bot submits directly to that pool (e.g., a Raydium AMM v4 swap). For tokens available on multiple pools, the bot routes through Jupiter Aggregator to find the best available price across Raydium, Orca, Meteora, and other liquidity sources.

The routing decision is made at execution time based on live liquidity data, not at the time the target wallet traded.

## What happens when execution fails

A copy trade execution can fail for several reasons:

| Reason | What the bot does |
|---|---|
| Slippage exceeded | Cancels the transaction; notifies you |
| Insufficient balance | Skips the trade; sends a low-balance alert |
| RPC timeout | Retries up to your configured retry count |
| Token filter blocked | Skips silently (or notifies if notifications are set to verbose) |
| Network outage | Queues pending retries; notifies you when connectivity restores |

Failed transactions do not charge the token purchase amount. You may lose a small priority fee on failed RPC submissions. <!-- TODO: confirm fee behavior on failed transactions when product is built -->
