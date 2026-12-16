![HedgeUSD banner](assets/banner-1280x640.png)

# HedgeUSD — Proof-of-Hedge Synthetic Dollar

A synthetic dollar backed by kHYPE and a live HYPE perp short on HyperCore, with backing proven onchain every block through Elysium precompiles. Built for the **Kinetiq Elysium Precompiles Hackathon** (Taikai), building window 21 Jan – 4 Feb 2027.

- Site: https://hedgeusd.cmd.page/ (GitHub Pages mirror: https://simplemon-41.github.io/hedgeusd/)
- The backing panel on the site is **demo data, clearly labeled** — live precompile reads start with the testnet deployment during the building window.

## How it works

1. Deposit kHYPE into the vault (keeps earning staking yield).
2. The vault sends a hedge intent through the writer precompile; a keeper places a matching HYPE perp short on HyperCore with a trade-only agent key.
3. HedgeUSD is minted against the delta-neutral position at a conservative ratio.
4. Every block, the contract reads the live position, balances and oracle price via precompiles and recomputes the backing ratio; drift triggers rebalancing.

## Precompiles

- **Elysium market-data precompile** — orderbook, prices, balances, positions with HyperCore block number (proof + rebalance sizing).
- **ElysiumCoreWriter** — hedge intents via keeper + trade-only agent key.
- **HyperEVM read precompiles `0x0800`–`0x0810`** and **CoreWriter `0x3333…3333`** — live today, adapter fallback.
- **Hyperliquid info API** — offchain cross-check. **CoinGecko API** — external risk score and rebalance trigger.

## Roadmap

- Days 1–2: official Elysium ABI/address check, adapter deploy, testnet wallets.
- Days 3–6: vault contract, mint/redeem, backing accounting, risk limits.
- Days 7–9: hedge rebalancing, keeper, liquidation/drift tests.
- Days 10–11: dashboard with live backing proof, CoinGecko risk score.
- Day 12: self-audit and stress tests.
- Day 13: demo video, README, Taikai submission (closes 4 Feb 2027 23:59 UTC).

Testnet project. Nothing here is financial advice.
