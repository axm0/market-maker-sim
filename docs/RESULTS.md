# Results

All numbers reproduce with `mm-sim all` (≈40s, single-threaded), except the
tuned rules at the end of section 4, which need `mm-sim baselines`. Default
market: tick $0.01, initial price $100, efficient-price volatility σ = $0.01/√s,
600s sessions, 24 seeds per configuration, strategies compared on common random
numbers. The strategy never sees generator truth: it runs on σ̂ = 0.0113 $/√s
(estimated from 5s realized volatility; true value 0.01) and k̂ = 72.8/$
(fitted from flow-only fill intensities). Raw data: `results/summary.json`.

## 1. Calibration: the assumed fill-intensity law actually holds

![fill intensity](figures/fill_intensity.png)

The A-S model *assumes* quotes at depth δ fill at rate `λ(δ) = A e^{−kδ}`. In
this simulator that law is emergent, not imposed: measured from flow-only
runs, log fill intensity is linear in depth with **R² = 0.993** (A = 1.86/s,
k = 72.8/$). This closes the loop between the environment and the strategy's
model class — the strategy is optimal *for a market like this one*, with
parameters measured, not assumed.

## 2. Head-to-head: A-S vs. fixed symmetric quotes

| | Avellaneda-Stoikov (γ=0.01) | Fixed ±1 tick | Fixed ±2 ticks | Fixed ±3 ticks |
|---|---|---|---|---|
| Mean final PnL | $8.93 | $6.08 | $9.47 | $7.33 |
| Std of final PnL | $2.43 | $2.86 | $4.03 | $3.60 |
| Episode Sharpe (across seeds) | 3.67 | 2.13 | 2.35 | 2.03 |
| Spread capture / inventory PnL | $19.34 / −$10.41 | $22.72 / −$16.64 | $16.26 / −$6.80 | $11.03 / −$3.69 |
| Mean \|inventory\| | 5.9 sh | 14.7 sh | 13.8 sh | 12.5 sh |
| Mean max \|inventory\| (cap 30) | 25.6 sh | 29.7 sh | 29.2 sh | 27.5 sh |
| Mean quoted spread | 3.7 ticks | 2.6 ticks | 4.6 ticks | 6.6 ticks |
| Volume | 1154 sh | 1892 sh | 764 sh | 360 sh |
| 5s markout, all / informed / noise ($/sh) | −0.010 / −0.024 / −0.002 | −0.008 / −0.019 / 0.000 | −0.009 / −0.026 / −0.001 | −0.012 / −0.034 / −0.002 |

![pnl distributions](figures/pnl_distributions.png)

**Paired inference** (episodes share seeds, so the difference is measured on
identical markets). The ranges are bootstrap 95% intervals over 24 seeds:

| A-S compared with | Mean PnL difference | Episodes won | Mean \|inventory\| difference | Ratio of PnL std |
|---|---|---|---|---|
| Fixed ±1 tick | +$2.85 (+1.36 to +4.45) | 79% | −8.8 sh (−9.7 to −7.9) | 0.85 (0.63 to 1.18) |
| Fixed ±2 ticks | −$0.53 (−2.41 to +1.40) | 46% | −7.9 sh (−8.9 to −6.9) | 0.60 (0.43 to 0.95) |
| Fixed ±3 ticks | +$1.60 (−0.22 to +3.36) | 71% | −6.6 sh (−8.2 to −5.0) | 0.68 (0.48 to 1.02) |

A-S does not earn more than the best fixed quote, 2 ticks. It holds less than
half the inventory of every fixed quote. Its PnL standard deviation is the
lowest of the four, but with 24 seeds only the interval against 2 ticks
excludes no difference.

The economics, not just the numbers:

* **All four quoters are profitable** (the noise flow subsidizes the market), but
  the fixed quotes passively accumulate inventory: with no skew, the position
  random-walks between the hard limits (mean |q| 12.5 to 14.7).
* **The skew works as the theory says.** The reservation-price shift tilts fill
  probabilities so the position mean-reverts, without ever crossing the spread
  to dump risk. A-S trades less than the 1 tick quote and more than the other two.
* **The decomposition shows where PnL comes from.** Inventory PnL is negative for
  all four. That is adverse selection showing up in the carried position (fills
  correlate with subsequent drift). It costs 73% of spread capture at 1 tick,
  54% for A-S, 42% at 2 ticks and 34% at 3 ticks.
