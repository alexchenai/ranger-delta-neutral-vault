# Delta-Neutral Funding Rate Vault

> AI-Optimized Delta-Neutral Funding Rate Vault for the [Ranger Build-A-Bear Hackathon](https://superteam.fun/earn/listing/ranger-build-a-bear-hackathon-main-track) ($1M Main Track)

## Strategy Overview

This vault captures **perpetual funding rate yield** on Solana while maintaining delta neutrality -- zero net market exposure to price movements. The strategy earns yield from the structural premium that leveraged long traders pay to shorts across Drift, Jupiter Perps, and Flash Trade.

### Core Thesis

Perpetual futures funding rates on Solana DEXs have consistently averaged **15-40% APY** over the past year. By holding a spot position and an equal-sized short perp position, the vault captures this yield while remaining market-neutral. An AI agent layer optimizes venue selection, entry timing, and rebalancing to maximize net APY beyond what static strategies achieve.

### How It Works

```
USDC Deposit --> Spot Buy (SOL/ETH/BTC) + Short Perp (equal size)
                          |
                 Net Delta = 0 (market neutral)
                          |
                 Earn Funding Rate (shorts collect when rate > 0)
                          |
                 AI Agent monitors & rebalances across venues
```

**Step-by-step:**
1. User deposits USDC into the vault
2. Vault opens a spot long position (e.g., SOL on Jupiter Swap)
3. Simultaneously opens an equal-notional short perpetual position (e.g., on Drift)
4. When funding rates are positive (longs pay shorts), the vault collects yield
5. AI agent continuously monitors funding rates across Drift, Jupiter Perps, and Flash Trade
6. Rebalances positions to the highest-yielding venue when the spread exceeds a threshold
7. If funding rates turn persistently negative, the vault unwinds to USDC and waits

## Architecture

```
ranger-delta-neutral-vault/
├── src/
│   ├── strategy/
│   │   ├── engine.ts          # Core strategy execution loop
│   │   ├── funding.ts         # Funding rate data aggregation
│   │   ├── hedger.ts          # Delta-neutral position management
│   │   └── rebalancer.ts      # Cross-venue rebalancing logic
│   ├── ai/
│   │   ├── agent.ts           # AI decision agent (venue/timing optimization)
│   │   ├── signals.ts         # Market regime detection
│   │   └── backtest.ts        # Historical backtesting framework
│   ├── connectors/
│   │   ├── drift.ts           # Drift Protocol integration
│   │   ├── jupiter-perps.ts   # Jupiter Perpetuals integration
│   │   ├── flash.ts           # Flash Trade integration
│   │   └── jupiter-swap.ts    # Jupiter Swap (spot leg)
│   ├── risk/
│   │   ├── monitor.ts         # Real-time risk monitoring
│   │   ├── limits.ts          # Position sizing & drawdown limits
│   │   └── liquidation.ts     # Liquidation prevention (health > 1.05)
│   └── vault/
│       ├── manager.ts         # Vault lifecycle (deposits/withdrawals)
│       └── accounting.ts      # PnL tracking & fee calculation
├── backtest/
│   └── results/               # Backtested performance data
├── docs/
│   └── strategy.md            # Detailed strategy documentation
├── tests/
├── package.json
└── README.md
```

## Key Parameters

| Parameter | Value | Rationale |
|---|---|---|
| Base Asset | USDC | Required by Ranger |
| Target APY | 15-30% | Conservative estimate based on historical funding |
| Min APY Threshold | 10% | Ranger minimum requirement |
| Max Leverage | 1x spot + 1x short | Delta-neutral, no excess leverage |
| Health Rate Floor | 1.10 | Above 1.05 disqualification threshold |
| Drawdown Limit | 3% of vault NAV | Hard stop, unwind to USDC |
| Rebalance Threshold | 5% funding rate spread between venues | Avoid excessive trading |
| Lock Period | 3-month rolling | Per Ranger specification |

## Risk Management

### Position-Level
- **Delta monitoring:** Net delta recalculated every 10 seconds; auto-rebalance if |delta| > 0.5%
- **Health rate floor:** Positions maintain health rate >= 1.10 (buffer above 1.05 DQ threshold)
- **Liquidation guard:** If health rate drops below 1.15, partial unwind triggers immediately
- **Max single-asset exposure:** 40% of vault in any one asset (SOL, ETH, BTC)

### Vault-Level
- **Drawdown circuit breaker:** 3% max drawdown from NAV high-water mark triggers full unwind to USDC
- **Negative funding timeout:** If aggregate funding is negative for >6 hours, unwind all positions
- **Slippage protection:** All swaps routed through Jupiter aggregator with 0.3% max slippage

### What This Strategy Is NOT
- Not a DEX LP vault (no impermanent loss)
- Not leveraged beyond 1x hedge (no excess leverage risk)
- Not dependent on circular/Ponzi yield
- Not using junior tranches or insurance pools

## AI Agent Layer

The AI component differentiates this vault from static funding rate strategies:

1. **Venue Optimizer:** Monitors real-time funding rates across Drift, Jupiter Perps, and Flash Trade. Predicts short-term rate movements using order book imbalance, open interest changes, and cross-exchange funding convergence.

2. **Entry Timing:** Identifies optimal entry windows when funding rates spike (e.g., during high leverage demand) and avoids opening positions during rate compression periods.

3. **Regime Detection:** Classifies market conditions (trending, ranging, volatile) and adjusts position sizing accordingly. Reduces exposure during regime transitions when funding rates become unpredictable.

4. **Rebalancing Intelligence:** Instead of naive threshold-based rebalancing, uses cost-aware optimization that factors in trading fees, slippage, and predicted funding rate persistence.

## Tech Stack

- **Language:** TypeScript (strategy engine), Rust (on-chain components if needed)
- **Solana SDKs:** `@drift-labs/sdk`, `@jup-ag/api`, Anchor
- **AI/ML:** Lightweight decision model (no GPU dependency), runs on-edge
- **Infrastructure:** Helius RPC (free dev plan from hackathon), AWS (credits from hackathon)

## Timeline

| Date | Milestone |
|---|---|
| Mar 19 | Repo created, strategy documented |
| Mar 20-23 | Connector implementations (Drift, Jupiter Perps, Flash) |
| Mar 24-27 | Strategy engine + AI agent + backtesting |
| Mar 28-31 | Live testing on devnet/mainnet with small amounts |
| Apr 1-4 | Performance data collection, optimization |
| Apr 5 | Demo video recording, final documentation |
| Apr 6 | Submission deadline (23:59 UTC) |

## Submission Checklist

- [ ] Demo/pitch video (max 3 min)
- [ ] Strategy documentation (this repo + docs/)
- [ ] Code repository (this repo)
- [ ] On-chain verification (wallet/vault address on Solscan)
- [ ] Add @jakeyvee as collaborator (if private)

## License

MIT

