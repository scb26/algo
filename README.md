# algo-research

Early-stage research and backtesting framework for hedged, intraday index-option strategies on Indian markets (NIFTY weekly options), using Dhan historical data.

**Status:** pre-release. Research only. No live order placement. Nothing here is financial advice or a proven edge.

## Goals
- Cache historical spot, VIX, futures and expired-options data locally (Parquet + DuckDB) so backtests run in seconds.
- Replay multi-leg, defined-risk strategies with per-leg slippage and exchange charges.
- Log why each decision was skipped (funnel diagnostics).
- Validate with chronological train/validation/test splits and preset go/no-go criteria before any paper or live use.

## Hard constraints
- Every short option leg has a bought hedge. No naked selling.
- Intraday only. No overnight positions.
- Order placement and risk limits belong in deterministic code, not an LLM.

## Layout
- `docs/strategy_spec_v1_3.md` - hedged option-selling spec
- `docs/data_format.md` - storage schema for downloaded data
- `src/` - downloader, loader, engine (to be added)
- `data/` - local data cache (git-ignored)

## Setup
Copy `.env.example` to `.env` and add your own Dhan credentials. Never commit `.env`.