* **Markouts identify who you lose to.** Fills against informed counterparties
  mark out at −1.9, −2.6 and −3.4 ticks/share at 1, 2 and 3 ticks, and −2.4 for
  A-S. Fills against noise are between 0 and −0.2 ticks. Tighter quotes get
  picked off on smaller mispricings.

A single-episode view of the mechanism (quotes hugging the mid, inventory
mean-reverting around zero, spread capture climbing steadily while inventory
PnL bleeds):

![episode](figures/episode_avellaneda_stoikov.png)

## 3. Risk aversion sweep: γ prices the risk-return frontier

![gamma sweep](figures/gamma_sweep.png)

| γ (1/$) | mean PnL | std PnL | mean \|q\| | spread (ticks) |
|---|---|---|---|---|
| 0.001 | $8.78 | 4.55 | 13.2 | 3.4 |
| 0.01 | $8.93 | 2.43 | 5.9 | 3.7 |
| 0.05 | $6.03 | 1.51 | 2.8 | 4.0 |
| 0.3 | −$1.75 | 1.34 | 1.3 | 5.2 |

γ is not a nuisance parameter — it selects a point on a risk-return frontier:

* **γ → 0**: the skew vanishes, inventory balloons (|q| 13.2), mean PnL is
  the same as γ=0.01 but with nearly twice the variance — you are paid the
  same to carry much more risk.
* **Moderate γ (0.005–0.02)**: inventory is controlled at almost no cost in
  mean PnL. This is the regime the model is for.
* **Large γ**: the strategy pays for insurance it doesn't need — the skew
  term (γσ²τ per unit) grows past the half-spread, so after every fill the
  strategy immediately sheds inventory at sacrificed edge, and the widening
  spread loses the fill flow; by γ=0.3 it loses money outright.

The monotone middle and right panels (inventory ↓, spread ↑ in γ) match the
closed-form comparative statics exactly.

## 4. Volatility sweep: adverse selection scales with σ

![sigma sweep](figures/sigma_sweep.png)

Raising σ gives informed traders more edge per trade — the efficient price
gets further through stale quotes before the book reprices. Both A-S inputs
(σ̂, k̂) are re-estimated per regime.

* **The adverse-selection signature is clean**: 5s markouts against informed
  counterparties deepen monotonically from −1.4 to −5.3 ticks/share as σ
  rises, while markouts against noise stay pinned near zero at every σ. That
  contrast *is* adverse selection, isolated in one figure.
* **A-S has a higher Sharpe than every fixed quote that ignores inventory**, up
  to σ=0.02: 7.7 vs 4.2 for the best one (σ=0.005), 4.1 vs 2.3 (σ=0.01), 2.2 vs
  1.1 (σ=0.02). With 24 seeds the Sharpe values themselves are rough: on 200
  other seeds the first one is 5.3 vs 3.9. Simple rules that do control inventory
  beat A-S, see below. A fixed quote sometimes has the higher *mean*:
  2 ticks at σ=0.01 ($9.47 vs $8.53) and 3 ticks at σ=0.02 ($10.06 vs $7.79). The latter
  comes with 2.6× the standard deviation — it is being paid for unpriced
  inventory risk.
* **σ=0.03 is a failure case**: A-S ≈ $0 ± 6.3, against
  $6.5 ± 12.2 at 3 ticks, −$9.3 ± 11.8 at 2 and −$35.9 ± 14.1 at 1.
  With the tick, spread, and flow held fixed, volatility this high makes the
  mid itself unreliable (mid–p* gap p95 ≈ 11 ticks) and passive quoting at a
  fixed γ stops paying. A real desk would widen γ, quote wider, or pull
  quotes — the model tells you *that* through its inputs, but only if you let
  γ respond to the regime. We report the fixed-γ result rather than tuning it
  away.

### Simple inventory rules, tuned on other seeds

The fixed quotes have no inventory control at all, so beating them does not show
that the A-S formula is needed. `mm-sim baselines` compares A-S with two simple
rules:

* **Linear skew**: a fixed half-spread around `mid − b·q`, with b in ticks per
  share. It uses no volatility estimate, no fill-intensity fit and no horizon.
* **Tighter limit**: the plain fixed quote, with a hard limit of 5 to 20 shares
  instead of 30.

