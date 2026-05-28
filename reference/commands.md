# Command reference

All commands are sent as Telegram messages to the bot. Commands are case-insensitive.

<!-- TODO: confirm final command set when product is built -->

## Setup and account

| Command | Description |
|---|---|
| `/start` | Initialize your account and create a trading wallet |
| `/wallet` | Show your trading wallet address |
| `/balance` | Show current SOL and token balances |
| `/importwallet` | Import an existing Solana private key |
| `/withdraw <amount> <address>` | Withdraw SOL to an external address |
| `/advanced <on\|off>` | Toggle advanced mode |

## Copy trade management

| Command | Description |
|---|---|
| `/copytrade <wallet>` | Add a new target wallet and start the setup wizard |
| `/copytrade <wallet> --clone <tag>` | Add a new target, cloning settings from an existing one |
| `/pause <tag>` | Pause copying for a specific target |
| `/resume <tag>` | Resume copying for a paused target |
| `/pauseall` | Pause all active copy trades |
| `/resumeall` | Resume all paused copy trades |
| `/remove <tag>` | Remove a target wallet and delete its settings |
| `/watch <wallet> <tag>` | Monitor a wallet without copying (watchlist) |
| `/dashboard` | Show all active and paused copy targets |

## Settings

| Command | Description |
|---|---|
| `/settings <tag>` | View all settings for a target wallet |
| `/settings <tag> <param> <value>` | Update a specific setting |
| `/globalsettings` | View and edit global bot settings |
| `/filters <tag>` | View and edit token filters for a target |
| `/filters <tag> reset` | Clear all filters for a target |

## Position management

| Command | Description |
|---|---|
| `/positions` | List all open token positions |
| `/sell <token> <amount>` | Sell a specific amount of a token |
| `/sell <token> all` | Sell entire position in a token |
| `/closeall` | Sell all open positions (requires confirmation) |

## Blacklist

| Command | Description |
|---|---|
| `/blacklist list` | View all blacklisted tokens |
| `/blacklist add <mint_address>` | Add a token to the blacklist |
| `/blacklist remove <mint_address>` | Remove a token from the blacklist |

## System

| Command | Description |
|---|---|
| `/status` | Show bot connection status and network health |
| `/notifications` | Configure notification verbosity and types |
| `/history` | Show recent copy trade history |
| `/pnl` | Show realized PnL summary |
| `/help` | Show a command list with brief descriptions |
