<p align="center">
  <img src=".github/assets/hero.svg" width="100%" alt="DecentraMind ($DMIND) on Ethereum: all-time-high market cap $11.7M. Bittensor's AI, right inside Telegram.">
</p>

<p align="center">
  <a href="https://gmgn.ai/eth/token/0x3eb9c7ee5f72e51f61e832137719fe8d1e53a2ce"><img src=".github/assets/btn-chart.svg" height="34" alt="DMIND chart on GMGN"></a>
</p>

**DecentraMind** was an AI assistant on Telegram, built on Bittensor. It plugged BitAPAI, the API
layer of Bittensor's decentralised AI network, into a bot anyone could talk to, with crypto market
data built in. Its token, $DMIND, launched on Ethereum on November 29, 2023 and peaked at an
**$11.7M** market cap.

> [!IMPORTANT]
> The source code was lost to a computer failure years ago, and the original repository no longer
> exists. This repository is a record of the project: what it was, when it launched, and an on-chain
> link between the wallet that deployed it and this GitHub account. See
> [Proof of ownership](#proof-of-ownership).

## What it was

- **A Telegram bot.** Ask it questions, research a topic or pull crypto data from any Telegram chat,
  with nothing to install.
- **Answered by Bittensor.** BitAPAI issues API keys for the Bittensor network's endpoints. The bot
  used them to reach models running across Bittensor's peer-to-peer network instead of one
  company's servers. On Bittensor, models are scored and priced by other models.
- **A crypto section.** Prices and market data came from the CoinGecko API.
- **The DMIND token.** It was set to unlock the bot's premium tier (advanced AI, personalised
  answers, data tools) and to reward active users. It had a fair launch on Uniswap.

## How it worked

<img src=".github/assets/how.svg" width="100%" alt="How DecentraMind worked: ask in Telegram, answered by Bittensor through BitAPAI, crypto data from CoinGecko, DMIND for premium features">

## Token

| | |
| --- | --- |
| Name | DecentraMind |
| Ticker | DMIND |
| Chain | Ethereum (ERC-20) |
| Contract | [`0x3eb9c7ee5f72e51f61e832137719fe8d1e53a2ce`](https://etherscan.io/token/0x3eb9c7ee5f72e51f61e832137719fe8d1e53a2ce) (source verified on Etherscan) |
| Supply | 10,000,000 (9 decimals) |
| Tax | 5% buy, 5% sell |
| Deployed | November 29, 2023, 20:41 UTC, block 18,679,719 |
| Liquidity | Uniswap, DMIND / WETH |
| Ownership | Renounced |
| All-time high | $11.7M market cap |

## Roadmap, as published

1. **Phase 1:** the first version of the bot, BitAPAI and CoinGecko integrations, the $DMIND token.
2. **Phase 2:** more features in the crypto section, settings to aggregate more AIs, extra features
   for $TAO and $DMIND holders, DMIND for premium access.
3. **Phase 3:** a white-label version of the bot for other groups and projects, and DecentraMind's own
   API endpoint to distribute AI.
4. **Phase 4:** revenue sharing, an AI repository, and a decentralised AI blockchain of its own.

## Proof of ownership

The contract was deployed by
[`0x654c3779f2C9928078aE8788a07DB250124c575C`](https://etherscan.io/address/0x654c3779f2C9928078aE8788a07DB250124c575C)
in transaction
[`0x1b07dba4…8f3b70`](https://etherscan.io/tx/0x1b07dba410f61a78952fdc7f2be9d9a077a8c58e1c0c691b2a37d0849d8f3b70).
Only the holder of that wallet's key can send a transaction from it, so the wallet sends one to
itself carrying this message:

```text
I deployed DecentraMind ($DMIND, 0x3eb9c7ee5f72e51f61e832137719fe8d1e53a2ce) from this wallet on November 29, 2023. My GitHub is github.com/BastianMIllan.
```

**Proof transaction:** pending.

To check it, open the transaction on Etherscan, confirm that **From** is the deployer address above,
then under **More details**, set **Input Data** to **View Input As > UTF-8** to read the message.

## Archive

- The website, as archived on December 13, 2023:
  [decentramind.bot on the Wayback Machine](https://web.archive.org/web/20231213051506/https://decentramind.bot/)
- The verified contract source on [Etherscan](https://etherscan.io/address/0x3eb9c7ee5f72e51f61e832137719fe8d1e53a2ce#code)

The logo and banner are in [`brand/`](brand).

<p align="center">
  <img src="brand/decentramind-logo-3d.png" width="160" alt="The DecentraMind logo">
</p>

---

<sub>Built by <a href="https://github.com/BastianMIllan">Bastian Milan</a> · <a href="https://x.com/Kvothe_Web3">@Kvothe_Web3</a></sub>
