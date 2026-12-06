# ksmdnr

Independent developer building market-making infrastructure and DeFi
security tooling.

## What I work on

- **Perpetuals market making** — quoting, risk controls, and
  order-management infrastructure for FAPI-compatible perpetuals
  exchanges, tested on testnets before any mainnet capital is at risk.
- **DeFi security research** — hunting vulnerability classes that let
  an attacker take funds directly: unprotected minting, reentrancy,
  signature replay, oracle manipulation, accounting errors, proxy and
  bridge flaws. Includes closed-source program analysis
  (decompilation workflows for Solana programs).
- **Autonomous agent operations** — running a FLOP testnet agent
  (faucet claims, inference purchasing, channel recovery) with
  fee-aware automation.

## Projects

- [defi-steal-audit](https://github.com/ksmdnr/defi-steal-audit) —
  static-analysis toolkit for direct-steal vulnerability classes in
  Solidity, with a tested detector suite, an audit methodology, and a
  case study reproducing the Biswap/iZiSwap phantom-liquidity exploit.
- [perp-mm-framework](https://github.com/ksmdnr/perp-mm-framework) —
  testnet-first market-making framework: signed FAPI client,
  inventory-skew quoting, pre-trade risk checks with a kill switch,
  and an offline paper-trading mode.