One tuning rule applies to every family at every σ: run the whole grid on seeds
2000 to 2099, keep the setting with the highest Sharpe, and report only that one
on seeds 10000 to 10199. The grids are half-spreads of 1, 2 and 3 ticks with b of
0.05, 0.1, 0.2 and 0.4 or limits of 5, 10, 15 and 20, and for A-S γ of 0.005,
0.01, 0.02 and 0.05. A-S also gets σ̂ and k̂ estimated again for each σ.

| σ | Strategy | Setting | Mean PnL | Std | Sharpe | Mean \|q\| | A-S (γ=0.01) minus this, Sharpe | Tuned A-S minus this, Sharpe |
|---|---|---|---:|---:|---:|---:|---:|---:|
| 0.005 | A-S | γ=0.01 | $8.09 | $1.54 | 5.26 | 8.3 |  | +0.71 (+0.01 to +1.44) |
| 0.005 | A-S, tuned | γ=0.05 | $7.09 | $1.19 | 5.97 | 4.5 | −0.71 (−1.44 to −0.01) |  |
| 0.005 | Linear skew | 1 tick, skew 0.1 | $6.05 | $0.93 | 6.48 | 2.6 | −1.23 (−2.10 to −0.42) | −0.52 (−1.45 to +0.39) |
| 0.005 | Tighter limit | 1 tick, limit 5 | $4.24 | $0.70 | 6.02 | 2.1 | −0.77 (−1.58 to −0.03) | −0.06 (−0.89 to +0.72) |
| 0.005 | Plain fixed | 1 tick | $8.10 | $2.10 | 3.87 | 13.5 | +1.39 (+0.80 to +2.01) | +2.10 (+1.44 to +2.83) |
| 0.005 | Plain fixed | 2 ticks | $5.69 | $2.12 | 2.68 | 12.8 | +2.58 (+2.11 to +3.10) | +3.28 (+2.70 to +3.96) |
| 0.005 | Plain fixed | 3 ticks | $3.27 | $2.17 | 1.50 | 11.2 | +3.75 (+3.30 to +4.30) | +4.46 (+3.93 to +5.12) |
| 0.01 | A-S | γ=0.01 | $8.57 | $2.19 | 3.90 | 6.3 |  | +0.26 (−0.39 to +0.91) |
| 0.01 | A-S, tuned | γ=0.02 | $7.95 | $1.91 | 4.16 | 4.4 | −0.26 (−0.91 to +0.39) |  |
| 0.01 | Linear skew | 1 tick, skew 0.1 | $6.03 | $1.26 | 4.80 | 3.0 | −0.90 (−1.58 to −0.26) | −0.64 (−1.42 to +0.12) |
| 0.01 | Tighter limit | 1 tick, limit 10 | $6.73 | $1.50 | 4.48 | 4.4 | −0.57 (−1.30 to +0.12) | −0.31 (−1.11 to +0.45) |
| 0.01 | Plain fixed | 1 tick | $5.75 | $4.04 | 1.42 | 14.4 | +2.48 (+1.99 to +3.03) | +2.74 (+2.29 to +3.28) |
| 0.01 | Plain fixed | 2 ticks | $8.96 | $4.18 | 2.14 | 13.7 | +1.76 (+1.25 to +2.31) | +2.02 (+1.52 to +2.59) |
| 0.01 | Plain fixed | 3 ticks | $7.33 | $4.25 | 1.72 | 13.2 | +2.18 (+1.72 to +2.69) | +2.44 (+1.95 to +3.01) |
| 0.02 | A-S | γ=0.01 | $7.07 | $3.51 | 2.01 | 4.4 |  |  |
| 0.02 | A-S, tuned | γ=0.01 | $7.07 | $3.51 | 2.01 | 4.4 |  |  |
| 0.02 | Linear skew | 3 ticks, skew 0.1 | $10.50 | $3.70 | 2.84 | 4.5 | −0.83 (−1.25 to −0.43) | −0.83 (−1.25 to −0.43) |
| 0.02 | Tighter limit | 3 ticks, limit 5 | $6.85 | $1.92 | 3.57 | 2.2 | −1.56 (−2.11 to −1.08) | −1.56 (−2.11 to −1.08) |
| 0.02 | Plain fixed | 1 tick | −$10.94 | $8.61 | −1.27 | 15.9 | +3.28 (+3.00 to +3.63) | +3.28 (+3.00 to +3.63) |
| 0.02 | Plain fixed | 2 ticks | $3.69 | $7.41 | 0.50 | 15.3 | +1.51 (+1.24 to +1.81) | +1.51 (+1.24 to +1.81) |
| 0.02 | Plain fixed | 3 ticks | $9.00 | $9.02 | 1.00 | 14.6 | +1.02 (+0.74 to +1.32) | +1.02 (+0.74 to +1.32) |

