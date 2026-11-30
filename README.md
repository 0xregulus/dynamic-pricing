# Dynamic Cryptocurrency Pricing

A Python engine that suggests prices for a merchant's products when the merchant gets paid in crypto. It reads market data, turns it into risk and trend signals, applies business rules, and comes with a CLI and a Streamlit dashboard.

## What it does and why

A merchant that charges in crypto is exposed to the asset's price swings: a fixed markup can be too thin in a volatile market and too high in a calm or rising one. This project turns recent price history into a **suggested markup and price per product**, within limits the merchant sets.

For each product in a YAML catalog, the engine:

1. **Loads hourly prices** from CoinMarketCap (API key required) or from a local CSV of `timestamp,price` rows.
2. **Computes signals** over a rolling window (`smoothing_window`): volatility from log returns, momentum (percent change), trend strength (short vs. long moving average) and a simple moving average.
3. **Prices the product** with a strategy: `target_margin` plus trend and momentum bonuses scaled by the product's `elasticity`, minus a volatility penalty, plus an adjustment specific to the strategy.
4. **Clamps the markup** to the `min_markup` / `max_markup` guardrails and returns `spot_price × (1 + markup)`.

### Strategies (`--market-condition`)

| Strategy | Behaviour |
|---|---|
| `balanced` (default) | Volatility-aware blend of trend, momentum and guardrails |
| `bull` | Lower risk aversion; adds extra markup for upward trend and momentum |
| `bear` | Higher risk aversion; subtracts markup on downward trend and momentum |
| `lateral` | Shrinks markup in proportion to drift, for sideways markets |
| `penetration` | Applies a discount bias to win market share |
| `competitor` | Moves the markup toward a named competitor's quote, minus a small undercut |

The competitor strategy reads quotes either from a **stub** (a fixed map with Binance, Kraken and Coinbase) or from CoinMarketCap's **market-pairs** endpoint, matched by exchange name.

## Architecture

```mermaid
flowchart LR
    CFG[YAML config<br/>products · guardrails · data source] --> ENG
    CSV[CSV sample] --> DS
    CMC[(CoinMarketCap API)] --> DS[Market data source]
    DS --> ENG[PriceEngine]
    ENG --> SIG[Signals<br/>volatility · momentum · trend]
    SIG --> STRAT[Pricing strategy]
    COMP[Competitor price service<br/>stub or CoinMarketCap] --> STRAT
    STRAT --> OUT[Price + markup per product]
    OUT --> CLI[CLI]
    OUT --> UI[Streamlit dashboard]
```

- `config.py`: loads and validates the YAML into dataclasses.
- `data_sources.py`: `BaseMarketDataSource` with CSV and CoinMarketCap versions.
- `signals.py`: rolling feature computation with pandas and NumPy.
- `pricing.py`: `VolatilityAwareStrategy` and its subclasses, one per market condition, plus `build_strategy()`.
- `competitors.py`: `CompetitorPriceService` (stub or CoinMarketCap, caches quotes per competitor).
- `engine.py`: `PriceEngine`, which connects the data source, signals and strategy.
- `streamlit_app.py`: interactive sandbox that uses the same modules.

## Tech stack

