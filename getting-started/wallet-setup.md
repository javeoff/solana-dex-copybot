# Wallet setup

The bot trades on your behalf using a Solana wallet it controls. This page explains how that wallet works and how to fund it.

## How the in-bot wallet works

When you send `/start` for the first time, the bot generates a fresh Solana keypair. This is your **trading wallet** — the address that signs and submits copy-trade transactions on Solana.

The wallet is:
- **Non-custodial** — you can export the private key at any time and import it into Phantom, Solflare, or any other Solana wallet <!-- TODO: confirm export mechanism when product is built -->
- **Isolated** — use it only for bot trading, not for holding long-term assets
- **Funded directly** — send SOL to it from any exchange or personal wallet

## View your wallet address

```text
/wallet
```

The bot replies with your Solana public key. You can also tap the address to copy it.

## Fund your wallet

Send SOL to your wallet address from:
- A centralized exchange (Binance, Coinbase, Kraken, etc.)
- A personal wallet (Phantom, Solflare, Backpack)
- Any other Solana-compatible source

Recommended minimum balance: **1 SOL** to cover priority fees and a few small test trades. A real copy-trading session requires more depending on your allocation settings.

## Check your balance

```text
/balance
```

## Import an existing wallet

If you prefer to use a wallet you already control, you can import it by providing the private key: <!-- TODO: confirm import flow and security model when product is built -->

```text
/importwallet
```

The bot will prompt you to paste your private key in a private message. After import, send the key message immediately — do not store it in any chat history.

**Warning:** Never import a wallet that holds assets you cannot afford to lose. Use a dedicated burner wallet for bot operations.

## Withdraw funds

To move SOL or tokens out of your trading wallet:

```text
/withdraw <amount> <destination_address>
```

For example:

```text
/withdraw 0.5 YourPhantomWalletAddress
```

## Next step

With your wallet funded, proceed to [Bot connection](./bot-connection.md) to verify the bot is monitoring the chain.