The ranges are paired bootstrap 95% intervals over the 200 seeds.

* **The linear skew has a higher Sharpe than A-S with γ=0.01 at every σ.** Against
  the tuned A-S the difference is clear only at σ=0.02. At 0.005 and 0.01 the
  interval includes zero.
* **A-S earns more money at low σ.** It makes $2.04 more per session than the
  linear skew at σ=0.005 (+$1.79 to +$2.29) and $2.53 more at 0.01 (+$2.19 to
  +$2.87), with more variance. At σ=0.02 it makes $3.43 less (−$4.12 to −$2.74).
* **At σ=0.02 the skew rule quotes wider.** Tuning picked 3 ticks, which gave an
  average spread of 6.9 ticks against 5.5 for A-S. I did not test how much of the
  gap comes from that.
* **No single simple rule is best everywhere.** The setting changes with σ, and the
  tighter limit wins at σ=0.02. Some picks are at the edge of their grid, so a
  wider search could still improve them.

## 5. Latency sweep: what quote staleness actually costs

![latency sweep](figures/latency_sweep.png)

The requote interval is the harness's latency knob: a slower quoting loop
reacts later to mid moves and inventory changes. Slowing from 0.25s to 10s
cuts PnL by ~44% ($8.93 → $5.04) and volume by ~62%.

The *channel* is the interesting part. The folk story is "slow quotes get
picked off" — deeper markouts. That is not what happens here: per-fill
markouts actually *shrink* with latency (informed markouts go from −2.4 to
−1.7 ticks) while volume collapses. The mechanism: informed traders in this
flow only attack the touch, and a stale quote left behind by the drifting mid
is protected by the resting depth in front of it — so staleness costs you the
*fills you no longer get* (and slower inventory control), not worse prices on
the fills you do get. Pick-off risk would need informed flow that snipes deep
into the book (a documented extension). An honest simulator tells you which
mechanism your assumptions actually produce.

There is also a small cost to quoting *too* fast: at 0.1s the strategy
re-prices on every half-tick bounce of the mid, churning away its FIFO queue
priority; 0.25s is the sweet spot in this regime.

## 6. Engine throughput

`benchmarks/bench_book.py` (M4 Max, CPython 3.12): **roughly 530,000 to 550,000
operations/second** on a mixed workload (50% limit / 20% market / 30% cancel),
flat from an empty book to 100,000 preloaded resting orders — best-price
access is a lazy heap (O(log n)) and order lookup is O(1), so nothing scales
with book size. The engine deliberately trades peak speed for auditability
(eager cancels, per-event allocation); at ~20 simulated events/second in the
backtest, that leaves four orders of magnitude of headroom.

## 7. What the simulator demonstrates

1. **Inventory skew is the cheap risk control.** Tilting quote *probabilities*
   (reservation price) cuts mean inventory by 53% to 60% against fixed quotes
   with identical plumbing on common random numbers, with no clear change in
   mean PnL against the best of them (2 ticks).
2. **Adverse selection is measurable and attributable.** Markouts split by
   counterparty pin the systematic losses on informed flow, deepening with
   σ, while noise flow is confirmed as the (near-)free revenue source.
3. **Model inputs must be estimated with microstructure care.** The naive
   high-frequency σ̂ is inflated 1.5–2.5× by bid-ask bounce; feeding it to A-S
   makes the skew overshoot and destroys performance. Sampling realized vol at
   5s (volatility-signature reasoning) fixed this — the single most
   instructive bug of the project.
4. **Theory holds where its assumptions hold, and degrades where they don't.**
   The exponential fill law emerges from the flow (R²=0.99), and A-S has a
   higher Sharpe than fixed quotes without inventory control up to σ=0.02. A
   tuned linear skew has a higher one still, so the gain comes from controlling
   inventory more than from the exact formula. At extreme σ with fixed γ, discrete
   ticks, passivity clipping, and mid-anchoring failure break the model's
   assumptions and it says so in the PnL.
5. **Latency costs show up where your flow model says they do.** Here,
   staleness costs volume and inventory control, not per-fill pick-offs —
   because informed traders only attack the touch. The claim "speed protects
   you from adverse selection" is a statement about the *flow*, and this
   simulator makes that dependence explicit.