- Python 3.10+, packaged with setuptools and managed with [uv](https://github.com/astral-sh/uv)
- pandas, NumPy, requests, PyYAML
- Streamlit (dashboard), pytest (tests)
- CoinMarketCap APIs (crypto/fiat map, historical quotes, market pairs)

## Run it locally

### Install

```bash
uv venv
source .venv/bin/activate
make install          # uv pip install .
make install-dev      # adds pytest
```

### Environment variables

Copy `.env.example` to `.env` and fill in the values. The CLI loads `.env` automatically, and variables already set in your shell take precedence.

| Variable | Purpose |
|---|---|
| `COINMARKETCAP_API_KEY` | Needed for live data and for CoinMarketCap competitor quotes |
| `DYNAMIC_PRICING_ENV_FILE` | Optional: path to an env file other than `.env` |
| `DYNAMIC_PRICING_COMPETITOR_PROVIDER` | Optional: default for `--competitor-provider` (`stub` or `coinmarketcap`) |

### CLI: live data (requires API key)

```bash
uv run python -m dynamic_pricing.cli \
  --config examples/configs/example_config.yaml \
  --market-condition balanced \
  --verbose
```

Add `--competitor-provider coinmarketcap` with `--market-condition competitor` to use live competitor quotes instead of the stub.

### CLI: offline with the bundled CSV

The sample config uses `provider: coinmarketcap`, which needs an API key even when you pass `--data`. To run fully offline, make a copy of the config with `provider: csv`:

```bash
sed 's/provider: coinmarketcap/provider: csv/' examples/configs/example_config.yaml > /tmp/csv_config.yaml
uv run python -m dynamic_pricing.cli \
  --config /tmp/csv_config.yaml \
  --data examples/data/sample_market_data.csv \
  --market-condition bull \
  --verbose
```

The CLI prints the recommended price and markup for each product. `--verbose` also prints the signals behind each result.

### Streamlit dashboard (live data)

```bash
uv pip install streamlit   # not yet declared as a project dependency (see Limitations)
make dashboard             # uv run streamlit run streamlit_app.py
```

The dashboard loads `examples/configs/example_config.yaml` and asks for a CoinMarketCap API key (prefilled from `COINMARKETCAP_API_KEY`). From the sidebar you can change the asset, quote currency, lookback, smoothing window, guardrails, per-product margin, elasticity and competitor, the strategy, and the competitor provider. It shows the latest price for each product, a price history chart and a signals table.

### Tests

```bash
make install-dev
uv run pytest
# or, without installing the dev extra first:
uv run --extra dev pytest
```

The tests cover the engine, the guardrails, how strategies change the markup, and the competitor service (with the CoinMarketCap calls mocked).

## Configuration

See [`examples/configs/example_config.yaml`](examples/configs/example_config.yaml):

- **`products`**: `name`, `target_margin`, `elasticity`, optional `competitor_name` (for example `Binance`, `Kraken`, `Coinbase`).
- **`guardrails`**: `min_markup` / `max_markup` bound the result; `volatility_floor` / `volatility_ceiling` set the range used to scale the volatility penalty.
- **`data_source`**: `provider` (`coinmarketcap` or `csv`), `asset` (symbol, slug or CoinMarketCap ID), `vs_currency`, `lookback_hours`, optional `api_url` / `api_key`.
- **`smoothing_window`**: rolling window, in data points (hourly candles), for the signals.

## Project structure

```
.
├── src/dynamic_pricing/
│   ├── cli.py            # argparse entry point
│   ├── config.py         # YAML → dataclasses
│   ├── data_sources.py   # CSV + CoinMarketCap market data
│   ├── signals.py        # volatility, momentum, trend strength
│   ├── pricing.py        # strategies + build_strategy()
│   ├── competitors.py    # competitor quote service
│   ├── engine.py         # PriceEngine orchestration
│   └── env.py            # minimal .env loader
├── streamlit_app.py      # interactive dashboard
├── examples/
│   ├── configs/          # sample catalog, guardrails, data source
│   └── data/             # sample hourly price CSV
├── tests/                # pytest suite
├── Makefile
└── pyproject.toml
```

## Extending

- Add a market data provider by implementing `BaseMarketDataSource.load_market_data()` and registering it in `build_market_data_source()`.
- Add a strategy by subclassing `VolatilityAwareStrategy` and overriding `_condition_adjustment()`, then mapping it in `build_strategy()`.
- Embed the engine in another service through `PriceEngine(config, data_source, strategy).run()`.

## Limitations and next steps

- **Prototype, not production.** The strategy weights are fixed constants in code and have not been backtested against real sales or market outcomes.
- **Streamlit is not a declared dependency.** `make install-ui` installs `.[ui]`, but `pyproject.toml` defines no `ui` extra, so Streamlit has to be installed by hand.
- **Offline mode needs `provider: csv`.** Passing `--data` alone with the sample config still requires an API key.
- **Stub competitor prices** are fixed BTC-level values and are only meaningful for the BTC example.
- The competitor strategy quietly falls back to no adjustment when a quote can't be fetched.
- Possible next steps: declare the `ui` extra, ship a CSV example config, add CI to run the tests, and backtest the strategies on historical data.
