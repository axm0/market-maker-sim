# Market making in a simulated order book

How much of a market maker’s performance comes from the pricing formula,
and how much comes from keeping inventory under control? This simulator
matches orders by price and time, then tracks spread income, inventory
gains and losses, and the price movement after each fill.

![Quotes, inventory and profit through one simulated session](docs/figures/episode_avellaneda_stoikov.png)

## What changed when the strategy tracked inventory?

At simulated volatility σ = 0.01, shifting quotes linearly with inventory
produced an episode Sharpe of **4.80** versus **4.16** for tuned
Avellaneda–Stoikov. Each rule was tuned on 100 seeds and compared on
200 different seeds. The difference at this volatility was inconclusive.
The clearest advantage for linear skew came at σ = 0.02.

These ratios compare simulated sessions. They are unannualized and
exclude the execution costs of a real exchange.

## Try it

Use Python 3.11 or later and uv. No market data download is needed.

```sh
uv venv
uv pip install -e ".[dev,plot]"
.venv/bin/python -m pytest -q
.venv/bin/mm-sim --help
```

Run `.venv/bin/mm-sim all` to regenerate the core figures and
`.venv/bin/mm-sim baselines` for the separate inventory experiment.
These commands overwrite the saved outputs.

[Full study](REPORT.md) · [Matching and strategy design](docs/DESIGN.md) ·
[Held-out measurements](results/baselines.json)
