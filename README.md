# SPY 12-Month Momentum

Long SPY when its trailing 12-month return is positive. Hold cash when that return is zero or negative.

This is a long/flat time-series momentum rule: one asset, one parameter, no short book. The signal is the sign of the 252-trading-day price change. The backtest steps aside in sustained downtrends instead of trying to pick a bottom.

## Rule

| | |
|---|---|
| Asset | SPY |
| Lookback | 252 trading days |
| Long | Trailing return > 0 |
| Cash | Trailing return ≤ 0 |
| Turnover | 35 trades over the full sample |

`pay_the_bills_momentum.py` writes that signal for the backtest framework: `+1` when momentum is positive, `-1` otherwise. The tested book is long or flat, not short.

## Results

Sample: 2004-01-01 to 2026-12-31. Costs: 5 bps slippage per side and $0.002 per share. Cash hurdle in the framework: 5% a year.

| Metric | Strategy | SPY buy and hold |
|---|---:|---:|
| CAGR | 7.04% | 10.23% |
| Max drawdown | −28.51% | ~−55% |
| Excess over cash | +2.04% | +5.23% |
| Trades | 35 | 0 |

Both research targets pass. Return clears cash by about 2 percentage points at the framework's 5% risk-free rate (closer to 5 points against realized T-bill yields of roughly 1.5–2% over the sample). Maximum drawdown stays well inside buy-and-hold.

Buy-and-hold still compounds faster. The point of the filter is the drawdown, not a higher CAGR.

The full note is in [`writeup.md`](writeup.md). The backtest report is [`PayTheBills_Report.pdf`](PayTheBills_Report.pdf).

## Why 12 months

Bear markets tend to keep going. Slow information diffusion, forced selling, and herding stretch downtrends, so the sign of the past year is a usable filter on the equity risk premium. The same idea shows up in time-series momentum (Moskowitz, Ooi, and Pedersen 2012) and in simple moving-average timing (Faber 2007).

Shorter windows were rejected before this one was kept:

- RSI mean reversion drew down harder than buy-and-hold in 2008–09. A crash is not a dip that has to revert.
- A 50/200-day moving-average cross worked, with a larger max drawdown (33.7% versus 28.5%) for similar returns, because it was slower to get back in.
- 3- and 6-month momentum means more trades. At 5 bps a side, that turnover eats the edge.

Twelve months was the shortest specification that stayed simple and still cleared both targets.

## Where it can fail

- **Fast crashes.** A one-year lookback is late. March 2020-style selloffs can do their damage before the signal turns off.
- **Sideways markets.** Small flips around zero produce whipsaw with no trend to pay for it.
- **High cash yields.** If T-bills pay 7–8%, a ~7% CAGR no longer clears a "cash plus 1–2%" hurdle.
- **Weaker trend persistence.** If medium-term equity autocorrelation fades, the filter stops earning its keep.

## What is in this repo

| File | Role |
|---|---|
| `pay_the_bills_momentum.py` | Strategy plugin. Registers a 252-day momentum signal. |
| `config.py` | Backtest settings used for the reported run. |
| `config_changes.diff` | Diff against the framework defaults. |
| `writeup.md` | Research note: hypothesis, rejects, failure modes, results. |
| `PayTheBills_Report.pdf` | Backtest report. |

The strategy file is a plugin. It imports `helpers.registry`, `helpers.timeframe_utils`, and `config` from the backtest framework, and it belongs in that framework's `custom_strategies/` directory. This folder is the research snapshot, not a standalone runner.

Settings that differ from the framework defaults:

- Data provider: Yahoo, so no API key is required.
- Portfolio: `SPY` only.
- Allocation: 100% of equity per position (`allocation_per_trade = 1.0`).
- Fill, costs, and the cash rate left at the defaults: next-day open, 5 bps, $0.002 per share, 5% risk-free rate.

## References

- Moskowitz, T. J., Ooi, Y. H., & Pedersen, L. H. (2012). Time series momentum. *Journal of Financial Economics*, 104(2), 228–250.
- Faber, M. T. (2007). A quantitative approach to tactical asset allocation. *Journal of Wealth Management*, 9(4), 69–79.
