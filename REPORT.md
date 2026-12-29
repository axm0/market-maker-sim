# market-maker-sim

[![CI](https://github.com/axm0/market-maker-sim/actions/workflows/ci.yml/badge.svg)](https://github.com/axm0/market-maker-sim/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/python-3.11%2B-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Style](https://img.shields.io/badge/style-ruff-261230)

**A self-contained limit-order-book market-making simulator**: a
price-time-priority matching engine, stochastic order flow with informed and
noise traders around a latent efficient price, the Avellaneda-Stoikov
optimal-quoting strategy, and a risk-adjusted backtest with an exact PnL
decomposition.

Built to study the core market-making trade-off — **spread income vs.
inventory risk vs. adverse selection** — end to end, with no proprietary data.
The book is a real matching engine, the flow is simulated, the strategy is a
published model, and every parameter the strategy uses is *estimated from the
simulated market itself*, never read from the generator.

<p align="center">
  <img src="docs/figures/episode_avellaneda_stoikov.png" width="850"
       alt="One Avellaneda-Stoikov episode: quotes tracking the mid, inventory mean-reverting around zero, spread capture climbing while inventory PnL bleeds">
</p>

*One 600-second episode: the strategy's quotes (blue/vermillion) hug the mid,
inventory mean-reverts around zero instead of trending, and the PnL
decomposition shows the business model — steady spread capture (green) funding
the adverse-selection bleed in inventory PnL (pink).*

---

## Headline result

24 seeds per strategy, identical market realizations (common random numbers),
strategy inputs calibrated from data, not truth:

| | **Avellaneda-Stoikov** (γ=0.01) | Fixed ±1 tick | Fixed ±2 ticks | Fixed ±3 ticks |
|---|---:|---:|---:|---:|
| Mean final PnL / session | $8.93 | $6.08 | $9.47 | $7.33 |
| Std of final PnL | $2.43 | $2.86 | $4.03 | $3.60 |
| Episode Sharpe (across seeds) | 3.67 | 2.13 | 2.35 | 2.03 |
| Spread capture / inventory PnL | $19.34 / −$10.41 | $22.72 / −$16.64 | $16.26 / −$6.80 | $11.03 / −$3.69 |
| Mean \|inventory\| | 5.9 sh | 14.7 sh | 13.8 sh | 12.5 sh |
| Mean quoted spread | 3.7 ticks | 2.6 ticks | 4.6 ticks | 6.6 ticks |
| Volume traded | 1,154 sh | 1,892 sh | 764 sh | 360 sh |
| 5s markout vs informed / vs noise | −2.4 / −0.2 ticks | −1.9 / 0.0 ticks | −2.6 / −0.1 ticks | −3.4 / −0.2 ticks |

<p align="center">
  <img src="docs/figures/pnl_distributions.png" width="850"
       alt="PnL paths and final-PnL distributions across seeds for each strategy">
</p>

**The reservation-price skew cuts mean inventory by more than half.** A-S holds
8.8 fewer shares than the 1 tick quote (7.9 to 9.7), 7.9 fewer than 2 ticks
(6.9 to 8.9) and 6.6 fewer than 3 ticks (5.0 to 8.2).

**Its PnL also varies less, but 24 seeds show this clearly only against
2 ticks.** The standard deviation is 0.85 times that of the 1 tick quote (0.63
to 1.18), 0.60 times that of 2 ticks (0.43 to 0.95) and 0.68 times that of
3 ticks (0.48 to 1.02).

**It does not earn more than the best fixed quote.** Against 2 ticks the mean
difference is −$0.53 per session (−$2.41 to +$1.40), and A-S wins 46% of
sessions. It earns $2.85 more than 1 tick (+$1.36 to +$4.45) and $1.60 more than
3 ticks (−$0.22 to +$3.36).

The ranges are 95% bootstrap intervals, paired by seed.

## How it works

```mermaid
flowchart LR
    subgraph market["Simulated market"]
        P["Latent efficient price p*<br/>(arithmetic BM, σ)"]
        F["Order flow (Poisson)<br/>noise · informed · value traders"]
        B["Matching engine<br/>price-time priority, integer ticks"]
        P --> F
        F -- "limit / market / cancel" --> B
    end
    C["Calibration<br/>fit λ(δ)=Ae^(−kδ), estimate σ̂"]
    S["Strategy<br/>Avellaneda-Stoikov / baseline"]
    E["Backtest harness<br/>event loop · accounting"]
    M["Metrics & figures<br/>PnL decomposition · Sharpe · markouts"]
    B -- "fills + book events" --> C
    C -- "k̂, σ̂" --> S
    S -- "quotes (cancel-replace)" --> B
    B -- "fills, marks" --> E
    E --> M
```

1. **Matching engine** ([`book.py`](src/market_maker_sim/book.py)) — limit /
   market / cancel orders, strict FIFO price-time priority, full event stream.
   All prices are integer ticks: matching logic contains zero floating point,
   so a whole class of bugs is unrepresentable.
2. **Order flow** ([`flow.py`](src/market_maker_sim/flow.py)) — noise traders
   (symmetric, information-free: the revenue source), informed traders (send
   market orders only when a quote is mispriced vs. p\*: pure adverse
   selection), and value traders (limit orders priced off p\* that anchor the
   book to fundamentals). Resting orders expire, keeping the book stationary.
3. **Strategy** ([`strategy.py`](src/market_maker_sim/strategy.py)) —
   Avellaneda-Stoikov reservation price `r = s − qγσ²(T−t)` and optimal spread
   `γσ²(T−t) + (2/γ)ln(1+γ/k)`, adapted to a discrete book: outward tick
   rounding, passive-only clipping, hard position limits. The baseline shares
   every mechanic except the quoting model, so comparisons isolate the model.
4. **Calibration** ([`calibration.py`](src/market_maker_sim/calibration.py)) —
   k from regressing log fill-intensity on depth in flow-only runs; σ from
   realized mid volatility sampled at 5s to kill bid-ask-bounce bias.
5. **Backtest & metrics** ([`backtest.py`](src/market_maker_sim/backtest.py),
   [`metrics.py`](src/market_maker_sim/metrics.py)) — one deterministic event
   queue, queue-priority-preserving quote management, integer cash accounting,
   and an **exact** decomposition `PnL ≡ spread capture + inventory PnL`
   (verified to machine precision in tests), plus markouts split by
   counterparty type.

## The experiments

### The fill-intensity law A-S assumes actually emerges from the flow

<p align="center">
  <img src="docs/figures/fill_intensity.png" width="520"
       alt="Empirical fill intensity vs quote depth with exponential fit, R² = 0.993">
</p>

The model assumes quotes at depth δ fill at rate `λ(δ) = A·e^(−kδ)`. Measured
from flow-only runs, log fill-intensity is linear in depth with **R² = 0.993**
(A = 1.86/s, k = 72.8/$). Nothing imposed this — it emerges from geometric
order sizes walking a finite-depth book — and the fitted k is what the
strategy quotes with.

### Risk aversion γ prices a risk-return frontier

<p align="center">
  <img src="docs/figures/gamma_sweep.png" width="850"
       alt="Gamma sweep: PnL, inventory, and quoted spread vs risk aversion">
</p>

γ → 0 recovers the unskewed quoter: same mean PnL, twice the variance,
inventory 13+ shares. Moderate γ controls inventory almost for free. Large γ
over-hedges — the skew per fill exceeds the half-spread, the strategy pays to
shed inventory instantly, and by γ = 0.3 it loses money. Inventory falls and
spread widens monotonically in γ, exactly as the closed forms say.

### Adverse selection scales with volatility — and is attributable

<p align="center">
  <img src="docs/figures/sigma_sweep.png" width="900"
       alt="Sigma sweep: PnL, Sharpe, and markouts by counterparty vs volatility">
</p>

Raising σ gives informed traders more edge per trade. Markouts against
**informed** counterparties deepen monotonically (−1.4 → −5.3 ticks/share)
while markouts against **noise** stay pinned at zero — that contrast *is*
adverse selection, isolated in one figure. At σ=0.03 the mid itself
becomes unreliable and fixed-γ passive quoting stops paying — reported as-is rather than tuned away.

### A simple inventory rule beats A-S on Sharpe

The fixed quotes above ignore inventory. I also tested two rules that don't: a
fixed quote whose center moves by a set number of ticks per share held, and a
fixed quote with a tighter position limit. For each σ I kept the setting with the
highest Sharpe on 100 seeds, then ran it on 200 other seeds:

| Sharpe across 200 seeds | σ=0.005 | σ=0.01 | σ=0.02 |
|---|---:|---:|---:|
| A-S, γ=0.01 | 5.26 | 3.90 | 2.01 |
| A-S, γ tuned the same way | 5.97 | 4.16 | 2.01 |
| Fixed quote with linear skew | **6.48** | **4.80** | 2.84 |
| Fixed quote with a tighter limit | 6.02 | 4.48 | **3.57** |
| Best plain fixed quote | 3.87 | 2.14 | 1.00 |
| *A-S (γ=0.01) minus linear skew, 95%* | −2.10 to −0.42 | −1.58 to −0.26 | −1.25 to −0.43 |

So the gain comes from controlling inventory, more than from the exact A-S
formula. A-S beats every plain fixed quote on Sharpe at all three σ. The linear
skew beats A-S at γ=0.01 at all three, but against the tuned A-S the difference
is clear only at σ=0.02. A-S earns more per session than the linear skew at
σ=0.005 and 0.01 ($2.04 and $2.53) and less at 0.02 ($3.43). Details are in
[docs/RESULTS.md](docs/RESULTS.md#simple-inventory-rules-tuned-on-other-seeds).

### What quote latency actually costs

<p align="center">
  <img src="docs/figures/latency_sweep.png" width="900"
       alt="Latency sweep: PnL, volume, and markouts vs requote interval">
</p>

Slowing the quoting loop from 0.25s to 10s cuts PnL ~44% and volume ~62% —
but through the *opposite* channel to the folk story. Per-fill markouts get
**better** with latency, not worse: informed traders in this flow only attack
the touch, so a stale quote left behind by the drifting mid is shielded by the
depth in front of it. Staleness costs the fills you no longer get and slower
inventory control, not worse prices on the fills you do get. Whether "speed
protects you from adverse selection" is true is a property of the *flow*, and
the simulator makes that dependence explicit. (There is also a measurable cost
to quoting too fast: at 0.1s the strategy churns away its FIFO queue priority
re-pricing on every half-tick bounce.)

## Correctness

The matching engine is the foundation, so it gets three layers of tests
(83 tests total):

* **Scenario tests** — every economic rule (price priority, FIFO, partial
  fills, walking the book, price improvement, marketable limits, cancel
  races) as a hand-checkable case: the human-readable spec.
* **Differential testing** — Hypothesis drives randomized order streams
  through the engine *and* a deliberately naive reference implementation
  (flat list, linear scans, obviously correct); fills and full book state
  must match after every operation, and any divergence shrinks to a minimal
  counterexample.
* **Invariants & conservation** — after every operation: book never crossed,
  FIFO order intact, no empty levels or zero-qty orders, order index in sync;
  every submitted share provably filled, cancelled, or resting.

Beyond the engine: backtests are bit-reproducible per seed, an independent
fill-stream replay must reproduce the recorded cash and inventory at every
mark, the PnL decomposition identity is asserted to machine precision, and
statistical tests verify Brownian √dt scaling and that informed flow actually
predicts price moves (and noise flow doesn't).

Engineering hygiene: the whole package passes **`mypy --strict`** (typed API,
`py.typed` marker), `ruff`, and CI runs lint + types + tests on Python
3.11–3.13. Strategy comparisons use common random numbers with **paired
bootstrap inference**, so reported differences are measured on identical
markets, not across independent noise.

**Throughput** (`benchmarks/bench_book.py`): roughly **530k to 550k engine
operations/second** on an M4 Max, on a mixed limit/market/cancel workload, flat from an empty book to 100k
resting orders (lazy-heap best-price access, O(1) order lookup) — four orders
of magnitude above what the simulation consumes, despite the engine
deliberately favoring auditability over peak speed.

## Quickstart

```bash
uv venv && uv pip install -e ".[dev,plot]"
```

```bash
.venv/bin/python -m pytest
```

```bash
.venv/bin/mm-sim all
```

`mm-sim all` (≈40s, single-threaded) regenerates every figure in
`docs/figures/` and the raw numbers in `results/summary.json`. Individual
stages: `mm-sim calibrate | episode | compare | sweep-gamma | sweep-sigma |
sweep-latency`. `mm-sim baselines` (about 12 minutes) tunes the simple inventory
rules and writes `results/baselines.json`. Engine benchmark:

```bash
.venv/bin/python benchmarks/bench_book.py
```

## Repository map

```
src/market_maker_sim/
├── orders.py        order & event types (integer-tick prices, frozen events)
├── book.py          matching engine: price-time priority, lazy heaps, eager cancels
├── flow.py          latent price + noise / informed / value trader populations
├── strategy.py      Avellaneda-Stoikov + symmetric and linear-skew baselines
├── calibration.py   fit λ(δ)=Ae^(−kδ); microstructure-robust σ estimation
├── backtest.py      event loop, quote management, exact accounting
├── metrics.py       PnL decomposition, Sharpe, markouts, summaries
├── plotting.py      all figures (colorblind-safe, fixed series identities)
└── experiments.py   CLI: mm-sim {all,calibrate,episode,compare,sweep-*,baselines}
tests/               83 tests: scenarios, differential+property, statistical
benchmarks/          engine throughput micro-benchmark
docs/DESIGN.md       the microstructure reasoning behind every decision
docs/RESULTS.md      full results write-up
```

## Documentation

* **[docs/DESIGN.md](docs/DESIGN.md)** — why inventory skew works, what
  adverse selection is and how the flow produces it, why prices are integer
  ticks, why σ must be estimated at coarse intervals (volatility-signature
  effect), how the decomposition identity is derived, and the known
  limitations.
* **[docs/RESULTS.md](docs/RESULTS.md)** — the full write-up: head-to-head
  comparison, γ frontier, adverse selection vs. σ, and what each experiment
  demonstrates.

## Possible extensions

Maker/taker fees, latency modeling, competing market makers, informed limit
orders, and replay against recorded crypto LOB feeds (the engine's event
interface is already order-message-shaped).

## References

* Avellaneda, M. and Stoikov, S. (2008). *High-frequency trading in a limit
  order book.* Quantitative Finance, 8(3), 217–224.
